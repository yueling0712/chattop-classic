# chattop 怀旧版

这里保存 chattop 各个历史版本的完整源码快照，供回看、对比和「考古」用。

- 正在开发的版本：https://github.com/yueling0712/chattop
- 本仓库不发布安装包，只有源码；每个版本对应一个 tag

## 版本索引

| tag | 说明 |
| --- | --- |
| `v1.0.0` | 最初的完整源码，只能连本机服务端联调，留作纪念 |
| `v1.1.0` | 第一版能公网使用的客户端 |
| `v1.1.1` | 好友分享（空间）、删好友、设备免验证、自动唤醒 |
| `v1.1.2` | 离线消息补发、未读红点、托盘常驻、引用转发多选表情、备注资料卡、群 @ |

新的版本发布后，本仓库会自动把主仓库的 tag 同步过来；旧版本只存档、不维护。

## 取某个版本的源码

- 网页：Tags 页找到对应版本，下载 `zip` 或 `tar.gz`
- 命令行：

```bash
git clone https://github.com/yueling0712/chattop-classic.git
cd chattop-classic
git checkout v1.1.1
```

## 自动同步

`.github/workflows/sync-history.yml` 每天凌晨从主仓库拉取 tag 并推送到本仓库。只新增、不删除，所以已经存进来的历史版本不会被覆盖或移除。
