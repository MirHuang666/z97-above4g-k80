# z97-above4g-k80

**让 Tesla K80 在一块老 Z97 主板上点亮的「方法记录」。**

本仓库**不包含、也不提供**任何东西的副本：

| 不提供 | 原因 |
|---|---|
| ❌ 主板 BIOS / 固件文件（`.bin` / `.rom` / `.f*`） | 厂商版权所有，改过的固件更不能二次分发 |
| ❌ K80 的 VBIOS | 同上（NVIDIA 版权） |
| ❌ 任何破解工具、补丁程序、二进制 | 只写思路和出处，不给文件 |
| ❌ 第三方源码 | 一个字节都不搬 |

这里有的只是：**原厂固件从哪来**、**要改哪个开关、为什么**、**相关工作在哪儿有原始出处**。
所有文件请自行从**厂商官方渠道**获取，所有修改请自行完成并自担风险。

配套仓库（补丁与脚本）：[k80-kepler-runtime](https://github.com/MirHuang666/k80-kepler-runtime)

---

## 1. 问题：为什么老主板点不亮 K80

K80 的显存**不是**常见的 256 MB BAR，而是**固定的 32 GB BAR** —— 它不是 Resizable BAR，大小写死在 VBIOS 里。

32 位地址空间（默认只到 4 GB）放不下这个 BAR。表现：

- 能上电、风扇转，但系统里**完全看不到设备**；
- 或者干脆**开不了机 / 卡自检 / 黑屏**。

**解法只有一个方向：让主板给 64 位 PCI 地址空间，即 Above 4G Decoding。**

---

## 2. 原厂固件的出处（自行获取）

| 内容 | 从哪来 |
|---|---|
| 主板 BIOS | **技嘉官网** → 支持 → 主板 → 搜索 `GA-Z97-HD3` → 驱动与 BIOS 页面，按**板卡版本（rev）**下载对应 BIOS |
| 核对版本 | 下载页会写适用 rev；主板 PCB 丝印上也有 rev 号。**刷错 rev 会变砖** |
| K80 VBIOS | **TechPowerUp VBIOS 数据库**（搜索 `Tesla K80`，核对 Device ID `10DE 102D` / `GK210`）——**仅用于备份和核对参数，不是用来刷的** |

> **本仓库不镜像这些文件。** 也别从网盘、论坛附件拿 BIOS：那是这类事故的主要来源。

---

## 3. 修改方法：分两种情况

### 情况 A —— 官方 BIOS 里就有 `Above 4G Decoding`（最常见，也是本机情况）

**这种情况下不需要改固件，只改设置。**

1. **先拔掉 K80**（关键，见 §4）。
2. 进 BIOS（Gigabyte Z97 一般是开机按 `Del`）。
3. 找 `Above 4G Decoding`，设为 **Enabled**。
   常见位置（**不同 BIOS 版本位置不一样，按实际找**）：
   - `Peripherals`
   - `BIOS Features`
   - `PCI Subsystem Settings`
4. 同时确认：
   - `CSM Support` → **Disabled**（纯 UEFI / 64 位 BAR 路径）
   - 首选显示设备 → **IGFX / 核显**（K80 没有显示输出）
5. 保存重启 → 关机 → 插回 K80 → 开机。

### 情况 B —— 官方 BIOS 里**没有**这个选项

这时才涉及"改主板固件"。**本仓库只说明这条路存在、原始出处在哪，不提供改好的固件。**

**原理（不改就不理解，理解了才知道风险）：**

- 主板的 UEFI 固件里，PCI 主机桥（Host Bridge / IIO）的初始化由一段 **PCIe 驱动模块**（DXE driver）配置。
- `Above 4G` 本质是让该模块在分配 BAR 时，允许使用 **4 GB 以上的 64 位地址**。
- 有的厂商在菜单里把这选项**隐藏了**，但代码路径还在 → 用 **UEFI 编辑器**把隐藏项**解出来**（改的是菜单和默认值，不是重写驱动）。
- 有的 BIOS 里这段逻辑真的被裁掉了 → 只能移植其它板子的模块，风险极高。

**原始出处（自己不存文件）：**

| 主题 | 出处 |
|---|---|
| 老主板缺 Above 4G 需要改 BIOS、以及被 K80 卡住的大量实例 | [Win-Raid 论坛](https://winraid.level1techs.com/t/request-above-4g-decoding-for-asrock-z97-extreme-9-and-asus-p8p67-evo/89575/128) |
| K80 是固定 32 GB BAR（不是 ReBAR）的说明 | 同上帖 |

**工具只给名字和用途，不给下载：**

| 工具 | 用途 | 从哪拿 |
|---|---|---|
| `UEFITool` | 打开/查看/提取 UEFI 固件里的模块 | 其作者官方发布页 |
| `AMIBCP` 等厂商配置工具 | 编辑菜单可见性 | 原厂/授权渠道 |
| 主板自带的 BIOS 刷写工具（如 Gigabyte `@BIOS` / Q-Flash） | 刷回原厂或已修改固件 | 技嘉官网 |

> ⚠️ **改固件的风险自担**：改错会变砖、会损坏 Inforom、可能需要编程器救砖。
> **务必先备份原厂固件，并准备好在另一台机器上恢复的手段。**

---

## 4. 顺序：先开 BIOS，再插卡（这条错了会白折腾一晚上）

> **必须先开 Above 4G，再把卡插上。**
> 反过来的话，有些板子直接卡自检、黑屏，连 BIOS 都进不去。

---

## 5. 供电：K80 用的是 EPS 定义，不是 PCIe 定义

**这是最容易烧坏卡的一步。**

K80 的 8-pin 辅助供电是 **PCIe 形状的插头、CPU/EPS 的针脚定义**。

| 需求 | 做法 |
|---|---|
| 一根线供一张卡 | 用 **EPS（CPU）一侧 → PCIe 外形一侧** 的转接线 |
| 直接插显卡的 PCIe 8-pin | ❌ **可能烧卡** |

功耗参考：每 die 出厂 **149 W**，上限 **175 W**，整卡约 300 W。

---

## 6. 驱动与验证

| 项 | 值 |
|---|---|
| 驱动 | **472.12**（470 系是最后一个支持 Kepler 的分支） |
| CUDA | **11.8**（CUDA 12 起删除 sm_35/sm_37） |
| 计算能力 | **3.7** |

```bat
nvidia-smi
```

成功时应看到：**两个** GPU 条目（`0` / `1`）各 12 GB、驱动 `472.12`、`Display Mode: Disabled`（未接显示器，正常）。

---

## 7. 常见坑（都是实际踩过的）

| 现象 | 原因 | 处理 |
|---|---|---|
| 插卡后黑屏、进不去 BIOS | Above 4G 没开就插了卡 | 拔卡 → 开 Above 4G → 再插 |
| 系统里看不到卡 | CSM 开着 / Above 4G 没生效 | 关 CSM，保存重启再看 |
| `nvidia-smi` 报 `temperature.gpu = 0`、`fan.speed = N/A` | K80 是被动散热，无板载风扇测速 | 温度走主板传感器；风扇接主板 4-pin PWM 驱动 |
| 显存够却报内存/提交量不足 | WDDM 下显存计入 Windows **commit** | 加物理内存 / 加大页面文件 / 显示交核显 |
| `nvidia-smi -pl` 设不住 | 档位范围 **100–175 W**，且**不持久** | 开机后重设（脚本见配套仓库） |

---

## 8. 出处汇总

| 主题 | 链接 |
|---|---|
| K80 需 Above 4G，且必须插卡前开 | [DeepMosaics #149](https://github.com/HypoX64/DeepMosaics/issues/149) |
| 老主板缺 Above 4G / K80 固定 32 GB BAR | [Win-Raid](https://winraid.level1techs.com/t/request-above-4g-decoding-for-asrock-z97-extreme-9-and-asus-p8p67-evo/89575/128) |
| K80 用 EPS 8-pin、TDP | [overclock.net](https://www.overclock.net/threads/help-overclocking-tesla-k80.1799894/) |
| K80 功耗墙 149 / 175 W | [TechPowerUp VBIOS](https://www.techpowerup.com/vgabios/277161/277161) |
| 驱动 470 + CUDA 11.4/11.8 是 K80 唯一组合 | [llama.cpp #12140](https://github.com/ggml-org/llama.cpp/issues/12140) |
| K80 散热改造 | [日文博客](https://blog.goo.ne.jp/amature_scientist/8) |

---

## 9. 合规声明

- 本仓库**只含文字**：方法、原理、出处链接、踩坑记录。
- **不含**任何 BIOS 固件、VBIOS、补丁文件、二进制或第三方源码。
- 文中提到的工具与固件，版权归各自权利人；请从**官方渠道**获取并遵守其许可。
- 修改固件属于用户自行承担风险的行为。

许可：文档内容 **MIT**。
