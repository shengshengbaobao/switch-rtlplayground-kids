<div align="center">

# 🌈 彩虹糖果屋 · 🌙 晚安星空屋

**RTLPlayground · 7018-2.5G 单机型定制固件**

基于 [VIKINGYFY/RTLPlayground](https://github.com/VIKINGYFY/RTLPlayground)（上游 2026-12-29 快照 54cdde37f）打造，为 *光年微 7018-2.5G*（`GUANGNIANWEI_7018_2_5G` / PCB `F7008_2_5GPOE_V1_2`，RTL8373N + RTL8224N，8×2.5G + 1×SFP+）内置两套幼儿园童趣手绘主题

[上游项目](https://github.com/VIKINGYFY/RTLPlayground) · [主题作品仓（实拍 / 设计说明 / 生成脚本）](https://github.com/shengshengbaobao/switch-rtlplayground-kids-theme) · [设备文档](https://github.com/RTLPlayground/firmware/blob/main/doc/devices/F7008-2.5GPOE-V1.2.md) · [硬件改动 PR #524](https://github.com/RTLPlayground/firmware/pull/524)

</div>

---

## ✨ 这个版本有什么

| | 特性 | 说明 |
|---|---|---|
| 🎨 | **双主题内置** | 亮色「🌈 彩虹糖果屋」/ 暗色「🌙 晚安星空屋」，可在「系统 → 显示 → 主题」切换或跟随系统深浅色（选择只保存在浏览器本地） |
| 🖍️ | **全手绘界面** | 13 个侧边栏手绘 SVG 图标（两套主题各一套）、卡片花边贴纸章、会笑的小网口（未连接是睡脸、已连接是笑脸）、糖果 / 星空两套配色；不引用外部字体与图片，断网也能正常显示 |
| 🧱 | **表格与控件修订** | 表格整行斑马纹 / 虚线、VLAN `- / U / T` 分色糖果胶囊、22px 手绘方糖复选框、风暴「数值 + 单位」连体胶囊、手绘下拉箭头、列宽收紧 |
| 🔌 | **光口实测** | SFP 端口 9 接华为 MA5671A 2.5G 猫棒正常识别，链路 2.5G 全双工；猫棒重启约 1 分钟内自动恢复 |
| 📦 | **单机型 + 预编译** | 只适配 `GUANGNIANWEI_7018_2_5G`；`firmware/` 自带可直接刷入的 `.bin` |
| ⚡ | **上游能力** | 跟随 VIKINGYFY 上游：端口状态 / VLAN / LACP / 组播 / ACL / STP / 风暴控制 / SNMP / DHCP Snooping 等全部功能，界面支持 简体中文 / English 切换 |

## 📸 界面

固件内置两套主题：**🌈 彩虹糖果屋**（亮色，`oat`）与 **🌙 晚安星空屋**（暗色，`night`），另有「跟随系统」。
切换入口在「系统 → 显示 → 主题」，选择存在浏览器 localStorage，换浏览器需重选。

### 🌈 彩虹糖果屋（亮色）

<img src="doc/screenshots/login.png" width="760" />

<img src="doc/screenshots/dashboard.png" width="860" />

<img src="doc/screenshots/ports.png" width="860" />

### 🌙 晚安星空屋（暗色）

<img src="doc/screenshots/login-night.png" width="760" />

<img src="doc/screenshots/dashboard-night.png" width="860" />

<img src="doc/screenshots/ports-night.png" width="860" />

更多实拍（两套主题 × 6 个页签）、配色与图标设计说明、主题生成脚本都在配套仓库 [switch-rtlplayground-kids-theme](https://github.com/shengshengbaobao/switch-rtlplayground-kids-theme)。本仓的 `html/index.html`、`html/login.html` 就是主题生成后的成品（内联样式 + SVG，编译时打进固件）；想改配色 / 图标，建议到主题仓改 `src/gen.js`、`src/icons.js` 后重新生成再覆盖过来。

---

## 📦 预编译固件（单机型）

本仓库只适配一台机器：**光年微 7018-2.5G**（`GUANGNIANWEI_7018_2_5G` / PCB `F7008_2_5GPOE_V1_2`，RTL8373N + RTL8224N，8×2.5G + 1×SFP+），其它机型请不要刷。

`firmware/rtlplayground-20270102-r1-eeb9f1b-GUANGNIANWEI_7018_2_5G.bin`（524288 字节）

- 对应源码：提交 `eeb9f1b`（v3.2，内置双主题「🌈 彩虹糖果屋 / 🌙 晚安星空屋」）
- 固件版本：`20270102-r1-eeb9f1b`
- sha256：`ab354b4fb05eb44efabb3e0e7fde3348eac67a608c3071bfd47651a047dc9868`（见 `firmware/sha256.txt`）
- 刷法：见下方「💾 刷机」；刷机前请先备份原厂固件与配置
- 实测：光口（端口 9）接华为 MA5671A 2.5G 猫棒正常识别，链路 2.5G 全双工；猫棒重启后约 1 分钟内自动恢复
- 若刷完首页端口 9 显示「未连接 / 关」且 `information.json` 里 `sfp_slot_0` 为空：先给设备（连带猫棒）断电 10 秒再上电。这是猫棒侧 I2C 卡死或接触问题，不是固件缺陷

---

## 🚀 编译

需要 **SDCC 4.6.0**，`make` 会自动下载源码并打补丁（首次约 25 MB，国内网络偏慢）。主题页面已在 `html/index.html`、`html/login.html` 里，直接编译即可。

```bash
git clone https://github.com/shengshengbaobao/switch-rtlplayground-kids.git
cd switch-rtlplayground-kids
make CI=1 MACHINE=GUANGNIANWEI_7018_2_5G -j4
```

产物在 `output/GUANGNIANWEI_7018_2_5G/rtlplayground-*.bin`。

> 依赖：`gcc` `make` `jq` `pkg-config` `zlib1g-dev`。Ubuntu 上 `sudo apt install -y build-essential jq pkg-config zlib1g-dev` 一次装齐。

## 💾 刷机

1. 浏览器打开交换机后台，登录（默认密码 `1234`）
2. 「系统 → 固件」选择 `rtlplayground-*.bin` 上传
3. 出现 `OK: checksum verified, rebooting` 后**等待约 1 分钟**（实测约 60–70 秒恢复访问），期间切勿断电

命令行方式：

```bash
curl -c ck -d 'pwd=1234' http://<交换机IP>/login
curl -b ck -F 'uploadedfile=@rtlplayground-*.bin' http://<交换机IP>/upload
```

> ⚠️ **刷机过程中绝对不要断电。** RTL8373 的启动 ROM 只从 SPI Flash 取镜像，变砖只能拆机用编程器（CH341A + SOIC-8 夹子）救。
>
> ✅ 网页刷机**不会**冲掉配置和主题：固件写在 `0x80000` 起的暂存区，配置在 `0x70000`。

## 🎨 自定义 CSS 主题包（可选）

除内置双主题外，固件保留了 CSS 主题包上传口：后台的 🎨 按钮，或命令行的 `POST /theme?crc=…`。它只往页面追加一段 CSS（可选换肤），不改固件。

- 文件 ≤ **4608 字节**（`THEME_SAFE_LEN`），超过会被固件直接拒绝
- 必须是 `multipart/form-data` 表单上传；直接 POST 裸文件会 400
- 样式**追加**在内置样式之后，覆盖内置规则需要 `!important`
- 不要引用外部图片 / 字体，设备访问不到外网
- 存在 SPI Flash `0x100000` 起、48 KB 空间里，**和固件、配置互不影响**，刷机不会冲掉
- 完整双主题（约 110 KB）远超上传上限，随固件编译内置，源码见主题仓 `theme/kids.css`

最小骨架见 [`doc/themes/example.css`](doc/themes/example.css)（带分区注释）。

命令行上传：

```bash
curl -c ck -d 'pwd=1234' http://<交换机IP>/login
curl -b ck -F 'file=@my.css' 'http://<交换机IP>/theme?crc=<CRC16-ARC>'
```

CRC 为文件内容的 CRC-16/ARC（多项式 `0xA001`，初值 `0`）。用网页按钮上传时会自动算，无需手动处理。

## 🧩 常用命令

| 操作 | 命令 |
|---|---|
| 查看端口状态 | `GET /ports.json`、`GET /traffic.json` |
| 查看 VLAN | `GET /vlanlist.json` |
| 查看配置 | `GET /config` |
| 写入配置 | `POST /config`（multipart，需重启生效） |
| 固定 SFP 速率 | 配置里加一行 `sfp 9 2g5`，重启后保持 2.5G |
| 重启 | `GET /reset` |

> 本机默认网段是 `192.168.10.x`，若交换机被 DHCP 接管，去主路由的租约表里按 MAC `06:05:18:83:82:38` 找它的新地址。

## 🙏 致谢

- [RTLPlayground](https://github.com/RTLPlayground/firmware) — 上游项目与维护者
- [VIKINGYFY](https://github.com/VIKINGYFY/RTLPlayground) — 功能与性能改进分支
- 所有为 RTL8372/8373 平台贡献代码的人

## 📄 许可

遵循上游项目许可。

## 🔗 上游必读

RTLPlayground 是面向部分瑞昱 RTL8372、RTL8373 系列交换机的开源固件，提供中文网页管理界面，支持端口状态、VLAN、链路聚合、组播、ACL 和 SFP 信息等功能。具体支持情况请查看[设备列表](doc/supported_devices.md)及对应的设备说明。
## 刷机注意事项
- **核对 PCB 板号和硬件版本。** 相同外壳型号可能使用不同 PCB，请按实际板号选择固件。
- [编译目标表](doc/machine_targets.md)列出了型号与 PCB 的对应关系。公版或品牌未确认的型号归入 `OEM`。部分板号已去掉厂商前缀，旧版固件升级时可能提示板号不匹配，请先核实实物版本和接线差异。
- **推荐使用编程器直接刷写。** 先完整备份原厂 SPI Flash，再将对应 PCB 的固件镜像从 Flash 起始地址刷入。注意保留固件写入范围以外的 MAC 地址、校准数据等原有内容。
- 刷机过程中保持供电稳定。刷写错误或断电可能导致设备无法启动，恢复时可能需要编程器。
- 所有机型默认根据芯片 UUID 和批次号生成以 `06:` 开头的管理 MAC，启动配置中的 `mac` 命令可指定其他地址。原先使用出厂 MAC 的设备升级后，DHCP 分配的地址可能变化。
- 默认配置通过 DHCP 获取管理地址，等待分配期间可在同网段访问 `192.168.10.10`。默认密码为 `1234`，刷机后请及时修改。
- 网页管理使用 HTTP，建议仅在可信网络中访问，避免直接暴露到公网。
## SPI Flash 容量
- 固件镜像为 512 KiB。部分 4 Mbit（512 KiB）Flash 设备可以运行固件，但容量不足以使用固件网页升级。
- 网页升级需要至少 8 Mbit（1 MiB）Flash。更换芯片时推荐 16 Mbit（2 MiB）或更大容量，并核对设备资料、芯片电压、封装和读写模式。原厂芯片容量更大时，应结合设备的数据布局选择容量并保留原有数据。
项目资料中有以下 SPI Flash 型号的使用或兼容记录。
| 容量 | 型号 |
| --- | --- |
| 16 Mbit（2 MiB） | Winbond W25Q16JV、复旦微 FM25Q16A |
| 32 Mbit（4 MiB） | Winbond W25Q32JV、兆易创新 GD25Q32E |
不同设备使用的 SPI Flash 封装大小可能不同，常见的 SOP-8 有窄体和宽体等规格。选购时请核对原机芯片的封装尺寸、引脚、完整料号、供电电压和设备支持的读取模式。具体机型的芯片记录可查看[硬件改装说明](doc/mods.md)。

## 编译工具链

项目使用带[补丁](sdcc/)的 SDCC 4.6.0。前 3 个补丁修正编译器和汇编器的代码生成问题。后两个补丁修复并行构建时的依赖顺序，确保归档 `mcs51.lib` 前已创建输出目录、编译 `asxxxx.lo` 前已生成 `bfd.h`。
