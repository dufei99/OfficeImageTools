图片工具 OfficeImageTools
=========================

功能
- 选中图片后，图片右下角出现放大镜和“图片工具”按钮
- 放大预览原图：滚轮缩放、拖动、上下张
- 双击图片也能放大预览，与点击右下角放大镜等效
- 旋转 / 翻转、一键整理图片、一键整理题注
- 导出当前原图 / 全部原图（按题注命名）
- 功能区“图片工具”选项卡提供同样功能
- 支持 WPS 文字 / 表格 / 演示（导出、整理、旋转等功能同样可用）

WPS 与功能开关
- 放大预览在 WPS 中默认关闭，在 Office 中默认开启
- 旋转 / 翻转默认开启
- 点击功能区“图片工具 → 设置 → 选项”可分别开关这两项功能
- 设置按 WPS 与 Office 分开保存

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
![toolbar](./toolbar.jpg)

![button](./button.jpg)

![button](./zoom.jpg)
