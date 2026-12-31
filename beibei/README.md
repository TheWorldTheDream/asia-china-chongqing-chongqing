# 重庆市北碚区 · 西南大学北区至嘉陵江岸

[打开三维地图](../../../../../viewer.html?region=asia/china/chongqing/chongqing/beibei&lod=high&theme=day)

本片区覆盖天生路、西南大学北区、文星湾附近坡地和嘉陵江一段，WGS84 范围为东经 106.419–106.4314 度、北纬 29.8216–29.845 度。284 个建筑轮廓取自 OpenStreetMap。中模保留 281 个，精模用 3 座单体替换相应轮廓，占 1.06%。区界外的北碚城区以及本片区内未收录的建筑均未补造。通用九类规则在本片区生成七种体量，未专门加入金色金融楼或工业仓库。

## 建筑核对

| 校方图文 | OSM 轮廓 | 照片中可辨的细节 | 推测的建筑高度 |
|---|---|---|---|
| [中心图书馆](https://www.swu.edu.cn/info/1153/16912.htm) | [350242168](https://www.openstreetmap.org/way/350242168) | 阅览翼弧面、错位白框、竖向馆名、屋顶格架 | 64.8 米 |
| [弘文图书馆 A 栋](https://www.swu.edu.cn/info/1153/16889.htm) | [843421780](https://www.openstreetmap.org/way/843421780) | 淡蓝窗间墙、三开间门廊、银色雕塑 | 17.2 米 |
| [田家炳教育书院](https://www.swu.edu.cn/info/1153/2334.htm) | [368605817](https://www.openstreetmap.org/way/368605817) | 青绿色竖肋、深红立柱、水平遮阳构件 | 35.6 米 |

楼层和高度依照片、占地与校方公布的面积估算，设备可能高于檐口。背立面、台阶和夜间灯光由建模者推定。[弘文馆 2015 年照片](https://commons.wikimedia.org/wiki/File:Lib_in_SWU.jpg)由广州阿沾以 CC BY-SA 4.0 发布，门柱饰面与校方照片不同，模型采用校方所示。校方照片与维基照片只作观察，未作为纹理或附件分发。另见 [背景建筑核对记录](building/references/reviewed.json)和[单体档案](building/index.json)。

[物理科学与技术学院航拍图](https://physics.swu.edu.cn/info/1362/5116.htm)中可见中心图书馆与宿舍楼群。原图 EXIF 含 DJI_0015.JPG，未给出可核实的离地高度。实拍是否低于 100 米尚无法证实。模型内的**模拟飞行**另按 501 个等距点与滤波地表对照，飞行器离地约 60.7–86.5 米，跟随相机约 67.7–95.6 米。该检查只针对预设巡游与地面之间的距离。

## 数据与局限

- [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) 提供道路、建筑、水面与航道，使用 ODbL 1.0。快照日期与校验值见 [manifest.json](manifest.json)。未标明高度的建筑综合 DSM 与用途估算。
- [Copernicus GLO-30](https://doi.org/10.5270/ESA-c5d3d65) 经坡面滤波后估算地面，区内地形约 174–280 米，采用 EGM2008 高程。兰海高速跨江双幅桥面依据南端接坡估为 218.5 米。局部挡墙、路面和坡地交接可能有高差。
- 嘉陵江取 174 米的近似水面。175 个完全位于水体内部的 5×5 窗口中心高程中位数为 174 米，未对应特定日期的实测水位。校内湖塘与江面高差较大，未作为同一水面绘制。
- [ESA WorldCover 2021](https://doi.org/10.5281/zenodo.7254221) 用于地表与树林分布。浏览器中 2,600 棵树来自确定性抽样，优先林区和校内空地，并避开道路、建筑和水体。树位未经实测。

## 复建

从仓库根目录运行。Python 环境需要 NumPy、Shapely 2.1 以上版本、osmium、rasterio，以及项目的 GLB 生成依赖。原始数据放在未纳入版本控制的 raw-sources 目录。

```bash
mkdir -p raw-sources/chongqing/osm raw-sources/beibei/osm
curl -fL https://download.geofabrik.de/asia/china/chongqing/chongqing-261230.osm.pbf -o raw-sources/chongqing/osm/chongqing.osm.pbf
echo '8012be8e31196de1d11da5da7b683a288507549630c1144654b6ae8d5130cb30  raw-sources/chongqing/osm/chongqing.osm.pbf' | shasum -a 256 -c -
python3 pipeline/prepare_shanghai_osm.py --pbf raw-sources/chongqing/osm/chongqing.osm.pbf --bounds 106.419 29.8216 106.4314 29.845 --channel 嘉陵江 --out raw-sources/beibei/osm/beibei.zip
python3 pipeline/prepare_chongqing_raster.py --district beibei --bounds 106.419 29.8216 106.4314 29.845
python3 pipeline/build_chongqing_beibei.py
node pipeline/validate_region.mjs asia/china/chongqing/chongqing/beibei
```

提取脚本沿用上海模块中的通用裁剪接口，显式传入重庆数据。构建脚本默认沿用已核对的照片索引，若需重新检索开放图片可加 `--online`。脚本使用 `build_region.py --ground-json` 生成地表和街区，再生成带 SHA-256 的档案、[Unity 和 UE5 清单](engine-manifest.json)与 [3D Tiles 1.1](tileset.json)。
