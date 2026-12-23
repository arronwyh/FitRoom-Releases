# FitRoom 0.1.1 单文件安装助手（含获取与校验） / One-file Setup with Acquisition

仅支持固定合成素材研究体验，不支持真人照片、自定义服装、尺码和真实试穿判断。

## 下载与验证

仅从 FitRoom 官方 Gitee / GitHub 发布页取得 FitRoom-0.1.1-Setup-With-Acquisition.exe（14,182,912 字节）。下载后在 PowerShell 执行：

    Get-FileHash -Algorithm SHA256 -LiteralPath ".\FitRoom-0.1.1-Setup-With-Acquisition.exe"

与公开 SHA256 完全一致：
b38cb2bd062615664d5575379a713b4a719de73edc29a5a507c10723bdd2693c

外层 EXE 未进行 Windows Authenticode 签名；不要关闭安全防护。外层启动时会核实内置十项正式签发文件的 SHA256 与 ECDSA P-256/SHA-256 签名。公钥锚 SHA256：968461c747d57123b9257204d2c676e2db60774934bb000d239b8fe975a68027。内层签名不替代发布页外层文件哈希校验。

## 安装步骤

1. 单独从官方获取 CPython 3.12.10 Windows x64：https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe 。建议独立安装位置，不改系统 PATH。不随本应用包分发 Python、第三方运行库或模型。
2. 双击单文件安装助手，点击“获取 / 验证官方依赖与模型”。选择“基础 App wheels”3件（56,510,633字节）及专用本地目录。如果已有完全相同的官方文件，选择“仅验证本地（不联网）”。如果需要取得缺失文件，选择“确认后下载”并明确同意总量、目标及官方来源；不会静默下载。已验证文件直接复用。断线后可选择相同目录继续，前缀须由本程序生成身份标记；若服务器拒绝正确206续传或哈希不符则停止并保留部分文件，另选干净目录或手工离线导入。
3. 点击“准备独立运行时”，选择官方 Python 目录、3个已验证 wheel 的目录和新运行环境目录，准备基础 App 运行时。
4. 点击“安装 / 升级 / 卸载”，在原正式签名安装器选择自定义安装位置（建议短路径如 D:\FitRoom）、已准备运行时、已签名 ZIP；助手可复制 ZIP 路径。确认安装后使用固定 FitRoomLauncher 或唯一 FitRoom 桌面入口。
5. 若需要实际新合成生成，重复第2步，取得或验证 AI 引擎 56个 wheel（2,104,955,951字节）及固定模型20文件（15,980,151,320字节）。模型可选国内 ModelScope 固定提交2bc2e0f64332317d1315dbc51d536f05b75df847，或海外 Hugging Face固定提交e7b7dc27f91deacad38e78976d1f2b499d76a294；路径、长度及SHA256完全锁定，不自动切换镜像。准备 AI 独立环境并在原安装器配置研究引擎，详细步骤见内置指南。

现已在本机完整验证既有3基础wheel、56 AI wheel、20模型的逐SHA256，实际模拟断点拼接、错误Range/超长/短包/取消/篡改拒绝及正确SHA晋升均通过；真实隔离签名安装和稳定入口健康验证通过。为避免重复下载约18GB，新增下载助手未在本轮对互联网重新执行完整传输，亦未验证普通中国网络或其他物理机器。若官方域、重定向、TLS、网络、Range、长度或SHA不符合预期，程序会停止并保留已验证文件，可改走官方手工下载或本地离线导入。按钮不安装系统软件、不自动启动推理，不上传照片或模型。

测试设备 Windows 11 x64、RTX 4070 SUPER 12GB。新合成试衣需 CUDA BF16、至少12 GiB可用RAM和9 GiB可用显存。其他设备尚未普遍验证。

English: One-file installer front-end embeds and verifies the exact signed 0.1.1 release assets. Optional acquisition starts only after an explicit user click and confirmation; official pinned wheels and the 20 model files are hash-checked, with local-cache verification and strict range/partial handling. Neither Python nor the model or engine wheels are redistributed in this file. The current tests verified the complete existing cache and simulated range handling, not a repeat full Internet transfer or a different physical computer. No real-person photos, custom garments, size or fit claims. Outer EXE is not Authenticode-signed; compare the official published SHA256 before running.

## 0.1.0 → 0.1.1 安全迁移 / Migration
关闭 FitRoom，使用此版本安装助手，在原签名安装器选择原安装短路径（不超过140字符）、原 runtime（源路径不超过155字符），执行一次人工签名升级。原模型缓存、运行环境及研究数据不变；不要删除原目录或重下模型。稳定启动器哈希锁改变意味着 0.1.0 不能无感升级。升级后可选国内 Gitee / 海外 GitHub 优先自动检查后续沿用同一启动器的签名版本，默认关闭；每次实际更新经确认。Gitee 小件固定直达 raw.giteeusercontent.com，应用ZIP由官方Release附件获取，仅允许gitee.com、foruda.gitee.com全程HTTPS有限跳转并验SHA256。已在本机通过53项独立回归、真实原生产签名0.1.0→0.1.1隔离迁移及安装助手签名安装健康检查；普通中国网络及其他电脑未普遍验收。
Close FitRoom and run this signed installer once over the existing installation; do not delete its runtime, caches or research data. Future releases sharing the same launcher can use signed update. Enable checks only after migration. The native updater uses the fixed Gitee raw origin and bounded HTTPS Release downloads, not arbitrary URLs. 53 independent regression cases and actual signed migration on the test machine passed; this is not general mainland-network or other-PC certification.
