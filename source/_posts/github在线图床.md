---
title: GitX在线图床
date: 2026-11-29 12:05:00
tags:
- github图床
- GitX图床
- 免费图床
- 图床教程
categories:
- 免费图床
img: https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/01-gallery-pc.jpg
newimg: true
comments: true
zhailu: GitX图床是一套基于GitHub API的在线图床，一个网页即可上传图片到自己的GitHub仓库并生成CDN链接，配置保存在浏览器本地，无需服务器、无需后端。
---

GitX 图床是一套基于 GitHub API 的**纯静态网页版图床**。它和传统图床最大的区别是：没有一个后端服务器，全部逻辑都在一个网页里完成，仓库地址、Token、图片缓存通通保存在你自己的浏览器本地缓存中，图片则直接传到你的 GitHub 仓库，再通过 jsDelivr CDN 生成可直接引用的外链。

简单说就是：**自己的仓库、自己的 Token、自己的浏览器，图床完全归自己掌控**，不依赖任何第三方中转服务。

效果演示（网页版）：

<a href="https://pic.hfanss.com" target="_blank">GitX 图床在线演示</a>

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/01-gallery-pc.jpg" alt="GitX图床PC端主界面" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

## 一、它能做什么

- 上传图片到 GitHub 仓库，自动生成 jsDelivr / Raw 等 CDN 链接
- 上传后自动复制到剪贴板，粘贴到 Markdown / 博客里就能用
- 支持复制、浏览器打开、删除单张图片，以及批量勾选删除
- 支持目录分类筛选、关键词搜索、分页浏览
- 支持白天 / 夜晚主题、中英文切换
- 手机端自适应：图片 1～2 列自动排列，操作按钮常驻
- 点击图片可放大预览，预览里可直接删除
- 配置可导入 / 导出（导出含 Token，方便换设备迁移）

## 二、准备工作

想要使用这个图床，需要准备两样东西：

**1. 一个专门用作图床的 GitHub 仓库**

随便新建一个公开仓库即可，不需要开启 Pages，专门放图片用。推荐单独建一个，比如 `githubpic` 这种，方便管理。

**2. 一个 GitHub 访问令牌（Token）**

Token 是图床上传图片的凭证。到 <a href="https://github.com/settings/tokens?type=beta" target="_blank">GitHub Token 设置页</a> 生成一个新的 Fine-grained token，权限至少勾选仓库的 `Contents: Read and write`（读写权限）。复制生成的 Token 备用，它只显示一次。

> 小白用户如果分不清权限，经典的 `repo` 权限全选也能用，但 Token 等同于密码，请不要泄露给他人。

## 三、首次配置

打开网页后，点击右上角的「设置」，填入下面几项：

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/02-settings-pc.jpg" alt="GitX图床设置面板" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

| 配置项 | 说明 |
| --- | --- |
| 仓库地址 | 支持直接粘贴完整网址，会自动解析出用户名和仓库名，如 `hfanss2/githubpic` |
| 分支 | 一般是 `main`，如果你的仓库用 `master` 就填 `master` |
| 访问令牌 Token | 第二步生成的 Token，点击「显示」可以切换明文查看 |
| 链接模板 | 默认 `jsDelivr Gcore 节点`（国内较快），私有仓库请改用 Raw 链接 |
| 复制格式 | 默认「纯链接」，也可选 Markdown、HTML、UBB |
| 上传时重命名 | 默认开启，用唯一 UUID 作文件名，避免中文和空格导致链接异常 |
| 界面语言 / 主题 | 中英文、白天夜晚，按喜好选择 |

填好后可以先点「测试连接」验证一下仓库和 Token 是否可用，确认无误再点「保存」。

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/04-about-pc.jpg" alt="关于本软件与配置维护" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

**关于数据保存在哪里**：所有配置都只存在浏览器本地缓存里，清除浏览器数据后需要重新配置。所以在「关于本软件」里提供了**导出配置**和**导入配置**——换电脑或清理缓存前，先把配置导出成 JSON 文件保存好，到新设备上再导入即可。注意导出的文件里包含明文 Token，请妥善保管。

## 四、上传图片

配置完成后，有两种上传方式：

1. 点击右上角「上传图片」，在弹窗里选择本地图片，可多选；
2. 直接把图片文件拖拽到页面里，松开即可上传。

上传成功后图片会进入网格列表，链接会自动复制到剪贴板，直接 `Ctrl+V` 粘贴到文章里就是可用外链。

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/01-gallery-pc.jpg" alt="上传后的图片网格" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

图片卡片上有三个操作按钮：

- **复制链接**：按你在设置里选的格式复制（纯链接 / Markdown / HTML / UBB）；
- **浏览器打开**：在新标签页打开原图；
- **删除**：从 GitHub 仓库永久删除这张图片（有二次确认，谨慎操作）。

卡片下方会显示图片所在目录和文件大小。右上角 Toolbar 里可以按目录筛选、搜索文件名，还能切换每页显示 10 / 20 / 50 张。

> 如果 CDN 图片一时没刷出来，点一下右上角的「刷新显示」会重新渲染当前页缩略图。

## 五、大图预览

点击任意图片会打开灯箱大图，支持左右箭头翻页（键盘 ← → 也可以），点图片本身或右上角 × 关闭。

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/03-lightbox-pc.jpg" alt="大图预览与右下角删除按钮" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

预览界面右下角有复制、打开原图，以及一个**红色的删除按钮**——看中哪张不想要的，在这里可以直接删掉。缩略图和大图都会优先显示完整图片，留白部分自动取图片的相近色填充，不会出现只看到局部的情况。

## 六、手机端使用

网页对手机做了完整适配：顶部只保留 Logo、折叠菜单、刷新和上传按钮，语言 / 主题 / 同步 / 设置都收进了折叠菜单；第二行是仓库名和目录下拉。

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/05-gallery-mobile.jpg" alt="手机端图片网格" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

<center><img src="https://gcore.jsdelivr.net/gh/hfanss2/githubpic@main/blog/06-menu-mobile.jpg" alt="手机端折叠菜单" style="max-width:100%;border-radius:8px;box-shadow:0 4px 16px rgba(0,0,0,.12)" /></center>

手机端的特点：

- 图片 1～2 列自适应，整图完整显示；
- 每张卡片的复制 / 打开 / 删除按钮常驻，不用悬停；
- 分页简化为「当前页 / 总页数」加每页条数下拉；
- 仓库名前有绿点 / 红点标识连接状态，绿成功、红失败；
- 点顶部菜单可展开语言、主题、同步仓库和设置。

## 七、常见问题

**Q：清除浏览器缓存后配置没了？**
A：配置存在浏览器本地，清除后需要重新填。建议提前用「导出配置」备份，之后「导入配置」一键恢复。

**Q：生成的 CDN 链接打不开？**
A：确认仓库是公开的；私有仓库无法用 jsDelivr 加速，需要在设置里把链接模板改成 GitHub Raw。另外 jsDelivr 对新上传的图片有缓存延迟，稍等几分钟再试。

**Q：同步失败 / 状态点是红的？**
A：多半是 Token 失效、权限不足或网络问题。到设置里重新填 Token 并「测试连接」，也可以点顶部「同步」手动刷新。

**Q：图片显示不完整？**
A：网页会把整张图缩放显示，空白处用相近色填充，不会裁切。如果看不到图，可能是 CDN 暂时超时，点「刷新显示」即可重新加载。

## 八、小结

GitX 图床把图床该有的功能都塞进了一个静态网页里：**无需服务器、无需数据库、无需备案**，只要有 GitHub 仓库和 Token，打开网页就能用。数据在自己浏览器、图片在自己仓库，既免费又可控。

如果你也想部署一份自己的，可以把这个网页放到任意静态托管服务（GitHub Pages、Netlify、Cloudflare Pages 都行），搭配自定义域名使用。

项目资源：<a href="https://github.com/hfanss2/pic-upload" target="_blank">GitX 图床项目地址</a>

相信大家的动手能力，改改配色、加个密码、接个数据库做成多用户版，都不是难事，欢迎自行 DIY。
