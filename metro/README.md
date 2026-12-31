# 重庆中心城区 · 两江四岸连续地图

[城市清单](../metro.json)连接巴南、大渡口、九龙坡、南岸、渝中、两江新区、沙坪坝和北碚的八处重点片区。东经 106.41°–106.61°、北纬 29.37°–29.85° 之间的连续矩形约宽 19 千米、长 53 千米。覆盖范围以图层边界为准，未覆盖重庆市全域。

[浏览器预览](../../../../../viewer.html?region=asia/china/chongqing/chongqing&lod=high&theme=day&fx=fast) · [建筑和地表来源](provenance.json) · [水面高程](river-profiles.json) · [UE5 / Unity 清单](engine-manifest.json) · [高精度 3D Tiles](tileset.json) · [低精度 3D Tiles](tileset-low.json)

## 如何拼接

4 列 10 行共 40 个瓦片，西北角为 `r0c0`。每片以自身 WGS84 中心为原点，米制坐标中 X 指东、Y 朝上、Z 指南。拼接时先按城市和瓦片每度经纬线米数的比值缩放 X、Z 轴，再平移到瓦片原点的城市坐标。Y 使用 EGM2008 高程。八个重点片区只叠加建筑和地标，避免重复绘制地面、水面和道路。

| 图层 | 内容 |
| --- | --- |
| 城市低模 | 35,324 个有效建筑轮廓，按质心归属唯一瓦片，跨界建筑保留整栋 |
| 城市中高模背景 | 33,392 个轮廓，剔除已由八个重点片区绘制的建筑 |
| 重点片区 | 原始 1,943 个轮廓经跨区去重保留 1,932 个。其中 1,889 个用街区模型表现，43 个被 28 座独立 LoD3 地标替代 |

原始矢量共 35,339 个轮廓。统一清理近邻顶点后，有 15 个低于编译器的 18 平方米门槛。[来源档案](provenance.json)记录筛除项、11 处跨区重复、原始输入和各 GLB 的 SHA-256。源类型、编号与质心共同标识独立轮廓，避免误合并同一 OSM 关系的不同楼体。

两江新区与渝中的取景范围重叠 6 个轮廓，其中包括重庆大剧院。南岸与渝中重叠 5 个。连续地图保留两江新区和南岸的原版模型，根据 `districtLayers.yuzhong` 载入去重后的渝中低模或中模。渝中单区和去重版本均包含百米楼宇精修。高模切换按地标登记的替换编号或半径扣除原楼体。

全部城市背景资产约 401.60 MiB。40 片低精度地面和水面合计约 23.96 MiB。城市清单的 `streaming` 建议在视点附近载入最多 10 片地面细节与 4 个重点片区，半径分别为 7.2 千米和 5.6 千米。远处楼体数量还取决于源数据覆盖率。

## 百米楼宇精修

[专项盘点](high-rise-refinement.json)逐一列出源轮廓、层数或高度来源、实际模型路径、PBR 立面方案、照片证据等级和 SHA-256。当前发布范围内共识别 108 个原始百米以上轮廓，98 个更新了三维窗龛、层间线脚、阳台或幕墙骨架、裙房及屋面机房；来福士 8 栋塔楼及水晶连廊由既有精模覆盖，世贸大厦父轮廓改为裙房，避免与同一座塔身重复。陆海国际中心、环球金融中心、英利金融中心、天和国际中心等依据公开建筑资料调整楼顶与幕墙，未有单楼实景证据的住宅及办公楼使用来源类型近似。华宇广场合并轮廓等多栋建筑的独立塔楼位置仍需更精确的开放足迹或照片核实。中高模按瓦片共享玻璃、石材、铝合金及混凝土四通道贴图；原始照片只用于事实与样式观察。此项不将估算型楼体计入已照片考证的 LoD3 地标数量。

## 资料与精度

- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，ODbL 1.0。[Geofabrik 重庆快照](https://download.geofabrik.de/asia/china/chongqing/chongqing-261230.osm.pbf)时间为 2026-12-30T21:21:26Z。全框内有 14,514 个 OSM 建筑轮廓、25,181 个道路要素和 308 个水面多边形。保留岸线转角、岛屿和原始路段起伏。跨江桥梁优先按各区共用的估算桥面接点定高，其他道路基于地表插值。
- [Overture Maps Foundation](https://docs.overturemaps.org/attribution/) 2026-12-16.0 和 Qian Shi 等人 [East Asian Buildings](https://doi.org/10.5281/zenodo.8174931)，CC BY 4.0。仅在重点区块外延 250 米内或长江、嘉陵江水域外延 300 米内补入 20,825 个真实轮廓。与 OSM 重叠面积达到较小轮廓的 20% 时优先保留 OSM。合并矢量库按 ODbL 1.0 提供。走廊以外仅采用 OSM，建筑覆盖较稀疏。未为未记录建筑虚构足迹。
- 对 35,324 个有效轮廓，1,631 个高度来自 OSM，20 个采用补充资料，6,519 个根据 DSM 与估算地面差值推算，27,154 个根据类型和尺度估算。具体地标的照片出处、观测特征及尺寸近似项见各区 `building/`。共享场景的建筑计数包含区域间的大范围过渡地带。
- [Copernicus DEM GLO-30](https://doi.org/10.5270/ESA-c5d3d65) 与 [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221) 生成统一的 727 × 1,735 像元地面格网，含外侧采样缓冲。坡地估算仍可能受树冠和屋顶影响。版权及来源全文见[城市清单](../metro.json)。
- 巴南体育场位于 `r9c1`。根据[建筑资料及看台平面](../banan/building/banan-stadium.json)，场地高程取九个场中 DSM 采样点中位数 204.365 米。按一角秒格网和带缓冲的 `sampleBounds` 与巴南分区对齐，逐点比较原始与修正地面，合入 28 个降低后的样本。沿平场段半径 59 米的跑道外侧轮廓约束地形三角网，避免粗网格跨越场地。两级地面在跑道范围内均不超过 203.915 米。变更点的行列号、标高和两份文件散列见 [localSiteGrading](provenance.json)。
- 长江与嘉陵江分别采用 269 和 249 个有效断面，结合 OSM 河道和开阔水域 DSM 中位数沿程插值。两江交汇处为 168 米。其他独立水体按连通范围采样，狭窄支流和小塘采用估算地面。水位反映源数据时相，河床下沉 2 米用于封闭模型，均不适于水深、航行或防洪判断。

## 复建与验证

从仓库根目录执行。Python 环境需要 NumPy、Shapely 2.2、osmium 4.4、PyArrow 27 和 Rasterio。先准备上述 PBF 到 `raw-sources/chongqing/osm/chongqing.osm.pbf`，并按各区说明备齐源轮廓压缩包、地标登记表和风格记录。大渡口、巴南、九龙坡使用各自的 `<区名>-merged.zip`，其余五区使用 `<区名>.zip`，均放在 `raw-sources/<区名>/osm/`。运行 `pipeline/build_chongqing_banan.py` 时保留 `raw-sources/banan/raster/ground.json` 与 `ground-venues.json` 供场地标高校正。版本轮换后可使用与档案散列匹配的缓存，或通过 `--partition` 指定对应的 Overture 分区文件。

```sh
python3 pipeline/prepare_chongqing_osm.py --cache
python3 pipeline/prepare_chongqing_metro.py --cache
python3 pipeline/prepare_chongqing_metro.py --corridor-only
python3 pipeline/prepare_chongqing_raster.py --district metro --bounds 106.41 29.37 106.61 29.85
python3 pipeline/prepare_chongqing_raster.py --profiles
python3 pipeline/build_chongqing_metro_context.py --jobs 4
python3 pipeline/refine_chongqing_highrises.py
python3 pipeline/build_chongqing_metro_context.py --verify
npm run provenance:sync
npm run catalog:sync
npm run export:engines
npm run validate
```

单独运行 `--verify` 无需原始数据。该命令校验 210 个城市 GLB 的 SHA-256、索引、法线、面朝向和共享材质引用。低精度 74 × 60 网格沿瓦片外边补插高精度 148 × 120 网格的中点，之后两者用同一岸线裁切。对 66 组相邻瓦片逐一比对水面、同级地面及两种交叉精度，共 330 组接缝。模型实测最大接缝差为 0.3443 毫米，阈值为 1 毫米。接缝误差只说明分块后的几何连续性。
