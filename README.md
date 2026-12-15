# 聊天头像识别与批量替换 App 使用与打包说明

本压缩包已包含完整的 App 前端文件、PWA 离线清单（`manifest.json` / `sw.js`）、App 图标（`icon-192.png` / `icon-512.png`）及原生封装配置（`capacitor.config.json`）。

## 方式一：直接使用（无需安装）
解压后直接双击 `index.html`，即可在电脑或手机浏览器中作为本地独立应用打开使用。

## 方式二：安装成手机 / 电脑桌面独立 App（PWA）
1. 将本目录部署到任意 HTTPS 静态空间（如 GitHub Pages、Vercel、Cloudflare Pages）或本地静态服务器。
2. 用手机浏览器（iOS Safari / Android Chrome）或电脑 Chrome/Edge 打开，点击「添加到主屏幕」或地址栏右侧的「安装应用」，即可像原生 App 一样独立图标启动。

## 方式三：打包为 Android APK（使用 Capacitor 或 HBuilderX）
- **HBuilderX（最简单）**：打开 HBuilderX -> 新建 5+App / WAP2APP 项目 -> 将本目录文件放入项目并运行「发行 -> 原生 App-云打包」即可生成 `.apk` / `.ipa`。
- **Capacitor 命令行**：
  ```bash
  npm init -y
  npm install @capacitor/core @capacitor/cli @capacitor/android
  npx cap add android
  npx cap open android
  ```
  在 Android Studio 中点击 `Build -> Build APK(s)` 即可导出安装包。
