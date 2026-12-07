# Morgan

面向本地小语言模型的 Windows 桌面聊天应用。通过 llama.cpp 在本机完成推理，提供本地聊天记录、可纠正个性化记忆、自定义人格文件、长上下文摘要、多模型 Profile 配置管理及按需网页搜索。

---

## 界面预览

### 1. 欢迎与快速提问引导
应用采用精致轻量的界面交互设计，提供即开即用的建议提示词，点击即可填充输入框。

![欢迎与快速提问引导](docs/images/empty_light.png)

### 2. 双主题支持（浅色 / 暖深色模式）
支持在设置中自由切换优雅明亮的浅色模式与质感微暖的深色护眼模式。

| 浅色模式 | 暖深色模式 |
| :---: | :---: |
| ![对话界面 - 浅色模式](docs/images/py_light.png) | ![对话界面 - 暖深色模式](docs/images/py_dark.png) |

### 3. 多模型 Profile 配置管理
支持多模型配置管理（Profile 卡片管理），可随时无缝切换不同量化版本或尺寸的模型，直观配置上下文窗口、GPU 卸载层数与输出限制。

![模型管理与配置切换](docs/images/i_settings_tab-model_light_1400.png)

### 4. 紧凑输入栏与快捷交互细节
输入区域采用卡片式布局，内置样式切换、记忆检索、联网搜索开关以及原生流畅的控制按钮。

<div align="center">
  <img src="docs/images/i_chip_light_420.png" width="380" alt="输入栏与快捷控制细节">
  <p><em>输入栏与快捷控制细节（自适应窄屏与弹窗交互）</em></p>
</div>

---

## 主要特性

- **纯本地推理**：通过 `llama.cpp` 原生 Windows 发行版调用 GPU/CPU 进行本地私密推理，数据不出本机。
- **本地记忆与人格**：支持聊天记忆提取与自定义 System Prompt 人格注入，记忆可手动增删纠正，不更新模型权重。
- **上下文预算管理**：动态计算模型上下文窗口占用，长对话自动执行结构化摘要，保证长程交流不超窗。
- **多模型灵活管理**：内置模型 Profile 注册表，桌面直接托管模型生命周期与原子切换。
- **智能按需搜索**：日常闲聊完全本地离线；涉及事实查询或知识缺口时可按需触发单轮网络补查并自动注入上下文。
- **Windows 原生集成**：基于 WebView2 (Edge Chromium) 与 pywebview，资源占用低，启动平滑。

---

## 快速上手

### 运行环境要求
- **系统**：Windows 10 / 11 (x64)
- **运行时组件**：Microsoft Edge WebView2 Runtime
- **Python**：Python 3.12+ 或 3.14（可选自备，支持免安装 portable Python）
- **推理程序**：与本机硬件/显卡兼容的 `llama.cpp` Windows 发行包（放置于 `runtime/llama.cpp/`）
- **模型**：兼容的 GGUF 格式模型（推荐 Qwen2.5-1.5B-Instruct 或 3B，放置于 `models/`）

### 初始化与启动

1. **环境与依赖初始化**：
   ```powershell
   # 创建虚拟环境、安装核心桌面依赖并生成基础配置文件
   .\setup.cmd

   # 如需启用可选的联网搜索功能，附带搜索依赖安装：
   .\setup.cmd -WithSearch
   ```

2. **放置模型与推理文件**：
   - 将 GGUF 模型文件（如 `qwen2.5-1.5b-instruct-q4_k_m.gguf`）放入 `models/` 目录；
   - 将下载解压的 llama.cpp 发行文件（包含 `llama-server.exe` 及相关 DLL）放入 `runtime/llama.cpp/` 目录；
   - 检查 `configs/deployment.json` 或 `configs/model_profiles.json` 确认路径。

3. **启动客户端**：
   ```powershell
   .\desktop.cmd
   ```

> [!TIP]
> 建议直接运行 `desktop.cmd`。桌面客户端具备完整的进程所有权管理，会自动拉起并托管模型推理进程，支持在界面中平滑切换模型与安全退出。

---

## 常用入口与工具

| 入口脚本 | 说明 |
|---|---|
| `desktop.cmd` / `desktop.ps1` | **桌面主入口**：唤起独立客户端窗口并自动托管模型服务 |
| `chatpage.cmd` / `chatpage.ps1` | **本地网页端**：在浏览器中打开聊天交互界面（默认 `http://127.0.0.1:8771/`） |
| `start.cmd` / `stop.cmd` / `status.cmd` | **底层服务控制**：单独控制后端的 llama.cpp 推理进程与查询状态 |
| `scripts/check_source_bundle.py` | **源码完整性检查**：静态检测依赖导入闭包、排除载荷与格式合规性 |

详细技术与隐私规范说明请参阅：
- [安装与运行指南](docs/INSTALL.md)
- [开发与测试规范](docs/DEVELOPMENT.md)
- [本地数据与联网隐私说明](docs/PRIVACY.md)
- [源码组织与裁剪范围](docs/SOURCE_LAYOUT.md)

---

## 源码目录结构

```text
├── configs/                    # 配置模板与结构示例（实际本地配置不上传）
├── docs/                       # 开发、安装、隐私文档与界面预览图
│   └── images/                 # README 预览截图
├── models/                     # 模型存放目录（README 说明，不含权重）
├── runtime/                    # llama.cpp 存放目录（不含二进制）
├── scripts/                    # 配置初始化、服务控制与源码检查脚本
├── src/hermes-lite/
│   ├── hermes_lite/            # 桌面主控、Web 服务、上下文装配与界面资源
│   └── scripts/                # 隔离自动化测试套件与模拟测试桩
├── desktop.cmd                 # 桌面启动入口
├── setup.cmd                   # 依赖环境配置入口
└── README.md
```

---

## 开源协议与第三方声明

本项目自有源码结构请见 [整理范围说明](docs/SOURCE_LAYOUT.md)。第三方组件许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
