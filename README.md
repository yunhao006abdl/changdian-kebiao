# 长电课表 1.8.1（build 103）

长春电子科技学院课程表助手（newclass 适配版）。

**这是学生个人维护版，不是学校官方应用，也不代表学校或原项目维护者。** 课表与考试数据来自学校教务系统，仅供个人学习生活使用。

## 下载

最新安装包：**1.8.1 · build 103 · 77,631,417 字节**

- [GitHub Release APK（推荐）](https://github.com/yunhao006abdl/changdian-kebiao/releases/download/latest/changdian-kebiao.apk)
- [国内镜像](https://gh-proxy.org/https://github.com/yunhao006abdl/changdian-kebiao/releases/download/latest/changdian-kebiao.apk)
- [固定版本 APK](https://github.com/yunhao006abdl/changdian-kebiao/releases/download/v1.8.1/changdian-kebiao-1.8.1.apk)
- [全部版本和更新说明](https://github.com/yunhao006abdl/changdian-kebiao/releases)

Releases 中有 `latest`（应用内自动更新通道）和 `v1.8.1`（固定版本下载）两个 1.8.1 发布条目，安装包内容相同。

安装包 SHA-256：

`57306eefe2830db90aa3b60fa7b4dde503c1593d176bf7353a4fdd5c673581ff`

校验文件：[SHA256SUMS](https://github.com/yunhao006abdl/changdian-kebiao/releases/download/latest/SHA256SUMS)。下载后可用任意 SHA-256 工具核对，值一致再安装。

## 为什么安装时提示“不是官方应用/官网”？

本应用没有上架学校网站或各大应用商店，Android 或手机厂商会对自行分发的 APK 给出这类提示。**这是系统提示，无法靠仿做“官网”或修改应用去掉**，也不应该伪装成学校官方应用。

- 应用内已移除“官网下载”等说法，改为“发布页”。
- 更新只从本仓库的发布页获取，并校验版本、包名、SHA-256 和签名。
- 如系统提示来源未知或未经验证，核对上面的 SHA-256 后可选择“仍然安装”。不要因为应用名里有“newclass”就把它当成学校官方软件。
- 如果你在应用商店或学校渠道看到了同名软件，那是别的版本；本页面不是它的官方下载页。

## 安装与更新

1. 允许浏览器或文件管理器安装未知来源应用。
2. 下载 APK，建议先核对 SHA-256。
3. 安装时若系统提示未经验证，请在核对校验值后选择继续安装。
4. **旧版一次性升级**：build 103 之前的旧包（包括 build 102 的更新地址问题）不会自动发现本版本。请手动安装一次本页面的 1.8.1 build 103；从 build 103 起，应用内“检查更新”才会稳定读取本仓库的 `latest` 更新通道。
5. 如果覆盖安装时提示签名不一致，请**不要卸载旧版**，以免丢失本机数据；先确认新旧包是否来自同一发布渠道。

本仓库此前由同一构建环境发布的 1.8.1 旧包可直接覆盖安装。不要安装来路不明的“破解版”“官网版”。

## 本次更新

- 修复部分手机登录教务时反复提示账号或密码错误的问题；自动后台同步不再尝试自动登录，登录失败时会保留当前课表。
- 移除所有宿舍电量、电费功能、相关页面、后台刷新、报告内容和桌面组件；不再提供含电量的“校园综合”组件。
- 应用内“检查更新”改为读取本项目的 GitHub Release，不再跳转旧官网；更新安装包会校验 SHA-256、包名、版本和签名。
- 修复 build 102 更新地址在部分镜像上只返回重定向、导致“检查更新”失败的问题；更新通道固定为 `latest`。
- 应用内更新弹窗会显示 SHA-256，并注明“个人维护版，非学校官方应用”；设置中新增“版本来源”说明。

## 主要功能

- 自动同步长电教务课表，查看上下课倒计时和明日安排
- 空教室查询
- 长电主校区校园地图
- 课表底部显示考试开始周
- 作业与待办、校历、天气、桌面组件

## 项目说明

- 非学校官方应用；不冒充学校，也不声称与学校合作。
- 基于 [adnogpu/newclass](https://github.com/adnogpu/newclass)（MIT）的长电适配版。
- 本仓库只发布安装包和更新说明。个人维护者：GitHub [@yunhao006abdl](https://github.com/yunhao006abdl)。
