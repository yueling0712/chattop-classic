# chattop 怀旧版

这里保存 chattop 各个历史版本的源码快照，并挂着每个版本重新构建的安装包，供回看、对比和「考古」用。

- 正在开发的版本（下最新）：https://github.com/yueling0712/chattop/releases/latest
- 本仓库只存档、不维护；每个版本对应一个 tag + 一个 Release

## 版本索引

| tag | 说明 |
| --- | --- |
| `v1.0.0` | 最初的完整源码，只能连本机服务端联调，留作纪念 |
| `v1.1.0` | 第一版能公网使用的客户端 |
| `v1.1.1` | 好友分享（空间）、删好友、设备免验证、自动唤醒 |
| `v1.1.2` | 离线消息补发、未读红点、托盘常驻、引用转发多选表情、备注资料卡、群 @ |
| `v1.1.3` | 注册不再发恢复码（解冻/换绑只验邮箱）、自动回复改成「离开状态」触发 |

新的版本发布后，本仓库会自动把主仓库的新版本归档成源码快照并打上同名 tag；旧版本只存档、不维护。

## 取某个版本

- 安装包：Releases 页对应版本下载 `setup.exe` / `win64.exe`（由该版本源码重新构建，未签名）
- 源码：Tags 页下载 `zip` / `tar.gz`，或者：

```bash
# 从主仓库拿完整源码（含 CI 配置）
git clone --branch v1.1.2 --depth 1 https://github.com/yueling0712/chattop.git

# 从本仓库拿快照源码
git clone https://github.com/yueling0712/chattop-classic.git
cd chattop-classic && git checkout v1.1.2
```

## 自动归档

`.github/workflows/archive-tags.yml` 每天凌晨把主仓库里还没归档的 tag 拉下来，去掉 `.github/` 后提交成一次源码快照并打同名 tag（只新增、不删除，历史版本不会被覆盖）。

`.github/workflows/build-history.yml` 负责从指定 tag 重新构建三个安装包并挂到 Release，手动触发，输入 tag 名即可。
