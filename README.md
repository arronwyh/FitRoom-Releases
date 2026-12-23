# FitRoom Releases | 合成素材研究体验版

**0.1.1 — 国内签名更新通道修复 / Gitee signed-update transport repair**

FitRoom 是闭源合成素材研究体验版。仅固定内置合成人台与纯色短袖素材，当前实际新生成限定 Violet51 / seed 511；其余历史示例供研究比较（含失败和未人工验收）。**不支持真人照片、自定义服装、任意图像、尺码或真实合身判断**。不宣称商业或线下试穿准确性。

## 下载 / Download

- 国内 Gitee： [0.1.1 发行版](https://gitee.com/arronwyh/fitroom-releases/releases/tag/v0.1.1)
- 海外 GitHub： [0.1.1 安装助手 ZIP（LZMA）](https://github.com/arronwyh/FitRoom-Releases/raw/main/preview/0.1.1/FitRoom-0.1.1-Setup-With-Acquisition-lzma.zip)
- [0.1.1 双语安装助手说明](preview/0.1.1/INSTALL_README_With_Acquisition.txt)，[签名内核使用指南](channel/latest/Guide.txt)。
- 历史 [GitHub 0.1.0](https://github.com/arronwyh/FitRoom-Releases/releases/tag/v0.1.0) 与 [Gitee 0.1.0](https://gitee.com/arronwyh/fitroom-releases/releases/tag/v0.1.0) 保留。

国内标准安装助手 ZIP 文件名：`FitRoom-0.1.1-Setup-With-Acquisition.zip`（12,880,448 bytes）

SHA256: `f5aed8c95a3b28379d108b859841dc78d4a567903851991cb7d65b6aeeaa70a7`

海外 LZMA 容器：`FitRoom-0.1.1-Setup-With-Acquisition-lzma.zip`（12,167,325 bytes），SHA256：`82fa9f1852f5ee9e9a0b95cd4adabbc86e1fb522e7041eab2063cedfe30ae440`。需支持 ZIP LZMA 的解压工具；两个容器中的五个已签文件逐字节相同。若 Windows 内置解压不支持，使用国内标准 ZIP 或已有兼容工具。

解压后 EXE SHA256: `b38cb2bd062615664d5575379a713b4a719de73edc29a5a507c10723bdd2693c`（14,182,912 bytes）。

外层 EXE 未签 Windows Authenticode，不可关闭安全防护。安装助手内置十件且逐 SHA256 验证，独立发行清单为 ECDSA P-256/SHA-256（IEEE P1363 64-byte signature）。公钥锚 SHA256：
`968461c747d57123b9257204d2c676e2db60774934bb000d239b8fe975a68027`。
内置清单签名不替代对外层下载哈希的核验。

## 升级 / Upgrade

0.1.0 的启动器带稳定哈希锁，因此 0.1.0→0.1.1 **需一次人工签名安装迁移**。关闭 FitRoom，运行新安装助手，选择原安装目录（完整路径≤140字符）与原 runtime（源路径≤155字符），保留已验证环境、模型缓存、研究数据和唯一桌面快捷方式。不要删除旧目录或重新下载模型。其后沿用同一启动器的正式签名版本可启用自动更新，默认关闭，每次安装更新需确认。GitHub 固定 `main/channel/latest` 包含完整十件；Gitee 小件走固定官方 raw.giteeusercontent.com，应用 ZIP 走版本化 Release 官方附件，有限 HTTPS 重定向仅允许 gitee.com 和 foruda.gitee.com，须在国内小件完整同步后可用。下载、签名、版本、全部哈希与健康检查不通过则不激活新版本。

## 安装依赖与验收 / Dependencies & tested scope

Windows 11 x64 / Edge WebView2，CPython 3.12.10，3件固定基础 wheel。应用内不包含第三方完整运行时或模型。实际研究生成需 CUDA BF16、至少 12GiB 可用内存、9GiB 可用显存（本机 RTX4070 SUPER 12GB）。官方 FLUX.2-klein-4B 固定 20 文件、15,980,151,320 bytes，ModelScope / Hugging Face 两固定提交元数据哈希一致；普通中国网络大模型传输未普遍验证。安装助手在明确同意后可取得或离线验证已下载依赖，不静默下载。官方模型和第三方许可证按原许可适用。

实机 53 项独立回归：14生产策略、26回环网络、13安装迁移回滚；正式生产签名完成隔离 0.1.0→0.1.1 迁移、原缓存和用户数据保留，安装助手 3基础/56引擎/20模型现有缓存逐SHA校验与范围/续传安全测试，隔离真实签名安装和启动健康验证。非其他物理机器或普通中国网络广泛认证。无生产源码、私钥、私有素材、真人照片或模型权重发布；平台自动生成的 source archive 只含本发行资产仓库内容，不是应用源码。

English: Closed-source synthetic research preview, not real-person try-on. Gitee supplies a standard ZIP; GitHub supplies a ZIP-LZMA container requiring a compatible unpacker. Both contain the exact same five signed files. Follow the bilingual guide. Verify official file hashes and signed manifest; the outer Windows EXE is not Authenticode-signed. Upgrade from 0.1.0 once using the new signed installer over the existing install root; preserve runtime, caches and data. Subsequent signed versions sharing the launcher can be checked from the fixed GitHub/Gitee update feeds. Gitee uses a version-bound release attachment with strictly limited HTTPS redirects and full hash checks. Local 53-case regression and actual signed migration/fresh installation passed; broad mainland-network and other physical PC support remain unverified. No private source, photos, signing key or model weights are distributed.
