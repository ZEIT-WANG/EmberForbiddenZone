# 余烬禁区 6.1 · Ember Forbidden Zone 6.1

一款基于 Godot 4.8 的离线单人射击游戏（64 位 Windows）。七个独立区域、35 个连续关卡、188 件战斗资产、14 个首领，全部封装进单个可执行文件，下载解压即可游玩。

![第一人称战斗](docs/Survival61.jpg)

> 下载：[Releases 发布页](https://github.com/ZEIT-WANG/EmberForbiddenZone/releases)
> 发布包：`EmberForbiddenZone61-Windows.zip`（1.03 GiB）

---

## 下载与运行

1. 打开 [Releases](https://github.com/ZEIT-WANG/EmberForbiddenZone/releases)，下载 `EmberForbiddenZone61-Windows.zip`。
2. 解压到任意目录，双击 **`EmberForbiddenZone61.exe`** 启动。
3. 无需安装 Godot，也无需联网。存档目录为 `%APPDATA%\EmberForbiddenZone61`；空档位会先尝试导入同位置的 6.0 档案。

### 校验

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `EmberForbiddenZone61-Windows.zip` | 1,106,776,014 | `5fe1582f4303162a94c845117c18a65c9ddfe2a3a89a3b3a408b32f46f8b163e` |
| `EmberForbiddenZone61.exe`（解压后） | 1,106,676,712 | `7c95f2cd5692f8b45e97ba833876b1519cc97486017ebeecd6ce211cc663fbce` |

### 运行环境

- 64 位 Windows，显卡需支持 Vulkan（渲染后端 Forward+）。
- 本版只发布了 Windows x64 构建；仅在开发机上运行与自检通过，未做全新系统环境或低配硬件的验证，最低配置以你的实际运行为准。

---

## 操作

| 动作 | 默认操作 |
|---|---|
| 移动／观察 | WASD／鼠标 |
| 远程射击／瞄准 | 左键／按住右键 |
| 瞄准时切换倍率 | T 或鼠标滚轮 |
| 近战轻击／重击 | 左键／右键 |
| 璀璨武器检视 | I，先结束攻击、瞄准、换弹或奔跑 |
| 换弹 | R |
| 奔跑／跳跃 | Shift／空格 |
| 换武器／技能 | Q／X |
| 交互 | E |
| 第一与第三人称／第三人称换肩 | V／B |
| 蹲下／趴下 | C／Z，再按恢复站姿 |
| 按住查看全图 | M，可在设置中重新绑定 |
| 暂停 | Esc |

远程武器有各自的弹匣容量。空弹时按攻击会开始更换，弹量在实际装入节点更新，更换完毕后才能再次开火。补充弹匣无需另购储备弹，开火仍按武器消耗能量；换武器会中断当前换弹。近战在挥击释放段判定命中，按武器采用突刺或横斩轨迹。所有武器共享能量，能量不足时可换低耗武器或等待恢复。

---

## 区域与任务

每区为一片 256 × 256 米的连续地形，外围山体占用部分面积。七区各保留五个任务进度，复用各自的地表与建筑；任务之间会加载，单次探索中途无需穿门或读图。

右上角以场景俯视图为底图，北方朝上：薄荷色箭头是你的位置，红圈是活动感染源，金色圆环是任务目标。按住 **M** 查看全图，可通过支路寻找补给、治疗和交易点。底图记录进入区域时的地形与建筑，角色、近处敌人和任务符号实时更新，底图不会逐帧重绘破坏状态。

1. 先选一处红圈，接近后清完三波。可以绕过其他感染源。离开战斗中心超过 38 米会脱战，回来需要重新清剿。
2. 前往金环，清掉目标区三波。第 3 和第 5 个任务的最后一波会出现首领。
3. 撤离信标亮起后接近，按 E 再确认一次。附近有掉落物时，先移开视线或调整位置。

| 区域 | 地标与路线 |
|---|---|
| 地表残骸 | 沿公路直穿立交，或从两侧的废墟绕行 |
| 腐化下水道 | 沿露天总渠、旧管线和侧岸前进 |
| 机械坟场 | 从起重机与熔炉之间的交叉道切入 |
| 污染原点 | 环绕核心天井，穿过石像与根系 |
| 废弃矿井 | 通过岩脊间隙、矿轨与钻机接近目标 |
| 实验冷库 | 避开隔离翼正面，走外侧设备平台 |
| 馈赠之地 | 穿过林地、树根与高架树冠 |

---

## 画面

![第三人称视角](docs/field15.jpg)

![职业阵容](docs/catalog0.png)

---

## 素材与动作

- **武器**：9 把远程与 5 件近战武器使用导入模型替换，其余 102 件沿用 6.0 武器。
- **角色**：8 名角色使用两套军用人体网格，保留共享骨架与部分职业装备。
- **敌人**：14 个首领与 20 个普通／精英敌人加入扫描部件或实物装备，沿用原有主体、技能和绑定；另有 16 个敌人沿用 6.0 模型。
- **动作**：CMU 三段动捕提取关节旋转，分别混合进跳跃、攻击和感染者移动；移动步态与持枪、开火、换弹等动作取自公开动捕与动画库。

外部模型、材质与动捕的完整署名、来源链接和许可条款见：

- [`CREDITS61.md`](CREDITS61.md)（第三方素材署名：CC BY 4.0、CC0、CC BY 3.0 等）
- [`Godot-Licenses.txt`](Godot-Licenses.txt)（引擎及随附组件的许可文本）

---

## 发布包内容

`EmberForbiddenZone61-Windows.zip` 仅包含运行所需文件，不附带源码、中间模型或构建缓存：

| 文件 | 说明 |
|---|---|
| `EmberForbiddenZone61.exe` | 游戏主程序，已内嵌全部资源包 |
| `README.md` | 游戏内随附的操作与区域说明 |
| `CREDITS61.md` | 第三方素材署名与许可 |
| `Godot-Licenses.txt` | Godot 引擎及组件许可 |

## 验证记录

- 解压后的发布版 exe 以 `--headless --selfcheck` 运行通过，退出码 0，输出：
  `SELFCHECK PASS: 188 combat assets, rigged operators and named animations; 35 continuous landscape missions; 140 encounters and 420 waves; 14 boss identities, 35 exits and both cameras`
- `EmberForbiddenZone61-Windows.zip` 完整性校验通过（`zipfile.testzip()` 无损坏项），4 个成员与构建目录中的同名文件逐字节一致。

## 仓库说明

本仓库仅存放发布说明、署名文件与截图；可执行发布包通过 [Releases](https://github.com/ZEIT-WANG/EmberForbiddenZone/releases) 分发。游戏未附带额外开源许可证声明，第三方素材按其各自许可使用，详见 `CREDITS61.md` 与 `Godot-Licenses.txt`。

作者：ZEIT-WANG
