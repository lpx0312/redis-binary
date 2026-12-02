# 设计决策：glibc 基线与 Redis 分发策略

> **结论先行：源码编译出的 ELF 二进制，兼容性由编译机的 glibc 版本决定，与发行版无关。**
> 本项目最终选择 **glibc 2.17（CentOS 7）单基线**，只按 CPU 架构产出 `amd64` / `arm64`
> 两个包，目标机零依赖安装。

## 1. 问题从哪来

最初参照 kubekey 的 `hack/gen-repository-iso/dockerfile.*`，为每个系统准备一个 Dockerfile。
真正落地时发现：kubekey 的做法和 Redis 二进制打包，解决的不是同一个问题。

| 对比项 | kubekey | redis-binary |
| ---- | ---- | ---- |
| 产物 | 各发行版仓库里的原生 RPM / DEB 包 | 从源码编译出的 ELF 二进制 |
| 与系统的关系 | 强绑定：CentOS 7 的 RPM 装不到 Ubuntu，麒麟的源只有麒麟有 | 只依赖编译机 glibc 版本，与发行版无直接关系 |
| 是否必须逐系统 | 必须 | 不需要 |

所以“为什么 kubekey 有一堆 Dockerfile，而 Redis 只有一个”不是偷懒，而是产物形态不同。

## 2. 两类产物的兼容性模型

### 2.1 RPM / DEB：和系统强绑定

- 包内写死了依赖的系统库版本、包管理器元数据、安装脚本路径；
- 不同发行版的目录布局、systemd 版本、SELinux 策略都不同；
- 因此只能“一个系统一个包”，或者至少“一个发行版大版本一个包”。

### 2.2 ELF 二进制：只看 glibc 和动态库

- 编译时链接器把用到的每个 libc 函数标注上最低版本需求，例如 `memcpy@GLIBC_2.14`；
- 这个“需求清单”写死在 ELF 文件里，运行时由目标机的动态链接器检查；
- 只要目标机 glibc **≥ 需求清单里的最高版本**，就能运行；
- 发行版名字、包管理器、目录布局都不参与这个判断。

因此，**源码编译产物应该按 glibc 基线分档，而不是按操作系统分档。**

## 3. glibc 符号版本机制

### 3.1 机制

1. 编译时，链接器给每个引用的 libc 符号打上最低版本标签，例如 `memcpy@GLIBC_2.14`；
2. 运行时，目标机的 `ld-linux` 检查这些标签；
3. glibc 从 2.0 时代起严格保证旧符号永远存在，**向后兼容是它的 ABI 铁律**；
4. 在 glibc 2.17 上编译，需求清单最高就是 `GLIBC_2.17` 或更低；
5. 所以任何 glibc ≥ 2.17 的系统都能跑；反过来，在 2.36 上编译的包拿到 2.17 上会报
   `version 'GLIBC_2.34' not found`。

验证命令：

```bash
# 编译机 glibc
ldd --version | head -1

# 产物要求的最高 GLIBC 符号
objdump -T bin/redis-server | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -1
```

### 3.2 主流系统兼容矩阵

| 系统 | glibc | 能否运行 2.17 基线产物 |
| ---- | ---- | ---- |
| CentOS 7 | 2.17 | ✅（编译机本身） |
| CentOS 8 / Rocky 8 / Anolis 8 | 2.28 | ✅ |
| 麒麟 V10 SP1-SP3 | 2.28 | ✅ |
| openEuler 20.03 / 22.03 / 24.03 | 2.28 / 2.34 / 2.38 | ✅ |
| Debian 9 / 10 / 11 / 12 | 2.24 / 2.28 / 2.31 / 2.36 | ✅ |
| Ubuntu 16.04 / 18.04 / 20.04 / 22.04 / 24.04 | 2.23 / 2.27 / 2.31 / 2.35 / 2.39 | ✅ |

> 这张表是“能跑”的下界判断，不是“官方认证”。实际交付前仍应在目标系统做一次真机回归，
> 见 [testing.md](./testing.md)。

### 3.3 三个例外

1. **Alpine / musl 系统**：glibc 链接的二进制在 musl 上直接报错，跑不了；需要单独出 musl 静态包。
2. **glibc < 2.17**：主要是 CentOS 6（2.12），早已 EOL，一般不用管。
3. **架构不匹配**：x86_64 包不能丢到 aarch64 机器，所以 amd64 / arm64 各出一个。

除了这三条，没有其他会翻车的场景。

## 4. Redis 官方到底怎么发二进制

这一点容易想当然。实际调查结论是：**Redis 官方不发布独立的 Linux 预编译二进制。**

### 4.1 download.redis.io 上全是源码包

`https://download.redis.io/releases/redis-7.4.1.tar.gz` 解压出来是 `.c/.h` 和 Makefile，
需要用户自己编译。官方发布工具链（`utils/releasetools/01_create_tarball.sh` →
`scripts/tarball.sh`）只负责打源码 tarball、上传、生成哈希，全程没有编译步骤。

### 4.2 官方真正维护的“可运行二进制”是 Docker 镜像

`redis` 官方镜像由 docker-library/redis 维护（Redis 公司参与）：

- **debian 变体**：`FROM debian:bookworm-slim`（glibc 2.36），容器内
  `make -j$(nproc) BUILD_TLS=yes`，默认 jemalloc，amd64/arm64 多架构；
- **alpine 变体**：`FROM alpine:3.21`（musl），同样 `BUILD_TLS=yes`。

官方编译基线其实很新（Debian 12 / Alpine 3.21），不是“用很老的环境编译”。
它能在任何机器上跑，是因为容器自带 glibc，与宿主机无关——这和离线二进制包是两回事。

### 4.3 packages.redis.io：按操作系统分包的 apt/yum 仓库

官方确实提供二进制，但形态是 **按发行版 + 版本分的 `.deb` / `.rpm`**，
CentOS/Rocky/Ubuntu/Debian 各有各的包。注意：**官方做二进制分发时，恰恰是按系统逐个编译打包的。**

### 4.4 官方为什么不做“通用静态包”

1. **安全更新责任（最核心）**
   - 动态链接下，OpenSSL 出 CVE，发行版发一个 `libssl` 补丁包，重启即愈，Redis 官方不用动；
   - 静态二进制把 OpenSSL 冻进文件，每个 CVE 都要官方重新编译、重新发布、用户重新下载；
   - 对百万级下游部署，这是不可接受的持续运维责任。
2. **平台集成**
   - 发行版包能接入 systemd、日志轮转、SELinux 策略、发行版补丁流程；
   - 通用 tarball 是孤岛，不符合企业发行版的玩法。
3. **历史与商业模式**
   - antirez 时代的发布流程只有源码 tarball；
   - 后来的 Redis 公司靠 Redis Enterprise/Stack 商业化，OSS 侧“源码 + Docker 镜像 + 系统包”已覆盖所有场景。

**对自建 CI、离线分发到自己机房的场景，这三条理由都不成立**：CVE 来了重新点一次
workflow、发一个新版本即可；平台集成由自己的部署脚本负责。所以不能直接照搬官方的取舍。

## 5. 静态 musl 方案对比

| 维度 | musl 静态单二进制 | glibc 2.17 + 包内 lib（本项目） |
| ---- | ---- | ---- |
| 产物形态 | 6 个裸二进制，一个 tar.gz | `bin/` + `lib/` 目录结构 |
| 目标机要求 | 零要求，glibc/musl 通吃（含 Alpine） | glibc ≥ 2.17，Alpine 跑不了 |
| 库版本混乱免疫力 | 完全免疫（OpenSSL 1.0/3 之争与它无关） | 依赖 RPATH 正确性，但已用三道检查兜住 |
| 运维心智 | 最低：扔上去就能跑 | 需要理解 glibc 基线概念 |
| 性能 | jemalloc 静态链入，musl malloc 的弱势不影响 Redis；网络栈无差异 | 与官方一致 |
| DNS | musl 自带 resolver：只认 `/etc/hosts` + `/etc/resolv.conf`，不支持 LDAP/mDNS 等 NSS 扩展 | 走 glibc NSS，行为与常规系统一致 |
| 体积 | 每个二进制约 5–8 MB | 约 8 MB/包（含两个 .so） |
| CVE 响应 | OpenSSL 冻在文件里，需重新发版 | 可替换包内 `.so`，也可重新发版 |
| 适用场景 | 装完就走的部署工具、机器多且杂、无 CVE 整改时限 | 生产长期运行、安全合规敏感、有 CVE 整改流程 |

**最终选择：glibc 2.17 + 包内 lib。** 理由：

- 与企业和发行版的常规做法一致（动态链接、库可替换）；
- 覆盖麒麟、openEuler、CentOS、Debian 等全部目标系统；
- 保留动态库可替换的运维灵活性；
- 静态方案留作备选，遇到“目标机装不了任何东西”的极端场景再切。

## 6. 最终决策

- **编译基线**：CentOS 7.9.2009，glibc 2.17，单档；
- **架构**：amd64 / arm64 各一个包；
- **产物命名**：`redis-<version>-linux-amd64.tar.gz` / `redis-<version>-linux-arm64.tar.gz`；
- **运行时依赖**：只依赖目标机 glibc 本体；TLS 库在包内 `lib/`，jemalloc 静态链入；
- **不按系统分档**：CentOS 7 和麒麟 V10 编出来的包没有本质区别，按系统做 20 个 Dockerfile 是无意义开销。

## 7. 复用与边界

这套决策框架可以直接复用到其他源码编译型中间件（PostgreSQL、MySQL、Nginx、etcd 等）：

1. 先确认产物是“原生系统包”还是“源码编译 ELF”；
2. 是 ELF，就找目标机群的 **glibc 最低公约数**；
3. 用最低基线编译，向上兼容；
4. 把非 glibc 依赖打进包内并设 RPATH；
5. 用符号检查 + 泄漏检查 + 真机回归兜底。

PostgreSQL 17.11 的落地过程见
[postgresql-binary/docs/build-system.md](https://github.com/lpx0312/postgresql-binary/blob/main/docs/build-system.md)。

## 8. 相关文档

- [构建体系](./build-system.md)
- [真机验证](./testing.md)
- [README](../README.md)
