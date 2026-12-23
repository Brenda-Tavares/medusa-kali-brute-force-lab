# 使用 Medusa 和 Kali Linux 模拟密码暴力破解

> 受控的网络安全学习实验：记录密码攻击概念与防御实践。
> [English](README.md) · [Português](README_PT.md) · [简体中文](README_ZH.md)

**作者：** [Brenda Tavares](https://github.com/Brenda-Tavares) · **课程：** DIO 与 Santander Academy 合作的网络安全项目 · **最后更新：** 2026-12-22

本仓库记录网络安全学习项目中已完成的实践练习。练习在自有的 Kali Linux 和 Metasploitable 2 虚拟机之间，通过隔离且获准的实验网络开展，内容包括服务发现、FTP 身份验证测试、DVWA 登录表单，以及 SMB 枚举和身份验证测试。该项目用于教学，旨在说明弱凭据的风险及其防护措施，而不是针对真实系统。

> **授权与安全。** 仅在自有系统或已获得明确授权的系统上进行密码审计练习。将易受攻击的虚拟机置于隔离的 host-only 网络中，测试前确认目标地址，不要将这些技术用于公共系统或第三方系统。

---

## 1. 问题

过短、重复使用、容易猜测或仍为默认值的密码，可能使服务容易受到重复登录尝试的影响。猜中密码可能导致数据暴露或进一步访问。暴力破解会自动化大量密码尝试；密码喷洒则使用少量常见密码尝试多个账户。这两种方式都说明，身份验证不能只依赖密码，还需要额外防护。

网络安全教育需要让学习者切实理解这些风险，同时避免危及真实系统或人员。挑战在于：在刻意设置为易受攻击的环境中观察其机制，只记录可验证的内容，并将练习与有效的防护措施联系起来。

## 2. 实验设计思路

这些练习在作者自己的 VirtualBox 虚拟机中完成，并使用挑战说明中建议的 host-only 网络：

1. 检查 Kali Linux 和 Metasploitable 2 的网络接口，并确认目标在实验网络中的地址。
2. 检查目标连通性并探测选定服务。
3. 在课程的 FTP 和 DVWA 练习中使用 Medusa，并使用规模较小、专门准备的候选列表。
4. 枚举 SMB 信息，在实验环境中测试提供的 SMB 账户候选项，并使用 `smbclient` 检查访问情况。
5. 谨慎记录结果，区分已验证的访问与仅在请求或笔记中观察到的值。

此处描述的所有测试均针对实验目标 `192.168.56.102`，没有针对公共系统或第三方系统。Kali 中显示的回环地址 `127.0.0.1/8` 属于本地接口，并非目标地址。

## 3. 解决方案

本项目记录的是受控实验练习，不提供生产环境安全工具或可直接运行的攻击工作流。刻意易受攻击的目标有助于研究弱凭据和重复身份验证尝试如何导致账户暴露。

练习内容包括 FTP 身份验证测试及客户端访问验证、在浏览器网络工具中观察 DVWA 登录请求，以及 SMB 枚举和身份验证测试。现有截图记录了 Metasploitable 2 的网络接口及其实验网络地址，可用于说明网络配置，但本身不能证明某次身份验证成功。

练习录像可通过 [Google Drive](https://drive.google.com/drive/folders/1DR3Z3qh0YfBT88LteLwmYL-iKjKIdKOB?usp=sharing) 查看。以下结果仅限于练习记录中明确报告的内容；未提供输出或明确成功信息时，本 README 不推断结果。

### 测试记录与观察结果

| 练习 | 执行内容 | 根据现有记录可以说明的内容 |
|---|---|---|
| 网络与服务检查 | 检查连通性，并对 `192.168.56.102` 的 21、22、80、445 和 139 端口进行服务版本探测 | 已执行检查，但未提供输出，因此本文不声称连通性或服务版本检查的具体结果。 |
| FTP | 使用 Medusa 测试候选用户名和密码，随后使用 FTP 客户端检查访问 | 记录中报告并验证的凭据为 `msfadmin` / `msfadmin`。 |
| DVWA | 打开 `192.168.56.102/dvwa`，并在浏览器 Network 面板中检查登录请求 | 记录将 `msfadmin` / `1233456` 和 `admin` / `password` 列为请求中的值，但无法证明其中哪一组（如果有）成功通过身份验证。 |
| SMB 枚举 | 运行 `enum4linux` 并将输出保存为 `enum4_output.txt` | 记录提到密码 `123456`，但未将其关联到具体账户，也未提供枚举输出。 |
| SMB 身份验证与验证 | 使用 Medusa 测试候选用户名和密码列表，并在 `smbclient` 中使用 `msfadmin` 检查 SMB 访问 | 提供的记录显示在密码提示处输入了 `msfadmin`。由于未提供客户端输出，本文不声称身份验证或共享列表成功。 |

**术语说明：**记录中的 SMB Medusa 测试同时提供了用户名列表和密码列表。这描述的是对候选组合的测试；这本身并不等同于通常所说的“密码喷洒”，后者是将少量选定密码应用于多个账户。因此，本文将该活动称为 SMB 身份验证测试，不声称已获得密码喷洒结果。

### 学习目标

- 从概念上说明暴力破解与密码喷洒的区别。
- 认识弱密码、重复使用的密码或默认密码如何增加账户风险。
- 理解 Kali Linux、Medusa、SMB、Metasploitable 2 和 `smbclient` 在受控学习练习中的作用。
- 规划范围有限且获得授权的测试，并记录测试范围、观察结果和局限性。
- 提出防护建议，例如使用强且唯一的密码、多因素认证（MFA）、限制尝试频率、账户锁定或限速、监控以及限制网络访问。
- 通过结构清晰的 GitHub 项目，负责任地交流技术工作。

### 防御视角

组织可以通过要求使用唯一且足够强的密码和 MFA、限制重复认证尝试、检测异常登录模式、停用未使用的账户与服务，以及将 SMB 和其他管理服务限制在可信网络中来降低风险。选择和调整控制措施时应谨慎：过于激进的锁定策略本身也可能影响服务可用性，而不完整的日志会增加攻击检测难度。

## 4. 实验范围与证据

| 项目 | 范围 |
|---|---|
| 学习环境 | Kali Linux 和 Metasploitable 2 虚拟机 |
| 虚拟化与网络 | VirtualBox；实验用 host-only 网络 |
| 实验目标 | `192.168.56.102`（Metasploitable 2） |
| 测试的服务与应用 | FTP 登录、DVWA 和 SMB |
| 发现与枚举工具 | Nmap 服务版本扫描；`enum4linux` |
| 身份验证测试与验证工具 | Medusa；FTP 客户端；`smbclient` |
| 当前可用的图像证据 | Metasploitable 2 网络接口截图 |

### 网络接口证据

下图展示了项目提供的 Metasploitable 2 控制台输出。图中 `eth0` 接口地址为 `192.168.56.102/24`；使用前请在虚拟机中确认当前地址，因为地址可能会变化。

![Metasploitable 2 网络接口](screenshots/metasploitable-network-interface.png)

录像存储在 Google Drive 中，不在本仓库内。能否访问取决于该文件夹的共享权限。上方测试记录依据练习笔记整理；不会仅凭录像推断其他结果。

## 5. 工具与概念

| 组件 | 在学习场景中的作用 |
|---|---|
| Kali Linux | 安全测试工作站 |
| Metasploitable 2 | 用于隔离实验的刻意易受攻击目标 |
| VirtualBox | 运行实验虚拟机 |
| Host-only 网络 | 将连接范围限制在主机和实验虚拟机之间 |
| Medusa | FTP、DVWA 和 SMB 练习中使用的身份验证测试工具 |
| SMB | 本练习研究其枚举与身份验证的网络文件共享协议 |
| `smbclient` | 用于检查 SMB 访问的客户端 |
| 字典列表 | 为获准练习准备的少量候选用户名或密码 |
| DVWA | 用于登录表单练习的刻意易受攻击 Web 应用 |

练习笔记还提到需要了解 Spring，但明确将其与已执行的测试区分开；它不属于本实验结果。

## 6. 项目结构

```text
.
├── README.md                         # 英文项目文档
├── README_PT.md                      # 葡萄牙语项目文档
├── README_ZH.md                      # 简体中文项目文档
└── screenshots/
    └── metasploitable-network-interface.png  # Metasploitable 2 网络接口截图
```

## 7. 开始学习练习

本仓库记录已完成的练习，不包含安装脚本、凭据字典文件或可直接运行的身份验证测试工作流。

1. 阅读课程资料和下方列出的官方文档。
2. 在 VirtualBox 中准备 Kali Linux 和 Metasploitable 2，并使用隔离的 host-only 网络。
3. 确认目标是预期的实验虚拟机，并记录其当前地址。
4. 将任何测试列表限制在获准的实验环境中；不要使用真实或泄露的凭据。
5. 记录每项测试的范围、条件、工具输出和验证证据。
6. 谨慎解释结果。请求中观察到的值并不能证明身份验证成功，测试未成功也不能证明服务安全。
7. 练习结束后，移除或停用实验环境中的易受攻击服务。

本 README 概述了测试及报告的结果，但不发布可直接复制执行的身份验证尝试步骤。笔记中未明确确认的结果均标记为未确定。

## 8. 课程背景

本练习是 DIO 与 Santander Academy 合作的网络安全项目中的一个模块。该项目涵盖人工智能基础、Linux、虚拟机、网络、网络安全、Kali Linux、Medusa 和 Python 等主题。课程的整体介绍还提到漏洞分析、渗透测试、恶意软件演示、中间人攻击概念、防御实践以及最终项目 GuardAI。这些内容属于课程整体范围，并非本仓库声称已交付的内容。

Santander 加速项目被描述为预备课程，内容涉及审查借助 AI 创建的应用、识别安全问题、架构弱点和运营风险。本 README 仅聚焦 Medusa 与 Kali Linux 项目模块。

## 9. 资源

### 课程资料

- [使用 Medusa 和 Kali Linux 创建密码暴力破解攻击 — 课件](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

### 官方及项目文档

- [Kali Linux](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa 文档](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap 参考指南](https://nmap.org/book/)

### GitHub 与 Markdown

- [GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [GitHub Certification 学习指南](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [GitHub 文档](https://docs.github.com/)
- [GitHub Markdown 语法](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## 10. 局限性与负责任的结果解读

- 受控实验环境无法代表所有真实网络或身份验证配置。
- 在刻意设置为易受攻击的虚拟机上测试成功，并不能证明其他系统也存在相同漏洞。
- 测试未成功并不能证明服务安全；结果取决于账户状态、配置、网络条件和测试范围。
- 截图仅记录网络接口地址，并不能证明身份验证成功。
- 笔记中记录的 DVWA 请求值并未被明确认定为已验证成功的凭据。
- 提到 `123456` 的 SMB 枚举记录没有指出对应账户。
- 笔记未包含 SMB 客户端输出，因此不声称 SMB 身份验证或共享枚举成功。
- 本项目是教学文档，不是渗透测试报告或安全认证。

练习的目标是理解风险并改进防护，同时确保所有测试均获得授权、处于隔离环境中并得到妥善记录。
