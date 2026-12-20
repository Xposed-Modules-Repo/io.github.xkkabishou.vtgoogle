# VTGOOGLE

面向 vivo 国行 OriginOS（Android 16–17）的 Xposed 模块。主要适配基线为 vivo X200 Ultra、OriginOS 7、Android 17。本次独立包名测试版已完成构建与本机手势组件匹配，尚未单独装机验证。

[项目主页与安装说明](https://github.com/xkkabishou/VTGOOGLE) · [公开版本](https://github.com/xkkabishou/VTGOOGLE/releases) · [反馈问题](https://github.com/xkkabishou/VTGOOGLE/issues)

## 功能

- 恢复 Google 系统特性，支持电源键双击打开钱包或自定义应用、长按唤起默认数字助理，以及长按手势条即圈即搜。
- 支持 FCM 推送和系统推送排除名单，适配系统原生实时更新与原子岛。
- 手动分享截图或文字，将航班和 12306 行程整理成 Google 钱包卡券。可按需开启通知与新截屏识别，首次使用可能需要下载识别模型。
- 可选的 Google 后台省电、QQ 白名单管理、智慧引擎通知过滤与 Android Auto USB 握手。

## 测试版升级

1.2.0-beta.2 支持按需唤醒、Gmail 推送同步和原生心跳与重连闹钟放行。公开版 beta.1 可直接覆盖。保留用户已保存的排除设置。

如需 FCM 跟随当前 VPN，请新增 Google Play 服务作用域，确认 VPN 已接管该服务，并重新加载系统框架和 Google Play 服务。VPN 内的出口取决于分流规则。未开启 VPN 时允许直连。

## 作用域

| 主用户作用域 | 功能 |
| --- | --- |
| 系统框架 `android` | 系统特性、电源键、输入法、推送、实时更新及后台策略 |
| Google Play 服务 `com.google.android.gms` | 让 FCM 推送连接跟随当前 VPN |
| `com.vivo.upslide` | 手势条长按与上下文搜索 |
| `com.android.systemui` | 实时更新及系统通知显示 |
| `com.vivo.systemuiplugin` | 原子岛进程中的实时更新资格判断 |

首次启用请按框架说明重新加载对应进程。临时 Root 设备整机重启后可能失去 Root。仅手动导入行程无需系统作用域。

## 迁移与权限

本版包名为 `io.github.xkkabishou.vtgoogle`。早期 `io.github.vtgoogle` 包名和签名不同，无法覆盖升级。请先恢复旧版管理的省电设置，再停用旧模块，避免同时启用两版。

实时更新审查需读取应用列表。自动识别通知和截图默认关闭，打开后需要相应的通知使用权或照片权限。生成的行程卡包含个人数据，未签名卡片不能替代承运人认可的票证。

后台省电默认关闭，初始分组全选。使用前请核对个人安全服务、离线查找、附近共享和系统扫描等分组。移除模块前先在设置页恢复，随后在框架中停用并重新加载对应进程。

项目代码采用 [GPL-3.0](https://github.com/xkkabishou/VTGOOGLE/blob/main/LICENSE)。
