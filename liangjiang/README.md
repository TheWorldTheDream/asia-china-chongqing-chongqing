# 重庆两江新区 · 江北嘴与两江交汇

本区块归入 2025 年行政区划调整后的重庆市两江新区（500157），采用江北嘴金融城至两江交汇的连续滨江片区，范围约 2.03 × 1.45 千米，包含河面与少量对岸地形。区块独立加载，地理坐标、高程基准和千厮门大桥简化桥面标高与相邻渝中区一致。

- 重庆大剧院（64 米），根据地面和高位照片还原分段棱角玻璃体量、倾斜屋顶、幕墙横肋和入口，夜间模拟蓝紫色灯光。
- 重庆科技馆（57 米），保留扇形折转轮廓、由高至低的屋顶、蓝色幕墙和米灰石板交错立面。
- 重庆国金中心 IFS（最高 300 米），包括五座塔楼及共用临街裙房，主塔具有斜顶、金属边框、机械层横带及幕墙结构，夜间提供竖线和冠部照明。

三项地标均由原始参数化几何生成。建筑照片的出处、授权、拍摄时段、目视核验结果和近似尺寸见 [building/index.json](building/index.json) 及单体档案，另记录实际 OSM 轮廓和高程样本。项目使用照片比对建筑形态，高位照片的离地高度无法验证，因此没有将其标注为 100 米以下无人机实测。黄昏、夜景照片用于确认发光区的分布，模型中的灯光效果是程序化近似。

OSM 快照载入 109 个建筑轮廓（包括裙房等独立要素），LoD3 替换后保留 105 个背景建筑。当前背景使用 8 种实际可辨认的生成形制，缺乏科技总部风格的可靠实例。地块内 OSM 建筑覆盖并不完整，完整街区覆盖将在重庆全城连接层中利用补充建筑数据完善。建筑标高来源分别为 OSM、DSM 和建筑类型推估。地标及道路使用 filtered DSM 地形的局部采样值定位，实际地面高程约 167.744–263.165 米（EGM2008）。长江、嘉陵江采用 Copernicus 产品中水体整平的参考高程 168 米，非实况水位。

## 在仓库根目录复建

需 Python、NumPy、Shapely 2.1+、osmium、rasterio 和 Node.js。将 Geofabrik 2026-12-30 重庆快照放到忽略目录（SHA-256 见 manifest.json），执行以下命令生成栅格、矢量与几何。LoD3 所需的局部轮廓与标高已经保存于 building/references/model-geometry.json。

```bash
p=asia/china/chongqing/chongqing/liangjiang
r=raw-sources/liangjiang
python3 pipeline/prepare_shanghai_osm.py --pbf raw-sources/chongqing/osm/chongqing.osm.pbf \
  --bounds 106.563 29.570 106.584 29.583 --channel 嘉陵江 --channel 长江 \
  --out "$r/osm/liangjiang.zip"
python3 pipeline/prepare_chongqing_raster.py --district liangjiang \
  --bounds 106.563 29.570 106.584 29.583
python3 pipeline/build_chongqing_liangjiang_landmarks.py
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/liangjiang.zip" \
  --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" \
  --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

地理输入采用 OpenStreetMap（ODbL 1.0）、Copernicus DEM GLO-30 和 ESA WorldCover 2021（CC BY 4.0），详细出处及版权声明见 manifest.json。建筑全部采用项目共享材质和独立建模的几何。
