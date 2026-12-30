# 云手 · 发版仓

这里只放**安装包和版本信息**，源码在私有仓 `mz2032/yunshou`，不对外。

## App 怎么用
云手「③ 检查更新」先读本仓的 `version.json`，`code` 比手机上的大就下载对应 `apk`，
再用系统安装器装好。读不到才回落到内网中控。

## 发新版
1. 把新包命名成 `PhoneCtl-<版本>.apk` 放进来
2. 改 `version.json` 的 `code`、`name`、`apk`
3. 发一个同名 tag 的 Release（可选，方便人手动下载）
