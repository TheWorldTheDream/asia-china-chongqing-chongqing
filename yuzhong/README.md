# 重庆市渝中区 · 朝天门—洪崖洞

本区块覆盖朝天门、洪崖洞、解放碑附近以及千厮门大桥两岸的连续 1.65 km × 1.55 km 片区，行政区代码 `500103`。边界 `[106.571, 29.559, 106.588, 29.573]`，WGS84 坐标，局部 ENU Y-up 米制，垂直基准 EGM2008。区块外的建筑、交通及两江下游由整城背景补充。

## 数据与建模依据

- OpenStreetMap 2026-12-30 21:21:26 UTC 的 Geofabrik 历史快照（ODbL-1.0）。本区保留 285 个实际 OSM 建筑足迹，201 条道路要素和实际江岸面，未为地标比例抽样或删除无关建筑。LoD2 剔除 11 个已被精模替代的足迹。OSM 足迹未覆盖所有现实建筑，Overture 的新增机器学习足迹交由整城背景补足。本区 LoD 数据仅采用 OSM，以便明确出典与重建边界。原始快照 SHA-256 `8012be8e31196de1d11da5da7b683a288507549630c1144654b6ae8d5130cb30`。[数据快照](https://download.geofabrik.de/asia/china/chongqing/chongqing-261230.osm.pbf)
- 原生约 30m Copernicus DEM GLO-30（COP-DEM-GLO-30-F）与 ESA WorldCover 2021 10m（CC BY 4.0）。约 30m 的 DSM 地表模型经双侧坡度预测、建筑区域低值过滤和局地平滑近似地形，保留山坡、山脊、阶地及地势高差。样区高程约 166.95–283.92m，水面取 168.0m EGM2008，即本地 DSM 纯水体样本中位数；水位并非实时或季节实测。城市地下层、窄阶梯与岩壁的实际高程无法由该分辨率精确辨识。[GLO-30](https://doi.org/10.5270/ESA-c5d3d65) · [WorldCover](https://doi.org/10.5281/zenodo.7254221)
- 精模依官方建筑、工程资料及开放照片目视核对，均为原创程序几何，采用共享 PBR 材质、实际三维外框和夜景灯槽。来福士按八塔实际 OSM 轮廓、CTBUH 高度和开发商公布的 300m 水晶廊尺寸构建。洪崖洞按临江地形、桥上日夜照片重建连续层间廊台、灰瓦屋顶、木柱廊与挡土基座。千厮门采用实际 OSM 轴线、主桥设计及两岸 DSM 端点估算连续桥面。东水门桥在本区只有路网段，高程与南岸区精模统一。
- 高位照片包括来福士近景地理位置、设计方俯视照片及千厮门桥 DJI 航拍、桥上洪崖洞日夜照片。来福士近景 EXIF 记录 325.588m，附近 DTM 227.295m，名义差 98.293m；EXIF 垂直基准和拍摄层位不明确。各照片真实 AGL 未经独立确认，不能宣称有已经验证≤100m AGL 的飞行航拍。另设置低空穿越路线，在嘉陵江水面168m以上约82–84m飞行。照片仅作建筑事实参考，不分发原图或任何原图像素。
- LoD2 按 OSM 标签、WorldCover 和尺度推断 7 类城市建筑原型。环球金融中心照片显示冷蓝银灰幕墙，已校正自动金色金融塔推断。未知单体使用确定性的外观原型与高度推断，原型数量不代表已实测对应建筑用途。各项高度与照片依据见 [`building/`](building/) 中档案。

## 成果与复建

三精模分别为来福士八塔与水晶廊、洪崖洞、千厮门嘉陵江大桥，密度为 3/285 = 1.05%。另有低/中精度地形、河面、道路、LoD1、LoD2、SHA-256 溯源档案和 UE5/Unity/OGC 3D Tiles 导出。

安装 NumPy、Shapely、rasterio、osmium 等 pipeline 所需依赖。示例以下一段命令所用 `python3` 环境为已安装这些依赖的环境。下载上述 OSM 历史快照至 `raw-sources/chongqing/osm/chongqing.osm.pbf`，栅格脚本按公开源文件的 COG 原生格网裁切。

```sh
python3 pipeline/prepare_chongqing_osm.py --bounds 106.571 29.559 106.588 29.573 --channel 嘉陵江 --channel 长江 --out raw-sources/yuzhong/osm/yuzhong.zip
python3 pipeline/prepare_chongqing_raster.py --district yuzhong --bounds 106.571 29.559 106.588 29.573
python3 pipeline/build_chongqing_yuzhong_raffles.py
python3 pipeline/build_chongqing_yuzhong_hongya.py
python3 pipeline/build_chongqing_yuzhong_qiansimen.py
python3 pipeline/scout_building_references.py --region-dir asia/china/chongqing/chongqing/yuzhong --osm-zip raw-sources/yuzhong/osm/yuzhong.zip
python3 pipeline/build_region.py --region-dir asia/china/chongqing/chongqing/yuzhong --osm-zip raw-sources/yuzhong/osm/yuzhong.zip --dem-json raw-sources/yuzhong/raster/dem.json --ground-json raw-sources/yuzhong/raster/ground.json --landcover-json raw-sources/yuzhong/raster/landcover.json
npm run provenance:sync -- --region-dir asia/china/chongqing/chongqing/yuzhong
npm run export:engines -- --region-dir asia/china/chongqing/chongqing/yuzhong
npm run validate -- asia/china/chongqing/chongqing/yuzhong
```

浏览 `viewer.html?region=asia/china/chongqing/chongqing/yuzhong&lod=high`，可分别点击三个地标按钮切换面向江岸的焦点视图，并通过地图、步行、低空穿越、水上观景和驾驶模式体验。所有全景、地标及路线的定位参数见 `manifest.json` 和 `landmarks/registry.json`。
