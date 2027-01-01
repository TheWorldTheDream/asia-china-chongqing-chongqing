# 重庆三维城市资产

TheWorld 城市子仓，挂载于主仓 `asia/china/chongqing/chongqing/`。首期覆盖渝中、两江新区、南岸、九龙坡、沙坪坝、大渡口、北碚、巴南的重点片区及两江山地连片城市地图。

- [在线三维地图](https://theworldthedream.github.io/viewer.html?region=asia/china/chongqing/chongqing&lod=high&theme=dusk&lang=zh)
- [城市清单](metro.json)：40 个连续瓦片，35,324 个有效建筑轮廓，28 座 LoD3 地标。
- [区块目录](index.json) · [照片考证](photo-audit.json) · [复建和验收](metro/README.md)
- [UE5 / Unity 清单](metro/engine-manifest.json) · [OGC 3D Tiles](metro/tileset.json)

构建管线、共享 PBR 材质和全局数据目录位于 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io)。各区源数据、模型许可与署名见区块的 `manifest.json`、`landmarks/registry.json` 和 `building/` 溯源档案。

## 近期照片验收状态

本次统一清查按实际拍摄日期距验收不超过两年的标准分级。历史照片来源和原有模型保留在建筑档案，近期日期证据待逐栋复审；当前通过近期照片验收的登记模型共 0 个。原模型几何与百米楼宇名录、历史照片记录见 `photo-audit.json`，登记数量与近期实景核验数量独立统计。
