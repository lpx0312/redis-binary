# 真机验证报告：测试矩阵、结果与盲区

> 验证对象：`redis-7.4.1-linux-amd64.tar.gz`（glibc 2.17 基线，Release `v7.4.1`）
> 验证目标：证明包在 CentOS 7（编译基线本身）和麒麟 V10（更高 glibc）上都能
> **零依赖安装、正常启动、持久化、TLS、Sentinel、压测**。
>
> 下表主机地址为 RFC 5737 文档保留地址，实际测试机已脱敏。

## 1. 验证环境

| 主机 | 系统 | glibc | 架构 | 结果 |
| ---- | ---- | ---- | ---- | ---- |
| 192.0.2.41 | CentOS 7 | 2.17 | x86_64 | ✅ 全部通过 |
| 192.0.2.42 | CentOS 7 | 2.17 | x86_64 | ✅ 全部通过 |
| 192.0.2.45 | 麒麟 V10 | 2.28 | x86_64 | ✅ 全部通过 |
| 192.0.2.46 | 麒麟 V10 | 2.28 | x86_64 | ⚠️ 未测：sshd 握手超时 |

192.0.2.46 的情况：能 ping 通、22 端口开着，但 SSH 握手持续超时，疑似 sshd 半挂。
它和 192.0.2.45 是同版本系统，45 通过基本等价，但**没有实测就不能算数**。
恢复后把包和测试脚本传过去跑一遍即可。

## 2. 测试矩阵

### 2.1 全部 6 个二进制可执行

```bash
for b in redis-server redis-cli redis-benchmark redis-sentinel redis-check-aof redis-check-rdb; do
  bin/$b --version
done
```

预期：全部输出版本信息；`redis-server` 显示 `v=7.4.1 malloc=jemalloc-5.3.0`。

### 2.2 依赖完整性

```bash
for b in bin/*; do
  if ldd "$b" 2>/dev/null | grep -q "not found"; then
    echo "FAIL: $b 有缺失库"; ldd "$b"; exit 1
  fi
done
```

重点看：

- `libssl.so.1.1` / `libcrypto.so.1.1` 是否解析到**包内** `lib/`；
- 除 glibc 四件套外，是否还有系统库依赖。

### 2.3 RDB 持久化

```bash
mkdir -p /tmp/rt
bin/redis-server --port 6379 --dir /tmp/rt --daemonize yes --save 1 1
bin/redis-cli -p 6379 set rdb_value ok
bin/redis-cli -p 6379 save
bin/redis-cli -p 6379 shutdown
bin/redis-check-rdb /tmp/rt/dump.rdb
# 重新启动，读回
bin/redis-server --port 6379 --dir /tmp/rt --daemonize yes
bin/redis-cli -p 6379 get rdb_value   # 应为 ok
```

> 断言坑：非 tty 下 `redis-cli` 输出不带引号，取到的是 `rdb_value` 而不是 `"rdb_value"`。
> 测试脚本按带引号比较会误判失败，实际 RDB 恢复是成功的。

### 2.4 AOF 持久化

```bash
bin/redis-server --port 6380 --dir /tmp/rt --appendonly yes --daemonize yes
bin/redis-cli -p 6380 set aof_value ok
bin/redis-cli -p 6380 shutdown
bin/redis-check-aof /tmp/rt/appendonlydir/appendonly.aof.manifest  # Redis 7 多部分 AOF
# 重新启动，读回
bin/redis-server --port 6380 --dir /tmp/rt --appendonly yes --daemonize yes
bin/redis-cli -p 6380 get aof_value   # 应为 ok
```

实测 `redis-check-aof` 报 `is valid`，重启后数据恢复。

### 2.5 TLS 模式（打包 libssl 的核心价值）

```bash
# 自签 CA + 服务端证书
openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -keyout ca.key -out ca.crt -subj "/CN=test-ca"
openssl req -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr -subj "/CN=localhost"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 1

# 纯 TLS 实例：port 0 关闭明文端口
bin/redis-server --port 0 --tls-port 6381 --dir /tmp/rt --daemonize yes \
  --tls-cert-file server.crt --tls-key-file server.key \
  --tls-ca-cert-file ca.crt --tls-auth-clients no

bin/redis-cli --tls --cacert ca.crt -p 6381 ping          # PONG
bin/redis-cli -p 6381 ping                                 # 应失败（明文端口已禁用）
```

这一项验证了：包内 `libssl/libcrypto` 能在目标机真正完成 TLS 握手，
而不是仅仅“ldd 能找到库”。

> 配置项坑：正确写法是 `tls-auth-clients`（复数），少写 s 会启动失败。

### 2.6 Sentinel

```bash
cat > /tmp/rt/sentinel.conf <<'EOF'
port 26379
sentinel monitor mymaster 127.0.0.1 6379 1
sentinel down-after-milliseconds mymaster 5000
EOF

bin/redis-sentinel /tmp/rt/sentinel.conf --daemonize yes
bin/redis-cli -p 26379 sentinel master mymaster
bin/redis-cli -p 26379 shutdown
```

预期：`sentinel master` 返回 master 地址、端口、状态等字段；能优雅关闭。

### 2.7 压力测试

```bash
bin/redis-benchmark -h 127.0.0.1 -p 6379 -n 5000 -c 20 -q
```

实测：全部命令 **20 万+ QPS**，p50 延迟约 **0.047 ms**。
（数值随机器规格变化，这里只证明包没有性能异常。）

## 3. 结果汇总

| 测试项 | 192.0.2.41 | 192.0.2.42 | 192.0.2.45 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| 6 个二进制 | ✅ | ✅ | ✅ | 版本、依赖均正常 |
| ldd 无缺库 | ✅ | ✅ | ✅ | libssl/libcrypto 走包内 |
| RDB 持久化 | ✅ | ✅ | ✅ | SAVE → check-rdb → 重启恢复 |
| AOF 持久化 | ✅ | ✅ | ✅ | check-aof valid → 重启恢复 |
| TLS | ✅ | ✅ | ✅ | 纯 TLS 实例 + `--tls` 读写 |
| Sentinel | ✅ | ✅ | ✅ | 启动、查询、关闭 |
| Benchmark | ✅ | ✅ | ✅ | 20 万+ QPS，p50 0.047ms |

**192.0.2.41 / 42（CentOS 7，glibc 2.17）：ALL FULL TESTS PASSED**
**192.0.2.45（麒麟 V10，glibc 2.28）：ALL FULL TESTS PASSED**

从第一次起停测试开始，Redis 包本身没有暴露过缺陷；补测过程中修的都是测试脚本自身的问题。

## 4. 测试脚本自身的坑

| # | 现象 | 根因 | 修复 |
| ---- | ---- | ---- | ---- |
| 1 | `pkill -f` 把自己的 shell 也杀了 | 匹配串出现在当前 shell 命令行里 | 用 pidfile 精确 kill，或 `pkill -f` 加更严格的模式 |
| 2 | AOF 实例日志显示 Ready，但脚本立即连接失败 | `--daemonize yes` 返回与端口就绪之间有竞态 | 加 `wait_up`：循环 `redis-cli ping` 直到成功 |
| 3 | RDB 恢复断言误判失败 | 非 tty 下 `redis-cli` 输出不带引号 | 比较 `rdb_value`，不要比较 `"rdb_value"` |
| 4 | TLS 实例起不来 | 配置项写成 `tls-auth-client`（单数） | 正确是 `tls-auth-clients`（复数） |
| 5 | `cd` 到目录后启动实例，实际没生效 | shell 的 `&` 优先级把 `cd ... && ...` 整条链后台化，工作目录/参数被切断 | 用 `--dir` 显式指定目录，或用子 shell 包住 |

## 5. 未覆盖项

1. **arm64 包没有在真实 arm64 机器上跑过**。CI 内只做了容器冒烟和 GLIBC 符号检查；
   Release 里的 arm64 tarball 目前只有“编译成功”级别的置信度。
   如有鲲鹏/飞腾/树莓派等 arm 机器，拿 `redis-7.4.1-linux-arm64.tar.gz` 跑同一套测试即可。
2. **192.0.2.46 未测**（sshd 无响应）。
3. **多节点场景未测**：主从复制、Sentinel 故障转移、Cluster 分片。
   这些属于部署层验证，建议在真实部署方案里单独做。
4. **Alpine/musl 未测**，按设计不支持（glibc 二进制在 musl 上跑不了）。

## 6. 复现说明与缺口

- 本次测试的原始 `full-test.sh` **没有提交进仓库**，测试机 `/tmp/redis-binary-test`
  也已不存在；目前只有本文的命令清单和结果记录。
- 建议后续重建 `full-test.sh` 并纳入仓库（例如 `test/full-test.sh`），
  至少覆盖本文七项，作为每次发版的回归脚本。
- 包和校验文件可从 Release 获取：
  `https://github.com/lpx0312/redis-binary/releases/tag/v7.4.1`

## 7. 与 PostgreSQL 17.11 测试的对照

| 维度 | Redis 7.4.1 | PostgreSQL 17.11 |
| ---- | ---- | ---- |
| 编译基线 | glibc 2.17 | glibc 2.17 |
| 测试机器 | 3 台（CentOS 7 ×2、麒麟 V10 ×1） | 3 台（CentOS 7 ×2、麒麟 V10 ×1） |
| 通过情况 | 3/3 通过 | 3/3 通过 |
| 性能 | benchmark 20 万+ QPS | pgbench 3203 / 4961 / 9318 TPS |
| 未覆盖 | arm64 真机、多节点 | TLS、TCP、arm64 真机、物理备份/PITR、locale |

PostgreSQL 的详细测试记录见
[postgresql-binary/docs/test-report.md](https://github.com/lpx0312/postgresql-binary/blob/main/docs/test-report.md)。

## 8. 相关文档

- [设计决策](./design-decisions.md)
- [构建体系](./build-system.md)
- [README](../README.md)
