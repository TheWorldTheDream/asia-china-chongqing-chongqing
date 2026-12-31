# 大渡口区 · 重钢工业遗址与长江崖岸

本区块（500104）沿长江西岸展开，范围为东经 106.4855°–106.498°、北纬 29.457°–29.477°，约 1.21 × 2.22 千米。由南至北经过义渡公园、原重钢型钢厂和动力厂煤气柜。范围仅覆盖该段滨江带。

[Three.js 预览](../../../../../viewer.html?region=asia/china/chongqing/chongqing/dadukou&lod=high&theme=day) · [地标索引](building/index.json) · [引擎清单](engine-manifest.json) · [OGC 3D Tiles 1.1](tileset.json)

## 建筑与地形

| 地标 | 三角面 | 现场及图纸对照 |
| --- | ---: | --- |
| [重庆工业博物馆主展馆](building/industrial-museum.json) | 27,962 | 旧混凝土排架、折面金属屏、两条高窗和悬置展厅 |
| [钢迁会生产车间与原重钢型钢厂](building/steel-migration-workshop.json) | 35,632 | 高窗、钢桁架、行车及 46、68、58 米三根烟囱 |
| [重钢动力厂煤气柜](building/steelworks-gasholder.json) | 40,562 | 银灰色筒身、环桁架、腰部双道平台与外置检修梯 |
| [郭选昌雕塑艺术馆](building/guo-xuanchang-gallery.json) | 26,334 | 低层展翼、双层檐口、玻璃中庭和反向斜冠 |

4 座地标各有实景资料，详情见表内档案。区政府和华龙网的两幅俯瞰照片可供辨认屋顶、台地及岸线，没有披露可验证的离地高度。未把这些画面计作 100 米以内航拍。照片只用于目视比对，未作为纹理分发。地标构件与灯光为参数化近似，艺术馆高度和层数、煤气柜扩容后尺寸、厂房内部定位和夜间灯位尚未经测绘核实。

[合并建筑底图](building/batch-lod2-buildings.json) 保留 OSM 4 个轮廓和经 Overture 补入的 376 个 East Asian Buildings 轮廓。低模 380 栋，中模 376 栋。主展馆和旧车间在 OSM 共用 1562987784，分别占据厂房网格内两个不同区域，合计扣除一次。另扣除煤气柜 21451551、艺术馆 1010408311 及与正门台阶重合的 GERS 附属轮廓。4 座精模占 380 个源轮廓的 1.05%。九类立面采用[街区样式推断](building/references/reviewed.json)，例如暖色金属、浅墙坡顶等表示外观，不推断经营单位或建筑的历史归属。

地形由 Copernicus GLO-30 地表高程和 WorldCover 土地覆盖分类估算。山地植被、旧厂房屋顶仍会影响坡度。按长江内部栅格高程取 170 米水位，采用 EGM2008 基准，不表示实时水位。沿 OSM 岸线裁切地面和水面。48 段道路中心线有地面高程，步行、驾车均沿原始路段取点。巡游、漂流两条航线以及环境船只路径均在水面范围内。

## 重建

仓库根目录下使用 Python、NumPy、Shapely、osmium、PyArrow 和栅格脚本列出的依赖。原始 PBF 和栅格缓存放在 raw-sources 下，不随区块分发。下载位置、版本、SHA-256 与署名见 [manifest.json](manifest.json)。区域地表和建筑批量处理共用 pipeline/build_region.py。

```bash
R=asia/china/chongqing/chongqing/dadukou
D=raw-sources/dadukou
python3 pipeline/prepare_chongqing_overture.py --cache
python3 pipeline/prepare_chongqing_overture.py --bounds 106.4855 29.457 106.498 29.477 --channel 长江 --out "$D/osm/dadukou-merged.zip"
python3 pipeline/prepare_chongqing_raster.py --district dadukou --bounds 106.4855 29.457 106.498 29.477
python3 pipeline/scout_building_references.py --region-dir "$R" --osm-zip "$D/osm/dadukou-merged.zip"
python3 pipeline/build_chongqing_dadukou.py
python3 pipeline/build_region.py --region-dir "$R" --osm-zip "$D/osm/dadukou-merged.zip" \
  --dem-json "$D/raster/dem.json" --ground-json "$D/raster/ground.json" --landcover-json "$D/raster/landcover.json"
npm run provenance:sync
npm run catalog:sync
npm run export:engines
npm run validate
```

- © OpenStreetMap contributors、Overture Maps Foundation，合并矢量数据库按 ODbL 1.0 提供。Qian Shi 等人 [East Asian Buildings](https://doi.org/10.5281/zenodo.8174931) 采用 CC BY 4.0，补充轮廓经空间筛选、去重和简化。
- 地形使用 [Copernicus DEM](https://doi.org/10.5270/ESA-c5d3d65)，完整版权声明见区块清单。地类来自 [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221)，CC BY 4.0。
- 原创模型与脚本按仓库许可分发，照片及图纸版权归原作者。
