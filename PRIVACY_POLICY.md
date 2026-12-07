# ZeroDrop · Privacy Policy (隐私政策)

**Effective Date / 生效日期**: December 2026  
**Applies to**: ZeroDrop for iOS, iPadOS, and macOS (`com.kinsonwu.zerodrop`)  
**Web Version / 网页版**: [https://kinson5.github.io/ZeroDrop/privacy.html](https://kinson5.github.io/ZeroDrop/privacy.html)

---

## English Privacy Policy

ZeroDrop is designed strictly around **local-first, zero-cloud privacy** and complies with Apple App Store Review Guidelines 5.1.

### 1. 100% Local Transfer & Zero Cloud Relays
- ZeroDrop operates **without** remote relay servers, cloud databases, user accounts, or third-party analytics/tracking SDKs.
- All transferred text messages, photos, and files stream strictly within your **local Wi-Fi/Hotspot LAN**, **Apple peer-to-peer Bluetooth/AWDL**, or **screen-to-camera optical QR signals**. Your transfer contents are never uploaded to any external internet server.
- *Optional Public Config Fetch (Free Edition Only)*: In the free edition, ZeroDrop may perform a read-only HTTPS GET request to fetch the static featured-app list (`matrix_apps.json`). This request carries zero user data, zero device identifiers, and zero usage logs. Once the one-time **Remove All Ads Forever** IAP is active, even this static config fetch is completely disabled.

### 2. Zero Personal Data Collection
- We do **not** collect, store, track, or transmit any personally identifiable information (PII), including names, phone numbers, email addresses, device identifiers (IDFA/IDFV), location data, IP access logs, or transferred contents.

### 3. System Permissions & Transparency
- **Local Network**: Used strictly inside your current LAN to serve the local web transfer UI and discover nearby peers in Bluetooth P2P mode.
- **Bluetooth**: Used solely in Bluetooth P2P mode to discover nearby Apple devices (`iPhone / iPad / Mac`) without internet or routers.
- **Camera**: Used solely in Optical QR mode on iPhone/iPad to scan QR codes in real time. No video frames are recorded, saved, or uploaded. (Mac Catalyst decodes QR images imported by the user.)
- **Photos**: Accessed strictly when you tap *Photos*, save a received image, or pick a QR image to decode.
- **Zero Location Permission**: ZeroDrop does **not** request or access GPS or Wi-Fi SSID location permissions.

### 4. Self-Destruct & Lifecycle Protection
- Tap **Burn** (or enable **Auto-Wipe on Service Stop** in Settings) to immediately erase in-memory messages, sandbox temporary files, and optical QR resume caches.
- **iOS / iPadOS**: When the app enters the background or the screen locks, local HTTP listeners and P2P radio broadcasts are suspended immediately.
- **macOS**: Local listeners remain active across desktop window switches for convenience and shut down cleanly (with optional auto-wipe) when you toggle services off or quit the app.

### 5. Contact & Support
If you have any questions about privacy or data handling in ZeroDrop, please contact us via GitHub Issues:  
**[https://github.com/kinson5/ZeroDrop/issues](https://github.com/kinson5/ZeroDrop/issues)**

---

## 简体中文隐私政策

ZeroDrop 严格遵循 Apple App Store 审核准则 5.1，坚持 **100% 本地闭环与零云端数据收集**原则：

### 1. 传输数据 100% 本地与零云端中继
- ZeroDrop 不存在任何用于存储或中转用户数据的远程服务器、云端数据库、账号系统或第三方统计追踪 SDK。
- 您发送的所有文本、照片与文件 100% 仅流转于本地局域网（LAN）、苹果设备点对点蓝牙（P2P）或光学二维码通道，绝不上传至任何公网服务器。
- *说明*：免费版启动时可能执行一次只读的公开静态推荐列表（`matrix_apps.json`）拉取，过程绝不携带或上报任何用户、设备或传输信息；激活一次性「永久移除所有广告」后将完全停用该请求，实现零公网推广流量。

### 2. 零个人身份信息收集
- 我们不收集、不追踪、不上报任何个人身份信息或设备识别码（包括姓名、手机号、邮箱、IDFA/IDFV、地理位置、网络日志及任何传输内容）。

### 3. 系统权限使用透明度
- **本地网络权限**：仅用于在当前局域网内建立本地 HTTP 传输通道及蓝牙 P2P 设备发现。
- **蓝牙权限**：仅在【蓝牙点对点】模式下用于免网配对邻近的 iPhone / iPad / Mac。
- **相机权限**：仅在 iPhone / iPad【光学二维码】模式下用于实时扫码识别，绝不录制、缓存或上传任何画面（Mac 端支持直接导入二维码图片识别）。
- **相册权限**：仅在您主动选取照片发送、保存收到的图片或导入二维码图片时访问。
- **零定位权限**：本软件不申请、不获取任何地理位置或 GPS 权限。

### 4. 阅后即焚与生命周期保护
- 点击主界面右上角 **【自焚】**（或在设置中开启 **【关闭服务时自动焚毁数据】**），即可物理抹除内存消息记录、本地沙盒临时文件与光学断点续传缓存。
- **iOS / iPadOS**：切回桌面或锁屏时立即挂起断开本地监听与无线电广播；**macOS**：切换窗口期间保持传输稳定，手动关闭开关或退出应用时彻底停服与清理。

### 5. 联系方式
如有任何隐私或合规相关问题，欢迎通过 GitHub Issues 与开发者联系：  
**[https://github.com/kinson5/ZeroDrop/issues](https://github.com/kinson5/ZeroDrop/issues)**
