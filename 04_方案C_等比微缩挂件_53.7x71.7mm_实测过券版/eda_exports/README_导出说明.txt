FEMME SOULE · 04 方案C 等比微缩挂件（实测过券版，53.74 × 71.66 mm）
EDA 工程与制造导出说明
====================================================================

本目录收录 EasyEDA Pro v4.1.128（嘉立创 EDA 专业版）于 2026-12-15 导出的版本文件，
对应仓库目录 04_方案C_等比微缩挂件_53.7x71.7mm_实测过券版。

文件清单
--------
ProPrj_FEMME SOULE 双面沉金NFC PCB谷子(方案C)_2026-12-15.epro2
    EasyEDA Pro 工程（.epro2 容器，内含 project2.json、IMAGE/ 与 .epru 工程记录）。
    这是工程内「FEMME SOULE 双面沉金NFC PCB谷子(4版本合集)」中绑定到方案C的导出，
    可在 EasyEDA Pro 中打开、查看和继续编辑。project2.json 中的简介与预览图链接
    属于工程自带说明；请以本目录和仓库资料为准。

方案C.zip
    Gerber 生产文件包，内含：
    Gerber_TopLayer.GTL、Gerber_BottomLayer.GBL、
    Gerber_TopSilkscreenLayer.GTO、Gerber_BottomSilkscreenLayer.GBO、
    Gerber_TopSolderMaskLayer.GTS、Gerber_BottomSolderMaskLayer.GBS、
    Gerber_BoardOutlineLayer.GKO、Gerber_DrillDrawingLayer.GDD、
    Drill_PTH_Through.DRL、FlyingProbeTesting.json、PCB下单必读.txt。

方案C.pdf
    板件位号图 / BOM 等内容的 PDF 导出（共 6 页）。

方案C.xlsx
    元件坐标/贴片数据表导出。本设计为纯 PCB 艺术板、无电子元器件，因此工作簿目前
    只有表头行（Designator、Device、Footprint、Mid X/Y、Ref X/Y、Pad X/Y 等），
    没有物料数据行。

方案C_AutoCAD2007.dxf
    AutoCAD 2007 ASCII DXF（AC1021），未做简化的大体积矢量导出，包含板框、顶层/
    底层铜皮、阻焊、丝印、钢网、孔层等图层，适合导入支持 DXF 的 EDA/CAD 工具。

使用说明
--------
1. 生产下单优先使用 Gerber 压缩包；工艺参数、沉金面积和下单选项以仓库根目录
   README.md 的选型表与打样指南为准，本文件不构成额外的工艺保证。
2. 公开版 .epro2 只清理了 EasyEDA 自动写入工程头的 user 账号元数据（账号 uuid、
   username、nickname、avatar 置空），不改变原理图/器件/PCB 图元/图层/规则等
   任何工程内容。重新封装后其压缩字节与厂商当场导出的 .epro2 不同，不属于原始
   导出文件的逐字节副本；其余文件按原样发布。
3. 所有公开文件的 SHA-256 见仓库根目录 EXPORT_CHECKSUMS.sha256。
