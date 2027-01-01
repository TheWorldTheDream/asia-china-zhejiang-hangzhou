# 杭州连续城区场景

杭州作为一个制作和浏览单元，通过 `../metro.json` 统一加载。`xiaoshan/`、`xihu/`、`binjiang/`、`shangcheng/` 仅保留已发布资产、实拍档案和旧链接的兼容存储；内部瓦片用于按视距加载，不是可选择的独立城市。余杭和其他新增覆盖直接进入杭州场景，没有另建未达到精修门槛的 `ready` 详细区。

## 实际覆盖与建筑数量

声明范围为 WGS84 `[119.67, 29.84, 120.70, 30.57]`，覆盖所提供余杭、萧山和西湖行政源的完整建筑中心点范围，以及其他七区源在矩形内的部分。这是杭州连续城区，**不是杭州市全部行政域**。

输入为十份 OSM 行政区相交完整要素提取，来自 Geofabrik 浙江快照 `2026-12-01T20:58:13Z`，ODbL 1.0，© OpenStreetMap contributors。原始 PBF SHA-256 为 `ece9a731cfba6ef68ee2f69d7487aad4b7689365f756f0eb085f4dae0916e289`。以类型和 OSM ID 合并跨区副本，保留完整轮廓、孔洞和同一来源的独立 polygon parts；复用已审查的 way/relation 别名，保留独立塔楼及不同垂直部分。

最终编译 **51,337 个有效建筑轮廓部分**，其中 28,895 个由已有精修范围和余杭工作层持有，其余 22,442 个由连续城区背景提供。源没有采用概览条数上限，也没有抽样削减楼栋。地下空间、未测量地铁出入口、18 平方米以下或退化轮廓、边界外中心点及确认重复项分别记录在 [source-audit.json](source-audit.json)。建筑部分数不等同于唯一 OSM 对象数，也不代表现实所有尚未录入 OSM 的建筑。

大莲花登记的 40 个源轮廓中，北侧 16 个部件的中心点越过了旧滨江范围上界。城市版按登记编号、来源区和主轮廓包含关系将它们一并交给滨江模型。完整远景仍计入这 16 个部件，近景的 `r2c4` 不再重复绘制它们。编号见 `metro.json` 的 `districtLayers.binjiang.crossBoundaryParts`。

## 地形、水系与地基

48 个内部瓦片共享同一 Terrarium z13 源格网及地表分类。源像素间距约 16.5 米，处理格网约 77.5×84.3 米，保留地形起伏及来源限制；格网间距不代表测量精度。当地源垂直基准未核实，没有声称已完成大地水准面转换或得到实测裸地。

水面仅位于 OSM 映射水岸和开放水道估计宽度内，保留岛屿和孔洞。全场景共享水力三角网：湖泊采用同一水位，钱塘江采用公开站点中潮位近似及河道梯度，其余水系采用地形支持、坡度受限的连通水位。`waterLevelM` 仅供反射参考，不能覆盖 GLB 中不同水体的真实显示高程；这些水位不是实时潮汐、航道水深或工程测量成果。

已有模型的 1,564 组地基约束采用其实际替换 OSM 轮廓及既有 `baseAltM`，在邻近 100 米内平滑衔接共享地形，同时参与普通建筑和道路高程采样。地形三角网插入轮廓约束，避免稀疏网格抹平雷峰塔等地标的局部山地。桥梁和明确的非建筑设施不用于抬升裸地。该处理保留已有模型的地面关系，**不把原有估计基础高程重新标为实测值**。

18 个登记项缺少可审查的地基轮廓，暂未用半径调整地面。具体位置见 [site-grades.json](site-grades.json) 的 `pending` 清单。

## 精修状态

全场景共登记 1,593 个模型，其中 37 个通过近期外景照片核验。扣除配套结构后，31 栋建筑在精修范围和工作层中占 0.1073%，在全部场景建筑轮廓中占 0.0604%。余杭工作层已核验 15 栋，目标为 790 栋。详见 [精修清单](../refinement-backlog.json) 和 [文一西路沿线优先级](../yuhang-refinement-plan.json)。

新增覆盖暂为有来源的背景体量。新详细区域至少 5%、萧山旗舰详细范围至少 30%、所有确认 ≥100 米的独立建筑及城市代表建筑/枢纽的近期实拍精修仍按原规则逐栋推进，**尚未完成这些精修门槛**。源照片像素未进入模型纹理或发布资产。

## 重建与验收

在仓库根目录、装有 NumPy、Pillow 和 Shapely ≥2.1 的 Python 环境运行以下命令。

```bash
python3 pipeline/prepare_hangzhou_metro_sources.py
npm run build:hangzhou:landmarks
python3 pipeline/build_hangzhou_metro_context.py --jobs 3 --compact-context-colors
npm run verify:hangzhou:landmarks
python3 pipeline/build_hangzhou_metro_context.py --verify
```

`--rebuild-surfaces` 仅重建共享地形/水面；`--rebuild-overlays` 重建兼容建筑覆盖层；`--refresh-metadata` 在独立照片考证完成后更新登记统计和哈希，不改变几何。实际发布还须执行项目四项同步和全仓验收。

[provenance.json](provenance.json) 记录输入/产物 SHA-256、地表来源、实际所有权及水位依据。8 个 float32 序列化后面积不足 0.01 平方米的水平薄片仅交换三角索引恢复与原竖直法线一致的绕向；位置、轮廓、楼栋数及其他面不变，具体坐标和面积见 [serialization-winding-audit.json](serialization-winding-audit.json)。

[geometry-audit.json](geometry-audit.json) 验证实际 GLB 的有限坐标、法线、绕向及非退化三角面，并在城市 ENU 中对**所有原始边界点双向比较**；地面、水底和岸壁的数值近重点不按数量误判为缺边。410 组同 LOD、跨 LOD 和水面接边均须保持原有 **1 毫米**几何误差上限，实测最大误差 **0.5024 毫米**。该数值描述内部数值接合，不表示真实地理位置或高程有亚毫米精度。
