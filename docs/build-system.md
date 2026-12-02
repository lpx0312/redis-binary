# 构建体系：CentOS 7 基线、RPATH 与零依赖打包

> 目标：在 GitHub Actions 上从 Redis 官方源码编译，产出 `amd64` / `arm64` 两个
> **解压即用、目标机零依赖**的 tar.gz，并发布到 GitHub Release。

## 1. 总体架构

```mermaid
flowchart LR
    A["base/Dockerfile-glib2.17<br/>CentOS 7 + devtoolset + OpenSSL 1.1.1w"] --> B["build/Dockerfile<br/>编译镜像"]
    B --> C["build/redis-build-binary.sh<br/>下载源码 → make → 打包 → 自检"]
    C --> D["redis-&lt;ver&gt;-linux-&lt;arch&gt;.tar.gz"]
    D --> E["GitHub Release<br/>v&lt;ver&gt;"]
```

三层职责：

| 层 | 文件 | 职责 |
| ---- | ---- | ---- |
| 基础镜像 | [base/Dockerfile-glib2.17](../base/Dockerfile-glib2.17) | 固定 glibc 2.17 工具链、OpenSSL 1.1.1、patchelf |
| 编译镜像 | [build/Dockerfile](../build/Dockerfile) | 注入版本号/架构，执行编译打包脚本 |
| 容器内脚本 | [build/redis-build-binary.sh](../build/redis-build-binary.sh) | 下载、编译、收集、RPATH、自检、打 tar.gz |
| CI 编排 | [build/ci-build-binary.sh](../build/ci-build-binary.sh) | 建基础镜像 → 建编译镜像 → `docker cp` 提取产物 |
| 工作流 | [.github/workflows/build-binary.yml](../.github/workflows/build-binary.yml) | 手动触发、双架构并行、发布 Release |

## 2. 基础镜像：为什么必须是 CentOS 7

基础镜像不是随便选一个“老系统”，而是为了把 glibc 压到目标机群的最低公约数 2.17。

### 2.1 组件清单

| 组件 | 版本/来源 | 作用 | 不装会怎样 |
| ---- | ---- | ---- | ---- |
| CentOS | 7.9.2009 | 提供 glibc 2.17 | 基线不成立 |
| yum 源 | vault.centos.org / 南大镜像 | CentOS 7 已 EOL，官方源失效 | `yum install` 全部 404 |
| devtoolset | 11（amd64）/ 10（arm64） | 新编译器 + 只引用 2.17 老符号 | 系统 gcc 4.8.5 不支持 C11，Redis 7.x 编译失败 |
| OpenSSL | 1.1.1w，自编译到 `/usr/local` | Redis 7.x TLS 需要 ≥ 1.1.0 | 系统 1.0.2k 缺 `SSL_set1_host` 等 API |
| patchelf | 0.19.1 | 给二进制设 RPATH | yum/epel 版本太老，设 RPATH 可能静默失败 |
| Perl | `perl` + `perl-core` | OpenSSL `./configure` 需要 Perl 5 | 报 `You need Perl 5.` |
| pkg-config | `pkgconfig` | Redis Makefile 探测 OpenSSL | 静默拿到空参数，报 `openssl/ssl.h: No such file` |
| zlib-devel | 系统包 | OpenSSL 的 zlib 模式 | `libcrypto` 链接失败 |

### 2.2 CentOS 7 EOL 源修复

镜像里 `centos:7.9.2009` 自带的 yum 源已经全部失效，必须改指存档：

- amd64：`https://vault.centos.org/centos/$releasever/os/$basearch/`
- arm64：`https://vault.centos.org/altarch/$releasever/os/$basearch/`
- 国内加速：`ZONE=cn` 时改用 `https://mirror.nju.edu.cn/centos-vault/...`
- `gpgcheck=0`：存档源 key 对不上，构建镜像场景可接受

SCL（devtoolset）仓库也要单独改指存档源，否则 `centos-release-scl` 装完仍然找不到包。

### 2.3 devtoolset 的双架构差异

- amd64：`devtoolset-11`（GCC 11.2.1）；
- arm64：`devtoolset-10`（GCC 10.2.1）——aarch64 的 SCL 没有 `devtoolset-11-gcc` 本体；
- 安装后建统一软链 `/opt/rh/devtoolset -> devtoolset-{10,11}`，这样 Dockerfile 的 `ENV`
  和运行时 `source /opt/rh/devtoolset/enable` 不需要按架构分支。

> **坑**：devtoolset 的 `enable` 脚本在 `set -u` 下会引用未定义的 `MANPATH` / `PERL5LIB` /
> `INFOPATH`，arm64 上直接报 `unbound variable`。source 前先设空默认值。

### 2.4 为什么自编译 OpenSSL 1.1.1w

- CentOS 7 系统自带 `openssl-1.0.2k`；
- Redis 7.x 开 `BUILD_TLS=yes` 需要 OpenSSL ≥ 1.1.0，1.0.2 缺 `SSL_set1_host` 等 API；
- 装到 `/usr/local/openssl-1.1`，**不覆盖系统包**，CentOS 7 自身工具仍用 1.0.2；
- 通过 `PATH` + `PKG_CONFIG_PATH` 暴露给编译；
- 产物包内自带 `libssl.so.1.1` / `libcrypto.so.1.1`，目标机不用装 OpenSSL。

## 3. 编译与打包流程

### 3.1 下载源码

- 首选 `https://download.redis.io/releases/redis-<version>.tar.gz`；
- 失败时 GitHub 兜底：`https://github.com/redis/redis/archive/refs/tags/<version>.tar.gz`；
- 两个源都失败才让构建失败。

### 3.2 编译参数

```bash
make -j"$(nproc)" BUILD_TLS=yes OPENSSL_PREFIX=/usr/local/openssl-1.1
```

- `BUILD_TLS=yes`：启用 TLS；
- `OPENSSL_PREFIX`：**必须显式传**。Redis 的 Makefile 里，OpenSSL 头文件路径只认这个变量，
  pkg-config 只用于链接参数（`--libs`）。只做 pkg-config 预检、不传 `OPENSSL_PREFIX`，
  仍然会报 `openssl/ssl.h: No such file or directory`；
- jemalloc 默认静态链入 `redis-server`，不需要额外参数。

### 3.3 收集二进制

```text
redis-server
redis-cli
redis-benchmark
redis-sentinel
redis-check-aof
redis-check-rdb
```

老版本 make 不单独产出 `redis-sentinel`，直接复制 `redis-server`（官方发布包也这么做）。

### 3.4 收集 TLS 运行库

```bash
ldd bin/redis-server | awk '/=> \// {print $3}' | grep -E 'lib(ssl|crypto)' | sort -u
```

把解析到的 `libssl.so.1.1` / `libcrypto.so.1.1` 复制到包内 `lib/`。
glibc 自身的 `libc/libm/libpthread/libdl` **不打包**，由目标系统提供。

### 3.5 设置 RPATH

```bash
patchelf --set-rpath '$ORIGIN/../lib' bin/*
```

`$ORIGIN` 是 ELF 运行时变量，表示“当前二进制所在目录”。所以 `bin/redis-server` 会去
`bin/../lib` 找库，与解压路径无关，解压到任何目录都能用。

### 3.6 打包

```text
redis-<version>-linux-<arch>/
├── bin/    6 个二进制
└── lib/    libssl.so.1.1、libcrypto.so.1.1
```

```bash
tar czf redis-<version>-linux-<arch>.tar.gz redis-<version>-linux-<arch>
```

## 4. 零依赖原理

在目标机执行 `ldd`，依赖只有两类：

```text
linux-vdso.so.1
libssl.so.1.1    => .../redis-7.4.1-linux-amd64/lib/libssl.so.1.1     ← 包内
libcrypto.so.1.1 => .../redis-7.4.1-linux-amd64/lib/libcrypto.so.1.1  ← 包内
libc.so.6        => /lib64/libc.so.6
libm.so.6        => /lib64/libm.so.6
libpthread.so.0  => /lib64/libpthread.so.0
libdl.so.2       => /lib64/libdl.so.2
```

| 依赖 | 来源 | 目标机要不要装 |
| ---- | ---- | ---- |
| `libc` / `libm` / `libpthread` / `libdl` | glibc 本体拆出的文件 | 不用，任何 Linux 必然有 |
| `libssl` / `libcrypto` | 包内 `lib/`，RPATH 引用 | 不用，与系统 OpenSSL 版本无关 |
| jemalloc | 静态链入 `redis-server` | 不用，`ldd` 里看不到 |

**唯一跑不了的场景**：Alpine/musl、glibc < 2.17、架构不匹配。

## 5. 三道质量防线

### 5.1 GLIBC 符号检查（构建时失败）

```bash
MAX_GLIBC=$(objdump -T bin/redis-server | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -1)
[ "$MAX_GLIBC" \> "GLIBC_2.17" ] && exit 1
```

这是最硬的一道：只要产物引用了高于 2.17 的符号，构建直接失败，不会把坏包发出去。

### 5.2 容器内冒烟测试

```bash
bin/redis-server --version
bin/redis-cli --version
ldd bin/redis-server | grep libssl   # 应解析到包内 lib/
```

### 5.3 依赖泄漏检查（PostgreSQL 项目补充）

编译容器里 `ldconfig` 能全局解析 `/usr/local` 的 OpenSSL，会掩盖“库没打进包”的问题。
所以在打包后增加一道检查：**所有非 glibc 依赖必须解析到包内，否则构建失败。**

Redis 当前脚本只打包了 `libssl/libcrypto`，依赖面小；如果以后增加 zlib 等依赖，
建议把 PostgreSQL 的泄漏检查移植过来（见
[postgresql-binary/docs/build-system.md](https://github.com/lpx0312/postgresql-binary/blob/main/docs/build-system.md)）。

## 6. 构建故障复盘

| # | 现象 | 根因 | 修复 |
| ---- | ---- | ---- | ---- |
| 1 | 新仓库 Actions 页面空白，workflow 不注册 | GitHub 对新仓库的 workflow 索引有延迟 | 修改 workflow 文件内容再推送，强制重新解析 |
| 2 | `OpenSSL configure` 报 `You need Perl 5.` | `centos:7` 基础镜像不带 Perl | 安装 `perl perl-core` |
| 3 | 编译报 `openssl/ssl.h: No such file or directory` | 缺 `pkg-config`，Redis Makefile 探测静默返回空 | 安装 `pkgconfig`，并加预检 |
| 4 | 预检通过但编译仍缺头文件 | Redis Makefile 头文件路径只认 `OPENSSL_PREFIX`，pkg-config 只管链接参数 | `make BUILD_TLS=yes OPENSSL_PREFIX=/usr/local/openssl-1.1` |
| 5 | 应用镜像构建时去 Docker Hub 拉基础镜像 | buildx 的 docker-container 驱动看不到本地 `--load` 的镜像 | 应用镜像改用经典 `docker build`（default 驱动） |
| 6 | arm64 构建报 `MANPATH: unbound variable` | devtoolset enable 脚本在 `set -u` 下引用未定义变量 | source 前 `export MANPATH="${MANPATH:-}" ...` |
| 7 | PG 目标机报 `cannot open shared object file: libcrypto.so.1.1` | 过滤 glibc 库的正则 `libc` 未锚定，前缀匹配掉了 `libcrypto` | 正则加 `.so` 后缀锚定 |
| 8 | PG 目标机缺 `libz.so.1` | OpenSSL 以 zlib 模式编译，`libcrypto` 依赖 libz；`*.so` 匹配不到 `*.so.1.1` | 用 `*.so*` 匹配，给 lib/ 下所有库设 `$ORIGIN` |
| 9 | 泄漏检查误报包内库 | ldd 打印 `$ORIGIN` 解析结果带 `bin/../` 路径段，按 `lib/` 子串比对会误报 | 按包根目录 `STAGE` 比对 |
| 10 | `matrix` + 动态 `runs-on` 触发 `startup_failure` | GitHub 启动阶段无法可靠解析动态 runner label | 拆成两个独立 job，`runs-on` 用静态字符串 |

第 7–9 条来自 PostgreSQL 项目，但任何“源码编译 + 包内 lib + RPATH”的方案都会遇到。

## 7. CI 流水线速览

- `compile-amd64`：`ubuntu-latest` 原生 runner；
- `compile-arm64`：`ubuntu-24.04-arm` 原生 arm64 runner，**不走 QEMU**，快且稳；
- 基础镜像在 runner 本地构建，用 buildx `type=gha` 缓存，不推任何 registry；
- 两个 job 各上传 artifact，`release` job 合并后生成 sha256 并发布到 `v<version>`；
- 不需要配置任何 registry secrets，只要有 `GITHUB_TOKEN` 和 `contents: write`。

完整 YAML 见 [.github/workflows/build-binary.yml](../.github/workflows/build-binary.yml)。

## 8. 本地构建

```bash
VERSION=7.4.1
ARCH=amd64

# 1. 基础镜像
docker buildx build --load --build-arg TARGETARCH=${ARCH} \
  -t redis-binary:base-glib-2.17 -f base/Dockerfile-glib2.17 .

# 2. 编译镜像
docker buildx build --load \
  --build-arg BASE_SYSTEM_VERSION=redis-binary:base-glib-2.17 \
  --build-arg REDIS_VERSION=${VERSION} --build-arg TARGETARCH=${ARCH} \
  -t redis-binary-build:${VERSION}-${ARCH} -f build/Dockerfile build/

# 3. 提取产物
docker create --name redis-extract redis-binary-build:${VERSION}-${ARCH} /bin/true
mkdir -p output && docker cp redis-extract:/root/output/. output/
docker rm -f redis-extract
```

国内网络给第 1 步加 `--build-arg ZONE=cn`；内网下载 patchelf 可加
`--build-arg GH_PROXY=https://gh.1102345.xyz/`。

## 9. 相关文档

- [设计决策](./design-decisions.md)
- [真机验证](./testing.md)
- [README](../README.md)
