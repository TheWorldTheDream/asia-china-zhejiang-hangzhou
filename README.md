# Hangzhou 3D City Assets Submodule (`asia/china/zhejiang/hangzhou`)

本仓库为 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io) 的杭州市（330100）独立三维资产子仓，覆盖萧山、滨江、上城与西湖已编译片区。

[打开杭州连片地图](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&lang=zh)

## 已发布区块与照片核验统计

| 区块 | 有效建筑轮廓 | 独立登记模型 | 近期照片核验建筑 | 其他待核验模型 | 程序化增强模型 |
|---|---:|---:|---:|---:|---:|
| binjiang | 3,995 | 104 | 2 | 19 | 83 |
| shangcheng | 6,348 | 121 | 0 | 40 | 81 |
| xiaoshan | 3,912 | 1,242 | 14 | 19 | 1,207 |
| xihu | 6,729 | 89 | 0 | 37 | 52 |

萧山重点地标按真实位置、独立结构和近期照片复核；大莲花、小莲花迁入滨江真实区域；钱江三桥按2026年9月建设状态建模。各区水面按映射河岸、湖泊、局部水位和地形重新编译；实测数据和估算口径见 `manifest.json`。每区保留 `building/` SHA-256 档案、UE5/Unity 与 OGC 3D Tiles 清单。

## 萧山国际机场

航站楼、连廊、84 条登机桥及塔台以独立真实足迹复建，9 张近两年真实相机照片支撑结构考证。航空地表包含现役 06/24（3400×60 米）与 07/25（3600×45 米）、377 段滑行道及 9 处机坪，规划第三跑道单列。

- `xiaoshan/airfield/airfield.glb` 与 `airfield/network.json`：独立航空设施及现役/规划资料。
- `xiaoshan/roads/network.json`：611 条道路来源、1,281 个道路图边、6 条逐段验证的连接路线。

模型的机场标高、标线、灯位及部分建筑细部为有来源的可视化估算。

## 开源许可

三维地理与建筑资产遵循 **ODbL 1.0 / CC BY 4.0** 开放可商用许可；引用的主仓 `/materials/` 22 套通用 PBR 材质遵循 **CC0 1.0**。
