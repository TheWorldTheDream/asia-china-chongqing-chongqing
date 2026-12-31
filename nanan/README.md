# 重庆市南岸区 · 南滨路与龙门浩

本区块采用真实连续 WGS84 范围 [106.584, 29.553, 106.599, 29.5658]，包含龙门浩—下浩里坡岸、长江南滨水面及东水门大桥南岸桥头。跨江设施的高模延伸至对岸以保持其完整空间关系，地标在南岸登记。

- LoD1 86 栋，LoD2 84 栋，两处原建筑轮廓被考证地标替换。145 条地面和高架道路以及真实长江水域和中心航道。
- 三座独立 LoD3 地标，东水门长江大桥主钢桁梁、觉林寺报恩塔及长江索道南站（含两条索道和静态轿厢）。全部含三维结构细节、夜间灯效与照片出处。
- 地形起伏来自 Copernicus GLO-30，采样网格最高约 456m（含边缘滤波区）。场景范围内保存约 168–411m 的起伏。两江 DSM 水面整平参考高程为 168m EGM2008，未引入季节水位观测。
- 桥面采用 234m EGM2008 近似值，依据南桥头 DSM 230.6–237.1m 及连接道路地面坡度估计；不是工程实测桥面。路网复用 `roadDecks` 中记录的标高，确保 GLB 桥体与道路一致。
- 背景建筑仅采用同一 OSM 快照内连续区域的所有合格建筑足迹。龙门浩、下浩里老街在 OSM 的足迹覆盖较稀疏，四类 LoD2 风格为该输入的实际统计。

## 复建与许可

OSM attribution、时间戳及许可详见 `manifest.json`。地理快照 2026-12-30T21:21:26Z 为 Geofabrik 重庆 PBF（ODbL 1.0），SHA-256 `8012be8e31196de1d11da5da7b683a288507549630c1144654b6ae8d5130cb30`。地形和地类分别来自 Copernicus GLO-30 与 ESA WorldCover 2021。照片用于观察形态、屋顶、坡岸关系及灯光，原照片及纹理未随资产分发。

从仓库根目录执行，Python 3.11 需 numpy、osmium、Shapely ≥ 2.1 和 rasterio：

```bash
p=asia/china/chongqing/chongqing/nanan
r=raw-sources/nanan
python3 pipeline/prepare_chongqing_osm.py --bounds 106.584 29.553 106.599 29.5658 --channel 长江 --out "$r/osm/nanan.zip"
python3 pipeline/prepare_chongqing_raster.py --district nanan --bounds 106.584 29.553 106.599 29.5658
python3 pipeline/build_chongqing_nanan.py
python3 pipeline/scout_building_references.py --region-dir "$p" --osm-zip "$r/osm/nanan.zip" --online
python3 pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/nanan.zip" --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

建议保存可重建的原始 PBF 缓存 `raw-sources/chongqing/osm/chongqing.osm.pbf`，历史快照可能轮换下线。单体历史资料、照片作者、查看方位、离地证据及建模简化均记录在 [building/index.json](building/index.json)。索道为静态演示，未包含实际实时车辆运动或测绘级缆索挠度。
