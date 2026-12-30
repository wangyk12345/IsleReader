<p align="center">
  <img src="assets/isle.svg" width="88" height="88" alt="屿读应用图标">
</p>

<h1 align="center">屿读 · IsleReader</h1>

<p align="center">
  把电子书、照片和扫描件变成可调字重的中英文读物。<br>
  Android 9+　·　离线 OCR　·　无需账号
</p>

<p align="center">
  <a href="https://github.com/wangyk12345/IsleReader/releases/latest/download/IsleReader.apk"><strong>下载安卓安装包 ↓</strong></a>　·　
  <a href="#安装与更新">扫码安装</a>　·　
  <a href="https://github.com/wangyk12345/IsleReader/releases/latest">最新正式版</a>
</p>

<p align="center">
  <a href="assets/reader.png"><img src="assets/reader.png" width="31%" alt="素白主题下的仿生阅读，部分中文词首加粗"></a>
  <a href="assets/night.png"><img src="assets/night.png" width="31%" alt="夜间主题下的同一篇文章"></a>
  <a href="assets/ocr.png"><img src="assets/ocr.png" width="31%" alt="将原图和中英文 OCR 识别结果上下对照，入库前可以修改文字"></a>
</p>

<p align="center"><sub>素白阅读　／　夜间阅读　／　原图与识别文字对照</sub></p>

<details>
<summary>再看三张截图 · 我的书架、阅读工具、设置</summary>

<p align="center">
  <a href="assets/shelf.png"><img src="assets/shelf.png" width="31%" alt="本机书架中的两本试读书和备份入口"></a>
  <a href="assets/tools.png"><img src="assets/tools.png" width="31%" alt="展开工具栏，选择搜索、书签、仿生、专注、排版或沉浸"></a>
  <a href="assets/settings.png"><img src="assets/settings.png" width="31%" alt="设置页中的阅读偏好、书架与数据、关于屿读"></a>
</p>

截图来自 2.3.0 阅读器的手机尺寸预览，使用内置试读本和测试样张。实际字体随设备而异。

</details>

[功能介绍](#功能介绍) · [版本历史](#版本历史) · [开发路线图](#开发路线图) · [常见问题](#常见问题) · [隐私政策](#隐私政策) · [开源组件声明](#开源组件声明)

## 安装与更新

<table>
<tr>
<td align="center" width="188">
<a href="https://github.com/wangyk12345/IsleReader/releases/latest"><img width="154" height="154" src="assets/download.png" alt="扫码打开屿读最新正式版发布页"></a><br>
<sub>手机扫码打开发布页</sub>
</td>
<td>
<strong>首次安装</strong><br>
在手机上打开<a href="https://github.com/wangyk12345/IsleReader/releases/latest">最新正式版</a>，从 Assets 下载 <code>IsleReader.apk</code>，打开文件后按系统提示安装。支持 Android 9 及以上和能运行 Android APK 的鸿蒙设备。<br><br>
<strong>已有旧版</strong><br>
先在「书架」中备份，再用新版 APK 直接覆盖安装。2.3.0 起可在右上角「设置 → 检查更新」手动查询新版。<br><br>
<a href="https://github.com/wangyk12345/IsleReader/releases/latest/download/SHA256SUMS.txt">下载 SHA-256 校验文件</a>
</td>
</tr>
</table>

## 功能介绍

**第一次打开，先用《山野来信》试试。** 点右下角「工具 → 仿生」，就能在原文与加粗版之间切换。比如同一句话，打开后会像这样显示。

> 天刚**蒙**蒙亮，我就被窗外的鸟鸣**叫**醒了。

在「工具 → 排版」中，**加粗比例**决定每个词里有多少字加粗，**加粗密度**决定隔多少个词强调一次。如果整页显得太重，先把密度调低一档。

| 想做什么 | 在哪里操作 |
| --- | --- |
| 读自己的书 | 点「书架 → 导入内容」，选择 EPUB、PDF、DOCX、TXT、Markdown，或直接粘贴文章。 |
| 读一页拍下来的书 | 导入 PNG、JPG、WebP 或 BMP。选择简体中文、繁体中文、英文或中英混合识别，对照原图改字，再加入书架。 |
| 读扫描 PDF | 默认逐页判断。有文字层时直接提取，遇到扫描页才启动 OCR。也能指定整本识别。 |
| 调整阅读节奏 | 在「工具 → 专注」选择行聚焦、段落聚焦、引导线、逐词闪读或专注计时。点「沉浸」可收起工具栏。 |
| 换字体和底色 | 在「排版」中调字号、行距、字体和主题。可选素白、暖纸、豆绿和夜间。 |
| 留下摘记 | 长按正文划线或写笔记，在「目录」中查看书签、笔记并导出 Markdown 摘记。 |
| 换设备继续读 | 在原设备「书架 → 备份书架」保存 `.yudu`，传到另一台设备，在「书架 → 恢复备份」中打开。 |

## 版本历史

| 版本 | 主要变化 |
| --- | --- |
| [2.3.0](https://github.com/wangyk12345/IsleReader/releases/tag/v2.3.0) · 2026-12-30 | 手机底栏精简为目录、进度和工具。新增独立设置页、GitHub 更新检查、开源许可、隐私说明和使用帮助。 |
| 2.2.0 · 早期本地版 | 提供 Android 应用，加入触控翻页、长按批注、系统文件选择器、本地 OCR 和跨设备书架备份。 |

[查看 GitHub 上发布的全部版本](https://github.com/wangyk12345/IsleReader/releases)

## 开发路线图

下面是待评估的改进方向，优先级会参考[使用反馈](https://github.com/wangyk12345/IsleReader/issues)，尚未确定上线日期。

- [ ] **拍照识别**　支持框选正文区域、旋转图片，减少页边和背景对识别的干扰。
- [ ] **阅读界面**　允许自定义「工具」里的快捷操作，改善小屏和横屏布局。
- [ ] **书架迁移**　恢复前列出疑似重复的书籍，供读者选择保留哪一份。

## 常见问题

<details>
<summary><strong>为什么下载页还有 Source code 文件？手机应该装哪个？</strong></summary>

请下载 **IsleReader.apk**。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明和配图。若设备仅支持原生鸿蒙应用，则无法安装这个 APK。

</details>

<details>
<summary><strong>为什么打开 PDF 后，版面和原书不同？</strong></summary>

屿读会提取文字并按当前字号重新排版。多栏、表格和公式可能改变阅读顺序。如果提取到乱码或只有页码，可在导入时将「PDF 处理方式」改成「全部页面 OCR」。建议保留原件，方便核对。

</details>

<details>
<summary><strong>识别有误，或者一本扫描书处理得很慢怎么办？</strong></summary>

使用清晰、摆正的横排印刷页，选择与原文相符的识别语言。单个文件最大 150 MB。页数多时可分批导入，并让应用留在前台。保存前请校对相似字、数字和标点。

</details>

<details>
<summary><strong>书架会自动同步吗？为什么恢复后有重名书？</strong></summary>

书架保存在本机。恢复备份会追加副本，重复恢复同一份备份可能出现重名书。核对进度和笔记后再移除多余副本。卸载或清除应用数据前，记得把备份保存到应用之外。

</details>

<details>
<summary><strong>检查更新连不上，或者提示请求次数受限怎么办？</strong></summary>

本地阅读与 OCR 仍可使用。稍后重试，或直接打开 [GitHub 发布页](https://github.com/wangyk12345/IsleReader/releases/latest) 对照版本号。如果启动后一直停留在加载画面，请更新系统 WebView 后重试。

</details>

## 隐私政策

文档解析、OCR 和阅读排版在设备上完成。屿读不要求注册账号，也不会将书籍、图片或笔记上传到 GitHub。只有手动检查更新时，应用才向 GitHub 请求公开版本信息。

**请妥善保管导出的文件。** `.yudu` 备份包含可直接读取的正文和个人摘记。了解[本地存储、联网范围、导出与删除](docs/PRIVACY.md)。

## 开源组件声明

屿读使用以下第三方组件。可在「设置 → 开源许可」离线查看，也可阅读[完整版权声明与许可原文](docs/THIRD_PARTY_NOTICES.md)。

| 组件 | 用途 | 许可 |
| --- | --- | --- |
| React、React DOM、Scheduler | 界面与渲染 | MIT |
| Lucide React | 界面图标 | ISC、MIT |
| fflate、Marked | 文档解压和 Markdown 解析 | MIT |
| PDF.js | PDF 文字提取与页面渲染 | Apache-2.0 |
| Adobe CMap、Foxit 和 Liberation 字体、PDF 图像解码组件 | PDF 字符映射、字体及图像处理 | 各自随附的许可 |
| Tesseract.js Core 及 OCR 模型 | 本地文字识别 | Apache-2.0 |
| @tesseract.js-data 的 chi_sim、chi_tra、eng 数据包 | 简中、繁中、英文识别资源封装 | MIT |

本仓库用于分发 Android 安装包、校验文件及使用文档。以上许可适用于相应的第三方组件，屿读应用源码未在此仓库发布。
