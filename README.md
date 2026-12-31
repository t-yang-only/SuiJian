<p align="center">
  <a href="https://suijian.yangonly.com/">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/intro-mobile.png">
      <img width="100%" src="assets/intro.png" alt="随键 · 对着手机说，电脑就能写。Android 与 Windows 跨设备输入工具。">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://suijian.yangonly.com/packages/1.6.5/SuiJian-Setup-1.6.5-x64.exe"><picture><source media="(max-width: 760px)" srcset="assets/windows-mobile.png"><img width="47%" src="assets/windows.png" alt="下载 Windows x64 安装程序"></picture></a>
  &nbsp;
  <a href="https://suijian.yangonly.com/packages/1.6.5/SuiJian-Android-1.6.5-arm64.apk"><picture><source media="(max-width: 760px)" srcset="assets/android-mobile.png"><img width="47%" src="assets/android.png" alt="下载 Android ARM64 原生 APK"></picture></a>
</p>

<p align="center">
  <strong>v1.6.5 稳定版</strong> &nbsp; · &nbsp; <a href="https://suijian.yangonly.com/#connect">连接指南</a> &nbsp; · &nbsp; <a href="https://suijian.yangonly.com/updates/">下载与更新</a>
</p>

## 先装两端，再连一次

1. 电脑安装 [Windows x64 版](https://github.com/t-yang-only/SuiJian/releases/download/v1.6.5/SuiJian-Setup-1.6.5-x64.exe)，手机安装 [Android 8+ ARM64 版](https://github.com/t-yang-only/SuiJian/releases/download/v1.6.5/SuiJian-Android-1.6.5-arm64.apk)。也可在电脑点「安装手机端」，用手机相机扫码下载。
2. 两端连接同一 Wi-Fi，在电脑显示二维码，用手机随键「扫码绑定」。也可以用六位授权码。
3. 打开电脑上的记事本，把光标放进去。在手机输入一句话，点「输入到焦点」。

**按住说话，原地松手会输入并按一次回车。** 想先改一改，右滑到「编辑」再松手。左滑可取消。

## 用手机，给电脑输入

| 场景 | 随键能做什么 |
| --- | --- |
| 说普通话 | 手机内置离线识别，边说边看预览。无需另外下载语音包。 |
| 边看视频边听写 | 「设置 → 外放过滤」默认自动减少外放串音。选「自然」可保持播放音量。 |
| 多部手机连一台电脑 | 各自扫码绑定，或登录同一账号自动配对。电脑逐条处理输入，文件可同时传输。 |
| 打字和回车 | 文字直接进入 Windows 当前输入框，保留剪贴板内容。也能单独按回车。 |
| 发图和文件 | 拍照、发截图或选文件。附件通过剪贴板插入，原件保存在电脑「下载 / 随键」。 |
| 不在同一网络 | 两端登录同一账号，自动发现电脑。跨网支持文字、手机转写结果和回车。 |

局域网、蓝牙和 USB 可免登录，也支持传附件与电脑转写。只绑定自己的设备，配对码请保密。若在电脑配置了模型接口，配对手机可同步接口和密钥。

## 获取更新

Windows 首次安装默认勾选开机自启，登录后最小化到托盘。进入「通用设置」可随时关闭。电脑和手机从 1.6.4 起支持应用内下载、进度显示与取消。新版提醒默认关闭，可分别开启。

- **Windows**　打开「通用设置」或右键托盘图标，点「检查更新」。
- **Android**　打开「设置 → 检查更新」，下载后在保存位置打开 APK。
- **可选组件**　仅电脑转写需要 [Whisper 语音包](https://github.com/t-yang-only/SuiJian/releases/download/v1.6.5/SuiJian-Whisper-1.6.5-x64.exe)（181.09 MB）。

[GitHub 正式版与校验值](https://github.com/t-yang-only/SuiJian/releases/latest)　·　[历史版本](https://github.com/t-yang-only/SuiJian/releases)　·　[香港下载站](https://suijian.yangonly.com/updates/)

<details>
  <summary>安装与校验说明</summary>

Android 原生包名为 `cn.suijian.input`，沿用发行签名。Windows 安装程序及语音包尚未做 Authenticode 签名，请核对 [SHA-256 清单](https://suijian.yangonly.com/SHA256SUMS.txt)。升级前请处理草稿，等待文件传输结束，再覆盖安装。

本仓库用于分发安装包和使用说明。GitHub 自动列出的 Source code 归档不含应用工程。
</details>
