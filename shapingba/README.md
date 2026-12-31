# 重庆市沙坪坝区 · 磁器口与嘉陵江岸

行政区划代码为 500106。区块范围为 `[106.437, 29.575, 106.458, 29.590]`，覆盖磁器口古镇、重庆1949大剧院、嘉陵江沿岸水域及学校片区。原点 `(106.4475, 29.5825, 0)`，Y-up ENU 米制坐标采用 EGM2008 正高。该范围为连续的核心展示片区。

## 资产与实景考证

- 28 个符合编译条件的 OSM 建筑轮廓保留于 LoD1，LoD2 中 25 个，另外三个替换为独立精模。采用编译器九类建筑风格体系，实际产生 6 类，地形高程 168–280.6 米。数据快照的磁器口普通建筑轮廓覆盖较少，因此单区块中可见缺失的街坊建筑；城市级上下文可使用独立的 Overture 补充轮廓。
- [宝轮寺大雄宝殿](building/baolun-temple-main-hall.json)：深色木柱、重檐小青瓦、斗拱、门斗与石阶，屋面弧度和高度为实景比例近似。邻接殿堂高度以同类传统构筑物推估。
- [重庆1949大剧院](building/chongqing-1949-theater.json)：主厅依据设计方公布 80m×72m×26m 的尺度重建。红色 GRG 内环与玻璃、GRC 斜坡环形表面、庭院玻璃框架、折翼屋顶、台阶及夜间暖金檐下灯、红色立面灯。设计团队公开实景有高位照片及暮色照片，飞行高度没有证据。
- [重庆抗战教育博物馆](building/war-education-museum.json)：旧四川省立教育学院近代砖木建筑。两层深色格窗、传统檐口和石砌台基、护栏及阶梯依图文集照片重建。尺寸、雕刻和夜间少量入口灯为近似。
- [照片清单](building/references/reviewed.json)保存照片作者、许可、观察及相机高度证据。开放许可图片和公开的建筑专业图册仅用于观察实际建筑事实，未将照片用于模型纹理。未发现可证明低于100m AGL的航拍元数据。实景以项目名、地理定位、OSM轮廓及图文对照核验。
- [建筑档案索引](building/index.json)提供 LoD3 考证和每个建筑资产 SHA-256。精模地基随真实地形采样延伸至最低脚点下约 2.6 米，河面简化为 EGM2008 正高 168 米。30 米 DSM 结合 WorldCover 的坡地滤波估算不能解析所有街巷台阶或道路层级。

## 数据与许可

| 数据 | 来源 |
| --- | --- |
| 建筑、道路、水域 | [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，ODbL 1.0；[Geofabrik 重庆 2026-12-30 快照](https://download.geofabrik.de/asia/china/chongqing/chongqing-261230.osm.pbf) |
| 地表高程 | [Copernicus DEM GLO-30 2021](https://doi.org/10.5270/ESA-c5d3d65)，EGM2008 正高；完整署名见 manifest |
| 自然地类 | [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221)，CC BY 4.0 |
| 建筑原型 | [磁器口历史文化街区](https://www.jianzhuyichan.com/Pages/ProjectDetails.aspx?id=605)、[重庆1949大剧院](https://www.gooood.cn/chongqing-1949-grand-theatre-by-yueji-architectural-design-office.htm)、[四川省立教育学院旧址](https://www.cqnews.net/1/detail/1286113481953042432/app/content_1286113481953042432.html) |
| 生成网格 | TheWorld Contributors，建筑原创程序几何 CC BY 4.0，OSM 派生数据 ODbL 1.0 |

源 PBF SHA-256 `8012be8e31196de1d11da5da7b683a288507549630c1144654b6ae8d5130cb30`。

## 重建

在仓库根目录使用 Python 3.11+，安装 NumPy、Shapely 2.2+、osmium、Rasterio。

```bash
python3 pipeline/prepare_shanghai_osm.py \
  --pbf raw-sources/chongqing/osm/chongqing.osm.pbf \
  --bounds 106.437 29.575 106.458 29.590 \
  --channel 嘉陵江 --out raw-sources/shapingba/osm/shapingba.zip
python3 pipeline/prepare_chongqing_raster.py \
  --district shapingba --bounds 106.437 29.575 106.458 29.590
python3 pipeline/build_chongqing_shapingba_landmarks.py
python3 pipeline/build_chongqing_shapingba_metadata.py
REGION=asia/china/chongqing/chongqing/shapingba
python3 pipeline/scout_building_references.py --region-dir "$REGION" \
  --osm-zip raw-sources/shapingba/osm/shapingba.zip
python3 pipeline/build_region.py --region-dir "$REGION" \
  --osm-zip raw-sources/shapingba/osm/shapingba.zip \
  --dem-json raw-sources/shapingba/raster/dem.json \
  --ground-json raw-sources/shapingba/raster/ground.json \
  --landcover-json raw-sources/shapingba/raster/landcover.json
npm run provenance:sync -- --region-dir "$REGION"
npm run export:engines -- --region-dir "$REGION"
npm run catalog:sync
npm run validate -- "$REGION"
```

[UE5 与 Unity 清单](engine-manifest.json) · [OGC 3D Tiles 1.1](tileset.json)
