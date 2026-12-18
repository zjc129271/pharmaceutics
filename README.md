# 制剂工坊 · 药剂学徒升职记 —— 部署说明

## 一、已经能用的在线链接（无需任何部署）

- **分享链接**：https://zhiji-factory.app.workbuddy.host/?sharecode=7LADSGP3P3
- **二维码**：本文件夹里的 `制剂工坊-扫码二维码.png`（可直接发班级群 / 打印贴教室）
- 特点：单文件网页，电脑、手机、平板都能开；进度存在学生自己的浏览器里，不上传任何数据。

> 说明：这是 WorkBuddy 托管的应用链接，现在就能发给学生用；下面第二节是把它放到**你自己的 GitHub** 上的方法。

---

## 二、部署到自己的 GitHub Pages（网页上点几下，不用敲命令）

准备：一个 GitHub 账号（github.com 免费注册）。需要上传的文件只有 **`index.html`**（想要说明也可以把本 `README.md` 一起传）。

### 第 1 步：新建仓库

1. 登录 GitHub，点右上角的 **+** → **New repository**
2. Repository name 填：`zhiji-factory`
3. 选择 **Public**（公开）
4. 点最下面的 **Create repository**

### 第 2 步：上传 `index.html`

1. 在新仓库页面，找到并点击 **uploading an existing file**（或点 **Add file → Upload files**）
2. 把本文件夹里的 `index.html` 拖进上传框（或点 choose your files 选择它）
3. 等文件显示出来，点绿色按钮 **Commit changes**

### 第 3 步：开启 Pages

1. 点仓库顶部的 **Settings**（设置）
2. 左侧菜单点 **Pages**
3. 在 **Build and deployment** 下：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`，后面的目录选 `/ (root)`
4. 点 **Save**

### 第 4 步：拿到链接

等 1–2 分钟，刷新 Settings → Pages 页面，顶部会出现：

```
https://你的GitHub用户名.github.io/zhiji-factory/
```

这就是你的游戏链接，任何手机/电脑浏览器都能打开。

### 第 5 步：做二维码发学生

把上面的链接粘到任意二维码生成器（比如草料二维码 `cli.im`，或微信里搜“二维码生成”小程序），生成二维码后发班级群、打印贴教室即可。

### 以后要更新内容怎么办？

- 打开你的仓库 → **Add file → Upload files** → 把新的 `index.html` 拖进去 → **Commit changes**（同名文件会被覆盖），等 1 分钟刷新链接即可。
- 学生进度存在各自浏览器里，更新网页不会清掉他们的进度。

> 小提醒：GitHub Pages 在国内部分网络、尤其是微信内置浏览器里可能打开较慢或打不开。正式发给学生用，优先用上面第一节的现成链接，或把 `index.html` 直接发到班级群让同学用手机浏览器打开；想稳定国内访问也可以放到腾讯云静态网站托管 / EdgeOne Pages 等国内平台。

---

## 三、离线使用

不想联网时：直接把 `index.html`（或它在本文件夹外的原文件 `药物制剂技术-制剂工坊.html`）通过微信发给学生，学生用手机浏览器打开即可，全部功能离线可用。
