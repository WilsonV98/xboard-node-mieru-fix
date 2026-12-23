# Xboard-Node mieru 用户热更新修复版（v1.13-mierufix1）

官方 v1.10～v1.13 的 mieru 节点不会更新用户名单：新注册、重置过 UUID 的用户要等后端重启才能连，被删除的用户反而还能连。这个版本修复了该问题，其余与官方 v1.13 相同。非官方版本。

## 一键安装

在每台 mieru 节点服务器上用 root 执行：

```bash
bash <(curl -fsSL https://github.com/WilsonV98/xboard-node-mieru-fix/releases/download/v1.13-mierufix1/install-fix.sh)
```

自动识别 amd64 / arm64，下载后校验 SHA256，备份原程序再替换；启动失败自动恢复。已经装过的机器重复执行不会重启。只支持 systemd 方式部署的节点。

恢复官方程序、查看版本：在上面的命令末尾加 ` rollback` 或 ` status`。

不能联网下载时，把 `install-fix.sh` 和对应架构的程序放在同一目录，执行 `bash install-fix.sh`。

## 会覆盖修复的操作

在节点上执行 `xbctl upgrade`，或重新运行面板给出的节点安装命令。之后重新执行一次一键安装即可。升级面板本身不影响。

## 源码

基于 https://github.com/cedar2025/xboard-node 的 v1.13，改动在 `mieru-user-update.patch`。编译需要 Go 1.26：

```bash
git clone --depth 1 -b v1.13 https://github.com/cedar2025/xboard-node && cd xboard-node
git apply ../mieru-user-update.patch
make build-linux VERSION=v1.13-mierufix1
```

新增的 mieru 入站改写自 sing-box（GPL-3.0），并使用 mieru（GPL-3.0）。
