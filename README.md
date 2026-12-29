# 🌱 1000次勇敢挑战 · GitHub Pages + iPhone App（3 分钟零服务器上线）

只用你现有的 **GitHub 账号**，就能免费拥有：
- 📱 **iPhone / 电脑桌面 App**（PWA 全屏运行、离线也能记）
- ☁️ **个人私密云同步**（自动存在你自己的 GitHub **私密 Gist** 里，外人不可见、永久免费、永不休眠）
- 🔄 **多端冲突安全合并**（手机离线记了一条、电脑也记了一条，联网后自动合并两条，互不覆盖）

---

## 第一步：把文件夹里的文件传到 GitHub（1 分钟）

1. 打开 [新建 GitHub 仓库](https://github.com/new)：
   - **Repository name** 填：`courage-1000`
   - 选择 **Public**（免费账号需要公开仓库才能开 GitHub Pages；放心，仓库里**只有空网页程序，不包含你的任何私人记录**，你的记录全存在私密 Gist 里！）
   - 点底部 **Create repository**。
2. 上传本文件夹 `courage-1000-github` 里的全部文件（以下二选一）：
   - **最简单（不用命令行）**：在新建好的仓库页面点 **uploading an existing file**，把 `courage-1000-github` 里面的所有文件（`index.html`、`manifest.webmanifest`、`sw.js`、`apple-touch-icon.png`、`icon-192.png`、`icon-512.png`、`.nojekyll`）全选拖进去，点 **Commit changes**。
   - **或者用 Git 命令行**：
     ```powershell
     cd courage-1000-github
     git init -b main
     git add .
     git commit -m "Launch 1000 Courage Challenge PWA"
     git remote add origin https://github.com/你的GitHub用户名/courage-1000.git
     git push -u origin main
     ```
3. 开启 GitHub Pages：
   - 进入仓库的 **Settings** → 左侧 **Pages**
   - **Branch** 选 `main`、目录选 `/ (root)` → 点 **Save**
   - 等约 30–60 秒刷新页面，顶部会出现你的专属网址：
     `https://你的GitHub用户名.github.io/courage-1000/`

---

## 第二步：在电脑上开启私密云同步（30 秒）

1. 在电脑浏览器打开你的网址：`https://你的GitHub用户名.github.io/courage-1000/`
2. 点右上角 **☁️ 开启云同步** → 点弹窗里的 **「一键去生成 ↗」**（会自动打开 GitHub Token 创建页并勾选好 `gist` 权限）。
3. 把 Expiration 选为 **No expiration**（省得以后过期再配），确认只勾选了 **gist**，点最底部 **Generate token**，复制那串 `ghp_...`。
4. 粘贴回网页弹窗，点 **「保存并立即同步」**——网页会自动在你的账号下创建一个 **Secret（仅自己可见）Gist** 并完成同步！

---

## 第三步：把 App 装到 iPhone 桌面（30 秒，免输长 Token）

1. 仍在电脑端的「☁️ 云同步」弹窗里，点 **「🔗 复制 iPhone 一键配对链接」**，发到微信「文件传输助手」或苹果备忘录（⚠️ 链接包含个人密钥，切勿转发给他人）。
2. 在 iPhone 上用 **Safari** 打开这条链接（打开瞬间网页会自动保存密钥并清除地址栏里的密钥，立刻同步完你电脑上的所有记录）。
3. 点 Safari 底部中间的 **分享按钮 ⬆️** → 往下滑点 **「添加到主屏幕」** → 点右上角「添加」。
4. 回到 iPhone 桌面，点开 **「1000次勇敢」** 图标，就可以像原生 App 一样随时随地记录和云同步啦！

*(电脑 Edge / Chrome 地址栏右侧点「安装应用」图标，也能固定成桌面软件。)*
