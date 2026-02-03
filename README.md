# WorkMark - 工作时间管理工具

## 项目概述

**WorkMark** 是一款基于 Web 的轻量级工作时间管理工具，采用纯前端技术实现，无需服务器支持。该工具可以帮助用户轻松记录和管理工作时间、考勤打卡等信息。

### 主要特性

- ✅ **纯前端实现** - 无需服务器，数据存储在浏览器本地
- ✅ **多数据存储支持** - 优先使用 IndexedDB，兼容 Cookie 存储
- ✅ **灵活的表格定制** - 支持自定义字段和项目列
- ✅ **多种导出格式** - 支持 CSV、Excel XML 和 XLSX 格式导出
- ✅ **响应式设计** - 适配桌面端和移动端设备
- ✅ **离线可用** - 完全离线运行，保护隐私数据

## 技术架构

### 核心技术栈
- **HTML5/CSS3** - 页面结构和样式
- **JavaScript (ES6+)** - 核心业务逻辑
- **IndexedDB** - 本地数据持久化存储
- **DOM Parser API** - XML 数据解析
- **SheetJS** - Excel 文件生成支持

### 文件结构
```
src/
├── index.html          # 主页入口
├── create.html         # 工作表创建页面
├── mark.html           # 工作表管理和编辑页面
├── libs/
│   └── xlsx.full.min.js # Excel处理库
```

## 功能说明

### 1. 主页面 (index.html)
- 提供三个主要功能入口：打卡、打开工作表、创建新工作表
- 简洁美观的界面设计，支持响应式布局

### 2. 创建工作表 (create.html)
- 自定义工作表名称
- 选择预设字段（日期、时间、周序、周期、数据、备注等）
- 支持添加自定义字段
- 数据本地存储（IndexedDB优先）

### 3. 工作表管理 (mark.html)
- 加载和切换不同工作表
- 签到功能（自动填充当前日期时间）
- 手动添加和编辑记录
- 记录删除功能
- 多种格式导出（CSV、Excel）
- 日期范围筛选和导出
- 工作表删除功能

## 安装和使用

### 本地部署
1. 克隆或下载项目代码
2. 直接在浏览器中打开 [index.html](file://d:\123_softs\WorkMark\src\index.html)
3. 无需安装任何依赖，即可使用全部功能

### 数据存储机制
- 优先使用浏览器的 IndexedDB 进行数据持久化
- 向后兼容 Cookie 存储机制
- 支持数据迁移（从 Cookie 迁移到 IndexedDB）

## 浏览器兼容性

- ✅ Chrome / Chromium (推荐)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ⚠️ 部分功能在较老浏览器中可能受限

## 导出功能

### 支持的导出格式
1. **CSV** - 标准逗号分隔值格式
2. **Excel XML** - Microsoft Excel XML 格式
3. **XLSX** - 现代 Excel 格式（需要 SheetJS 库）

### 导出方式
- 直接下载到本地
- 移动端分享功能
- Android WebView 特殊支持

## 开发说明

### 代码特点
- 无外部依赖（除 SheetJS 库外）
- 使用现代 JavaScript 特性
- 面向对象编程思想
- 注释完善的代码结构

### 自定义扩展
- 可根据需要修改字段类型
- 支持添加新的日期格式处理
- 可扩展更多导出格式

## 许可证

### MIT License

Copyright (c) 2023 WorkMark Project

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 致谢

- 感谢 SheetJS 项目提供的 Excel 处理能力
- 感谢开源社区的各种技术支持

## 更新日志

- **v1.0** - 初始版本，实现了基本的工作表管理和导出功能

---

*该项目完全开源，欢迎贡献代码和提出建议！*