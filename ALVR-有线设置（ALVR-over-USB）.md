## ALVR 配置

### ALVR 客户端（头显）：

* 必须打开并连接 WiFi，否则 ALVR 不会搜索服务器。
* 如果尚未将 USB 电缆从 PC 连接到头显，请将其连接到头显。USB 2.0 可以正常工作，但 3.0 及更高版本是最好的。

### ALVR 服务端（电脑）：

* 运行`adb shell svc usb setFunctions rndis` 命令（需要独立的 Android SDK 平台工具软件包，请[点击此处进行下载](https://developer.android.com/studio/releases/platform-tools?hl=zh-cn)）。
* 上一步会在头显和电脑之间创建一个新的网络连接，查看它的IP地址，如 `192.168.42.1`。
* 运行 `arp -a` 命令，找到 `192.168.42.` 开头的动态地址，如 `192.168.42.129`，这是您的头显有线 IP 地址。
* 运行 ALVR 服务端：
  * 如果检测到您的头显，请单击“信任”。单击“配置”，删除所有 IP 地址并添加头显有线 IP 地址。
  * 如果未检测到您的头显，请单击“手动添加客户端”，使用头显有线 IP 地址和头显屏幕上显示的主机名。
* 在 设置 > 连接 中关闭 Client discovery。

* * *

完成后，头显现在应通过 USB 建立连接。