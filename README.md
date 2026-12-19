# RedmiBook Pro 14 2022（OpenCore EFI）

这是一套面向 **RedmiBook Pro 14 2022（Ryzen 5 6600H / Radeon 660M）** 的 OpenCore EFI。2026.12.1终于更新了2.0版本。这次更新几乎解决了所有问题，驱动了所有能驱动的设备。

![1](Images/1.png)

---

## 1. 硬件与目标系统

| 项目      | 规格                                          |
| --------- | --------------------------------------------- |
| 笔记本    | RedmiBook Pro 14 2022                         |
| CPU       | AMD Ryzen 5 6600H                             |
| GPU       | AMD Radeon 660M                               |
| VBIOS ROM | `113-REMBRANDT-X35`，PCI 子系统 `1d72:2107`   |
| 屏幕      | 2560×1600（HiDPI 渲染为 1280×800）            |
| Wi‑Fi     | MediaTek MT7921（`14c3:7961`）                |
| 蓝牙      | MediaTek MT7961，USB `13d3:3564`（AzureWave） |
| 声卡      | Conexant CX8070                               |
| SMBIOS    | `MacPro7,1`                                   |
| 系统      | macOS 26.7 (25G229)，内核 25.6.0              |

---

## 2. 设备工作状态

### ✅ 已驱动

| 设备 / 功能                        | 驱动 kext                                                    |
| ---------------------------------- | ------------------------------------------------------------ |
| CPU 调频与电源管理                 | 无需额外 kext；`SSDT-PLUG-ALT.aml` 注入 `plugin-type=1`      |
| GPU / Metal 加速 / 视频解码 / 调频 | `Rembrandt660M.kext`（主驱动程序）                           |
| 亮度滑块 / 亮度键                  | `RmbPanel660M.kext`（亮度滑块修复）、`BrightnessKeys.kext`（亮度键修复） |
| Wi‑Fi                              | `AirportMtkWlan.kext` |
| 蓝牙                               | `AirportMtkBtFw.kext` + `AirportMtkBtPatcher.kext` |
| 声卡输出 / 扬声器                  | `SimpleHDA.kext` 、`AppleALC.kext`                           |
| 启动音（boot chime）               | `AudioDxe.efi` + `Resources/Audio/OCEFIAudio_VoiceOver_Boot.mp3` |
| 键盘                               | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext`        |
| 触控板（含多指手势）               | `VoodooI2C.kext`、`VoodooGPIO.kext`、`VoodooI2CServices.kext`、`VoodooI2CHID.kext`、`VoodooInput.kext` |
| 电池状态                           | `VirtualSMC.kext` + `SMCBatteryManager.kext`                 |
| NVMe / SSD                         | `NVMeFix.kext`                                               |
| AirDrop / 自动解锁 / 接力（AWDL） | `AirportMtkWlan.kext`（2.0 说过这个不可能支持，然后被打脸了） |

### ⚠️ 不工作 / 已知限制

| 项目                      | 说明                                                         |
| ------------------------- | ------------------------------------------------------------ |
| 原生睡眠（S3 / 深度睡眠） | 原驱动对 Lenovo 82TL 的适配太深，作者无力修改，本人也用不上，故不驱动。 |
| CPU 温度 / 频率传感器读数 | 其实是可以驱动的，奈何 kext 十分实验性，会导致严重的随机 kernel panic，遂不装驱动。参见 https://dortania.github.io/OpenCore-Post-Install/universal/pm.html#amd-cpu-power-management |
| 麦克风                    | 不工作，没驱动。参见 https://dortania.github.io/OpenCore-Post-Install/universal/audio.html#no-mic-on-amd |

---

## 3. 已知问题

- Wi-Fi 仅支持 WPA，不支持 WPA2 及更高版本。你需要调整你的路由器让它支持 WPA。macOS 可能会报告不安全，这是正常的。
- Edge 随机崩溃，几秒没反应然后恢复正常。
- 开启 Boot-chime 时有概率在启动过程中随机出现杂音，但它们对于 macOS 是无害的。不喜可以关闭 Boot-chime，或是直接移除 AudioDxe.efi 以根治；
- 启动过程会出现花屏，但它们是无害的；
- 如果你开了台前调度，你可能会感觉有点卡，这是正常的，由于这台设备性能也就这样；
- 采用 iMac20,1 作为 SMBIOS 时，USB 接口无效。这对我们的 EFI 并无影响，放在这里只是为了提醒可能需要用到不同 SMBIOS 的人；
- Release 版 EFI（即正式 EFI）无法进入恢复系统，无论内置还是外置。如有需要，需使用 Debug 版 EFI。详见 5.2。

## 4. Boot‑args

当前 `NVRAM → Add → boot-args`：

```
-lilubetaall -rmbumd -rmbnogolden slide=157
```

| 参数           | 含义                                                         |
| -------------- | ------------------------------------------------------------ |
| `-lilubetaall` | 允许 Lilu 在不受支持 / beta 版 macOS 上加载全部插件，核显驱动要用，kext作者说的，笔者也不知道为什么 |
| `-rmbumd`      | 启用 Rembrandt660M 的 UMD `pipeBankXor=0` 补丁，修复访达 / 系统设置 / 桌面文件夹图标 swizzle 错乱 |
| `-rmbnogolden` | 禁用 GC golden 寄存器覆写（保留 SDMA `GB_ADDR_CONFIG` 同步），注意这个 bootarg 是我魔改的核显 kext 中特有的，关于这个后面也有故事 |
| `slide=157`    | 固定 KASLR slide。去掉则由 OpenCore 随机生成，但是只有一部分 slide 可用，如果随机到不可用的 slide 值会卡`[EB|LOG:EXITBS:START]`。157是已知可用的值 |

---

## 5. 安装方法

和其它预制 EFI 的安装无异。只是这个 EFI 安装比较复杂。由于显卡驱动严格要求 macOS 26.7（25G229）版本的 macOS，所以如果你没有 Mac，需要先安装临时系统，再制作正式系统的安装盘从而安装正式系统。

### 5.1 BIOS 设置

开机时 Fn + F2 进 BIOS，关闭安全启动，将 UMA 显存大小拉到最大 2GB（我是 16GB RAM 机型的）。如果你的 UMA 显存大小不是 2GB，后续可能需要自己魔改显卡驱动。

### 5.2 安装临时 macOS

首先介绍一下项目目录的 Debug 版 EFI，即 EFI_DEBUG 文件夹。这个 EFI 默认开启全调试选项，关闭显卡驱动，方便大家测试。因为正式 EFI 经测试无法在 Recovery 环境下运行，所以以下涉及 Recovery 的操作均需使用 Debug 版 EFI。存在已知问题：1. 由于是 Debug 版，反应偏慢一点；2. 触控板的支持可能不好，或许会连带键盘失灵，务必慎用。

> [!NOTE]
>
> 如果你已经有一台 Apple Silicon Mac（或是 SMBIOS 支持 macOS Tahoe 的白苹果或黑苹果），那么你可以跳过这一步，直接来到 5.3。

首先依照 Dortania 的教程下载 macOS Recovery 系统（建议安装 macOS Tahoe）。然后用 Debug 版 EFI 启动（注意要生成 SMBIOS），走完安装流程即可。由于我们此处没有用到显卡驱动，所以步骤与 Dortania 无异。

### 5.3 制作 macOS Tahoe 26.7 启动盘

本教程译自 https://github.com/rthh21/660m-Metal/README.md，有改动。这一步请使用你的临时 macOS，或是前文提到过的 Mac。

> [!WARNING]
>
> 常见的黑苹果方法是下载 macOS Recovery（macrecovery.py），而 Recovery 总是安装最新版本。不要在最终安装中使用它。你需要完整的 26.7 安装包。

打开"终端"，确认苹果仍提供该 Build：

```sh
softwareupdate --list-full-installers | grep 25G229
```

它必须打印出 `* Title: macOS Tahoe, Version: 26.7, Size: 17951133KiB, Build: 25G229, ...`。如果没有任何输出，说明苹果已撤回该版本，该 kext 需要针对更新的构建版本进行更新：请提交一个 issue。

下载它（约 18 GB）。下载完成后会在"应用程序"中显示为 Install macOS Tahoe：

```sh
softwareupdate --fetch-full-installer --full-installer-version 26.7
```

插上 32 GB 的 U 盘。打开"磁盘工具"，选择"显示"→"显示所有设备"。选中 U 盘本身（最上面那一行，而不是其下的卷），点击"抹掉"。名称填 MyVolume，格式选 FAT，方案选 GUID 分区图。

将安装包写入 U 盘。它会要求输入密码，然后要求输入 Y，大约需要 20 分钟：

```sh
sudo "/Applications/Install macOS Tahoe.app/Contents/Resources/createinstallmedia" --volume /Volumes/MyVolume
```

### 5.4 安装 macOS Tahoe 26.7

本教程译自 https://github.com/rthh21/660m-Metal/README.md，有改动。

首先让 macOS 在没有 GPU 驱动的情况下跑起来。画面能显示，但一切都很慢、动画卡顿——这是正常的。

用 Debug 版 EFI 启动，选择 Install macOS Tahoe。在磁盘工具中把目标磁盘或分区抹掉为 APFS，然后安装。抹掉整块磁盘会删掉上面的 Windows：如果想保留 Windows，先阅读 Dortania 的 [Multiboot guide](https://dortania.github.io/OpenCore-Multiboot/)。笔记本会重启几次。每次都在启动菜单里选 U 盘，并在 OpenCore 中选 macOS Installer 条目，直到该条目变成你磁盘的名字。

完成设置助手后，关闭更新：系统设置 → 通用 → 软件更新，点击"自动更新"旁边的 ⓘ，把所有选项都关掉。永远不要点"立即更新"。

在终端检查构建版本，必须打印出 `25G229`：

```sh
sw_vers -buildVersion
```

让笔记本不插 U 盘也能启动：把 EFI 文件夹复制到内置磁盘的 EFI 分区，方法见 [Moving OpenCore from USB to macOS drive](https://dortania.github.io/OpenCore-Post-Install/universal/oc2hdd.html)。

现在你有了一个能运行但很慢的 macOS。保持这份 EFI 原样不要动：如果下一步出问题，它是你的退路。

### 5.5 部署 Release 版 EFI

用 Release 版 EFI（即正式 EFI）启动（将之前生成过的 SMBIOS 移至 Release 版），大功告成。如果遇到问题，请开启调试选项调试，或给本仓库提交 Issue。如果是显卡驱动问题，请根据下面的指示自己构建 Rembrandt660M.kext。

如果你确定显卡驱动的基本功能均可用，请先安装 Wi-Fi / 蓝牙驱动。如果你的 EFI 是直接从我的仓库 Copy 过来的，你应该可以看见 AirportMtkWlan Installer，点击运行，然后 Deploy All 3 to EFI（可能需要你将 EFI 本地安装），然后重启享用 Wi-Fi 和蓝牙。如果你无法连接你的 Wi-Fi，你可以检查一下你的路由器是否支持 WPA，由于本网卡只支持 WPA。

![3.png](Images/3.png)

接下来根据显卡驱动作者的指示，进行如下操作：

首先 Clone https://github.com/copws/660m-Metal，随后的操作在该目录下进行。

运行`zsh install.command` ，选择选项 3。它会开启视频加速，关闭睡眠，关闭自动更新。使用本 EFI 时务必注意不要更新系统，更新系统显卡驱动即失效。

## 6. 构建自己的 Rembrandt660M.kext

这一节特别说明一下本 EFI 使用的显卡驱动。原仓库 https://github.com/rthh21/660m-Metal 虽然成功驱动了 Radeon 660M，但似乎有点草台班子，一大堆仅仅适用于 Lenovo 82TL（原作者的测试机）的配置被端上了台面。https://github.com/copws/660m-Metal 是我改了部分代码（其实是我的 Agent）之后的显卡驱动源代码仓库，有兴趣可以前往观看，里面详细标注了改了哪些代码，驱动了哪些功能。下文无特殊说明，就使用我 fork 的仓库。

如果你发现预制的显卡驱动在你的机器上无法使用，或是你的 UMA 显存大小不是 2GB，请根据以下教程构建自己的 kext。本教程译自 https://github.com/rthh21/660m-Metal/README.md，有改动。

### 6.1 在 Linux 中读取 GPU 数据

该 kext 需要你 GPU 的 VBIOS 副本和四个数值。在驱动工作之前 macOS 无法显示这些信息，但 Linux 可以，而且无需安装任何东西。

从 ubuntu.com/download/desktop 下载 Ubuntu Desktop。

用 balenaEtcher 把它写到 8 GB 的 U 盘上。这会抹掉该 U 盘。

重启笔记本并打开启动菜单。选择 Try Ubuntu，不要选 Install。这样 Ubuntu 从 U 盘运行，不会改动你磁盘上的任何东西。从右上角连接 Wi-Fi。

插上第二个 U 盘。用 Ctrl+Alt+T 打开终端，逐条运行以下命令：

```sh
cd ~
{ lspci -nnv -d 1002:1681 | head -3; sudo dmesg | grep -E "ATOM BIOS|amdgpu.*(VRAM:|RAM width)"; } | tee gpu-info.txt
sudo cat /sys/firmware/acpi/tables/VFCT > VFCT.bin
ls -l VFCT.bin
```

在联想 82TL 上会打印如下内容（已精简，去掉了时间戳）：

> 译者注：联想 82TL 是显卡驱动作者的机型，这里我们学原作者的方法即可。

```plaintext
04:00.0 VGA compatible controller [0300]: ... [1002:1681] (rev 03) ...
Subsystem: Lenovo ... [17aa:3b1e]
amdgpu 0000:04:00.0: [drm] ATOM BIOS: 113-REMBRANDT-X37
amdgpu 0000:04:00.0: VRAM: 2048M 0x000000F400000000 - 0x000000F47FFFFFFF (2048M used)
amdgpu 0000:04:00.0: [drm] RAM width 128bits LPDDR5
-rw-rw-r-- 1 ubuntu ubuntu 44676 ... VFCT.bin
```

`lspci` 可能把 GPU 称作 "Radeon 680M"。那只是产品系列名；真正重要的是 `1002:1681`。

记下四个数值：子系统（上面是 `17aa:3b1e`）、修订版本（`03`）、显存 MB 数（`2048`）和内存位宽（`128`）。

- 出现 `VFCT.bin: No such file or directory`：说明你的固件没有以这种方式提供 VBIOS，kext 无法工作。停下来，去提交一个 issue。
- 没有 `amdgpu` 相关行：说明 Linux 没启动它的 GPU 驱动。试试最新的 Ubuntu。

仍在终端中，下载该项目并用你的显存和内存位宽运行它的 VBIOS 工具：

```sh
wget https://github.com/copws/660m-Metal/archive/refs/heads/main.zip
python3 -m zipfile -e main.zip .
python3 660m-Metal-main/tools/port_vbios.py VFCT.bin --vram-mb <VRAM> --bus-width <RAM width> | tee -a gpu-info.txt
```

输出末尾会有五行以 `constexpr` 开头的内容。下一步会用到它们。

打开"文件"应用，进入 Home，把 `gpu-info.txt` 和 `VFCT.bin` 拖到第二个 U 盘上。弹出 U 盘并关闭 Ubuntu。

> [!IMPORTANT]
>
> `VFCT.bin` 是你笔记本厂商的 VBIOS。请自己保管，不要上传到任何地方，哪怕是在 issue 里也不要。

### 6.2 编译 kext

以下所有操作都在笔记本的 macOS 终端中完成。

安装 Xcode 命令行工具。运行下面这条命令，并在弹出的窗口中点击"安装"：

```
xcode-select --install
```

安装 Kernel Debug Kit。前往 developer.apple.com/download/all 并用你的 Apple ID 登录。搜索 Kernel Debug Kit 26.7 build 25G229，下载 .dmg，打开它并运行里面的 .pkg。检查是否已安装：

```sh
ls /Library/Developer/KDKs/
```

它必须列出 `KDK_26.7_25G229.kdk`。

下载源码及其依赖。GPU 固件来自 Linux 官方固件仓库，版本要与该 kext 校验时使用的版本一致（标签 `20261019`）。`make firmware` 会拒绝其他任何版本：

```sh
mkdir -p ~/rmb && cd ~/rmb
git clone https://github.com/copws/660m-Metal.git
cd 660m-Metal
git clone https://github.com/acidanthera/MacKernelSDK.git deps/MacKernelSDK
mkdir -p deps/yellow_carp_fw
for f in me pfp ce mec mec2 rlc sdma toc dmcub vcn; do
curl -fL -o deps/yellow_carp_fw/yellow_carp_$f.bin \
"https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/amdgpu/yellow_carp_$f.bin?h=20261019"
done
ls -l deps/yellow_carp_fw
```

最后一条命令必须列出十个 `yellow_carp_*.bin` 文件，且没有一个大小为 0 字节。

填入你的 VBIOS 数值。插上存有 `gpu-info.txt` 的 U 盘，打开文件编辑：

```sh
open -e src/Rembrandt660M/vbios_augment.hpp
```

文件顶部附近有五行以 `constexpr` 开头的内容（从 `kRawLen` 到 `kVramMb`）。用你 `gpu-info.txt` 里的那五行替换它们，保存（Cmd+S）并关闭文本编辑。

填入你的 PCI ID。在第一行中，把三个值换成前面得到的你自己的值：小写、不带 `0x`，例如子系统 `1043:1e12`、修订版本 `c1`，就写成 `SV=1043 SD=1e12 REV=c1`。然后运行所有行：

```sh
SV=<subsystem vendor> SD=<subsystem id> REV=<revision>
sed -i '' -e "s/0x17aa/0x$SV/g" -e "s/0x3b1e/0x$SD/g" \
-e "s/\"revision-id\") == 3/\"revision-id\") == 0x$REV/" \
-e "s/\"revision-id\") != 3/\"revision-id\") != 0x$REV/" src/Rembrandt660M/mmio.cpp
grep -n -E "subsystem-(vendor-)?id|revision-id" src/Rembrandt660M/mmio.cpp
```

`grep` 会显示决定 kext 是否操作该 GPU 的两处检查。现在两处都必须包含你的三个数值。

编译：

```sh
cd src/Rembrandt660M
export PATH="/Library/Developer/CommandLineTools/usr/bin:$PATH"
make firmware
make
make check
```

`make check` 必须以 `RESULT: PASS` 结束。你的 kext 位于 `~/rmb/660m-Metal/src/Rembrandt660M/Rembrandt660M.kext`。如果某条命令报错停止，请提交一个 issue 并粘贴完整输出。

### 6.3 开启硬件加速

**简单方法：`install.command`**。它会替你完成这整一步，做法与下面各步完全相同：

下载这个仓库：点绿色的 Code 按钮 → Download ZIP，然后在"下载"文件夹中双击 zip。

准备测试 U 盘：在磁盘工具中把一个 U 盘抹掉为 MS-DOS（FAT），方案选 GUID 分区图，并保持插着。

打开终端并运行：

```
cd ~/Downloads/660m-Metal-main
zsh install.command
```

如果你用的是第 7 步自己编译的 kext，在第二行加上 `--kext <你的 Rembrandt660M.kext 路径>`。

选择 1（测试 U 盘）。它会检查 macOS 构建版本、找到 GPU 及其 PCI 路径、把你的 EFI 备份到 Documents/660m-EFI-backups（并用 SHA-256 校验）、把 EFI 复制到 U 盘，然后紧接在 Lilu 之后加入 kext，并加上 DeviceProperties 以及 `-lilubetaall -rmbumd -rmbnogolden`。它绝不会改动 PlatformInfo、SIP 或 NVRAM。

重启并选择 U 盘（见下面第 7 项）。如果成功，再运行一次并选择 2（内置 EFI），然后选择 3（第 10 步的设置）。

如果它打印出 STOP，会说明原因，并且从那一步之后什么都没改动。要手动操作，或者想看清它到底改了什么，请改用下面的步骤。

先在一个测试 U 盘上做改动。如果出问题，把 U 盘拔掉，笔记本就会照旧启动。

制作测试 U 盘。在磁盘工具中把一个 U 盘抹掉为 MS-DOS（FAT），方案选 GUID 分区图。然后挂载你在第 6.5 步装入 OpenCore 的 EFI 分区。`diskutil list` 会把它显示为内置磁盘下类型为 EFI 的那一行，例如 `disk0s1`：

```
diskutil list
sudo diskutil mount <identifier, e.g. disk0s1>
```

把里面的整个 EFI 文件夹复制到 U 盘。

加入 kext。把 `Rembrandt660M.kext`（第 7 步你自己编译的，或 `dist/Rembrandt660M.kext`）复制到 U 盘上的 `EFI/OC/Kexts`。

注册它。在 ProperTree 中打开 U 盘的 `EFI/OC/config.plist`，对 U 盘的 OC 文件夹执行 File → OC Snapshot。在 Kernel → Add 中，确认新条目紧接在 Lilu 之后，且 Enabled 为 True。

找到 GPU 的路径。下载 gfxutil 并解压。在终端里把 gfxutil 文件拖到窗口，在后面输入 ` | grep -i 1002:1681` 然后回车。如果 macOS 阻止它运行，到系统设置 → 隐私与安全性中允许，再运行一次。复制以 `PciRoot` 开头的那部分。在 82TL 上是 `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x0)`。

向 macOS 描述这块 GPU。在 ProperTree 中，在 DeviceProperties → Add 下，添加一个类型为 Dictionary 的子项，其键就是上面那个路径。给它添加以下子项：

| 键                                              | 类型    | 值               |
| ----------------------------------------------- | ------- | ---------------- |
| device-id                                       | Data    | FF730000         |
| compatible                                      | String  | pci1002,73ff     |
| model                                           | String  | AMD Radeon 660M  |
| LoadAccelerator, LoadController, LoadHWServices | Boolean | True             |
| CFG_USE_AGDC                                    | Data    | 0000000000000000 |
| CFG_NO_BOOT_PWDN                                | Data    | 0100000000000000 |
| AAPL,iokit-ignore-ndrv                          | Data    | 01000000         |

不要添加 `ATY,bin_image`：在 25G229 上它根本传不到驱动，这正是 kext 自己构建该图像的原因。`AAPL00,override-no-connect`是可选的。不要从别人的 EFI 里复制 `AAPL00,override-no-connect`；那是他们屏幕的 EDID。

打开 UMD 修复。在 NVRAM → Add → `7C436110-AB2A-4BBB-A880-FE41995C9F82` → boot-args 中，在现有内容后面加上 `-lilubetaall -rmbumd -rmbnogolden`。保留 `-v keepsyms=1`。没有 `-rmbumd`，Safari 里的文字和图标会错乱；没有 `-rmbnogolden`，这台笔记本会卡在 GPU 重启循环里，所以在这个分支上它是必须的。

保存文件。重启，在启动菜单中选择测试 U 盘，然后在 OpenCore 中选择 macOS。

如果启动时卡住，长按电源键 10 秒，拔掉 U 盘再开机：笔记本会像之前一样从内置磁盘启动。然后阅读“如果出问题了”一节。

### 6.4 检查结果

打开终端并运行：

```
system_profiler SPDisplaysDataType | grep -E "Chipset|VRAM|Metal"
grep -a "\[vbios\]" /private/var/log/rmb-msgbuf.log | tail -3
```

在 BIOS 中设置了 4 GB 显存的 82TL 上，会打印：

```
Chipset Model: AMD Radeon 660M
VRAM (Total): 4 GB
Metal Support: Metal 3
```

以及一行 `[vbios] ATY,bin_image set from ACPI VFCT (0xb600 bytes, fnv ...)`。现在动画应该流畅了。

如果成功，就把它固化下来。用 `install.command` 的话，再运行一次并选择 2。手动操作的话：挂载内置 EFI 分区（第 8.1 步），把它当前的 EFI 文件夹复制到安全的地方，比如你的"文稿"文件夹。然后用测试 U 盘上的 EFI 文件夹替换它。保留那根测试 U 盘：万一内置 EFI 出问题，它能启动同一个系统。

### 6.5 如果出问题了

kext 把日志写到 `/private/var/log/rmb-msgbuf.log`（无需 sudo 即可读取）。

| 你看到的现象                                                 | 原因                                                         | 处理方式                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 黑屏，或卡在出现 Apple Logo 之后                             | 显示修复不适用于你的笔记本，或 kext 有问题                   | 拔掉测试 U 盘，从内置磁盘启动，回到原本可用的系统。把 `-rem660off` 加到 U 盘的 boot-args：如果这样能启动，说明是 kext 导致的。然后逐个尝试各个功能性的 boot-args（见显卡驱动仓库的 Boot-args 一节） |
| 日志中出现 `VFCT ... rejected (raw image is not the verified Lenovo VBIOS)` | kext 不认识这个 VBIOS：可能是别的笔记本或 BIOS 上用的现成 kext，也可能是第 7.4 步填错了数值 | 重新构建显卡驱动                                             |
| 日志里没有 `[vbios]` 行，macOS 仍然很慢                      | kext 没有加载，或 PCI ID 检查没匹配上                        | `kmutil showloaded \| grep -i rembrandt` 必须列出它。检查 Kernel → Add 中的顺序（要紧接在 Lilu 之后），然后检查 6.3 |
| 文字和图标错乱                                               | 缺少 `-rmbumd`                                               | 把它加到 boot-args                                           |
| 黑屏或 GPU 重启循环                                          | 缺少 `-rmbnogolden`                                          | 把它加到 boot-args                                           |
| 屏幕停留在 60 Hz                                             | EDID 问题                                                    | `grep -a edidfix /private/var/log/rmb-msgbuf.log`            |
| 笔记本死机，你不得不强制关机                                 | 原因未知                                                     | 重新开机并提交一个 issue，说明你当时在做什么。kext 会在下次启动时把死机前约 2 分钟的内容保存到 `/private/var/log/rmb-msgbuf.prev.log`；请附上它 |

要寻求帮助，就在终端运行诊断脚本（在下载的文件夹中，如第 8 步那样）：

```
zsh doctor.command
```

它会检查安装情况（macOS 构建版本、kext 是否加载、VBIOS 是否被接受、DeviceProperties、boot-args、GPU 重启、上次关机、睡眠、更新），打印出有问题的地方，并把 `660m-doctor-<日期>.zip` 保存到桌面。它不会改动任何东西，也不需要密码。Wi-Fi 名称、MAC 和 IP 地址、你的用户名和计算机名都会被遮盖；序列号、VBIOS 和 PlatformInfo 则完全不包含在内。提交一个 issue，附上该 zip、你自己编译 kext 时的 `gpu-info.txt`，以及你做过的操作。**永远不要附上 `VFCT.bin`。**

## 7. EFI 构建小故事

这里是作者构建 EFI 时遇到的一些问题以及解决方案，希望可以给遇到相似问题的人启发。作者大量使用 WorkBuddy 辅助，不然以作者的 Hackintosh 水平是难以实现如下更改的。

### 7.0 神秘的 TSC 问题

（模仿 Agent 排版）

**现象：** 进入恢复系统之后 30s 左右死机。
**根因：**macOS 26.4 神秘的 TSC 问题。
**解决：**打了[同机型不同 CPU 的 EFI](https://github.com/wzh4869/RedmiBook-Pro14-2022-Ryzen-Hackintosh) 的 AMD Vanilla 补丁，问题解决。在此特别感谢。

### 7.1 GPU 黑屏，只有鼠标指针

忙活了两周，然后被 AI 1h 秒了

**现象：** 启动几秒后 `Rendering not finished` → GPU 重启 → WindowServer 被看门狗杀死 → 黑屏仅剩鼠标指针。
**根因：** `applyGcGolden()` 把联想 82TL 的寄存器值（`GL2C_ADDR_MATCH_MASK fffffff3`、`UTCL1_CTRL 100000`）写进本机 X35 ROM，固件随后写回 Navi23 的值（`ffffffcf` / `b00000`），guard 又改回去，来回拉扯卡死 GFX 引擎。
**解决：** 在 `golden.cpp` 增加 `-rmbnogolden` 开关，跳过 GC golden 写入与 guard，保留 SDMA 同步。修复后 GPU 重启、硬件错误、KIQ 超时均为 0。

### 7.2 Wi‑Fi 与蓝牙反复崩溃

蓝牙这块人类略胜一筹，AI 一直让我放弃蓝牙，然后人类给 AI 找项目。

**现象：** 蓝牙面板显示虚构控制器（`Chipset: BCM_4350C2` / `Vendor ID 0x004C`），`bluetoothd` 每 30 秒崩溃重启；USB ID spoof 的 v1/v2/v3 全部失败，且都崩在同一偏移 `bluetoothd+0x7bd5f9`。
**根因：** 病根在 USB 设备归属层，不在用户态白名单。USB 复合设备被 `AppleUSBHostCompositeDevice`（得分 60000）抢走，`bluetoothd` 独占打开失败后回落到假控制器，看门狗收集日志失败 → `abort()`。
**解决（历史方案，已被取代）：** 放弃 USB ID spoof，改用 `mnnobre/SimpleMtkBtFw` + `BlueToolFixup`，并写入 NVRAM 变量 `bluetoothExternalDongleFailed=00` 与 `bluetoothInternalControllerInfo`（14 字节零）。识别到真实 MAC 与 `THIRD_PARTY_DONGLE`，固件正常上传，零崩溃。

**2026.12.6 更新：** 改用最新版 `AirportMtkWlan Installer` 安装 2.4.2 全套驱动后，`SimpleMtkBtFw`、`SimpleMtkBtPatcher`、`BlueToolFixup` 三个补丁**不再需要**——新版 `AirportMtkBtFw.kext` + `AirportMtkBtPatcher.kext` 直接可用，且 `AirportMtkWlan.kext` 2.4.2 原生支持 **AWDL**（隔空投送 / 自动解锁）。实测 `awdl0` 接口 `UP,RUNNING`，系统报告 `AirDrop: Supported`、`Auto Unlock: Supported`。因此从仓库 Release EFI 中清空了这四款 kext，由 Installer 在用户机器上按需安装；两个 EFI_DEBUG 则内置新版 2.4.2 驱动以便离线排障。详见 7.9。

### 7.3 亮度滑块消失

**根因：** Apple 背光驱动按「面板 ID」查表，本机从未安装 codeless kext `RmbPanel660M`，查不到表项。
**解决：** 从驱动二进制的格式串 `F%uT%04x`（UID 十进制 + DisplayProductID 十六进制）推导出本机唯一正确的 key `F19T0a92`（第一次误写成 `F13T0a92` 导致滑块不出现）。注入后滑块正常。

### 7.4 图标 swizzle 错乱（访达 / 设置 / 桌面）

**现象：** 粘贴任何文件夹都显示为花屏方块；蓝色选中后约 3 秒正确又错乱。
**根因：** `umdRoute()` 把 `_cs_validate_page` 的 `0x134` 字节与 25G229 逐字比对，但 Lilu 已把入口前 6 字节替换为 `ff 25 disp32` 跳转桩，校验在 `+0x0` 失败 → `pipeBankXor patch off`，补丁从未安装。
**解决：** 修改 `umdpatch.cpp`，接受「6 字节 `ff 25` 桩 + 剩余 `0x12e` 字节匹配」这一形态，由 `routeMultipleLong()` 把旧链读进 `orgCsValidatePage` 实现链式 hook。日志确认 `HwlComputePipeBankXor patched -> pipeBankXor 0` 命中 2 次，`cs_invalid_page=0`，图标恢复正常。
**教训：** 不要在 `cs_validate_page` 这个并发热路径上加全局重入计数器——曾因多线程误判重入而跳过原函数调用，导致全系统代码页被判无效、进程被 SIGKILL 循环。

### 7.5 触控板完全不工作 + 触摸时键盘串字符

也是，1.0 版本忙活好久，被 AI 5min 秒了

**根因：** DSDT 中 `TPD0`(ELAN2310) / `TPD1`(GXT7863) 的 `_STA` 要求 `TPOS >= 0x60`，而 macOS 不回答 Windows OSI，`TPOS=0` → 设备被 ACPI 隐藏，`VoodooI2CHID` 无设备可匹配；同时 PS2 栈与 I2C 触控板冲突导致键盘串字符。
**解决：** 对 DSDT 做两条 19 字节等长补丁，把 `TPOS >= 0x60` 改为 `TPOS >= 0x00`（对无符号字节恒真），保留 `THPD` 型号判断。触控板由 I2C HID 驱动，键盘恢复正常。

### 7.6 概率性卡 `[EB|LOG:EXITBS:START]`

同上，这个 Bug 在调试阶段真的很折磨，我还是在最后阶段修的

**认知：** 这行其实是 OC 日志正常结尾（`ExitBootServices` 后日志停止写入），真正的卡点是概率性启动失败。
**根因：** `ProvideCustomSlide=True` 时 boot.efi 每次随机注入 `slide=N`（80–255），某些值在本平台会挂死。
**解决：** 在 boot-args 写死已验证的稳定值 `slide=157`。多次重启确认不再卡。

### 7.7 其他整理

- `alcid=15` → `DeviceProperties` 永久注入 `layout-id`
- OpenCore 1.0.8 **DEBUG → RELEASE**（只换 `BOOTx64.efi`、`OpenCore.efi`、`OpenRuntime.efi`）
- 启用启动 GUI：GoldenGate 主题 + 当前壁纸自制 `Background.icns`（`ic07`/`ic13` 均为 2560×1600）
- 关闭全部调试日志参数与 `Misc/Debug` 开关，实现静默启动
- 设置 `Misc/Security/AllowSetDefault=True`，可在 OpenCanopy 菜单中把 macOS Tahoe 设为默认启动项
- 移除从未加载的 `SMCAMDProcessor.kext`
- 删除假 HDEF 路径 `PciRoot(0x0)/Pci(0x1b,0x0)`（`layout-id=1`，Intel 旧路径，本机无此设备）。保留真路径 `PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)` 的 `layout-id=15`

### 7.8 启动音无声

**现象：** 配好 `UEFI/Audio` 后启动音仍不响。DEBUG 日志给出关键行 `is 32 2 2`（即 44.1kHz）——本机 CX8070 codec 只支持 48kHz，OC 音频栈报 `Unsupported`。

**解决：** 用 `lameenc` 把 `Resources/Audio/OCEFIAudio_VoiceOver_Boot.mp3` 重采样为 **48kHz / 96kbps**（原 44.1kHz 版备份为 `OCEFIAudio_VoiceOver_Boot.mp3.orig-44k-20261130-2220`）；日志变为 `is 64 2 2 … Success`，启动音正常。相关配置：`AudioSupport=True`、`AudioDevice=PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)`、`AudioCodec=0`、`PlayChime=Enabled`、`AudioOutMask=-1`、`SetupDelay=500`，`AudioDxe.efi` 已启用，`StartupMute=00`。

### 7.9 无线驱动升级到 AirportMtkWlan 2.4.2 全套（AWDL 可用）

**背景：** 旧方案是 `AirportMtkWlan.kext` 2.3.2 + `SimpleMtkBtFw` + `SimpleMtkBtPatcher` + `BlueToolFixup` 四件套，且需要 USB ID spoof、NVRAM 变量等一系列补丁才能稳定。

**新方案：** 用最新版 `AirportMtkWlan Installer`（Full Suite）安装 2.4.2 驱动，只需三款 kext：

| kext | 版本 | Bundle ID | 作用 |
| ---- | ---- | --------- | ---- |
| `AirportMtkWlan.kext` | 2.4.2 | `com.flxxxxddd.AirportMtkWlan` | Wi‑Fi（config 中限定 `MinKernel=25.0.0`、`MaxKernel=25.99.99`） |
| `AirportMtkBtPatcher.kext` | 2.4.2 | `com.arxusion.AirportMtkBtPatcher` | 蓝牙补丁（依赖 Lilu ≥ 1.2.0） |
| `AirportMtkBtFw.kext` | 2.4.2 | `com.arxusion.AirportMtkBtFw` | 蓝牙固件 |

**实测结果（2026.12.6，macOS 26.7 / 25G229）：**

- `kextstat`：`AirportMtkWlan 2.4.2`、`AirportMtkBtPatcher 2.4.2`、`AirportMtkBtFw 2.4.2` 全部加载
- `ifconfig awdl0`：`flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST>`，有 IPv6 链路本地地址 → **AWDL 可用**
- `system_profiler SPAirPortDataType`：`AirDrop: Supported`、`Auto Unlock: Supported` → **隔空投送 / 自动解锁可用**
- Wi‑Fi 已连接 802.11ax（5GHz 80MHz，MCS 11），蓝牙正常

**EFI 改动：**

- **仓库 `EFI/`（Release）**：清空四款旧无线 kext（`AirportMtkWlan`、`BlueToolFixup`、`SimpleMtkBtFw`、`SimpleMtkBtPatcher`），并从 `Kernel/Add` 删除对应四条。Release EFI 现在**不含无线驱动**，请按官方 Installer 的说明安装 2.4.2 驱动。备份：`EFI/OC/backup/config-before-wireless-cleanup-20261206-100349.plist`
- **仓库 `EFI_DEBUG/` 与实时 `/Volumes/EFI/EFI_DEBUG/`**：旧驱动换成新版 2.4.2 三件套，配置条目与运行 EFI 一致。备份：`OC/backup/config-before-wireless-upgrade-20261206-100349.plist`
- NVRAM 变量 `bluetoothExternalDongleFailed`、`bluetoothInternalControllerInfo` 保留（运行 EFI 中也保留，无害）

---

## 5. 致谢

- [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) — OpenCore、OpenCanopy、OpenRuntime
- [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) — GoldenGate 主题与 GUI 资源
- [acidanthera/Lilu](https://github.com/acidanthera/Lilu) — 内核补丁框架
- [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) — 系统事件屏蔽
- [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) — SMC 与电池管理
- [dhinakg/AMFIPass](https://github.com/dhinakg/AMFIPass) — AMFI 兼容
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) — 安装与配置指南
- [wzh4869/RedmiBook-Pro14-2022-Ryzen-Hackintosh](https://github.com/wzh4869/RedmiBook-Pro14-2022-Ryzen-Hackintosh) — 给了很多配置上的参考和启发

- [rthh21/660m-Metal](https://github.com/rthh21/660m-Metal) — Rembrandt660M 与 RmbPanel660M，本项目的核心补丁基础

- [mnnobre/AirportMtkWlan](https://github.com/mnnobre/AirportMtkWlan) — MT7921/MT7922 Wi‑Fi 与蓝牙全套驱动（2.4.2，原生支持 AWDL；旧方案所需的 SimpleMtkBtFw / SimpleMtkBtPatcher / BlueToolFixup 已被取代）
- [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) — 旧方案 BlueToolFixup（已移除）

- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) — Tahoe 原生 AppleHDA 恢复
- [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) — 声卡布局补丁

- [acidanthera/VoodooI2C](https://github.com/acidanthera/VoodooI2C) — I2C HID 触控板
- [acidanthera/VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2Controller) — PS2 键盘 / 鼠标
- [acidanthera/VoodooInput](https://github.com/acidanthera/VoodooInput) — 触控板输入引擎

- [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) — NVMe 电源管理
- [corpnewt/SSDTTime](https://github.com/corpnewt/SSDTTime)、[corpnewt/ProperTree](https://github.com/corpnewt/ProperTree) — ACPI 与配置工具
- xlnc — AppleMCEReporterDisabler

- WorkBuddy（我的 Agent）、Claude Code（显卡驱动作者的 Agent）— 神秘嘉宾

