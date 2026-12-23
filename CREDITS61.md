# 余烬禁区 6.1  /  第三方素材署名

以下三项采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。感谢原作者。原作者未参与本作，也不代表其认可本作。

- DanlyVostok (1799danly)，[Military tactical suit (LowPolyGameReady)](https://sketchfab.com/3d-models/military-tactical-suit-lowpolygameready-ef698ce36b1545a78ce592dd3db4c7ed)。使用合并网格与压缩纹理转换版，重映射蒙皮、转码贴图、调整装备与配色，派生感染体。
- BAMEN，[FREE Military Soldier RIGGED](https://sketchfab.com/3d-models/free-military-soldier-rigged-e9c56308a67d4a3db62e914fafa4d198)。使用骨架与绑定姿势，适配手臂逆运动学与手指。
- Ian Mason、Sebastian Starke、Taku Komura，[100STYLE Dataset](https://zenodo.org/records/8127870)。步态片段已切分、循环和重定向，6.0 调整高度并与持枪、蹲姿混合。

中间资源来源为 [cktang88/3d-fps](https://github.com/cktang88/3d-fps/tree/main/public/assets/models/characters) 的 soldier.glb 和 soldier_tac.glb。Quaternius 的 [Universal Animation Library 1 & 2](https://quaternius.com/) 为 CC0，使用其重定向版的持枪、开火、换弹、近战与匍匐动作。

## 环境及生物

新增模型和材质来自 [Poly Haven](https://polyhaven.com/license)，采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。street_rat 重新蒙皮，添加感染背刺、发光组织、尾部和四肢动画。

- [street_rat](https://polyhaven.com/a/street_rat)
- [street_lamp_01](https://polyhaven.com/a/street_lamp_01)
- [trashbag](https://polyhaven.com/a/trashbag)
- [overhead_crane](https://polyhaven.com/a/overhead_crane)
- [root_cluster_01](https://polyhaven.com/a/root_cluster_01)
- [dead_tree_trunk_02](https://polyhaven.com/a/dead_tree_trunk_02)
- [cement_bag](https://polyhaven.com/a/cement_bag)
- [pine_roots](https://polyhaven.com/a/pine_roots)
- [corrugated_iron_02](https://polyhaven.com/a/corrugated_iron_02)
- [damaged_plaster](https://polyhaven.com/a/damaged_plaster)
- [road_damaged](https://polyhaven.com/a/road_damaged)
- [dirty_tiles](https://polyhaven.com/a/dirty_tiles)
- [painted_brick](https://polyhaven.com/a/painted_brick)



- [barrel_03](https://polyhaven.com/a/barrel_03)
- [boulder_01](https://polyhaven.com/a/boulder_01)
- [concrete_road_barrier](https://polyhaven.com/a/concrete_road_barrier)
- [hanging_industrial_lamp](https://polyhaven.com/a/hanging_industrial_lamp)
- [industrial_caged_sconce](https://polyhaven.com/a/industrial_caged_sconce)
- [old_military_crate](https://polyhaven.com/a/old_military_crate)
- [rock_moss_set_01](https://polyhaven.com/a/rock_moss_set_01)

原始 glTF 与依赖存放于 model_sources 下的同名目录。tools/pack58.py 生成单文件 GLB，运行时按场景尺度摆放。军用箱使用闭合的一组。

## 表面材质

- [asphalt_02](https://polyhaven.com/a/asphalt_02)
- [brown_mud_leaves_01](https://polyhaven.com/a/brown_mud_leaves_01)
- [concrete_wall_007](https://polyhaven.com/a/concrete_wall_007)
- [fabric_pattern_05](https://polyhaven.com/a/fabric_pattern_05)
- [red_brick_03](https://polyhaven.com/a/red_brick_03)
- [rock_face_03](https://polyhaven.com/a/rock_face_03)
- [rusty_metal_02](https://polyhaven.com/a/rusty_metal_02)
- [worn_planks](https://polyhaven.com/a/worn_planks)

data/textures58 存放 1K 贴图。七套环境材质使用基色、OpenGL 法线和粗糙度。fabric_pattern_05 只使用粗糙度作为服装表面变化的采样源。


## 6.0 新增资源
- Poly Haven，CC0，https://polyhaven.com/license 。扫描与实物模型经 GLB 格式转换。原资源页
- https://polyhaven.com/a/rock_moss_set_02
- https://polyhaven.com/a/bark_debris_01
- https://polyhaven.com/a/industrial_pipe_lamp
- https://polyhaven.com/a/concrete_road_barrier_02
- https://polyhaven.com/a/tree_stump_02

- The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Carnegie Mellon University Graphics Lab Motion Capture Database, http://mocap.cs.cmu.edu/ . Subject 02, 02_05 and 02_07. BVH conversion by Bruce Hahn (Cgspeed), https://github.com/una-dinosauria/cmu-mocap/tree/master/data/002 . 采用上肢旋转变化用于近战动作混合。

## 6.1 资产与改动

以下武器从 [3d-fps](https://github.com/cktang88/3d-fps/blob/main/docs/FP_FRAMING.md) 所收录模型中提取静态枪体，移除原有手臂、动作和控制数据，解压几何，转码贴图并适配握持位置。使用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 或所列 CC0。

| 作品 | 作者 | 来源 | 授权 |
|---|---|---|---|
| FPS Arms remington (Remington 870 pump + grip template) | ccransh (870 by tris09) | https://sketchfab.com/3d-models/fps-arms-remington-shotgun-e68ef617fe8a48cca8610d016ffd5881 | CC-BY 4.0 |
| M4A1 | Firewarden | https://sketchfab.com/3d-models/m4a1-40d8ef818c7549a896371cbb1f64fec6 | CC-BY 4.0 |
| FN Scar-L Assault Rifle | Hitansh_3DArtist | https://sketchfab.com/3d-models/fn-scar-l-assault-rifle-ea1823de59684fd596d9f6726382f948 | CC-BY 4.0 |
| MP5 Submachine Gun | Rotuma | https://sketchfab.com/3d-models/mp5-submachine-gun-a73b61932a0e4eecb5db5c63c158aa24 | CC-BY 4.0 |
| Special Sniper Rifle VSS Vintorez | ArmsMuseum | https://sketchfab.com/3d-models/special-sniper-rifle-vss-vintorez-4d5d8c1b7b79429abfa4816f18330089 | CC0 |
| M24 Bounty Hunter Sniper Rifle | Naudaff3D | https://sketchfab.com/3d-models/m24-bounty-hunter-sniper-rifle-d40e74e2259549f5b025807163f1028c | CC-BY 4.0 |
| AWM | erhanmatur | https://sketchfab.com/3d-models/awm-bacc05ad5c074c9daa3aa7ca02766a6c | CC-BY 4.0 |
| Sig Sauer P226 | Alexcanot | https://sketchfab.com/3d-models/sig-sauer-p226-e3d4f1ab22f342f4a0891743353c114c | CC-BY 4.0 |
| M1911 pistol | egorbelous | https://sketchfab.com/3d-models/m1911-pistol-80a0b8a6c4314da4a7b3a7cfe6cec1d4 | CC-BY 4.0 |

- 车辆残骸 [Destroyed Ford Crown Vic / alexdelker](https://sketchfab.com/3d-models/destroyed-ford-crown-vic-1506140c97654d759cc4c60c20d1d2a8) 与 [Sikorsky UH-60 Black Hawk / helijah](https://sketchfab.com/3d-models/sikorsky-uh-60-black-hawk-ee81eb66006b4d8980d0cf9ff6304b69)，CC BY 4.0，经 3d-fps 的简化版本转码、调整尺寸。
- [Infinite, 3D Head Scan / Lee Perry-Smith](https://github.com/mrdoob/three.js/tree/dev/examples/models/gltf/LeePerrySmith)，源自 Infinite-Realities / www.triplegangers.com，采用 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。转码、调整脸型与肤色、重绑及感染化。本游戏角色为虚构形象。
- [FlightHelmet](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/FlightHelmet) (Gary Hsu)、[SciFiHelmet](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/SciFiHelmet) (Michael Pavlovic / Norbert Nopper)、[ScatteringSkull](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ScatteringSkull) (Vladimir Petkovic)，CC0。调整尺寸、几何、材质和骨骼绑定。
- [Poly Haven CC0](https://polyhaven.com/license) 实物资产，转码、局部简化、绑定或场景布置。
- https://polyhaven.com/a/old_gas_mask
- https://polyhaven.com/a/fish_knife
- https://polyhaven.com/a/wooden_axe
- https://polyhaven.com/a/hatchet
- https://polyhaven.com/a/ornate_war_hammer
- https://polyhaven.com/a/sledgehammer_01
- https://polyhaven.com/a/horse_head
- https://polyhaven.com/a/gothic_statue
- https://polyhaven.com/a/old_military_compressor
- https://polyhaven.com/a/modular_industrial_pipes_01
- https://polyhaven.com/a/root_cluster_02

- 上述 BAMEN 的 FREE Military Soldier RIGGED 本次同时使用身体网格，重新配置服装材质。
- CMU 02_04、20_08、76_01，跳跃、僵尸步态、攻击的关节旋转片段。授权与资助声明见上。BVH 来源 https://github.com/una-dinosauria/cmu-mocap/tree/master/data 。
- 构建期间使用 meshoptimizer 解码器，许可见源工程 model_sources/incoming61/meshopt.txt。Godot 许可见随附 Godot-Licenses.txt。
