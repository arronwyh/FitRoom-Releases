# FitRoom 0.1.0 | 合成素材研究体验版 / Synthetic Research Preview

**重要：不支持真人照片、不支持自定义图片或实际服装尺寸/合体度预测。** 当前仅支持内置固定 Violet51 / seed 511 的合成人台和纯色 T 恤的本机研究生成；10 个历史案例（包括失败及未经人工验收的结果）可供对照。输出用于研究体验，不代表真实试衣效果。真人照片训练与支持是后续计划，不属于此版本。

## 获取和安装 / Download and installation

1. 取 `channel/latest/` 下全部十个文件，存放在同一目录，**不要修改或混用版本**。阅读 `Guide.txt` 双语详细操作指南。
2. 按 `runtime_recipe.json` 获取官方 CPython 3.12.10 Windows x64 及固定三个官方 wheels；从同一目录运行 `FitRoomRuntimePrepare.exe`，选择 app 运行时模式并准备新的本地目录。软件不自动下载这些依赖。
3. 运行 `FitRoomSetup.exe`，选择应用安装目录、已准备的运行时及 `FitRoom-App.zip`，检查签名，再安装。请选择较短的路径，例如 `D:\FitRoom`；传统 Win32/.NET 路径长度限制可能使过深目录安装失败，失败不会激活新版本。可选唯一桌面快捷方式。固定入口 `FitRoomLauncher.exe`。
4. 如需实际新合成生成，另按 `engine_acquisition_lock.json` 取得 56 个固定官方 wheels（约 2.105 GB），用 RuntimePrepare 的 AI 引擎模式离线安装；模型独立取得，不能把个人照片或自定义文件作为输入。官方 FLUX.2-klein-4B Apache-2.0 固定 [Hugging Face revision](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B/tree/e7b7dc27f91deacad38e78976d1f2b499d76a294) 或元数据匹配 ModelScope revision `2bc2e0f64332317d1315dbc51d536f05b75df847`；20 文件共 15,980,151,320 字节，普通中国网络完整传输未验证。选择安装器“配置研究引擎”绑定固定官方模型与本机 engine Python。按 Guide 操作，模型不会自动下载。
5. 已实际验证 Windows 11 x64、RTX 4070 SUPER 12 GB、CUDA 13 BF16、CPython 3.12.10；新生成要求至少 12 GiB 空闲系统RAM和 9 GiB 空闲VRAM，不保证其他机器/驱动兼容。软件可在未配置 AI 引擎时浏览固定历史研究案例。
6. 安装器可选自动检查 Gitee 优先／GitHub 优先／关闭（默认关闭）；下载和应用签名更新需确认，无模型自动下载。网络、签名或健康失败保留已验证版本。卸载可逆归档，仅迁移应用程序，保留本地模型和运行时。

## 签名和隐私 / Release integrity & privacy

发布清单使用独立 ECDSA P-256/SHA-256 签名，不是 Windows Authenticode 代码签名。公钥信任锚 SHA256：`968461c747d57123b9257204d2c676e2db60774934bb000d239b8fe975a68027`。签名由安装器、运行时准备器和稳定启动器验证。不要关闭操作系统安全保护。生成仅本机运行，不接受真人照片，不发送生成图像或个人数据。可选更新仅访问固定发布源。

## 权利与署名 / Rights and acknowledgments

FitRoom 为闭源研究体验发行包，不分发应用源代码、私有签名材料、引擎环境、模型权重或真实人物资料。合成素材来源及第三方许可、MakeHuman/MPFB CC0 基础数据、FLUX.2-klein-4B Apache-2.0、WebView2 与 Nuitka 运行时许可在 `FitRoom-App.zip` 内的 `NOTICE.txt` 和对应许可文本中。模型和运行时从各自官方来源单独取得、遵守相应许可；没有第三方产品背书。

English: Research preview only. The sole live case is the locked synthetic Violet51 / seed 511 mannequin and plain T-shirt. No real-person upload, arbitrary input, sizing or physical fit claims. Follow the bilingual Guide and acquire the pinned official local runtimes and model files separately. Use a shallow install path such as `D:\FitRoom` to avoid Windows legacy path limits. The tested Windows/NVIDIA environment and integrity/privacy limitations are stated above. Detached release validation is not Authenticode. Optional signed update checks are off by default.

## 便捷安装包 / Convenient installer

推荐下载 [FitRoom 0.1.0 安装助手（ZIP LZMA）](preview/0.1.0/FitRoom-0.1.0-Setup-With-Acquisition-lzma.zip)。请用支持 ZIP LZMA 的解压工具（如 7-Zip 或 WinRAR）解压其中五个文件到同一短路径目录，核对签名清单与 SHA256，再运行唯一安装助手 EXE `FitRoom-0.1.0-Setup-With-Acquisition.exe`。不要将 ZIP 当作 EXE；Windows 内置解压工具不保证支持 ZIP LZMA。原始 EXE 和四个独立签名/说明文件均完整保留在压缩包，EXE SHA256：`4c691c3f0ce73eda63b656d70f4c29073fc7d90514cfdd17df293e300bf2368c`。ZIP SHA256：`b8389ff7fbc4f601a8aa437218da98646985acf4fdf3418aa84f20c098cef5a8`。运行时与模型仍需按安装助手主动选择从官方来源下载或导入，非完整离线大模型安装器；普通中国网络完整传输尚未验证。签名清单为独立发布完整性验证，非 Windows Authenticode。原 `channel/latest/` 十个已签发文件不变。

Recommended: download the [convenient installer archive](preview/0.1.0/FitRoom-0.1.0-Setup-With-Acquisition-lzma.zip), extract all five files with an archive utility supporting ZIP LZMA (e.g., 7-Zip or WinRAR), verify the signed supplement and its SHA256, then run the single installer EXE. The helper offers user-initiated official runtime/model acquisition or offline import. It is not a bundled offline model and is not Authenticode signed. The original ten-file signed update feed remains unchanged.
