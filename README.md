# Hangzhou 3D City Assets Submodule (`asia/china/zhejiang/hangzhou`)

本仓库为 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io) 的杭州市（330100）独立三维资产子仓，通过 [metro.json](metro.json) 统一加载地形、水系、交通和 51,337 个建筑轮廓。覆盖范围、精度和数据来源见 [杭州连续城区场景](metro/README.md)。

[打开杭州连片地图](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&lang=zh)

## 西站和欧美金融城

- [杭州西站站房](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&landmark=hangzhou-west-station) · [云门](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&landmark=hangzhou-west-cloud-gate) · [南侧双塔](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&landmark=yunmen-centre-tower-a)
- [欧美金融城](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&landmark=efc-british-centre-source-tower) · [万创国际](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=night&light=daily&landmark=efc-wecan-t1) · [澳洲中心北楼](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=night&light=daily&landmark=efc-australia-centre-t8) · [景兴路连廊](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=day&landmark=efc-live-galleries) · [英国中心夜景](https://theworldthedream.github.io/viewer.html?region=asia/china/zhejiang/hangzhou&lod=high&theme=night&light=daily&landmark=efc-uk-centre-t2)

云门中心 A、B 塔分别为 320 米和 300 米。四座塔楼基于带尺寸的总平面定位，位置存在米级偏差。欧美金融城包含英国中心双塔、美国中心两座楼、万创国际两栋公寓、澳洲中心南北两楼和商业连廊。澳洲中心南楼约 175.5 米，北楼约 150 米，均为估算值。详细资料见 [建筑档案](yuhang/building/README.md) 和 [高楼核验表](yuhang/building/tall-building-inventory.json)。

## 统一场景中的模型和照片核验统计

| 区块 | 有效建筑轮廓 | 独立登记模型 | 近期照片核验建筑 | 其他待核验模型 | 程序化增强模型 |
|---|---:|---:|---:|---:|---:|
| binjiang | 3,995 | 104 | 2 | 19 | 83 |
| shangcheng | 6,348 | 121 | 0 | 40 | 81 |
| xiaoshan | 3,912 | 1,242 | 14 | 19 | 1,207 |
| xihu | 6,729 | 89 | 0 | 37 | 52 |
| yuhang（制作中） | 7,895 | 37 | 15 | 0 | 18 |

余杭的 19 个近期实拍核验模型中，15 栋计入独立建筑，4 组配套结构单列。10% 的精修目标需要 790 栋，详见 [精修计划](yuhang-refinement-plan.json)。良渚莫角山台地并入地形。其余良渚候选模型保留在源仓供复核，未登记为已完成建筑。

萧山重点地标按真实位置、独立结构和近期照片复核；大莲花、小莲花迁入滨江真实区域；钱江三桥按2026年9月建设状态建模。各区水面按映射河岸、湖泊、局部水位和地形重新编译；实测数据和估算口径见 `manifest.json`。每区保留 `building/` SHA-256 档案、UE5/Unity 与 OGC 3D Tiles 清单。

## 萧山国际机场

航站楼、连廊、84 条登机桥及塔台以独立真实足迹复建，9 张近两年真实相机照片支撑结构考证。航空地表包含现役 06/24（3400×60 米）与 07/25（3600×45 米）、377 段滑行道及 9 处机坪，规划第三跑道单列。

- `xiaoshan/airfield/airfield.glb` 与 `airfield/network.json`：独立航空设施及现役/规划资料。
- `xiaoshan/roads/network.json`：611 条道路来源、1,281 个道路图边、6 条逐段验证的连接路线。

模型的机场标高、标线、灯位及部分建筑细部为有来源的可视化估算。

## 署名与许可

地理数据来自 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，遵循 ODbL 1.0。各模型的作者、来源及许可见对应建筑档案。项目及共享材质的许可说明见 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io/blob/main/LICENSE)。
