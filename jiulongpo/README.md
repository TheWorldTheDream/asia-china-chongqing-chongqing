# 重庆市九龙坡区 · 黄桷坪（长江岸）

本区块选取 106.537°E–106.551°E、29.4821°N–29.4905°N 的连续约 1.36 × 0.93 km 窗口，包括黄桷坪山坡、川美老校区、重庆美术公园的原发电厂工业遗存与长江河面。场景为 WGS84 局部 Y-up ENU 米制坐标，东为 +X，北为 −Z，高程采用 EGM2008。

| 资产 | 数量 |
| --- | ---: |
| 建筑足迹 | 333（5 OSM + 328 Overture） |
| LoD2 建筑 | 323 |
| 重叠地标足迹切除 | 10 |
| 地面道路 | 21 段 |
| 独立 LoD3 地标 | 4（1.20%） |
| 场景地面高程 | 168.5–263.097 m |
| 局部河面 | 169 m |

四个地标为原发电厂东北烟囱、西南烟囱、原发电厂厂房、重庆当代美术馆。两座烟囱高 240 米，依据公开照明工程资料表现五道维护平台及高段通透 LED 格栅。厂房以高位实景照片和地理轮廓近似构建机房屋面、双锅炉钢架、弯曲管道和输送廊。红砖美术馆按实景入口、高方形中庭、平屋面、凹进窄窗和宽石阶建模。模型使用公共 PBR 材质与独立的发光几何，兼容四种场景夜景模式。

烟囱半径、厂房分块、辅助厂房与美术馆高度及局部朝向采用照片比例估算。老出渣房的 OSM 轮廓涵盖一个烟囱节点，精模将该辅助体量分段并为烟囱留空。真实烟囱低段有投影照明，本模型以简化的独立灯具呈现。承建方 DJI 高位照片的实际 AGL 无法核实。区内 LoD2 采用九种规范风貌预设，匿名足迹的建筑外形与用途为类型推断，财务、科技两类为控制显示风貌的预设；不声称相应匿名建筑存在已核实的金融或科技总部。参考照片仅用于事实观察，未将其影像、艺术品及投影内容嵌入模型。

实际地形由 Copernicus GLO-30 DSM、ESA WorldCover 地表分类与 OSM 水陆岸线导出；真实建筑平面取 OSM 和 Overture Maps 中授权的 East Asian Buildings 足迹补充。地表高度为滤波估算，江面取局部 DSM 水体中位高程；建筑高度依据 OSM 信息、DSM 与地表差值、照片比例粗估和通用建筑类别推断。

[建筑考证档案](building/index.json) · [开放照片与实际观察记录](building/references/reviewed.json) · [风貌映射](building/references/style-overrides.json)

## 数据来源及复建

原始 OSM 快照时间 2026-12-30T21:21:26Z。Overture Maps 发布版为 2026-12-16.0，含 East Asian Buildings CC BY 4.0 轮廓。详见 [清单](manifest.json) 的源链接、授权和 SHA-256；原始 PBF、栅格、Parquet 与参考照片均在 Git 忽略的缓存目录中。

在仓库根目录安装 Python 依赖（NumPy、osmium、Shapely ≥ 2.1、PyArrow 27、Rasterio）。获取清单指定 Geofabrik 重庆 PBF 文件到 `raw-sources/chongqing/osm/chongqing.osm.pbf`。执行：

```bash
p=asia/china/chongqing/chongqing/jiulongpo
r=raw-sources/jiulongpo
python3 pipeline/prepare_chongqing_overture.py --cache
python3 pipeline/prepare_chongqing_overture.py --bounds 106.537 29.4821 106.551 29.4905 \
    --channel 长江 --out "$r/osm/jiulongpo-merged.zip"
python3 pipeline/prepare_chongqing_raster.py --district jiulongpo \
    --bounds 106.537 29.4821 106.551 29.4905
python3 pipeline/build_chongqing_jiulongpo_metadata.py
python3 pipeline/build_chongqing_jiulongpo_landmarks.py
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm/jiulongpo-merged.zip"
python3 pipeline/build_chongqing_jiulongpo_styles.py
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/jiulongpo-merged.zip" \
    --dem-json "$r/raster/dem.json" --landcover-json "$r/raster/landcover.json" \
    --ground-json "$r/raster/ground.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

[UE5 / Unity 引擎清单](engine-manifest.json) · [OGC 3D Tiles 1.1](tileset.json)
