图片工具 OfficeImageTools
=========================

功能

- 双击图片放大预览，与点击右下角放大镜等效
- 放大预览原图（滚轮缩放、拖动、上下张）
- 整理图片（最大页面宽度和页面高度）、
- 整理题注（将文中手工题注整理成可题注域，可整体更换题注标签）
- 整理引用（将文中手工引用题注整理成引用题注域）
- 从题注跳转到引出处（多处引用列出引用列表供选择，ribbon工具栏可切换上一处/下一处引用）
- 题注可切换显示或隐藏标签和编号
- 导出当前原图 / 全部原图（按题注命名）
- 支持 Office（Word、Excel、PowerPoint）/ WPS（导出、整理、旋转等功能同样可用）

WPS 与功能开关
- 放大预览在 WPS 中默认关闭，在 Office 中默认开启
- 旋转 / 翻转默认开启
- 点击功能区“图片工具 → 设置 → 选项”可分别开关这两项功能

系统要求
- Windows 10 / 11
- .NET Framework 4.8（Win10 1903+、Win11 自带）
- Word / Excel / PowerPoint 2013 及以上，或 WPS Office（32/64 位均可）

安装
1. 关闭所有 Office / WPS 窗口
2. 运行 OfficeImageTools-版本号-setup.exe（按用户安装，不需要管理员）
3. 打开 Word / Excel / PowerPoint / WPS，功能区会出现“图片工具”

卸载
设置 → 应用 → 已安装的应用 → 图片工具 OfficeImageTools → 卸载
（也可以运行安装目录 %LOCALAPPDATA%\OfficeImageTools\uninstall.exe）

常见问题
- 没有“图片工具”选项卡：
  文件 → 选项 → 加载项 → 管理“COM 加载项” → 勾选“图片工具”。
- 仍不显示：关闭 Office 后重新运行安装包；若被杀毒软件拦截，请放行。
- 日志：%LOCALAPPDATA%\OfficeImageTools\addin.log
- 
![toolbar](./toolbar.webp)

工具栏

![button](./button.webp)

图片按钮

![zoom](./zoom.webp)

图片放大预览窗（支持缩放、切换上图连贯浏览）

![seting](./seting.webp)

配置项

![caption](./caption.webp)

整理题注配置项

![cross](./cross.webp)

整理交叉引用配置项

![output](./output.webp)

按题注命名导出原图
