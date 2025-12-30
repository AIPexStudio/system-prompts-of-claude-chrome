# Claude Chrome 系统提示词和工具定义

[English README](README.md) | [中文版 README](README.zh.md)

本仓库包含 Claude Chrome 的系统提示词和工具定义，Claude Chrome 是一个网页自动化助手。

> 📖 **Claude for Chrome 是如何工作的**：详细了解 Claude Chrome 的工作原理，请参阅 [Claude for Chrome 是如何工作的](https://www.claudechrome.com/zh/blog/how-claude-chrome-works)。

## 📁 项目结构

```
.
├── system/          # 系统提示词
└── tools/          # 工具定义（JSON 格式）
```

## 📝 系统提示词

系统提示词位于 `system/` 目录：

- **[prompt-1.txt](system/prompt-1.txt)** - 主要系统提示词，包含安全规则、行为指令和浏览器自动化指南
- **[prompt-2.txt](system/prompt-2.txt)** - 平台特定信息（Mac 系统、键盘快捷键）
- **[prompt-3.txt](system/prompt-3.txt)** - 浏览器标签页使用说明和最佳实践
- **[prompt-4.txt](system/prompt-4.txt)** - 轮次回答开始指令

## 🛠️ 工具

工具定义位于 `tools/` 目录。每个工具都在单独的 JSON 文件中定义：

### 页面读取与导航
- **[read_page.json](tools/read_page.json)** - 获取页面元素的无障碍树（Accessibility Tree）表示
- **[find.json](tools/find.json)** - 使用自然语言查询查找页面元素
- **[get_page_text.json](tools/get_page_text.json)** - 从页面提取原始文本内容
- **[navigate.json](tools/navigate.json)** - 导航到指定 URL 或浏览器历史记录

### 交互与自动化
- **[computer.json](tools/computer.json)** - 鼠标和键盘交互，以及截图功能
- **[form_input.json](tools/form_input.json)** - 在表单元素中设置值
- **[javascript_tool.json](tools/javascript_tool.json)** - 在页面上下文中执行 JavaScript 代码

### 标签页管理
- **[tabs_create.json](tools/tabs_create.json)** - 创建新的浏览器标签页
- **[tabs_context.json](tools/tabs_context.json)** - 获取标签页的上下文信息

### 媒体与文件
- **[upload_image.json](tools/upload_image.json)** - 上传图片到文件输入框或拖放目标
- **[gif_creator.json](tools/gif_creator.json)** - 录制并导出浏览器操作为动画 GIF

### 调试与监控
- **[read_console_messages.json](tools/read_console_messages.json)** - 读取浏览器控制台消息
- **[read_network_requests.json](tools/read_network_requests.json)** - 读取 HTTP 网络请求信息

### 实用工具
- **[resize_window.json](tools/resize_window.json)** - 调整浏览器窗口尺寸

### 自定义工具
- **[update_plan.json](tools/update_plan.json)** - 更新并向用户展示计划以获取批准
- **[turn_answer_start.json](tools/turn_answer_start.json)** - 标记一轮响应的开始

## 📖 使用方法

每个工具文件都包含完整的 JSON 定义，包括：
- `name`: 工具标识符
- `description`: 工具的功能描述
- `input_schema`: 参数及其类型
- 其他元数据（如 `type`、`cache_control`）

系统提示词文件包含 Claude Chrome 助手的指令和指南。

## 🔗 相关资源

本仓库可作为以下内容的参考：
- 系统提示词结构和内容
- 工具定义模式
- 浏览器自动化能力

