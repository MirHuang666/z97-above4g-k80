# z97-above4g-k80

**让 Tesla K80 在一块老 Z97 主板上点亮、认全 24 GB、能长期跑起来的方法记录。**

本仓库**只写方法和出处**，不放任何第三方补丁或二进制。
补丁和脚本在配套仓库：[k80-kepler-runtime](https://github.com/576984518/k80-kepler-runtime)

实测平台：

| 部件 | 型号 |
|---|---|
| 主板 | **Gigabyte GA-Z97-HD3**（BIOS 版本见下） |
| CPU | Intel Core i5-4590（HD 4600 核显） |
| 内存 | 1× 8 GB DDR3-1600（`ChannelA-DIMM0`） |
| 显卡 | **Tesla K80**（2× GK210 / 24 GB）+ 核显负责显示 |
| 电源 | 1250 W 巨龙（矿机电源） |
| 系统 | Windows（WDDM 模式，非 TCC） |

---

## 1. 为什么老主板会点不亮 K80

K80 的显存**不是**常见的 256 MB BAR，而是**固定 32 GB 的 BAR**（它不是 Resizable BAR，大小写死在 VBIOS 里）。
如果 BIOS 只给 32 位地址空间（默认 4 GB 以下），就放不下这个 BAR —— 表现是**能上电、风扇转、但系统里什么都看不到**，甚至开不了机。

**解法：开 Above 4G Decoding（64 位 PCI 地址空间）。**

---

## 2. 步骤（顺序很重要）

### 2.1 先开 BIOS，再插卡

> **必须先开 Above 4G，再把卡插上。**
> 反了的话，有些板子会直接卡在自检、黑屏，连 BIOS 都进不去。

1. 关机拔电，**先不插 K80**。
2. 开机进 BIOS（Z97-HD3 是 `Del`）。
3. 找 `Peripherals` → `Above 4G Decoding`（有的 BIOS 版本在 `BIOS Features` 或 `PCI Subsystem Settings` 下），设为 **Enabled**。
4. 顺手确认：
   - `CSM Support` → **Disabled**（纯 UEFI，K80 要 64 位 BAR）
   - `Init Display First` / 主显示 → **IGFX / 核显**
5. 保存重启，确认能进系统。
6. 关机拔电，插 K80，接好辅助供电，开机。

### 2.2 供电：K80 用的是 EPS 口，不是 PCIe 口

**这是最容易烧坏卡的一步。**

K80 的 8-pin 辅助供电是 **PCIe 形状的插头，但针脚定义是 CPU/EPS 的**。
把显卡的 PCIe 8-pin 硬插进去（或反过来）**会烧**。

| 需求 | 做法 |
|---|---|
| 一根线供一张卡 | **CPU/EPS 8-pin** 转接线，接电源的 EPS 输出 |
| 转接线形状 | 一端 EPS（进电源），一端 PCIe 外形（进卡） |

功耗：每 die 出厂 **149 W**，上限 **175 W**；整卡约 300 W。
一张卡走**一路** PCIe/EPS 供电在 149 W 下足够。

### 2.3 驱动

| 项 | 值 |
|---|---|
| 驱动 | **472.12**（470 系是最后一个支持 Kepler 的分支） |
| CUDA | **11.8**（CUDA 12 起删除了 sm_35/sm_37） |
| 计算能力 | **3.7** |

装完在设备管理器里应该能看到**两个** K80 设备（一张卡两颗 die）。

### 2.4 显示走核显

K80 **没有显示输出接口**，必须靠核显/另一张卡出画面。

这样也顺带解决了另一个问题：K80 的显存在 **WDDM** 模式下会被算进 Windows 的**系统提交量（commit）**，
8 GB 物理内存 + 24 GB 显存很容易把提交量顶爆，出现 `RAM graph capacity exceeded` 这类报错。
把显示交给核显、K80 只做计算，能少一层麻烦（见配套仓库 `docs/measurements.md`）。

---

## 3. 验证是否成功

```bat
nvidia-smi
```

应当看到：

- **两个** GPU 条目（`0` 和 `1`），各 12 GB；
- `Display Mode`：`Disabled`（没有接显示设备，正常）；
- 驱动版本 `472.12`。

如果只看得到一个、或者 `nvidia-smi` 报错，回到 §2.1 检查 Above 4G 和 CSM。

---

## 4. 踩过的坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 插卡后黑屏、进不去 BIOS | Above 4G 没开就插了卡 | 拔卡→开 Above 4G→再插 |
| 系统里看不到卡 | CSM 开着 / Above 4G 没生效 | CSM 关掉，保存后重启再看 |
| `nvidia-smi` 报 `temperature.gpu = 0`、`fan.speed = N/A` | K80 是被动散热卡，没有板载风扇测速 | 温度用 FanControl 等工具从主板传感器读；风扇接主板 4-pin PWM 驱动 |
| 显存够但报内存/提交量不足 | WDDM 把显存算进 commit | 加物理内存 / 加大页面文件 / 显示走核显 |
| 功耗贴 149 W 不上去 | `nvidia-smi -pl` 档位范围是 **100–175 W**，且**不持久** | 开机后重设（脚本见配套仓库 `scripts/sp-power.cmd`） |

---

## 5. 出处

| 主题 | 链接 |
|---|---|
| K80 需要 Above 4G、且必须在插卡前开 | [DeepMosaics #149](https://github.com/HypoX64/DeepMosaics/issues/149) |
| K80 是固定 32 GB BAR（非 ReBAR） | [Win-Raid 论坛](https://winraid.level1techs.com/t/request-above-4g-decoding-for-asrock-z97-extreme-9-and-asus-p8p67-evo/89575/128) |
| K80 用 EPS 8-pin、TDP 改法 | [overclock.net](https://www.overclock.net/threads/help-overclocking-tesla-k80.1799894/) |
| K80 功耗墙 149 W / 上限 175 W | [TechPowerUp VBIOS](https://www.techpowerup.com/vgabios/277161/277161) |
| K80 散热风罩 / 风扇转接 | [Thingiverse](https://www.thingiverse.com/thing:6430291) |
| 驱动 470 + CUDA 11.4/11.8 是 K80 唯一组合 | [llama.cpp #12140](https://github.com/ggml-org/llama.cpp/issues/12140) |
| 散热改造实测 | [日文博客](https://blog.goo.ne.jp/amature_scientist/8) |

---

## 6. 许可

文档：**MIT**。本仓库不包含任何第三方源码或二进制。
