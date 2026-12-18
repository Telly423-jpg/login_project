# 简易全栈用户登录系统（Localhost 本地演示版）

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/github-repo-blue?logo=github)

这是一个基于 **Python (Flask)** 与原生 **HTML/CSS** 构建的轻量级本地 Web 登录演示项目。项目专为本地开发与入门学习设计，完整展示了从前端表单收集数据、后端处理请求、安全哈希加密到本地文件持久化存储的基础全栈工作流。

---

## ✨ 核心功能

* **简洁的前端界面**：使用原生 HTML5 与 CSS3 构建居中的卡片式登录界面，包含基础的表单必填项校验。
* **本地化数据存储**：后端自动检测并创建 `user_data` 文件夹，将每次提交的记录按时间戳追加保存至本地文本文件中。
* **安全密码加密**：采用 `Werkzeug` 提供的哈希加密算法（`generate_password_hash`）对密码进行不可逆加密处理，避免明文存储带来的安全隐患。
* **本地人机验证（可选）**：支持接入 Cloudflare Turnstile 测试密钥，在 `localhost` 环境下模拟前端验证与后端 Token 校验流程。

---

## 🛠️ 技术栈

* **后端框架**：Python 3 / Flask
* **前端技术**：HTML5 / CSS3
* **安全组件**：Werkzeug Security（密码哈希） / Cloudflare Turnstile（可选测试集成）

---

## 📂 目录结构

```text
login_project/
├── app.py              # Flask 后端主程序（路由、加密与文件写入逻辑）
├── README.md           # 项目说明文档
├── user_data/          # 本地数据存储目录（运行后自动生成）
│   └── accounts.txt    # 加密后的用户提交记录
└── templates/          # 前端模板目录（名称固定）
    └── login.html      # 登录页面视图
```

---

## 🚀 本地运行指南

### 1. 克隆或下载项目
确保你的电脑上已安装 Python 3，并进入项目根目录 `login_project/`。

### 2. 安装依赖
打开终端（命令行），运行以下命令安装 Flask：

```bash
pip install flask
```

*(注：如果你在代码中启用了 Cloudflare Turnstile 验证测试，请额外安装 `requests` 库：)*

```bash
pip install requests
```

### 3. 启动本地服务器
在终端中运行主程序：

```bash
python app.py
```

看到终端输出 `Running on http://127.0.0.1:5000` 即表示启动成功。

### 4. 访问与测试
1. 打开浏览器，访问 `http://127.0.0.1:5000` 或 `http://localhost:5000`。
2. 输入任意测试用户名与密码，点击提交按钮。
3. 回到项目文件夹，查看自动生成的 `user_data/accounts.txt` 文件，即可看到带有时间戳和加密密码的保存记录。

---

## ⚠️ 安全与使用声明

* 本项目仅用于 **Localhost 本地环境** 下的前后端交互学习与基础安全编码演示。
* 请勿在未配置 HTTPS、专业数据库（如 MySQL / PostgreSQL）及完整会话鉴权机制的情况下，直接将此项目部署至公网生产环境。

