# Overlays 简体中文

BMW iDrive 8 的 [Overlays](https://github.com/IterioDev/car-apps) 非官方汉化版。基于原版应用 1.5.2，当前汉化版本 **1.5.3**；原作者是 **IterioDev**，此仓库不是官方项目。仓库所有者表示已获得作者对公开发布汉化版的许可；其他人修改或再分发原项目仍须遵守[原项目许可](https://github.com/IterioDev/car-apps/blob/main/LICENSE.md)。

汉化的是应用设置界面，**不包含**独立的 Overlays 工具与其他依赖。原版 1.5.2 要求 **Overlays 工具 0.6.0**、mgu-deploy 0.7.5；工具需从 IterioDev 原版来源安装或更新。原版自 1.5.0 起，换挡提示灯的转速直接在本应用设置，不再读取车辆转速上限。

## 在车机商店安装

1. **设置 → 添加来源**：输入 `justethan/overlays-zh-cn`，选择 **Releases**，然后点**立即检查**。已添加过此来源的只需点立即检查。
2. 打开 **Overlays（中文）1.5.3** 并安装或更新。若原版 Overlays 来自 IterioDev 来源，商店会阻止跨来源覆盖；需先在**已安装**中只移除原版应用，**不要连同依赖工具一起移除**，再安装汉化版。建议先拍下原有设置。
3. 如显示**等待重启**，按商店提示完成后，在**已安装**中确认版本。

[下载 1.5.3 安装包](https://github.com/justethan/overlays-zh-cn/releases/tag/iteriodev_overlays%401.5.3)。**不要使用 1.4.1 或 1.4.2**：它们分别有解包失败、文字不显示的问题。1.4.3 已由用户反馈在实车上正常显示中文；1.5.3 离线渲染与打包校验通过，实车尚未验证，其他车辆和软件版本未验证。
