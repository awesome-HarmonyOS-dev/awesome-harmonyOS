# 鸿蒙电脑（HarmonyOS PC）开发编程工具盘点

> 面向开发者整理：各语言新手开发指南、华为应用市场上架的开发/编程工具（含“应用尝鲜”渠道）、AI 工具版图（AI GUI & AI CLI）与各类效率工具。
> 信息截至 2026-10，持续更新中。

## 目录

- [一、新手开发实践指南](#一新手开发实践指南)
- [二、官方 IDE 与 AI 开发套件](#二官方-ide-与-ai-开发套件)
- [三、三方IDE工具](#三三方ide工具)
- [四、AI 工具版图（AI GUI & AI CLI）](#四ai-工具版图ai-gui--ai-cli)
- [五、版本控制与代码托管](#五版本控制与代码托管)
- [六、终端与远程开发](#六终端与远程开发)
- [七、辅助与效率工具](#七辅助与效率工具)
- [八、编辑器与代码工具](#八编辑器与代码工具)
- [九、笔记与文档工具](#九笔记与文档工具)
- [十、文件比较与传输工具](#十文件比较与传输工具)
- [十一、图片查看与编辑工具](#十一图片查看与编辑工具)
- [十二、视频与音频工具](#十二视频与音频工具)
- [十三、网络与虚拟化工具](#十三网络与虚拟化工具)
- [十四、说明与建议](#十四说明与建议)
- [相关资源](#相关资源)

## 一、新手开发实践指南

> 按“你想学什么”找入口：以下链接均为华为官方文档或社区实践验证的教程资源，覆盖各开发场景的入门路径。

- [HarmonyBrew](https://atomgit.com/Harmonybrew) - 鸿蒙电脑上的命令行包管理器，支持在鸿蒙 PC / 开发板 / 容器中使用，一条命令装齐 curl、make、zsh 等常用开发工具（[官方文档](https://harmonybrew.atomgit.com/)）。

### 鸿蒙应用开发（ArkTS / ArkUI / Electron /QT ）

OpenHarmony PC Developer 社区的[「鸿蒙应用开发」文档](https://ohpcd.atomgit.com/docs/wiki/01-harmonyos-app/README)，覆盖 ArkTS 原生、Electron、Qt 等技术路线与工具盘点。以下是该分类下的开发文档：

- [鸿蒙 PC 应用开发指导](https://ohpcd.atomgit.com/docs/wiki/01-harmonyos-app/app-guide/README) - DevEco Studio 创建鸿蒙 PC 原生应用的完整流程；介绍 DevEco Studio 开发与 Command Line Tools 的 AI 辅助编程两种方式，涵盖 Native C++ 工程创建、无线调试与 HDC 连接。
- [Electron 使用说明](https://ohpcd.atomgit.com/docs/wiki/01-harmonyos-app/electron/README) - 从零搭建鸿蒙 PC Electron 开发环境与示例，含基础工具安装、预构建工程获取、示例代码与常见问题。
- [鸿蒙 PC Node-API 开发指导](https://ohpcd.atomgit.com/docs/wiki/01-harmonyos-app/node-api/README) - Node-API 原生扩展开发与调试；在鸿蒙 PC 上用 Node.js 与 Express 开发后端 API 服务，含环境准备与依赖兼容性说明。
- [Qt HarmonyOS 环境搭建说明书](https://ohpcd.atomgit.com/docs/wiki/01-harmonyos-app/qt_5_12_12_open_src/README) - Qt 5.12.12 源码在鸿蒙 PC 的编译环境搭建，附执行脚本、源码补丁与 demo 工程。


### Python / Java /  JS TS / Go / Rust 通用编程

- [鸿蒙 PC 部署 Python 环境](https://blog.csdn.net/g310773517/article/details/156549733) - 通过“Python 安装器”一键部署 Python 3.12，跑通第一个程序与 pip 三方库。
- [Python C 扩展库编译指南](https://blog.csdn.net/qq8864/article/details/163024355) - 进阶：在鸿蒙 PC 上编译安装带 C 扩展的三方库（含踩坑记录）。

### 开源软件移植教程

待更新中...

### 社区与生态

- [GitCode OpenHarmonyPCDeveloper 组织](https://gitcode.com/OpenHarmonyPCDeveloper) - 鸿蒙 PC 开发者开源组织，PC 应用移植与共建。
- https://ohpcd.atomgit.com/docs -开发者开源组织，PC三方库、PC开源应用移植共建。

## 二、官方 IDE 与 AI 开发套件

| 工具 | 简介 | 获取方式 / 下载链接 |
| --- | --- | --- |
| **DevEco Studio（鸿蒙电脑版）** | 首个原生运行在鸿蒙电脑上的 HarmonyOS 应用 IDE，基于毕方（BitFun）平台构建：代码编辑、编译构建、调试、性能调优、多设备预览一体化。2026-10-08 起开放公测（26.0.0.201 Beta1） | 应用市场 > 我的 > 应用尝鲜；[官方安装指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-software-install) |
| **DevEco Code（鸿蒙电脑版）** | 一站式鸿蒙应用 AI Agent 开发工具，内置 GLM5.3 / GLM5.1 等大模型，支持 Plan / Build / Goal 多种开发模式，集成鸿蒙知识库、Skills 与 MCP | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=DevEco%20Code) |
| **DevEco CLI（鸿蒙电脑版）** | 命令行 AI 开发套件，一条 init 命令即可把鸿蒙开发 Skill 部署到本机各类 Agent 工具，打通终端开发流 | 随 DevEco Studio 公测发布；见官方文档 |
| **CodeArt IDE** | 华为云轻量级代码编辑器，支持多语言开发，界面简洁 | 应用市场  |
| **CodeArts Agent** | 华为云 AI 编程智能体（码道 IDE） | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=CodeArts%20Agent)|

## 三、三方IDE工具

| 工具 | 简介 | 获取方式 |
| --- | --- | --- |
| **AirCode** | 轻量编码环境，代码以 WebAssembly 在沙箱中编译运行，适合 C++ 等语言上手练习 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=AirCode) |
| **MKIDE** | 在鸿蒙设备上提供 IntelliJ IDEA 式的 Java 开发环境，补齐鸿蒙平板/电脑的 Java 编程生产力 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=MKIDE) |
| **Java编译器IDE** | 集成完整 Java 编译运行环境，安装后无需其他软件即可编写、编译与运行 Java 代码 | [应用市场下载](https://appgallery.huawei.com/app/C105046959) |
| **Python编译器IDE** | 集成完整 Python 编译运行环境，图形界面安装与管理三方模块（内置 pygame 等） | [应用市场下载](https://appgallery.huawei.com/app/C108427187) |
| **循造IDE** | 深开鸿适配版三方 IDE，原生适配、Agent 就绪，支持 React / Vue / 静态站点开箱预览 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E5%BE%AA%E9%80%A0IDE) |
| **LiteIDE** | Go 语言的轻量级开源集成开发环境 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_LiteIDE) |
| **JupyterLab** | Jupyter 项目的新一代交互式计算环境，支持数据分析与科学计算 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_JupyterLab) |
| **RedPandaCPP** | 面向编程入门和初级用户的C/C++集成开发环境， Dev C++鸿蒙化改名为RedPandaCPP | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=RedPandaCPP) |
| **Thonny** | Thonny 是一款适合初学者的 Python 集成开发环境，内置 Python 解释器和调试器；新增基于 Qt 5 Widge…（v1.2.0，MIT） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_thonny) · [下载](https://hmapp.atomgit.com/apps/21) |
| **VSCode** | vscodium for HarmonyOS PC（v1.0.0，MIT） | [仓库](https://github.com/HanversionOvO/MKCode) · [下载](https://hmapp.atomgit.com/apps/62) |
| **JupyterNotebook** | Jupyter Notebook 是用于交互式计算和数据科学的开源 Web 应用程序，支持将代码、数学公式和可视化内容整合到 N…（v1.0.0，BSD-3-Clause） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_jupyterNotebook) · [下载](https://hmapp.atomgit.com/apps/64) |

## 四、AI 工具版图（AI GUI & AI CLI）

> 鸿蒙电脑上可运行的 AI 工具全景：带界面的一类（AI GUI）已批量上架华为应用市场，开箱即用；命令行的一类（AI CLI）多为开源编程智能体，在鸿蒙电脑自带终端中即装即用。

### 4.1 AI GUI 工具（应用市场已上架）

#### AI GUI智能体工具

| 工具 | 简介 | 获取方式 |
| --- | --- | --- |
| **WorkBuddy** | 腾讯 CodeBuddy 桌面版：AI IDE + 内置 codebuddy CLI，自带 Node / Python / Git 运行时，开箱即写代码 | [应用市场详情页](https://appgallery.huawei.com/app/C117700477) |
| **BitFun（毕方）** | 华为自研技术平台底座，鸿蒙电脑版 DevEco Studio 基于其构建 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=BitFun) |
| **OpenDesk** | OpenHarmony 社区智能体桌面：ACP 协议宿主调度外部智能体，内置浏览器与插件系统 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.ohpcd.opendesk) |
| **OpenClaw助手** | 开源 AI Agent 一键部署向导，依托融合开发引擎的 openEuler 终端运行 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=OpenClaw%E5%8A%A9%E6%89%8B) |
| **Qoder CN** | 阿里推出的编程智能体，鸿蒙电脑版已上架 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Qoder%20CN) |
| **kimi** | 月之暗面鸿蒙电脑版办公助手 | [应用市场下载](https://appgallery.huawei.com/app/C110026431) |
| **Cube Agent** | 面向鸿蒙电脑的一台原生AI工作台 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Cube%20Agent) |
| **豆包** | 字节跳动AI型工作助手 | [应用市场下载](https://appgallery.huawei.com/app/C109089785) |
| **千问** | 阿里大模型官方助手 | [应用市场下载](https://appgallery.huawei.com/app/C109126425) |
| **千问办公** | 阿里大模型官方助手 | [应用市场下载](https://appgallery.huawei.com/app/C119438227) |
| **Chatbox** | AI客户端应用和智能助手 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Chatbox) |
| **讯飞星火** | 高效解决工作、学习、生活场景问题的AI助手 | [应用市场下载](https://appgallery.huawei.com/app/C108597195) |
| **Cherry Studio** | 一款支持多个大语言模型的桌面客户端 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Cherry%20Studio) |
| **WorkSwarm** | 一款原生智能体对话应用 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=WorkSwarm) |
| **ArkPilot** | 一款AI Agent工作台应用 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=ArkPilot) |
| **AnythingLLM** | 开源的企业级 AI 聊天应用，支持多模型接入与知识库管理 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_AnythingLLM) |




### 4.2 AI CLI 工具（终端里的编程智能体）

> 多数为 npm/pip 一条命令安装，在鸿蒙电脑自带终端运行，配置 API Key 即用。

#### 开源 Agent CLI

| 工具 | 简介 | 仓库 |
| --- | --- | --- |
| **OpenDesk CLI** | opendesk终端编程智能体 |https://opendesk.matrix.openharmony.cn/docs/quickstart/cli/ https://www.bilibili.com/video/BV1PEWw6GEWw/?spm_id_from=333.337.search-card.all.click&vd_source=caec68426b7a936ef3e9b97d6de1317d |
| **Qwen Code** | 阿里通义千问开源 CLI |通过harmonybrew直接安装 |
| **OpenCode** | 社区热门开源终端 Agent |通过harmonybrew直接安装,https://gitcode.com/OpenHarmonyPCDeveloper/ohpcd-brew，安装命令：brew install opencode|
| **Openclaw** | 社区热门开源终端 Agent |通过harmonybrew直接安装,https://gitcode.com/OpenHarmonyPCDeveloper/ohpcd-brew|
| **Gemini CLI** | Google 开源终端 AI 助手，免费额度慷慨 |通过harmonybrew直接安装,https://gitcode.com/OpenHarmonyPCDeveloper/ohpcd-brew|
| **cline** | AI 编码代理 |通过harmonybrew直接安装,https://gitcode.com/OpenHarmonyPCDeveloper/ohpcd-brew|
| **harness agent** | AI 编码智能体 |通过harmonybrew直接安装,https://gitcode.com/OpenHarmonyPCDeveloper/ohpcd-brew，安装命令：brew install hermes-agent|
| **kimi code CLI** | 月之暗面开源 CLI |通过npm安装，https://www.kimi.com/code/docs/kimi-code-cli/guides/getting-started.html|
| **Codex CLI** | OpenAI 开源（Rust）轻量编码智能体 |通过harmonybrew安装，https://atomgit.com/Harmonybrew/homebrew-core，安装命令：brew install codex|
| **Claude Code** | Anthropic 官方终端编程智能体 |通过harmonybrew直接安装,https://atomgit.com/social4hyq/homebrew-core |
| **hermes** | Hermes 是一个由美国 Nous Research推出的 可长期运行、能自主执行任务并持续学习的 AI Agent |通过harmonybrew直接安装|
| **codebuddy CLI** | 腾讯云推出的AI命令行编程工具 |通过harmonybrew直接安装|
| **CodeWhale** | 终端编程智能体 |通过harmonybrew直接安装，安装命令：brew install codewhale|
| **AtomCode** | 一款运行在终端的开源 AI 编码智能体 |可通过 Harmonybrew 获取。安装命令：brew install atomcode|


## 五、版本控制与代码托管

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **GitNext** | 鸿蒙原生 Git 客户端，随时查看与管理代码仓库 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.gitnext) |
| **HmCodeHub** | 鸿蒙电脑上的 GitHub 客户端，浏览仓库、Issue 等更顺手 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=xyz.zhousg.harmony_github) |
| **kgit** | 鸿蒙电脑上的 git工具 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=kgit)|
| **GitCoder** | 鸿蒙上面向开发者的一款多平台Git客户端，支持Gitcode、GitHub、Gitee三大代码托管平台 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=GitCoder)|
| **脉git** | 鸿蒙上一款git图形客户端 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E8%84%89git)|
| **TortoiseSVN** | TortoiseSVN是一款专为鸿蒙 PC 打造的 Subversion（SVN）版本控制客户端，基于经典开源项目 Tortoi…（v1.0.0，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_TortoiseSVNNext) · [下载](https://hmapp.atomgit.com/apps/6) |


## 六、终端与远程开发

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **Xshell** | SSH终端，支持SFTP、RDP等 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=Xshell)|
| **QuickVNC (based on TigerVNC)** | 基于TigerVNC基础上修改和扩展的VNC客户端 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=QuickVNC%20%28based%20on%20TigerVNC%29)|
| **CrossShellNext** | SSH 终端工具，支持多会话管理与密钥登录，远程开发必备 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.CrossShellNext) |
| **FtpNextClient** | 免费 FTP / SFTP / Telnet 客户端，本地与远程文件互传 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.ftpnext_client) |
| **FtpNextServer** | 免费 FTP / SSH / Telnet 服务器端，把鸿蒙电脑变成远程主机 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.ftpnext_server) |
| **AirFTP** | 轻量、高效的FTP/FTPS/SFTP文件传输客户端 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=AirFTP)|
| **优速FTP** | FTP文件传输客户端 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E4%BC%98%E9%80%9FFTP)|
| **TermNext** | 一款专业SSH客户端 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=TermNext)|
| **CodeDock** | 一款面向开发者的远程代码编辑工具 |[应用市场下载](https://appgallery.huawei.com/app/search?keyword=CodeDock)|
| **Putty** | SSH终端连接应用工具（v1.2.3，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/CrossShellNext/tree/sideload) · [下载](https://hmapp.atomgit.com/apps/4) |
| **FreeRdp** | FreeRDP is a free remote desktop protocol library and clients（v3.33.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_LibreRDP/tree/sideload) · [下载](https://hmapp.atomgit.com/apps/10) |
| **Tabby** | Tabby 是开源跳平台终端模拟器，支持 SSH、串口与本机会话。鸿蒙侧 Electron 无法直接承载，本项目以 xterm.…（v1.0.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_Tabby) · [下载](https://hmapp.atomgit.com/apps/26) |
| **Electerm** | electerm app in harmony OS（v1.37.0，MIT） | [仓库](https://github.com/electerm/electerm-harmony) · [主页](https://electerm.org) · [下载](https://hmapp.atomgit.com/apps/66) |

## 七、辅助与效率工具

### 7.1 Linux 虚拟机

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **融合开发引擎** | 华为官方发布，运行在harmonyOS上的一个Linux虚拟机 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E8%9E%8D%E5%90%88%E5%BC%80%E5%8F%91%E5%BC%95%E6%93%8E)|
| **HISH** | 运行在harmonyOS上的一个Linux虚拟机 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=HISH)|
| **融合开发图像引擎** | 基于融合开发引擎做的Linux GUI程序，支持运行VScode、CLion、Google Chrome、QT Creator、ZCode、Intellij IDEA等Linux版本应用 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E8%9E%8D%E5%90%88%E5%BC%80%E5%8F%91%E5%9B%BE%E5%83%8F%E5%BC%95%E6%93%8E)|

### 7.2 数据库工具

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **Navicat Premium Lite** | 免费数据库统一管理（MySQL / PostgreSQL 等） | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Navicat) |
| **DB Browser for SQLite**（AirBase） | SQLite 数据库可视化管理，支持建库、编辑数据与执行 SQL 查询 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=AirBase)；[开源地址](https://gitcode.com/Andy88/Harmony-SQLiteBrowser) |
| **Queryon for SQLite** | 鸿蒙上一款轻量级数据库管理工具 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Queryon%20for%20SQLite) |
| **数据库管理工具** | 鸿蒙上一款轻量级数据库管理工具 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=%E6%95%B0%E6%8D%AE%E5%BA%93%E7%AE%A1%E7%90%86%E5%B7%A5%E5%85%B7) |
| **SQLNexus** | 鸿蒙上一款专业数据库管理工具 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=SQLNexus) |
| **Redis** | 数据库、缓存以及消息中间件工具 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Redis) |
| **Another Redis Desktop Manager** | 开源的 Redis 桌面管理客户端 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_AnotherRedisDesktopManager) |
| **Beekeeper Studio** | 开源跨平台的 SQL 编辑和数据库管理工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_beekeeper-studio) |
| **pgAdmin** | PostgreSQL 数据库的开源管理和开发平台 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_pgAdmin4) |
| **DbGate** | 开源的跨平台数据库管理工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_dbgate) |
| **CHINER** | 开源的数据库建模工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_chiner) |
| **HeidiSQL** | 本项目参照上游 HeidiSQL 的功能规格，基于 ArkTS+ArkUI 全新原生实现，打造 HarmonyOS PC 平台的…（v1.0.0，GPL-2.0-only） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_HeidiSQL) · [下载](https://hmapp.atomgit.com/apps/60) |
| **DBeaver** | 本项目参照上游 DBeaver 的功能规格，基于 ArkTS+ArkUI 全新原生实现，打造 HarmonyOS PC 平台的开…（v1.0.0，Apache-2.0） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_DBeaver) · [下载](https://hmapp.atomgit.com/apps/70) |


### 7.3 抓包与测试工具

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **Wireshark**（AirShark） | 网络协议分析工具，抓包深度解析数据包，用于网络调试与排障 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=AirShark)；[开源地址](https://gitcode.com/Andy88/Harmony-Wireshark) |
| **MQTTX** | 开源的 MQTT 客户端测试工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_MQTTX) |
| **glogg** | 开源的日志文件查看和分析器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_glogg) |
| **Wireshark** | Read-only mirror of Wireshark's Git repository at https://gitlab…（v1.0.0，GPL-2.0-only） | [仓库](https://github.com/wireshark/wireshark) · [主页](https://www.wireshark.org) · [下载](https://hmapp.atomgit.com/apps/41) |

### 7.4 科学计算与辅助效率工具

| 工具 | 简介 | 下载链接 |
| --- | --- | --- |
| **DevBox** | 面向鸿蒙 PC 的开发者工具集，常用开发小工具与云端开发环境一站式获取 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.develop.opensource.devbox) |
| **MWorks.Syslab** | 同元软控科学计算与系统仿真环境（Julia 内核），数据分析与算法验证 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=com.tongyuan.mworks.syslab.pc) |
| **鸿蒙JSON转对象工具** | JSON 快速转鸿蒙数据类（ArkTS），省去手写样板代码 | [应用市场详情页](https://appgallery.huawei.com/app/detail?id=top.sevenfire.ccjsonzs) |
| **HMOS代码工坊** | 华为官方示例代码库，分类浏览可直接运行的应用案例 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=HMOS%E4%BB%A3%E7%A0%81%E5%B7%A5%E5%9D%8A) |
| **MKLab** | 一款适合学习、科研、工程计算及日常数据处理的应用 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=MKLab) |
| **Gsas2** | GSAS-II 是基于 Python/Fortran 的开源晶体衍射与 Rietveld 精修软件；针对鸿蒙 PC 无法运行 w…（v1.0.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_GSAS-II) · [主页](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_GSAS-II) · [下载](https://hmapp.atomgit.com/apps/19) |
| **RStudio** | 开源 R 语言集成开发环境，采用 Qt Widgets 原生工作区与 ArkTS Stage 宿主进行鸿蒙 PC 适配；通过 H…（v0.1.0，AGPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_rstudio) · [下载](https://hmapp.atomgit.com/apps/20) |
| **PSPP** | 本项目基于上游 GNU PSPP 2.1.2 开展 OpenHarmony（HarmonyOS PC）平台移植适配。GNU PS…（v1.0.1，GPL-3.0-only） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_PSPP) · [下载](https://hmapp.atomgit.com/apps/23) |
| **TamsAnalyzer** | TAMS Analyzer 是面向 macOS 的开源质性研究资料编码与分析工具；针对鸿蒙 PC 无法运行 Cocoa/Nib …（v1.0.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_TAMS-Analyzer) · [下载](https://hmapp.atomgit.com/apps/24) |
| **KiCad** | KiCad 是开源电子设计自动化（EDA）套件。本项目采用ArkTS 应用壳 + XComponent 承载 wxWidgets…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_KiCad) · [下载](https://hmapp.atomgit.com/apps/29) |
| **GeoGebra** | GeoGebra apps (mirror)（v1.6.0，Other） | [仓库](https://github.com/geogebra/geogebra) · [主页](https://www.geogebra.org) · [下载](https://hmapp.atomgit.com/apps/35) |
| **QGIS** | QGIS 是开源地理信息系统软件。本项目采用ArkTS 应用壳 + XComponent 承载 Qt 原生界面，复用 Qt fo…（v1.4.1，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_QGIS) · [下载](https://hmapp.atomgit.com/apps/36) |
| **SciDAVis** | SciDAVis 是开源科学数据绘图与分析软件，提供曲线绘图、数据表拟合与批量图处理。本项目将 SciDAVis 移植到 Har…（v1.0.0，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_SciDAVis) · [下载](https://hmapp.atomgit.com/apps/40) |
| **APE质粒编辑器** | 本项目基于上游ApE开展OpenHarmony平台移植适配。ApE是开源质粒序列编辑工具，支持DNA序列查看、质粒图谱绘制、酶切…（v1.0.0，Other） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_ApE) · [下载](https://hmapp.atomgit.com/apps/65) |
| **SweetHome3D** | 本项目基于上游Sweet Home 3D开展OpenHarmony平台移植适配。Sweet Home 3D是基于Java开发的开…（v1.0.0，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_SweetHome3D) · [下载](https://hmapp.atomgit.com/apps/67) |
| **OpenPLC** | 本项目基于上游OpenPLC_v3开展OpenHarmony平台移植适配。OpenPLC是开源PLC实现方案，支持标准IEC 6…（v1.0.0，GPL-3.0-only） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_OpenPLC) · [下载](https://hmapp.atomgit.com/apps/68) |
| **Optiland** | Optiland 是开源的几何光学设计库（顺序光线追迹）。本项目面向 HarmonyOS PC（2in1 / 平板），将光学设计…（v1.0.0，MIT） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Optiland) · [下载](https://hmapp.atomgit.com/apps/71) |

## 八、编辑器与代码工具

### 8.1 代码编辑器

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Neovim** | 著名编辑器 Vim 的分支，通过更积极的重构使其更易维护和扩展 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_neovim) |
| **Notepad--** | Notepad++ 的开源替代品 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/notepad--_ohos) |
| **MarkText** | 开源的 Markdown 编辑器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_marktext) |
| **electron-markdownify** | 基于 Electron 的轻量开源 Markdown 桌面编辑器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_markdownify) |
| **TeX IDE (based on TeXstudio)** | TexStudio的替代品，基于TexStudio改编和移植 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=TeX%20IDE%20%28based%20on%20TeXstudio%29) |
| **TeXstudio** | TeXstudio 是基于开源项目TeXstudio（https://github.com/texstudio-org/texs…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_TeX_IDE/tree/sideload) · [下载](https://hmapp.atomgit.com/apps/13) |
| **Notepad++** | 开源文本与代码编辑器 Notepad++ 的鸿蒙 PC 适配项目。基于 Qt for OpenHarmony，将 Scintil…（v8.9.11，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_notepad-plus-plus) · [下载](https://hmapp.atomgit.com/apps/38) |
| **TexStudio** | TeXstudioNext 是基于原版TeXstudio源码的LaTeX集成编辑环境实现，主要专注于纯血鸿蒙PC电脑（v1.0.0，MPL-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_TeX_IDE) · [下载](https://hmapp.atomgit.com/apps/47) |

### 8.2 编程辅助工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **AutoHotkey** | 自动化脚本工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_AutoHotkey) |
| **RenderDoc** | 图形 API 调试工具，支持 Vulkan / D3D11 / D3D12 / OpenGL | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_renderdoc) |
| **Luyten** | Java 反编译 GUI 工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Luyten) |
| **HiJson** | JSON 格式化工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_HiJson) |
| **Regexxer** | 开源的图形化搜索和替换工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_regexxer_electron) |
| **jd-gui** | 图形化 Java 反汇编工具，支持跨平台使用 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_JD-GUI) |
| **CopyQ** | 开源的剪贴板管理器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_CopyQ) |
| **hexedit** | 基于开源项目 HexEdit（Windows 经典十六进制编辑器，MIT 协议）https://github.com/strob…（v1.0.0，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_HexEdit/tree/sideload) · [下载](https://hmapp.atomgit.com/apps/3) |
| **Netron** | NeVie 基于Netron进行的鸿蒙适配，是一款开源的神经网络模型可视化工具，支持 ONNX、PyTorch、TensorFl…（v1.0.0，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_NetronNext) · [下载](https://hmapp.atomgit.com/apps/12) |
| **Sourcetrail** | Sourcetrail基于sourcetrail进行鸿蒙适配，是一款免费开源、完全离线的交互式源代码探索工具，专为帮助开发者快速…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_SourcetraiNext) · [下载](https://hmapp.atomgit.com/apps/15) |

## 九、笔记与文档工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Doxywizard** | 基于doxygen源码移植，doxygen的原生替代 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=Doxywizard) |
| **Logseq** | 开源的隐私至上的知识管理和协作平台 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_logseq) |
| **Trilium Notes** | 开源的层级笔记应用 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Trilium) |
| **Nixnote** | Evernote 的开源客户端（NixNote 2） | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_nixnote2_electron) |
| **Xournal** | 开源的笔记和 PDF 标注软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_xournal_electron) |
| **GNOTE便笺** | GNOME 的桌面便签应用 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_gnote_electron) |
| **Anki** | 开源的间隔重复记忆辅助软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Anki) |
| **OnlyOffice** | ONLYOFFICE Desktop Editors 是开源办公套件，覆盖文档、表格与演示。本项目采用ArkTS 应用壳 + X…（v1.0.0，MPL-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_ONLYOFFICE) · [下载](https://hmapp.atomgit.com/apps/27) |
| **Zotero** | Zotero is a free, easy-to-use tool to help you collect, organize…（v1.0.0，Other） | [仓库](https://github.com/zotero/zotero) · [主页](https://www.zotero.org) · [下载](https://hmapp.atomgit.com/apps/31) |
| **LibreOffice** | ibreOffice 向 HarmonyOS（OHOS arm64）移植的构建工程仓库：收录本平台适配补丁、依赖栈与交叉构建配置…（v1.6.0，MPL-2.0） | [仓库](https://gitcode.com/Andy88/Harmony-LibreOffice) · [下载](https://hmapp.atomgit.com/apps/48) |
| **DeckCraft** | DeckCraft 是开源演示文稿工具（Rust 桌面应用）。本项目将 DeckCraft 移植到 HarmonyOS PC，采…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_deckcraft) · [下载](https://hmapp.atomgit.com/apps/51) |
| **GridCraft** | GridCraft 是开源电子表格（Rust + egui/eframe 桌面应用）。本项目将 GridCraft 移植到 Ha…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_gridcraft) · [下载](https://hmapp.atomgit.com/apps/52) |
| **PdfCraft** | PdfCraft 是开源PDF 阅读与编辑器（Rust + egui/eframe 桌面应用）。本项目将 PdfCraft 移植…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_pdfcraft) · [下载](https://hmapp.atomgit.com/apps/55) |
| **WordCraft** | WordCraft 是开源文字处理器（Rust + egui/eframe 桌面应用）。本项目将 WordCraft 移植到 H…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_wordcraft) · [下载](https://hmapp.atomgit.com/apps/59) |
| **Joplin** | 基于 React Native 的笔记与待办应用，经 RNOH（react-native-harmony）桥接移植，按「存储→安…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_joplin) · [下载](https://hmapp.atomgit.com/apps/61) |
| **OBsidian** | Using Obsidian on your HarmonyOS PC or tablet（v1.0.0，Other） | [仓库](https://github.com/HanversionOvO/OHSidian) · [下载](https://hmapp.atomgit.com/apps/63) |

## 十、文件比较与传输工具

### 10.1 文件比较工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **MeldNext (based on Meld)** | 可视化diff工具，比较、合并文件、目录等 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=MeldNext%20%28based%20on%20Meld%29)|
| **Kdiff3** | 开源的差异比较和合并工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_KDiff3) |
| **Meldmerge** | 同 Meld 比较工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_meldmerge_electron) |
| **DiffPDF** | 用于比较两个 PDF 文件差异的开源工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_DiffPDF) |

### 10.2 文件传输工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **LANDrop** | 开源的跨平台局域网文件传输工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_LANDrop) |
| **NitroShare** | 开源的跨平台局域网文件传输工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_NitroShare) |
| **LocalSend** | 开源的跨平台局域网文件传输工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_localsend) |
| **FileZilla** | FileZilla是一款免费开源的FTP客户端软件，支持 HarmonyOS系统，主要用于客户端链接服务端进行数据传输等。（v1.2.4，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/FtpNextClient) · [下载](https://hmapp.atomgit.com/apps/8) |
| **FTP SERVER** | FTP SERVER 是一款轻量级开源 FTP 服务器软件，支持 HarmonyOS 系统，一键部署即可快速共享与管理本地文件。（v1.0.5，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/FtpNextServer) · [下载](https://hmapp.atomgit.com/apps/9) |
| **WinSCP** | 这是面向 HarmonyOS 的原生 ArkTS 客户端工程。原仓库中的 WinSCP C++Builder/MFC 代码只能作…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_winscp) · [下载](https://hmapp.atomgit.com/apps/16) |

## 十一、图片查看与编辑工具

### 11.1 图片查看器

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **gThumb** | GNOME 桌面环境的开源图像查看器和浏览器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_gThumb_electron) |
| **nomacs** | 开源的图像查看器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_nomacs) |
| **Ristretto** | XFCE 桌面环境的图像查看器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_ristretto_electron) |
| **imv** | 开源的轻量级图像查看器，支持 Wayland 和 X11 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_imv_electron) |
| **phototonic** | 开源的图像查看器和管理器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_phototonic) |

### 11.2 图片编辑工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Shotwell** | GNOME 的照片管理器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_shotwell_electron) |
| **PhotoFlare** | 开源的照片编辑器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Photoflare) |
| **Pinta** | 开源的图像编辑和绘图软件（灵感来自 Paint.NET） | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Pinta) |
| **Tesseract** | 开源的 OCR 引擎 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Tesseract) |
| **DrawIO** | DrawIO是一个离线优先的鸿蒙绘图/图表应用,把 draw.io(v31.1.5)移植到 HarmonyOS 原生架构(Ark…（v31.1.5，AGPL-3.0-only） | [仓库](https://gitee.com/kehahn/Graphcraft) · [下载](https://hmapp.atomgit.com/apps/14) |
| **Blender** | BlenderBIM（BlenderBIM Add-on）是 IfcOpenShell 项目旗下的开源 BIM 建模套件，以 I…（v1.0.0，LGPL-3.0-only） | [仓库](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_BlenderBIM) · [下载](https://hmapp.atomgit.com/apps/25) |
| **GIMP** | GIMP 是 GNU 图像处理程序，提供照片修饰、图像合成与绘画等能力。本项目将 GIMP 3.x 移植到 HarmonyOS …（v1.0.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_GIMP) · [下载](https://hmapp.atomgit.com/apps/28) |
| **Darktable** | darktable 是开源摄影后期与 RAW 工作流软件。本项目采用ArkTS 应用壳 + XComponent 承载 GTK …（v1.1.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_darktable) · [下载](https://hmapp.atomgit.com/apps/30) |
| **Inkscape** | 无论你是插画师，设计师，网页设计者还是仅想创作一些矢量图的新手，Inkscape都适合你！ 灵活的绘图工具 支持多种文件格式 强…（v2.2.0，GPL-2.0-only） | [仓库](https://github.com/inkscape/inkscape) · [下载](https://hmapp.atomgit.com/apps/33) |
| **PhotoCraft** | PhotoCraft 是开源照片编辑器（Rust + egui/eframe 桌面应用）。本项目将 PhotoCraft 移植到…（v1.0.0，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_photocraft) · [下载](https://hmapp.atomgit.com/apps/42) |
| **VectorCraft** | VectorCraft 是开源矢量图形设计工具（Rust + egui/eframe 桌面应用）。本项目将 VectorCraf…（v1.0.0，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_vectorcraft) · [下载](https://hmapp.atomgit.com/apps/43) |
| **LightCraft** | LightCraft 是开源无损照片调色工具（Rust + egui/eframe 桌面应用）。本项目将 LightCraft …（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_lightcraft) · [下载](https://hmapp.atomgit.com/apps/50) |
| **FigCraft** | FigCraft 是开源界面设计与原型工具（Rust + egui/eframe 桌面应用）。本项目将 FigCraft 移植到…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_figcraft) · [下载](https://hmapp.atomgit.com/apps/56) |
| **DesignCraft** | DesignCraft 是开源页面排版设计工具（Rust + egui/eframe 桌面应用）。本项目将 DesignCraf…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_designcraft) · [下载](https://hmapp.atomgit.com/apps/57) |
| **CADCraft** | CADCraft 是开源计算机辅助设计工具（Rust + egui/eframe 桌面应用）。本项目将 CADCraft 移植到…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_cadcraft) · [下载](https://hmapp.atomgit.com/apps/58) |
| **Krita** | 大型 Qt+KDE 数字绘画软件，因依赖整套 KDE Frameworks 与众多原生库难直接编译，采用 Qt-for-Harm…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_krita) · [下载](https://hmapp.atomgit.com/apps/69) |

## 十二、视频与音频工具

### 12.1 视频播放与编辑

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Minitube** | 开源的 YouTube 客户端播放器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_Minitube) |
| **MoonPlayer** | 跨平台的开源网络视频播放器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_MoonPlayer) |
| **TupiTube** | 开源的 2D 动画软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_TupiTube) |
| **qjackctl** | 开源的 JACK 音频连接工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_QjackCtl) |
| **Audacity** | Audacity 是一款易于使用的多轨音频编辑和录制软件，主要专注于纯血鸿蒙PC电脑。（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_AudacityNext) · [下载](https://hmapp.atomgit.com/apps/5) |
| **Shotcut** | 开源跨平台视频编辑器（原 mltframework/shotcut，基于 MLT 框架），因 OHOS 仅提供 Qt 5.15、…（v25.06.17，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_Shotcut) · [下载](https://hmapp.atomgit.com/apps/22) |
| **LMMS** | LMMS 是开源数字音乐工作站。本项目采用Qt5 全量移植，ArkTS 应用壳 + XComponent 承载 Qt 界面；已完…（v1.0.0，Other） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_LMMS) · [下载](https://hmapp.atomgit.com/apps/34) |
| **VLC Media Player** | VLC media player - plays everything, runs anywhere. Code here: h…（v1.0.0，GPL-2.0-only） | [仓库](https://github.com/videolan/vlc) · [主页](http://www.videolan.org/vlc) · [下载](https://hmapp.atomgit.com/apps/37) |
| **HandBrake** | HandBrake 是开源视频格式转码工具。本项目采用ArkTS 应用壳 + XComponent 承载 GTK 原生界面，复用…（v1.0.0，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_HandBrake) · [下载](https://hmapp.atomgit.com/apps/44) |
| **OBS Studio** | OBS Studio 是开源录屏与直播推流软件。本项目采用ArkTS 应用壳 + XComponent 承载 Qt 原生界面，复…（v1.0.0，GPL-2.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_OBS-Studio) · [下载](https://hmapp.atomgit.com/apps/45) |
| **Kdenlive** | Kdenlive 是 KDE 开源视频剪辑软件。本项目采用ArkTS 应用壳 + XComponent 承载 Qt/KDE 原生…（v1.6.1，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_kdenlive) · [下载](https://hmapp.atomgit.com/apps/46) |
| **SoundCraft** | SoundCraft 是开源数字音频工作站（Rust + egui/eframe 桌面应用）。本项目将 SoundCraft 移…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_soundcraft) · [下载](https://hmapp.atomgit.com/apps/49) |
| **FilmCraft** | FilmCraft 是开源非线性视频编辑器（Rust + egui/eframe 桌面应用）。本项目将 FilmCraft 移植…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_filmcraft) · [下载](https://hmapp.atomgit.com/apps/53) |
| **EffectCraft** | EffectCraft 是开源动态图形与视频特效工具（Rust + egui/eframe 桌面应用）。本项目将 EffectC…（v3.5.1，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_effectcraft) · [下载](https://hmapp.atomgit.com/apps/54) |

### 12.2 音乐播放器

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **LXMusic** | 开源的轻量级音乐播放器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_LXMusic) |
| **YesPlayMusic** | 开源的音乐播放器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_yesplaymusic) |
| **MuseScore** | MuseScore is an open source and free music notation software. Fo…（v1.4.0，Other） | [仓库](https://github.com/musescore/MuseScore) · [主页](https://musescore.org) · [下载](https://hmapp.atomgit.com/apps/32) |

## 十三、网络与虚拟化工具

### 13.1 网络工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Hoppscotch** | Postman 的开源替代，用于调试、测试 HTTP 接口（REST、GraphQL、WebSocket、MQTT） | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_hoppscotch) |
| **EasyTier** | 开源的简单安全的去中心化组网和内网穿透工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_easytier) |
| **Carnac** | 开源按键操作屏幕显示工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_carnac_electron) |
| **OpenVPN** | 开源OpenVPN鸿蒙化项目（v1.0.0，GPL-2.0-only） | [仓库](https://github.com/pailguo/OvpnLink) · [下载](https://hmapp.atomgit.com/apps/11) |
| **Postwoman** | 开源 API 调试工具（原 Postwoman），用 selfhost-web 静态产物经 Electron 壳以 Web ke…（v1.0.0，MIT） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_hoppscotch) · [下载](https://hmapp.atomgit.com/apps/39) |

### 13.2 虚拟化与兼容层

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **QEMU** | 通用的开源机器模拟器与虚拟化器 | [开源地址](https://github.com/harmoninux/qemu) |
| **WineHua** | 基于 Wine 的 Windows 应用兼容层，用于在非 Windows 系统上运行 Windows 程序 | [开源地址](https://github.com/winehua/WineHua) |

### 13.3 安全与密码管理

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **KeePass** | 免费开源的密码管理器 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_keepass_electron) |
| **KeePassXC** | 密码管理器 KeePass 的现代跨平台分支 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_KeePassXC) |
| **owasp zap** | owasp zap基于OWASP ZAP 2.11.1进行鸿蒙适配，提供拦截代理与断点、手动请求调试、站点爬取、主动/被动漏洞扫…（v1.0.0，Apache-2.0） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_ZaproxyNext/tree/sideload) · [下载](https://hmapp.atomgit.com/apps/7) |

### 13.4 其他实用工具

| 工具 | 简介 | 开源地址 |
| --- | --- | --- |
| **Etcher** | 开源 USB / SD 卡启动盘制作工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_etcher) |
| **Easystroke** | Linux 下的开源鼠标手势识别软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_easystroke_electron) |
| **7-Zip** | 开源的文件压缩和解压工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_7-Zip) |
| **Freeplane** | 基于 FreeMind 的开源思维导图软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_freeplane_electron) |
| **Pencil** | 开源的 GUI 原型设计工具 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_pencil) |
| **TuxPaint** | 面向儿童的开源绘画软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_tuxpaint) |
| **KTouch** | KDE 下的开源打字辅导软件 | [开源地址](https://atomgit.com/OpenHarmonyPCDeveloper/ohos_KTouch) |
| **HexEdit** | 十六进制编辑器 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=HexEdit)|
| **NeViz (based on Netron）** | 基于Netron源码移植，Netron的替代品 | [应用市场下载](https://appgallery.huawei.com/app/search?keyword=NeViz%20%28based%20on%20Netron%EF%BC%89)|
| **Ditto** | Ditto is an extension to the standard windows clipboard. It save…（v1.0.0，GPL-3.0-only） | [仓库](https://gitcode.com/OpenHarmonyPCDeveloper/ohos_Ditto) · [下载](https://hmapp.atomgit.com/apps/18) |




## 十四、说明与建议

1. **应用尝鲜通道**：DevEco Studio 等官方工具目前通过“华为应用市场 > 我的 > 应用尝鲜”分发，普通搜索可能搜不到。
2. **运行环境**：DevEco Studio 鸿蒙电脑版要求 HarmonyOS 7.0 及以上，支持 MateBook Pro / MateBook Fold 非凡大师等机型。
3. **生态现状**：VS Code、JetBrains 系列等桌面 IDE 的鸿蒙原生版本暂未上架，可关注官方后续公告。
4. **链接说明**：三方工具链接来自社区盘点（2025-12），若失效请以应用市场内搜索结果为准。


## 相关资源

- [HarmonyOS 开发者官网](https://developer.huawei.com/consumer/cn/) - 官方文档、SDK 下载与活动公告。
- [HarmonyOS 开发指南](https://developer.huawei.com/consumer/cn/doc/) - 系统性官方开发文档。
- [华为应用市场](https://appgallery.huawei.com/) - 本文所有工具的官方分发渠道。
- [harmony-pc-apps](https://gitcode.com/OpenHarmonyPCDeveloper/harmony-pc-apps) - 鸿蒙 PC 开源应用清单与移植参考。
- [华为开发者社区论坛](https://developer.huawei.com/consumer/cn/forum/) - 鸿蒙开发问题交流与技术讨论。

> 欢迎在评论区补充遗漏的工具与教程，本文持续更新。


## 开源应用索引（hmapp）

- [鸿蒙 PC 开源软件索引（68 款，按类别整理）](hmapp-apps.md) - 数据来自 hmapp.atomgit.com，按开发、数据库、网络、办公、图形、音视频、科学计算等类别整理。
