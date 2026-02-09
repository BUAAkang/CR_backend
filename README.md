# CR-Backend: 需求文档处理后端系统

## 项目概述

CR-Backend 是一个专为 MEMS（微机电系统）需求管理而设计的智能化文档处理系统。基于 Flask 框架构建，该系统提供完整的需求文档生命周期管理解决方案，包括文档解析、需求树构建、标准化验证和结构化导出等核心功能。

### 主要特性
- 🔄 **自动化文档解析**: 支持 Word/文本文档的智能解析和结构化处理
- 🌳 **层级需求树构建**: 基于文档标题层级自动构建需求依赖关系
- ✅ **标准化合规验证**: 集成附录J标准，确保需求文档符合行业规范
- 📊 **多格式导出支持**: 提供 JSON 等多种格式的需求数据导出功能

## 项目文件树结构

```
CR_backend/
├── README.md                   # 项目说明文档
├── 功能.md                     # 功能需求设计文档
├── config.py                   # 应用配置文件
├── run.py                      # 应用启动入口文件
├── app/                        # 主应用包
│   ├── __init__.py            # Flask应用初始化，配置应用实例
│   ├── routes/                 # 路由模块目录
│   │   ├── __init__.py        # 路由注册，将所有蓝图注册到应用
│   │   ├── export.py          # 需求导出接口，提供JSON格式需求导出功能
│   │   ├── parse.py           # 文档解析接口，解析文档并构建需求树
│   │   ├── upload.py          # 文件上传接口，处理文档上传和存储
│   │   └── validate.py        # 需求验证接口，基于附录J进行合规性验证
│   ├── services/              # 业务逻辑服务层（待实现）
│   ├── static/                # 静态资源目录（待使用）
│   ├── templates/             # 模板文件目录（待使用）
│   └── utils/                 # 工具函数目录（待实现）
├── appendices/                # 附录文件存储目录（用于存储验证规则）
├── uploads/                   # 上传文件存储目录
└── venv/                      # Python虚拟环境目录
```

## 核心功能

### 1. 文档上传功能 (`upload.py`)
- 支持 `.txt` 和 `.docx` 格式文件上传
- 自动生成文档ID，支持文档类型标记
- 文件安全验证和本地存储

### 2. 文档解析功能 (`parse.py`)
- 基于 `python-docx` 库解析Word文档
- 自动识别标题层级（Heading 1, 2, 3...）
- 构建层级化需求树结构
- 支持文本内容提取和分类

### 3. 需求验证功能 (`validate.py`)
- 基于MEMS标准附录J进行合规性检查
- 逐项验证需求是否符合规范
- 支持大模型调用进行智能验证
- 返回详细的验证结果和改进建议

### 4. 需求导出功能 (`export.py`)
- 导出结构化的JSON格式需求
- 保持需求间的层级关系
- 支持批量需求数据处理

## 技术栈

### 核心框架
- **Flask 2.3.3**: 现代化轻量级Web框架，提供RESTful API支持
- **Werkzeug 2.3.7**: WSGI工具库，增强Web服务功能
- **Flask Blueprint**: 模块化路由管理，支持大型应用架构

### 文档处理引擎
- **python-docx 0.8.11**: 专业级Word文档解析库
- **lxml 4.9.3**: 高性能XML/HTML解析器
- **chardet 5.2.0**: 智能文本编码检测

### 网络与集成
- **requests 2.31.0**: HTTP客户端库，支持大模型API调用
- **Flask-CORS 4.0.0**: 跨域资源共享支持

### 生产环境支持
- **gunicorn 21.2.0**: 高性能WSGI服务器
- **JSON/UTF-8**: 标准化数据交换和中文支持

## 项目依赖

本项目的完整依赖列表详见 [requirements.txt](requirements.txt) 文件。

### 核心依赖
- **Flask 2.3.3**: Web框架核心
- **python-docx 0.8.11**: Word文档处理
- **requests 2.31.0**: HTTP客户端

### 生产环境依赖
- **gunicorn 21.2.0**: WSGI应用服务器
- **Flask-CORS 4.0.0**: 跨域支持

### 快速安装
```bash
pip install -r requirements.txt
```

## 快速开始

### 📋 环境要求
- Python 3.8 或更高版本
- pip 包管理器
- 2GB 可用磁盘空间

### 🚀 一键部署

#### 1. 克隆项目并准备环境
```bash
# 进入项目目录
cd CR_backend

# 创建Python虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 升级pip到最新版本
python -m pip install --upgrade pip
```

#### 2. 安装项目依赖
```bash
# 安装所有依赖包
pip install -r requirements.txt
```

#### 3. 初始化项目结构
```bash
# Windows:
if not exist uploads mkdir uploads
if not exist appendices mkdir appendices

# macOS/Linux:
mkdir -p uploads appendices
```

#### 4. 启动开发服务器
```bash
# 方式1: 直接运行主文件
python run.py

# 方式2: 使用Flask CLI（推荐）
set FLASK_APP=run.py
set FLASK_ENV=development
flask run

# 或在 Unix 系统:
export FLASK_APP=run.py
export FLASK_ENV=development
flask run
```

#### 5. 验证部署
访问 `http://localhost:5000` 确认服务正常运行。

### 🔧 生产环境部署
```bash
# 使用 gunicorn 启动生产服务
gunicorn -w 4 -b 0.0.0.0:5000 --timeout 120 run:app
```

## 🔌 API 接口文档

> **基础URL**: `http://localhost:5000`  
> **Content-Type**: `application/json`  
> **编码**: `UTF-8`

### 1. 文件上传
```
POST /upload
Content-Type: multipart/form-data

参数:
- file: 文件对象（.txt或.docx）
- file_type: 文档类型（如"需求规格说明"）

响应:
{
  "doc_id": "生成的文档ID",
  "filename": "原文件名",
  "file_type": "文档类型",
  "filepath": "存储路径"
}
```

### 2. 文档解析
```
POST /parse
Content-Type: application/json

参数:
{
  "doc_id": "文档ID"
}

响应:
{
  "requirement_tree": {
    "id": "root",
    "name": "文档名称",
    "children": [...]
  }
}
```

### 3. 需求验证
```
POST /validate
Content-Type: application/json

参数:
{
  "doc_id": "文档ID"
}

响应:
{
  "validation_results": [
    {
      "id": "需求ID",
      "name": "需求名称",
      "result": true/false,
      "reason": "验证说明",
      "parent_id": "父节点ID"
    }
  ]
}
```

### 4. 需求导出
```
POST /export
Content-Type: application/json

参数:
{
  "doc_id": "文档ID"
}

响应:
{
  "export_file": "导出文件名",
  "requirements": [
    {
      "id": "需求ID",
      "title": "需求标题",
      "description": "需求描述",
      "parent_id": "父需求ID"
    }
  ]
}
```

## 开发指南

### 代码结构设计模式
- **蓝图模式**: 使用Flask Blueprint进行模块化开发
- **配置分离**: 将配置信息独立到 `config.py`
- **RESTful API**: 遵循REST架构设计原则

### 扩展开发
1. **services层**: 在 `app/services/` 目录下实现业务逻辑
2. **utils层**: 在 `app/utils/` 目录下添加工具函数
3. **大模型集成**: 在验证功能中集成ChatGPT/Claude等API

### 数据库集成（计划中）
- 文档元数据存储
- 验证结果持久化
- 用户权限管理

## 配置说明

### `config.py` 配置项
- `UPLOAD_FOLDER`: 上传文件存储目录
- `APPENDICES_FOLDER`: 附录文件存储目录
- `ALLOWED_EXTENSIONS`: 允许的文件扩展名
- `SECRET_KEY`: Flask应用密钥（生产环境需修改）
- `DEBUG`: 调试模式开关

### 生产环境配置
```python
# config.py 生产环境配置
SECRET_KEY = 'your-production-secret-key'
DEBUG = False
UPLOAD_FOLDER = '/var/www/cr-backend/uploads'
```

## 部署指南

### Docker 部署（推荐）
```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 5000

CMD ["python", "run.py"]
```

### 传统部署
```bash
# 使用 gunicorn 生产服务器
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 run:app
```

## 📈 项目开发状态

### ✅ 已完成功能
| 功能模块 | 完成状态 | 说明 |
|---------|---------|------|
| Flask应用框架 | ✅ 完成 | 基础架构搭建完毕 |
| 文件上传接口 | ✅ 完成 | 支持多格式文件上传 |
| 文档解析引擎 | ✅ 完成 | Word/文本解析功能 |
| 需求树构建 | ✅ 完成 | 层级结构自动生成 |
| 验证框架 | ✅ 完成 | 基础验证逻辑实现 |
| 需求导出 | ✅ 完成 | JSON格式数据导出 |

### 🚧 开发中功能（优先级排序）
| 功能模块 | 优先级 | 预期完成时间 | 负责人 |
|---------|--------|-------------|--------|
| 附录J规则引擎 | 🔥 高 | 2周内 | 开发团队 |
| 大模型API集成 | 🔥 高 | 3周内 | 开发团队 |
| 错误处理系统 | ⚡ 中 | 4周内 | 开发团队 |
| 数据库集成 | ⚡ 中 | 6周内 | 开发团队 |
| 用户认证系统 | 💡 低 | 8周内 | 开发团队 |
| Web前端界面 | 💡 低 | 10周内 | 前端团队 |

### ⚠️ 已知问题与风险
- **性能问题**: 大文档解析时间较长，需要异步处理优化
- **安全性**: 文件上传缺少安全检查，需要添加恶意文件检测
- **稳定性**: 验证逻辑为模拟实现，需要接入真实的大模型API
- **扩展性**: 当前架构需要重构以支持高并发访问

## 开发团队

- **负责人**: 龙星宇（后端实现）
- **顾问**: 仝羽翔、康宇翔（技术指导）

## 许可证

本项目为内部开发项目，暂未开源。

## 联系方式

如有问题或建议，请联系开发团队进行线上讨论。

---

*最后更新时间: 2026年2月9日*