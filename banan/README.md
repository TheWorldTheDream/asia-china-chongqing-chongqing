# 重庆市巴南区 · 鱼洞华熙LIVE与长江滨岸

行政区划代码 500113。WGS84 范围 `[106.5011, 29.37835, 106.5054, 29.4005]`，沿鱼洞站、体育中心、山城街区至长江主航道的连续南北片段。建筑轮廓全部来自开放地图数据，覆盖范围外的城市与大桥主体不在模型内。

| 资产 | 规模 |
| --- | ---: |
| LoD1 建筑轮廓 | 438（8 OSM + 430 Overture） |
| LoD2 建筑 | 432 |
| LoD3 地标 | 5（替换 6 个 OSM 轮廓） |
| 地标占比 | 1.14% |
| 道路段 | 86（含一条桥路） |
| 河面与中心航道 | 各 1 条地理要素 |
| 地表高程 | 172–270.088 m |
| 全部 GLB 文件 | 8.88 MiB |

## 实景考证

- [华熙文体中心](building/huaxi-main-arena.json)依据七层大跨场馆工程报道、政府公开照片及景观设计方夜景鸟瞰，建模圆角暗色屋盖、玻璃内墙、分段铝板外皮、外部发光屏幕及架空商业平台。
- [巴南区体育场 HI-ZONE](building/banan-stadium.json)依据 UD 都市建筑发布的改造平面剖面、金伟琦实拍及本色营造鸟瞰，保留开放椭圆跑道、分区阶梯看台、足球场、东南侧架空银色幕皮、彩色店铺及环形灯带。
- [巴南区体育馆](building/banan-gymnasium.json)依据本色营造地面及高位照片建模旧馆的弧形折肋外立面、玻璃底层、入口挑檐、柱廊及彩色台阶。
- [轨道交通鱼洞站](building/yudong-station.json)依据重庆轨交18在 Wikimedia Commons 发布的南侧站房照片及建成鸟瞰，重现褐色竖板、开放廊柱、长条屋顶及高架单轨双岛式站台。
- [华熙LIVE展示中心圆亭](building/moonlight-pavilion.json)以圆形建筑 OSM 实际轮廓、场馆协会的两层圆柱展厅报道及建成鸟瞰为依据。现行 OSM 名称为月光电竞。
- [风貌核对记录](building/references/reviewed.json)包含实地照片来源、观测特征及相机高度证据。已有公开鸟瞰未记录实际航拍 AGL，不能确证低于 100 m。全部 GLB 几何为独立制作，未嵌入参考图像。街景采风记录保留四向观察点；圆亭、体育馆、体育场、站房的精确高度依照片比例估计。

## 开放数据与基准

- © OpenStreetMap contributors，ODbL 1.0。Geofabrik 重庆快照 2026-12-30T21:21:26Z，SHA-256 `8012be8e31196de1d11da5da7b683a288507549630c1144654b6ae8d5130cb30`。
- Overture Maps 2026-12-16.0，源为 East Asian Buildings（Qian Shi 等，Zenodo，CC BY 4.0）。430 个补充轮廓保留 GERS 标识，采用 18 m² 面积门槛与 OSM 重叠去重。完整出典及原始数据哈希见 [source-lineage.json](building/references/source-lineage.json)。
- Copernicus DEM GLO-30，EGM2008 正高。30 m DSM 经坡地相关滤波估计地表。体育场设计为平坦人工场地，其周围原生 DSM 混有看台高值，场内地面按九个中央采样点中位数 204.365 m 做局部 28 个网格点限制并向看台过渡。
- ESA WorldCover 2021 v200（CC BY 4.0）用于地表分类。长江演示水位根据本区 63 个原始 DSM 内部水面样本取 172 m，与实际矢量岸线和主航道对齐。水位不代表实时季节水情。
- 281 个背景建筑按实际 OSM 住宅、教育医疗、商业、公共体育用地面归类，[用途核对记录](building/references/landuse-context.json)及 [风貌覆盖表](building/references/style-overrides.json)保留对应出典。区域 LoD2 包括住宅 296、教育医疗 60、现代幕墙 39、商业 16、传统低层风貌 14、公共体育 7 六类视觉原型。未核实金融塔、科技总部或工业厂房出现在此片段。传统低层是类型先验，未认定真实文保身份。
- 建筑高度由 57 个 DSM 估算、380 个类型先验及 1 个有地上三层公开资料的商业楼高度估算组成。场景非测绘级模型。详细资料见 [manifest.json](manifest.json) 和 [building/index.json](building/index.json)。

## 交互核验

全域沙盘、实景低空巡飞、街头漫步、山地道路驾车和江面巡游已经在本地 Three.js 浏览器中运行。101 点采样核对低空巡飞全航程为约 74–90 m AGL；步行、驾车均使用短的实际 OSM 道路直线路段。四种共享夜间灯光模式通过实渲。测试环境观察到 60 FPS，5 个精模合计 71,236 三角面，GLB 检查无退化三角或非单位法向量，浏览器控制台无警告或错误。

## 复建

在仓库根目录运行。依赖 Python、NumPy、rasterio、osmium 4.4、Shapely 2.2 和 PyArrow 27。共享材质由仓库提供。原始 PBF 缓存路径为 `raw-sources/chongqing/osm/chongqing.osm.pbf`，按上述版本与哈希获取。

```bash
# 首次准备重庆 Overture 跨区共享缓存。
python3 pipeline/prepare_chongqing_overture.py --cache
python3 pipeline/prepare_chongqing_overture.py \
  --bounds 106.5011 29.37835 106.5054 29.4005 \
  --channel 长江 --out raw-sources/banan/osm/banan-merged.zip

python3 pipeline/prepare_chongqing_raster.py \
  --district banan --bounds 106.5011 29.37835 106.5054 29.4005

python3 pipeline/build_chongqing_banan_landmarks.py
python3 pipeline/build_chongqing_banan.py

r=asia/china/chongqing/chongqing/banan
python3 pipeline/scout_building_references.py --region-dir "$r" \
  --osm-zip raw-sources/banan/osm/banan-merged.zip
python3 pipeline/build_chongqing_banan_styles.py
python3 pipeline/build_region.py --region-dir "$r" \
  --osm-zip raw-sources/banan/osm/banan-merged.zip \
  --dem-json raw-sources/banan/raster/dem.json \
  --ground-json raw-sources/banan/raster/ground-venues.json \
  --landcover-json raw-sources/banan/raster/landcover.json

npm run provenance:sync -- --region-dir "$r"
npm run export:engines -- --region-dir "$r"
npm run validate -- "$r"
```

UE5、Unity 导入信息见 [engine-manifest.json](engine-manifest.json)，OGC 3D Tiles 1.1 入口见 [tileset.json](tileset.json)，全部建筑 SHA-256 见 [building/index.json](building/index.json)。
