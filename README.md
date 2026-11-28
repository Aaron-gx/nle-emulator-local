# 物联网仿真实训教学平台 · 本地部署包

把一套物联网仿真实训教学平台部署到本机运行，**不依赖校园网**。
包含前端应用、自建后端、教学素材三部分，开箱即用。

---

## 快速开始

### 方式一：发布包（推荐，无需装任何环境）

到 [Releases](https://github.com/Aaron-gx/nle-emulator-local/releases) 下载
`nle-platform-vX.Y.Z-win64.zip`（当前版本 v1.0.1），解压后**双击包内的
`物联网仿真平台.exe`**：

- 首次运行自动建库并导入数据
- 服务就绪后自动打开浏览器
- 默认账号 `local-admin / local-admin`（无需配置）

### 方式二：源码运行

需要 **Node.js 22 或更高**（用到内置 `node:sqlite`，无需额外安装数据库）。

```powershell
# 1. 配置账号
Copy-Item .env.example .env
#    编辑 .env，填写 NLE_USER / NLE_PASS（本地登录用）

# 2. 启动（首次会自动建库并导入数据）
.\start.ps1

# 3. 浏览器打开
#    教学平台  http://127.0.0.1:8090/training/
#    仿真平台  http://127.0.0.1:8090/emulator/
#    通行证    http://127.0.0.1:8090/account/
```

`start.ps1` 会同时启动：

- **后端** `127.0.0.1:8091` —— 业务接口与数据（SQLite）
- **前端** `127.0.0.1:8090` —— 三个应用的静态服务，并把接口请求转发到后端

端口被占用时会自动顺延；换端口用 `.\start.ps1 -Port 9000`。

### 默认账号

| 场景 | 账号 | 密码 |
|---|---|---|
| 发布包首次启动（包内没有 `.env`） | `local-admin` | `local-admin` |
| 源码方式、已配置 `.env` | `NLE_USER` 的值 | `NLE_PASS` 的值 |

- 一套账号三个应用通用（教学平台 / 仿真平台 / 通行证），角色是**管理员（老师）**
- 改密码：编辑 `.env` 的 `NLE_PASS` 后执行 `cd backend; node import.mjs`，
  会同步更新管理员密码（改完重启服务生效）
- 密码在 `backend/data/platform.db` 的 users 表中**明文存储**，本包只面向
  本机/局域网使用，不要直接暴露到公网
- 内置的 6 个学生账号未配置手机号，而登录按手机号查库，因此**默认无法登录**；
  需要学生视角时，给 `users` 表对应记录补上 `phone` 字段即可（密码为 `student`）

---

## 能做什么

| 功能 | 说明 |
|---|---|
| 教学平台 | 任务、题库、成绩、统计 |
| 题库 | 5332 道题，含单选/多选/判断/填空，可作答与判分 |
| 仿真平台 | 画布式电路与物联网设备仿真，设备拖拽、连线、仿真运行；支持导入任意 `.N2V` 工程包（真实解密） |
| 教学素材 | 课件文档、实操视频、仿真工程、示例源码 |
| 账号体系 | 本地签发与校验，不依赖外部服务 |

**仿真运行需要额外的桌面助手**（见下节）。

---

## 需要另外准备的两样

本地部署包不含它们，请按需自备：

### 1. 桌面助手（仿真功能的前提）

仿真平台画布中的设备拖拽、连线与仿真运行，由本机的一个独立进程负责，
浏览器通过 `ws://127.0.0.1:6600` 与它通信。

未安装时仿真平台会提示"未安装或未打开桌面仿真助手"，**此时仿真实验无法运行**，但其余功能正常。

安装包：`NLEEmulatorClientAssistant.exe`（厂商提供，约 32 MB）。
双击安装并启动后，仿真功能即可使用。

### 2. 文档渲染服务（可选）

在线预览 Office / PDF 课件需要 [kkFileView](https://github.com/kekingcn/kkFileView)。
本包只含其前端页面，不含渲染后端。若需预览课件：

```powershell
docker run -d -p 8012:8012 keking/kkfileview
```

不需要预览文档时可以忽略。

---

## 目录结构

```
site/                前端应用（教学平台 / 仿真平台 / 通行证 / 文档预览）
site_readable/       反格式化后的前端源码，便于二次开发
backend/             后端服务
  ├─ server.mjs      API 服务
  ├─ auth.mjs        登录态签发与校验
  ├─ db.mjs          数据库结构
  ├─ import.mjs      数据导入
  ├─ n2v.mjs         .N2V 工程包解密/加密
  ├─ verify.mjs      接口自检（30 项）
  ├─ offline-test.mjs 离线自检（17 项）
  └─ cleanup.mjs     运行时数据清理
server/serve.mjs     静态服务与接口转发
launcher/            一键启动器（Node SEA 打包为独立 exe，见 launcher/README.md）
assets/              厂商桌面助手安装包（不入库，需自备，见上）
data/                业务数据与教学素材
tools/               构建与迁移脚本（反格式化、可移植素材、CDP 等）
start.ps1            一键启动（源码方式）
OFFLINE.md           离线部署与换机迁移说明
```

### 架构

前后端分离，两个 Node 进程，HTTP 通信：

```
浏览器
  │
  ▼
8090  server/serve.mjs     静态文件 + 反向代理 + 登录态桥接
  │
  ▼  /training-server/* /emulator-server/* /gateway/*
8091  backend/server.mjs   纯 API 服务 + SQLite
```

仿真功能的设备通信不经过这两层：浏览器直连本地桌面助手
`ws://127.0.0.1:6600`（厂商组件）。

---

## 配置说明

`.env` 由 `.env.example` 复制而来，各项含义：

| 变量 | 说明 |
|---|---|
| `NLE_USER` / `NLE_PASS` | 本地登录账号与密码（不配置时建库默认 `local-admin` / `local-admin`，见「默认账号」） |
| `S_PORT` / `B_PORT` | 前端 / 后端端口 |
| `NLE_LOCAL` / `NLE_BACKEND` | 前端访问地址 / 后端地址 |

`.env` 已被 gitignore，不会进入版本库。

---

## 教学素材

`data/assets/` 内含随包提供的教学素材：

```
课件      章节教学文档（.docx）
视频      实操演示视频（.mp4）
源码      编码练习示例（.cs）
案例      项目案例包（.zip）
说明      实训连线说明（.html）
```

**仿真工程文件（`.N2V`）可直接导入**：在仿真平台工具栏选择文件即可，
后端使用前端内置的密钥做真实解密（见 `backend/n2v.mjs`），导入哪个文件
就载入哪个工程。`data/assets/` 已附带数个示例工程（克隆仓库时被
gitignore，可从发布包获取）。早期的 `backend/data/n2v/` 明文库机制已废弃。

**版权提示**：这些素材著作权归原平台/院校所有，本包仅用于个人离线学习。
请勿公开传播或用于商业用途。

---

## 自检

```powershell
cd backend
node verify.mjs           # 接口契约自检，应全部通过
node offline-test.mjs     # 断网自检：上游不可达时整站仍可运行
```

`offline-test.mjs` 会临时使用 8095/8096 端口，结束后自动释放。

---

## 已知限制

- 文档预览需要额外的 kkFileView 后端（见上）
- 仿真运行需要桌面助手（见上）
- 代码编译类实训依赖厂商在线编译服务，离线环境不可用
- 课程目录结构未包含（素材以文件形式提供）
- 云平台（ndp.nlecloud.com）**下行控制不可用**：仿真固件内的设备密钥是
  厂商默认值，与你在云端注册设备的 SecretKey 不一致时，云端不会下发
  `$#CTLO` 控制指令（上传与"在线"状态不受影响）。对齐密钥后即可恢复
- 内置学生账号未配置手机号，默认只有 `.env`（或首次建库的
  `local-admin`）管理员可以登录

---

## 环境要求

- Windows
- 方式一（发布包）：免装 Node，解压即用
- 方式二（源码）：Node.js ≥ 22
- 现代浏览器（Chrome / Edge）
