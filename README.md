# Beeper RX-01 网络呼机

Mac 桌面上的网络学习呼机。认识一次 TCP 重传，看懂同一连接的往返延迟变化，或翻阅本次运行中收到的联网消息。

[官网与安装说明](https://harnessloom.com/beeper-rx01/) · [官网下载 DMG](https://harnessloom.com/downloads/Beeper-RX-01-1.0-universal.dmg) · [GitHub Release 下载](https://github.com/jokeuncle/beeper-rx01/releases/download/v1.0/Beeper-RX-01-1.0-universal.dmg)

1.0 预览版支持 macOS 13 及以上，包含 Apple 芯片与 Intel 两个架构。此版本采用 ad-hoc 签名，未经 Apple 公证，首次打开可能被 Gatekeeper 拦截。请参阅 [Apple 的安装说明](https://support.apple.com/zh-cn/102445)。

打开 DMG，将 Beeper 拖入「应用程序」并启动。左右键翻阅消息，橙色键返回实时画面。网络记录只在内存中保留；退出后清空。

将 [SHA256SUMS.txt](./SHA256SUMS.txt) 与安装包放在同一文件夹，运行 `shasum -a 256 -c SHA256SUMS.txt` 即可验证下载。
