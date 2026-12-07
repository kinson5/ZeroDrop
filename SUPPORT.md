# ZeroDrop · Support & Help Center (技术支持与帮助)

Welcome to **ZeroDrop** — an ultra-lightweight, zero-cloud wireless transfer utility for **iPhone, iPad, and Mac**.  
欢迎使用 **ZeroDrop** —— 专为 **iPhone、iPad 与 Mac** 打造的零云端多模态无线快传工具。

> **Quick Links / 快捷链接**  
> • Support Page / 技术支持网页: [https://kinson5.github.io/ZeroDrop/support.html](https://kinson5.github.io/ZeroDrop/support.html)  
> • Privacy Policy / 隐私政策: [https://kinson5.github.io/ZeroDrop/privacy.html](https://kinson5.github.io/ZeroDrop/privacy.html)  
> • Report an Issue / 提交反馈与问题: [https://github.com/kinson5/ZeroDrop/issues](https://github.com/kinson5/ZeroDrop/issues)

---

## English Support Guide

### 1. Three Offline Wireless Transfer Modes

1. **LAN & Personal Hotspot (Cross-Platform · Browser-Based on Peer)**
   - **Supported Peers**: Windows PC, macOS, Linux, Android, iPhone, iPad (no client installation needed on the receiving/browser side).
   - **How to Use**: Turn on the **LAN Hotspot** toggle in ZeroDrop, then let the peer device scan the displayed QR code or open the shown local IP URL (for example `http://192.168.x.x:8080` or `http://172.20.10.1:8080`) in Safari/Chrome/Edge.
   - **Features**: Bidirectional text, clipboard sync, original photos, multi-GB files, HTTP Range resume, broadcast or 1-to-1 private targeting, batch ZIP download, 4-digit PIN protection, and instant browser lockout when the host stops.
   - **Platform Shortcuts**:
     - **iOS / iPadOS**: Use the system **Share Sheet → ZeroDrop** directly from Photos, Files, or other apps; iCloud assets automatically display a download progress indicator before sending.
     - **macOS (Universal App)**: Drag and drop files or photos directly from **Finder** into the ZeroDrop window. Active services remain running while switching windows until you toggle them off or quit the app.

2. **Apple Bluetooth P2P (`MultipeerConnectivity`)**
   - **Supported Devices**: iPhone, iPad, and Mac.
   - **How to Use**: Switch both nearby Apple devices to **Bluetooth P2P**, toggle ON, and ensure **Bluetooth**, **Wi-Fi**, and **Local Network** permissions are enabled. Devices auto-discover via BLE and transfer over encrypted **AWDL 5 GHz Wi-Fi Direct** without needing a router or hotspot.

3. **Air-Gapped Optical QR (`Single / Dual / Quad · 10 or 16 FPS`)**
   - **True Physical Air Gap**: Zero Wi-Fi, cellular, or Bluetooth radio emissions.
   - **Capabilities**: Instant text QR codes, plus file fountain streams (Images ≤ 5 MB with HEIC compression, Documents/Text ≤ 3 MB with LZMA compression, Other files ≤ 1 MB) with offline breakpoint resume.
   - **Receiving**: On **iPhone / iPad**, tap **Scan** and aim the camera at the animated QR screen; on **Mac**, choose **Scan** to decode static QR images imported from Photos or local files/screenshots.

---

### 2. FAQ & Troubleshooting

- **Why can't a browser connect to my local IP URL?**
  1. Ensure both devices are on the same Wi-Fi network (or connected to your iPhone Personal Hotspot) and **AP/Client Isolation** is disabled on public/guest routers.
  2. Grant **Local Network** permission in *System Settings → ZeroDrop*.
  3. If **LAN 4-Digit Access PIN** is enabled in ZeroDrop Settings, enter the 4-digit PIN displayed on the host screen.
- **How do I restore my "Remove All Ads Forever" purchase (`com.kinsonwu.zerodrop.removeads`)?**
  1. All core transfer features in ZeroDrop are **100% free** with no subscriptions or feature paywalls.
  2. If you previously purchased the one-time **Remove All Ads Forever** IAP, sign in with the same Apple ID on your iPhone, iPad, or Mac, tap **No Ads** (or *Settings → Remove All Ads Forever*), and tap **Restore Purchases**.
- **How do I contact support?**
  Please open an issue at **[github.com/kinson5/ZeroDrop/issues](https://github.com/kinson5/ZeroDrop/issues)** with your device model, OS version, and transfer mode.

---

## 简体中文支持与常见问题

### 一、三大免网快传模式概览

1. **局域网 / 个人热点（跨平台 · 对端免装 App）**
   - 开启 **局域网热点** 开关后，Windows、Mac、Android 或另一台手机只需扫码或浏览器打开局域网地址即可双向传文本、原图、GB 级大文件与一键打包 ZIP。
   - **快捷操作**：iOS 支持相册/文件「分享 → ZeroDrop」，选择 iCloud 云端素材时会自动提示下载同步进度；Mac 端支持从**访达 (Finder)** 直接拖放文件进窗口发送，切窗口不中断服务。
   - **安全防护**：支持设置 **4 位访问口令 (PIN)** 防误连；主机停止服务时网页端即时锁定提示。
2. **蓝牙点对点（Apple P2P · 免 Wi-Fi 免热点）**
   - 支持 **iPhone / iPad / Mac** 靠近自动搜寻握手，建立一对一硬件加密 AWDL 高速直连通道（需确保系统蓝牙、Wi-Fi 及「本地网络」权限已开启）。
3. **光学二维码（物理单向隔离）**
   - 支持纯文本即时生码，以及图片 ≤ 5 MB、文档 ≤ 3 MB、其他 ≤ 1 MB 文件的单/双/四码 **10 / 16 FPS** 喷泉轮播与断点续传；Mac 端支持从相册或本地文件/截图导入二维码图片识别。

### 二、常见问题解答

- **Q：如何在新设备或 Mac 上恢复「永久移除所有广告」？**  
  ZeroDrop 全部核心传输功能本就 **100% 免费**。如果您已买断无广版（`com.kinsonwu.zerodrop.removeads`），请在新设备登录同一 Apple ID，进入右上角「去广告」（或「设置 → 永久移除所有广告」），点击底部 **「恢复购买」** 即可跨 iPhone / iPad / Mac 免费恢复。
- **Q：需要反馈问题或提交建议怎么办？**  
  欢迎前往 **[https://github.com/kinson5/ZeroDrop/issues](https://github.com/kinson5/ZeroDrop/issues)** 提交 Issue，注明设备型号、系统版本与复现步骤，我们会及时跟进处理。
