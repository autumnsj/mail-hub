# Mail Hub (纯本地跨平台桌面邮箱管理器)

> 🌐 **官方网站**：[https://autumnsj.github.io/mail-hub/](https://autumnsj.github.io/mail-hub/)
> 📦 **最新安装包下载**：[GitHub Releases (Windows / macOS)](https://github.com/autumnsj/mail-hub/releases/latest)

基于 **Electron 30 + React 18 + TypeScript + Ant Design 5 + Tiptap** 纯本地重构的跨平台桌面应用。**独立原生窗口运行（非网页），数据 100% 保存在本地电脑，完美支持 Windows 与 macOS！**

---

## 🌟 核心功能一览

1. **统一发件与收件配置 (SMTP & IMAP)**
   - 快捷预设填充主流邮箱参数（QQ邮箱、163网易、Gmail、腾讯企业邮、阿里企业邮、AWS SES 等）。
   - **双向真实连通性测试**：一键发送测试邮件测试 SMTP 发信，一键验证 IMAP 登录。
   - **每日配额防封**：设置单日最大发信量，跨天自动清零，超限自动熔断切换其他发件箱。

2. **多邮箱智能分摊群发 (逐封独立发送 + 抖动防封)**
   - **100% 逐封独立投递**：虽然是批量任务，但底层严格按每封信单独进行 SMTP 投递，**收件人互不可见**，杜绝被判定为垃圾群发，保护客户隐私与送达率。
   - **完全可配置的防封抖动延时**：
     - **随机抖动范围自由配置**：支持设置最短与最长间隔（如 3.0 ~ 8.0 秒随机浮动），打破机械发送规律，模拟真人操作；
     - **连续批次深度大休眠保护**：支持配置“每连续发送 N 封（如 10 封），强制深度休眠 M 秒（如 30~60 秒）”，完美绕开邮件服务商的每小时峰值频控；
     - **失败换箱重试**：单封邮件若因偶然网络原因失败，可配置自动换下一个发件箱重试 1~2 次。
   - **实时动态流水追踪**：任务大厅实时显示当前正在向哪个收件人发送、正在使用的发件箱名称、当前随机抖动休眠倒计时，并支持在任务中途随时“调速/修改抖动参数”。

3. **收件箱与一键快捷回复 (Inbox & Reply)**
   - 多邮箱聚合收取邮件，支持按指定邮箱筛选。
   - **只读协议保护**：采用 IMAP 只读模式收取，不改变您在其他客户端的已读状态。
   - **一键快捷回复**：阅读邮件时一键点击“回复”，系统自动带入发件人、生成 `Re: 主题` 并自动引用原邮件正文，挑选任意发件箱即可直接发出。

4. **单封即时发送 (Single Send)**
   - 自由挑选发件箱，直接撰写富文本并即时精准发出。

5. **所见即所得富文本编辑 (Tiptap Rich Editor)**
   - 标题、加粗、斜体、删除线、列表、超链接、图片与 HTML 源码双向查看。
   - **动态变量个性化插值**：支持插入 `{name}`（收件人称呼）、`{email}`（收件人邮箱）、`{date}`（当前日期）、`{datetime}` 等，发送时自动替换。

6. **联系人与大文本批量导入**
   - 群组分类管理，支持大文本直接粘贴批量导入（自动识别 `abc@qq.com`、`张三,zhangsan@domain.com`、`李四 <lisi@test.com>` 并自动去重）。

7. **配置与数据一键导入导出 (换机与迁移)**
   - **发件箱配置导出/导入**：在发件箱管理页面一键唤起系统文件对话框，将已有的所有发件箱（SMTP、IMAP、授权码密码、限额等）导出为标准 JSON 配置文件；换新电脑或在 Windows 上可一键“导入配置”，秒级同步所有邮箱，无需逐个重新配置。
   - **全量数据备份与恢复**：在工作台概览中支持一键导出完整数据备份（发件箱、群组、联系人、邮件模板），并支持一键恢复。

8. **任务调度大厅与明细监控**
   - 实时进度条与成功/失败数统计，支持**随时暂停、恢复、终止**。
   - 逐封邮件明细日志：清晰记录每封邮件分别是由**哪个发件箱**发出的、发送时间、状态及具体报错信息。

---

## 📧 AWS SES 发信配置（仅发信）

mail-hub 可以将 **Amazon SES** 作为纯 SMTP 发件箱接入；SES 本身不提供 IMAP 收件箱，因此收信需另配真实邮箱账号。

### 前置条件

1. 在 AWS SES 中完成发信域名的验证（如 `example.com`），并配置好 DKIM。
2. 账号处于 **Production（生产模式）**，否则只能向已验证地址发信。
3. 进入 AWS 控制台 **SES → SMTP settings → Create SMTP credentials**，创建并保存：
   - **SMTP Username**
   - **SMTP Password**

### 在 mail-hub 中添加

点击「添加常规邮箱配置」→ 快捷预设选择「AWS SES (587/仅发信)」，然后按实际信息填写：

| 配置项 | 填写内容 |
| :--- | :--- |
| 邮箱地址 (From Email) | 已验证域名下的地址，如 `support@example.com` |
| SMTP 地址 | `email-smtp.us-east-1.amazonaws.com`（按实际区域替换 `us-east-1`） |
| 端口 | `587`（SSL 关闭，STARTTLS）或 `465`（SSL 开启） |
| 登录账号 | **SMTP Username**（不是邮箱地址） |
| 授权码 / 密码 | **SMTP Password** |
| 开启此账号收信功能 | **关闭**（SES 没有 IMAP） |
| 单日上限 | 按 SES 账号配额填写（如生产模式 `50000`） |

保存后可用「连通测试」向自己的收件邮箱发送一封测试邮件验证。

### 收信与回复说明

- SES 与 Cloudflare Email Routing 均不提供 IMAP 收件箱，不能作为 mail-hub 的收信账号直接登录。
- 可将域名邮件转发到 Gmail / QQ / 企业邮等真实邮箱，在 mail-hub 中添加该邮箱的 IMAP 收信；阅读邮件点击「回复」时，在「选用发件邮箱」中选择 SES 发件箱，即可用 SES 域名地址回复。
- 回复由 SES 直接发出，不会出现在 Gmail/QQ 等原收件邮箱的“已发送”中，仅保存在 mail-hub 本地发送记录。
- AWS SES 的收信能力（SES Receiving）只会投递到 S3 / Lambda / SNS，当前版本未接入。

---

## 🚀 本地开发与启动

在项目根目录下：

### 1. 启动桌面应用开发环境
```bash
npm run dev
```
> Vite 会同时编译 Electron 主进程与渲染进程，并**自动弹出原生的桌面应用程序窗口**，支持热重载（HMR）！

---

## 📦 打包生成 Windows / macOS 安装包

本项目使用纯 JS/TS 方案（nodemailer + imapflow + mailparser），**零 C++ 原生编译依赖**，无论是 Mac 还是 Windows 均可秒级一键打包！

### 打包 Windows 版本 (.exe)
```bash
npm run build:win
```
> 将在 `release/` 目录下生成：
> - **Windows 安装包**：`MailHub Setup 1.0.0.exe` (支持自定义安装目录、自动生成桌面快捷方式)
> - **免安装便携绿色版**：`MailHub 1.0.0.exe` (双击即用)

### 打包 macOS 版本 (.dmg / .app)
```bash
npm run build:mac
```
> 将在 `release/` 目录下生成 macOS 的 `.dmg` 安装镜像与可执行程序。

---

## 💾 本地数据存储位置

所有发件箱账号、收件邮件、联系人、模板与发送流水日志完全保存在本地，不经过任何云端服务器：
- **Windows**：`%APPDATA%\mail-hub-desktop\mail_hub_data.json`
- **macOS**：`~/Library/Application Support/mail-hub-desktop/mail_hub_data.json`
