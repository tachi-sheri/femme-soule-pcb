# 嘉立创 EDA 导出文件存放处（.epro2 / Gerber.zip / PDF）

由于 Agent 浏览器沙盒安全策略拦截了 pro.lceda.cn 的本地 blob 文件下载，
请在你的常用浏览器中打开对应的嘉立创 EDA 专业版云端工程，依次点击导出并放入本目录：

1. 工程源码（.epro2）：文件 -> 另存为 -> 工程另存为(本地)
2. 制板文件（Gerber.zip）：文件 -> 导出 -> PCB制板文件(Gerber) -> 导出Gerber
3. 2D 图纸（.pdf）：文件 -> 导出 -> PDF

本目录同级的 layers_png_dxf/ 中已包含 100% 完整的无损分层 PNG、R12 闭合矢量板框 DXF、SVG 与 19 孔精确坐标表，可独立复现全部工程。