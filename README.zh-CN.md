# RTX HDR Unlock

**[English](README.md)** | **简体中文**

RTX HDR Unlock 修复部分 NVIDIA RTX HDR 色调映射内核的 **1000 尼特高光裁切问题**。这些内核即使收到 **2000 尼特** 的峰值设置，仍会在 **1000 尼特** 左右把高光压平。

本项目通过进程内内存补丁把内部高光上限真正提升到 **2000 尼特**，同时完整保留原有的 Oklab 色域映射与正常的峰值亮度调节逻辑。

## 解决什么问题

在受影响的内核中，哪怕将峰值亮度设到 1000 尼特以上，内部仍会撞上 `1.0` 的归一化上限（`1.0 = 1000 尼特`）。结果就是画面最亮处在 **1000 尼特** 附近变成平台，接近纯白的高光层次会糊成同一亮度。

加载本 DLL 后：

- 受裁切影响的内核上限提升到 **2000 尼特**。
- 实际输出目标亮度仍然由 **NVIDIA App / RTX HDR 峰值亮度滑块** 决定。
- 如果你的显示器峰值是 **2000 尼特**，NVIDIA 里继续设 **2000** 即可，不会把所有画面强行拉到 2000 尼特。
- 不会修改磁盘上的系统驱动文件。

## 如何使用

### 1. 编译或获取 `RtxHdrUnlock.dll`

同一个 DLL 文件既可以改名当系统代理 DLL 使用，也可以直接改成 `.asi` 插件使用。

### 2. 放到目标程序（游戏）主 `.exe` 同目录

把 `RtxHdrUnlock.dll` 复制到主程序所在目录，并改名为目标程序实际会加载的**任意一个**名字：

- `dxgi.dll`（大多数 DirectX 11 / 12 游戏优先推荐）
- `winmm.dll`
- `version.dll`
- `winhttp.dll`
- `psapi.dll`

如果游戏本身已经装有 ASI Loader，也可以改成任意 `.asi` 文件名，例如：

- `RtxHdrUnlock.asi`

### 3. 启动程序并查看日志

DLL 被加载后，会在同目录自动生成 `RtxHdrUnlock.log`，并在每次重新加载时自动清空旧内容：

- `DLL_LOADED`：DLL 已被进程加载，等待首次代理调用或 `InitializeASI`。
- `PATCH_READY` 表示本显卡能运行的 RTX HDR 内核均已通过校验。日志中 `written` 是本次修补的副本数，`already patched` 是此前已修补的副本数，`native_peak` 是驱动原生支持峰值调节的副本数。`tier=known` 表示与已验证的内核逐字节相同，`tier=structural` 表示根据代码结构定位了补丁。
- `REJECTED`：显卡架构不符，或某个内核与预期结构不一致，未做任何修改。

### 注意事项

- **不要覆盖**游戏目录里原本就存在的同名 DLL，也不要直接覆盖已有的 ReShade / Special K 代理文件；如果有冲突，换用列表中的其它文件名即可。
- `psapi.dll` 在 Windows 中属于 `KnownDLLs`。普通按名称导入会直接走系统目录的 `psapi.dll`，只有宿主或加载器按完整路径显式加载本地文件时才会生效。常规放游戏目录请优先用 `dxgi.dll`、`winmm.dll`、`version.dll` 或 `winhttp.dll`。
- `.asi` 模式需要已有的 ASI Loader 在 `DllMain` 之外调用 `InitializeASI`，并且早于首次 RTX HDR 初始化。
- 卸载时，关闭游戏并删除你放入的 DLL / ASI 文件（以及 `RtxHdrUnlock.log`）即可。

## 工作原理

NVIDIA 的 `truehdr_drtm` CUDA 内核会读取用户设置的峰值亮度，并除以 `1000.0` 作为归一化参数参与计算。受影响的内核在 Oklab 色域映射阶段使用了以下 **1000 尼特** 上限常数。

1. 上界容差判断固定为 `1.001`（即 `(1000 + 1) / 1000`）。
2. 最终通道钳制上限固定为 `1.0`（即 `1000 / 1000`）。

因此，即使传入了 2000 尼特的参数，超过 `1.0` 的高亮部分依然会在最后阶段被截回约 1000 尼特。

`RtxHdrUnlock.dll` 在 RTX HDR 真正初始化前，在当前进程内存里完成修复：

1. 在 `DllMain` 中只记录模块句柄，并向 `RtxHdrUnlock.log` 写入 `DLL_LOADED`，不在系统加载器锁内执行重操作。
2. 当目标程序第一次调用被代理的导出函数（或 ASI Loader 调用 `InitializeASI`）时，定位当前生效的 NVIDIA 驱动目录，并在**预加载驱动模块之前**扫描磁盘上的 `nvAIHDRx.dll` 与 `nvwgf2umx.dll`，找出其中所有 `truehdr_drtm` 内核副本，包括 **CUBIN**（CUDA ELF）和 **PTX** 文本。扫描不依赖驱动版本号、整个 DLL 的哈希或固定地址。
3. 对本显卡能运行的副本，先用完整 PTX 的 SHA-256 识别已实测支持原生峰值调节的代码。其余副本必须包含 18 处与 `1.001` 比较的 Oklab 色域判断、对应的 `-0.001` 判断，以及同一批候选通道上的最终 `min(c, 1.0)` 钳制。任一副本未通过识别就拒绝整次补丁。
4. 预加载模块后校验每个可用副本的内存字节，只在仍有固定上限的副本中将容差改为 `2.001`、钳制改为 `2.0`。在 635.05 上，两个驱动模块各修补一份 SM80 CUBIN，每份修改 36 处。两份原生支持峰值调节的 PTX 均通过校验，写入次数为零。
5. 每次写入后都立即回读比对；一旦任一步骤失败，会把两个模块中已修改的字节和页面保护全部回滚到原始状态。

```mermaid
flowchart LR
  A[程序加载改名后的 DLL 或 ASI] --> B[首次导出函数调用 / InitializeASI]
  B --> C[扫描磁盘上 nvAIHDRx.dll 与 nvwgf2umx.dll 中的 truehdr_drtm CUBIN/PTX]
  C --> D[校验原生峰值 PTX 或定位 Oklab 容差与上限]
  D --> E[预加载模块并把定位到的常数改为 2000 尼特]
  E --> F[回读校验并刷新指令缓存]
  F --> G[将原函数调用无损转发给 System32 真实 DLL]
```

## 如何构建

### 环境要求

- Windows 10 / 11 x64
- Python 3，并安装 `pefile`（`pip install pefile`）
- LLVM `clang-cl.exe`（默认路径：`C:/Program Files/LLVM/bin/clang-cl.exe`）
- Visual Studio 2022 `ml64.exe`（或 LLVM `llvm-ml64.exe`）及 Windows SDK

如果你的 `clang-cl.exe` 或 `ml64.exe` 安装在其它位置，修改 `tools/build_proxy.ps1` 顶部的两个路径变量即可。

### 编译命令

在仓库根目录用 PowerShell 执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\build_proxy.ps1
```

构建脚本会：

1. 调用 `tools/generate_proxy_exports.py` 扫描本机 `System32` 下的 `dxgi`、`winmm`、`version`、`winhttp`、`psapi` 导出表，生成保持 x64 调用约定的汇编转发桩（输出到 `analysis/proxy_build/universal/`）。
2. 汇编转发桩，完整保留整数寄存器（`RCX`、`RDX`、`R8`、`R9`）、浮点寄存器（`XMM0–XMM3`）与调用方栈参数。
3. 编译 `src/proxy.cpp`，在 `dist/RtxHdrUnlock.dll` 生成最终单文件 DLL。

## 兼容性与安全性

- 已验证的 NVIDIA x64 驱动包括 **616.92、617.42、621.01、621.14、635.05**。前四版共有的内核逐字节相同，PTX 从 621.01 开始出现。
- **635.05** 的 SM80 CUBIN 仍会裁切高光，PTX 已能按请求的亮度输出。首次成功初始化时，日志显示 `2 written, 0 already patched` 和 `native_peak=2`。在 RTX 4080 Laptop 上请求 2000 尼特时，修补后的 CUBIN 和驱动原版 PTX 的 scRGB 白点均实测为 **1999.86 尼特**。
- 后续驱动若重新编译了带固定上限的内核，DLL 仍可按代码结构识别并修补，日志显示 `tier=structural`。原生峰值 PTX 仅接受已实测的完整内容。可用内核无法识别时，DLL 会拒绝整次补丁并继续转发系统调用。
- 显卡要求不变：仅限 **Ada（`SM 8.9`）**。
- 驱动更新后，可以运行 `python tools/carrier_locator.py` 查看 DLL 会对当前驱动做什么；加上 `--cuda-ab`（需要 `numpy`）会在独立的 CUDA 进程里重做一次高光对比测试。
