# 词典笔 - 系统镜像资源

本仓库用于存放词典笔相关的系统固件资源，包括根文件系统（rootfs），启动镜像（boot）和OTA更新包。

## 资源下载

镜像及下载链接统一在 **Releases** 页面发布：

👉 [Releases 页面](https://github.com/lbdl0030/dictpen-rootfs/releases)

## 镜像发布规则

- 新发布的镜像按**产品型号或 SKU** 区分。Release 标题使用设备产品名。
- OTA 按产品分别发布。标签使用 `型号-OTA`（例如 `YDL011-OTA`）；同一型号有多个 SKU 时，用 `SKU-OTA` 区分其他版本。
- 只提供下载链接的 OTA，正文和 `-url.txt` 附件均包含同一条 `.img` 直链；镜像本体不作为附件上传。
- 已发布的旧镜像保留原标签；部分旧标签使用内部代号，查找时仍可参考下面的设备树模型映射表。

## 文件说明

| 文件类型 | 说明 | 注意事项 |
|---------|------|----------|
| rootfs | 根文件系统镜像 | **未改写读写权限** |
| boot | 启动分区镜像 | 包含内核及启动相关文件 |
| OTA | 词典笔 OS 更新包 | 包含全量包和增量包。请按产品型号或 SKU 查找，并核对 Release 中的适用设备、包类型和版本要求。 |

> ⚠️ **重要提醒**：下载或刷入前，以 Release 的适用设备说明为准。请核对产品型号、SKU（如有）和所需的 OS 版本；型号不明时先对照设备树模型映射表。

---

## 如何确认您的设备型号

在词典笔上执行以下命令（可通过 ADB Shell 或终端模拟器）：

```bash
cat /proc/device-tree/model
```

输出示例：

```text
Rockchip RK3566 Youdao CHERRY Board
```

将输出结果与下方的设备树模型映射表对照，确认对应的内部代号或兼容型号。然后在 Releases 中按产品型号或 SKU 查找镜像，并核对适用设备说明。

---

## 设备树模型 → 内部代号映射表

本表列出设备树模型（`dts_model`）、内部代号（`Hardware_type`）及兼容型号，供识别设备和查找旧版镜像时参考。新 Release 按产品型号或 SKU 标注。

> **如何获取设备树模型**：在词典笔终端执行 `cat /proc/device-tree/model`，将输出结果与下表对照。


## 设备树模型 → 内部代号映射表

> **注意**：同一设备树模型可能对应多个市售型号，请以 `cat /proc/device-tree/model` 的输出为准，并结合下表查找对应的内部代号和兼容型号。

### Rockchip RK3566 平台

| 设备树模型 | 内部代号 | 兼容型号（待确认） |
|-----------|----------|-------------------|
| `Rockchip RK3566 Youdao CHERRY Board` | `Cherry-3566` | X7、X3s、X6plus |
| `Rockchip RK3566 Youdao CHERRY LP4 Board` | `Cherry-3566` | 待确认 |
| `Rockchip RK3566 Youdao CHERRY LP4 HUSB311 Board` | `Cherry-3566` | 待确认 |
| `Rockchip RK3566 Youdao CHERRY LPDDR3 Husb311 Board` | `Cherry-3566` | X3s |
| `Rockchip RK3566 Youdao CHERRY Mobiiot V10` | `Cherry-3566-mobiiot` | 待确认 |
| `Rockchip rk3566 for Youdao Kiwi V0 version` | `Kiwi-3566` | 待确认 |
| `Rockchip RK3566 Youdao Almond Board` | `Almond` | 待确认 |
| `Rockchip RK3566 Youdao Almond V2 Board` | `Almond` | P5 |

### Rockchip RK3562 平台

| 设备树模型 | 内部代号 | 兼容型号（待确认） |
|-----------|----------|-------------------|
| `Rockchip RK3562 ORANGE LP4 V10 Board` | `RK3562_Orange` | 待确认（非 X7） |
| `Rockchip RK3562 MELON LP4 V10 Board` | `RK3562_Melon` | 待确认 |
| `Rockchip RK3562 OLIVE LP4 V10 Board` | `RK3562_Olive` | 待确认 |
| `Rockchip RK3562 Y02 LP4 V10 Board` | `RK3562_Y02` | X7P |
| `Rockchip RK3562 Y02-1 LP4 V10 Board` | `RK3562_Y02-1` | X7P长续航版 |
| `Rockchip RK3562 Y03 LP4 V10 Board` | `RK3562_Y03` | 答疑笔 space one |
| `Rockchip RK3562 Y07 LP4 V10 Board` | `RK3562_Y07` | 答疑笔 space X |
| `Rockchip RK3562 POPCORN LP4 V10 Board` | `RK3562_Popcorn` | 待确认 |

### Rockchip RK3326 平台

| 设备树模型 | 内部代号 | 兼容型号（待确认） |
|-----------|----------|-------------------|
| `Rockchip rk3326 evb lpddr3 v10 board for linux` | `Dictpen2.0` | 待确认 |
| `Rockchip rk3326 for Youdao v5 version` | `Dictpen2.0` | 待确认 |
| `Rockchip rk3326 for Youdao Cherry V0 version` | `Cherry` | 词典笔三代 |
| `Rockchip rk3326 for Youdao Cherry Husb311 version` | `Cherry` | 待确认 |
| `Rockchip rk3326 for Youdao Kiwi V0 version` | `Kiwi-3326` | G3 |
| `Rockchip rk3326 for mango version` | `Mango` | K3 |
| `Rockchip rk3326 for apollo version` | `Apollo` | 待确认 |
| `Rockchip rk3326 for apollo Husb311 version` | `Apollo` | 待确认 |
| `Rockchip rk3326 for apollo pro version` | `Apollo_Pro` | 听力宝apollo pro |
| `Rockchip rk3326 for apollo Husb311 pro version` | `Apollo_Pro` | 待确认 |
| `Rockchip rk3326 for hermes version` | `Hermes` | 听力宝E6 |
| `Rockchip rk3326 for hermes Husb311 version` | `Hermes` | 待确认 |
| `Rockchip rk3326 for exam version` | `Exam` | 待确认 |
| `Rockchip rk3326 for exam husb311 version` | `Exam` | 待确认 |
| `Rockchip RK3326S Y05 LP4 V10 Board` | `RK3326S_Y05` | 听力宝Y05 |

### Cvitek CV1826 平台

| 设备树模型 | 内部代号 | 兼容型号（待确认） |
|-----------|----------|-------------------|
| `Cvitek Cv1826 for Youdao Cherry V0 version` | `Cherry_Cvitek_1826` | 待确认 |
| `Cvitek Cv1826 for Youdao Cherry V1 5G version` | `Cherry_Cvitek_1826` | 待确认 |
| `Cvitek Cv1826 for Youdao Melon V0 version` | `CV1826_Melon` | X6 |
| `Cvitek Cv1826 for Youdao PineApple V0 version` | `PineApple` | S6P |
| `Cvitek Cv1826 for Youdao Plum V0 version` | `Plum` | S6 |
| `Cvitek Cv1826 for Youdao Y08 V0 version` | `Y08_CV1813` | S7 |

### Rockchip RV1106 平台

| 设备树模型 | 内部代号 | 兼容型号（待确认） |
|-----------|----------|-------------------|
| `Rockchip RV1106 for Hermes V10 Board` | `Hermes` | 听力宝E6 |
| `Rockchip RV1106 for Hermes V1 Board` | `Hermes` | 听力宝E6P |
| `Rockchip RV1106 for Peach V10 Board` | `Peach_RV1106` | 待确认 |
| `Rockchip RV1106 for Peach Demo V10 Board` | `Peach_Demo_RV1106` | 待确认 |
| `Rockchip RV1106 for Pear V10 Board` | `Pear_RV1106` | A6P |
| `Rockchip RV1106 for Y09 V10 Board` | `Y09_RV1106` | A7 |
| `Rockchip RV1106 for Y09P V10 Board` | `Y09P_RV1106` | A7P |
| `Rockchip RV1106 for Y11 Board` | `Y11_RV1106` | 待确认 |
| `Rockchip RV1106 for Y24 V0 Board` | `Y24_RV1106` | 待确认 |
| `Rockchip RV1106G Y06 Board` | `Y06_RV1106` | 待确认 |

### 特殊说明

- **相同代号，不同芯片**：部分代号（如 `Cherry`、`Kiwi`、`Apollo`、`Hermes`）会出现在多个芯片平台上，匹配时需同时检查芯片型号。
- **PCB 版本后缀**：`V0`、`V1`、`V4`、`V5` 等表示硬件 PCB 迭代版本，通常不影响主型号判断。
- **工程代号**：`Y02`、`Y03`、`Y05`、`Y06`、`Y07`、`Y08`、`Y09`、`Y11`、`Y24` 等为内部工程代号，对应市售型号未知。
- **未知型号**：`Almond`、`Mango`、`Melon`、`Olive`、`Orange`、`Popcorn`、`PineApple`、`Plum`、`Peach`、`Pear`、`Hermes` 等代号暂无对应的市售型号确认信息。

---

## 免责声明

- 请勿用于商业用途，下载后请于24小时内删除。
- Release 发布的镜像仅供参考，使用前请自行评估。因使用本仓库镜像导致的问题，本人概不负责。
- 本仓库提供的固件镜像仅供个人学习、技术研究及设备维修使用。
- 所有文件的版权归原始权利人 网易有道 所有。
- 如果你版权方认为该仓库侵犯了您的权益，请直接联系本人（或通过 GitHub 提交 DMCA 请求）。

## 问题反馈

如遇到镜像相关问题，请提交 Issue。若您有意愿提供您的设备型号设备树信息和内部代号，请提交Issue，这将帮助我们完善映射表信息

## 更新说明

目前部分镜像的格式信息尚未完善（如 OTA 包），我会持续对已发布的 Release 进行补充和修正，感谢理解。

1. 修改了release的标题命名，固件包统一为firmware
2. 更新部分OTA分类逻辑和设备树模型映射表
3. 更新github pages页面
4. 新发布的镜像改为按产品型号或 SKU 区分；保留设备树模型映射表。

