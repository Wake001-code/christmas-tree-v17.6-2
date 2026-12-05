# 部署指南 · Christmas Tree v17.6

## 项目说明

- 单文件交互式 3D 粒子圣诞树（Three.js + MediaPipe Hands 手势控制），版本 Grand Luxury Tree v17.6.5。
- 页面入口：`index.html`（桌面 / 手机自适应，同一文件）。
- 上游仓库：<https://github.com/Hwescon/christmas-tree-v17.6>，原始素材为飞书文档《12.13号圣诞树代码 V17.6 版本》。`README.md` 保留上游的修复记录、功能说明与已知问题，部署前建议先读一遍。
- 上游线上演示：<https://hwescon.github.io/christmas-tree-v17.6/>
- 上游未提供 LICENSE；本仓库仅为学习 / 个人展示用途的复刻，商用前请联系原作者确认授权。

## 一、本地预览

页面调用摄像头做手势识别，必须走 `http` 安全上下文，直接双击 `index.html`（`file://`）无法使用摄像头。

```powershell
cd christmas-tree-v17.6
python -m http.server 8123 --bind 127.0.0.1
# 浏览器打开
http://127.0.0.1:8123/index.html
```

首次加载依赖外网 CDN：jsDelivr（Three.js、MediaPipe）、Google Fonts、MediaPipe 手部模型；网络较差时会停在 `SYSTEM INITIALIZING`，建议 Wi-Fi 环境下使用。

## 二、推送到 GitHub 并开启 Pages

### 1. 在 GitHub 网页新建空仓库

- 仓库名：`christmas-tree-v17.6`
- **不要**勾选 “Add a README file”、`.gitignore` 或 license（本地已带，避免合并冲突）。

### 2. 配置提交身份（仅首次）

```powershell
git config user.name "Wake001-code"
git config user.email "你的邮箱，或 GitHub noreply 邮箱"
```

### 3. 关联远程仓库并推送

```powershell
git remote add origin https://github.com/Wake001-code/christmas-tree-v17.6.git
git push -u origin main
```

### 4. 开启 GitHub Pages

仓库页面 → **Settings** → **Pages**：

- Source：`Deploy from a branch`
- Branch：`main`，文件夹 `/ (root)`
- 点击 **Save**，等待 1–2 分钟。

### 5. 访问地址

```
https://Wake001-code.github.io/christmas-tree-v17.6/
```

## 三、操作与排障

- 手势：手掌张开 = 散开，握拳 = 聚合，捏合 = 抓照片；距离 20–30cm，手倾斜约 45°，光线充足。
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转；鼠标拖标题，滑杆调粒子密度与雪花。
- 推送时若提示认证失败：凭据管理器中 GitHub 凭据已过期，重新登录或更新 Personal Access Token 后再推。
- Pages 页面打不开：检查 Settings → Pages 的分支与文件夹是否选对，确认 `index.html` 在仓库根目录；CDN 被墙会导致页面转圈，可换网络环境验证。
