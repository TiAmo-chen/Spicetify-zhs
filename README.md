<table>
  <tr>
    <td>
      <img align="right" src="./images/preview.png" alt="预览" width="50%">
      <div align="center">
        <img align="center" src="https://i.imgur.com/gWx75QA.png" alt="Logo" width="70" height="90">
        <h3 align="center">Comfy Spicetify</h3>
        <p align="center">舒适地享受音乐</p>
        <a href="https://github.com/Comfy-Themes/Spicetify/issues">报告问题</a> ・ <a href="https://discord.gg/comfy-camp-811203761619337259">加入支持服务器</a> ・
        <a href="Comfy/README.md">预览图片</a>
      </div>
      <hr>
      <h4> ✅ 推荐版本</h4>
        <li>🔥 Spicetify: <code><a href="https://github.com/spicetify/spicetify-cli/releases/tag/v2.38.3">2.38.5</a></code></li>
        <li>🟢 Spotify: <code><a href="https://docs.google.com/spreadsheets/d/1wztO1L4zvNykBRw7X4jxP8pvo11oQjT0O5DvZ_-S4Ok/edit#gid=803394557&range=D2">1.2.51</a></code></li>
      <hr>
    </td>
  </tr>
</table>

## 🌏 中文版说明

这是 Comfy 主题的中文汉化版本。原版仓库：[Comfy-Themes/Spicetify](https://github.com/Comfy-Themes/Spicetify)

### 安装中文版

```bash
# 克隆本仓库
cd ~/.spicetify/Themes
git clone https://github.com/TiAmo-chen/Spicetify-zhs Comfy

# 应用主题
spicetify config current_theme Comfy
spicetify config color_scheme comfy
spicetify config inject_css 1 replace_colors 1 overwrite_assets 1 inject_theme_js 1
spicetify apply
```

### 更新后恢复汉化

如果 Spotify 更新后界面变回英文，只需重新运行：

```bash
spicetify apply
```

---

### 📥 自动安装

---

Windows -> **PowerShell**:

```powershell
iwr -useb https://raw.githubusercontent.com/NYRI4/Comfy-spicetify/main/install.ps1 | iex
```

macOS 和 Linux -> **Bash**:

```bash
curl -fsSL https://raw.githubusercontent.com/NYRI4/Comfy-spicetify/main/install.sh | sh
```

### 📥 手动安装

---

### 下载 Comfy

进入 `.spicetify` 目录下的 `Themes` 文件夹并运行：

```sh
git clone https://github.com/Comfy-Themes/Spicetify
```

将文件夹重命名为 `Comfy`，然后运行以下命令应用：

```powershell
spicetify config current_theme Comfy
spicetify config color_scheme <选项>
spicetify config inject_css 1 replace_colors 1 overwrite_assets 1 inject_theme_js 1
spicetify apply
```

#### 选择配色方案

你可以点击[这里](https://github.com/Comfy-Themes/Spicetify/tree/main/images/color-schemes)查看图片来选择最适合你设置的配色！
带有文件夹的配色方案如[这里](https://github.com/Comfy-Themes/Spicetify/tree/main/images/color-schemes/rose-pine)，通常需要组合使用：

{文件夹名}-{文件名}

你可以在 [color.ini](https://github.com/Comfy-Themes/Spicetify/blob/main/Comfy/color.ini) 文件中找到所有可用的 color_schemes。

```powershell
spicetify config color_scheme rose-pine-moon
```

### ⚠️️ 注意

---

对于使用 Spicetify `2.8.2` 或更高版本的用户，主题会自动更新。但对于不想更新到最新版本 Spicetify 的用户：

1. 访问[这里](https://comfy-themes.github.io/Spicetify/Comfy/theme.script.js)
2. 复制整个代码（抱歉会闪眼）
3. 进入 Spicetify/themes/Comfy 文件夹
4. 打开 `theme.js` 文件，粘贴代码并**保存**
5. 之后在终端运行 `spicetify apply`
6. 享受吧！

对于不想更新到最新版本 Spicetify 的用户，对[这个文件](https://comfy-themes.github.io/Spicetify/Comfy/app.css)执行相同操作，将其粘贴到 `user.css` 中替换 `@import`。

### 🖌️ 自定义

---

进入你的主题文件夹并打开以下任一文件：

`color.ini` - 修改颜色

`user.css` - 修改样式

`theme.js` - 修改设置

### ♥ 捐赠指南

---

想捐款吗？请根据你看重的价值来决定捐赠给谁：

- 主题与扩展维护 - [OhItsTom](https://ko-fi.com/ohitstom)
- 主题设计 - [Nyria](https://ko-fi.com/nyria)
