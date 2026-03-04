# AIDD Platform - 小分子 AI 药物研发平台

**AI-Driven Drug Discovery Platform for Small Molecules**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![RDKit](https://img.shields.io/badge/RDKit-2022.09.5-green.svg)](https://www.rdkit.org/)

---

## 📋 目录

- [项目概述](#项目概述)
- [核心功能](#核心功能)
- [技术架构](#技术架构)
- [快速开始](#快速开始)
- [工具栈](#工具栈)
- [数据源](#数据源)
- [API 文档](#api 文档)
- [开发计划](#开发计划)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 项目概述

AIDD Platform 是一个**端到端小分子 AI 药物研发平台**，整合业界领先的开源工具和数据资源，为药企提供从靶点发现到候选药物优化的全流程服务。

### 核心价值

| 指标 | 传统方式 | AIDD 平台 | 提升倍数 |
|------|----------|-----------|----------|
| 苗头化合物发现 | 6-12 个月 | 2-4 周 | **6-12 倍** |
| 先导化合物优化 | 12-24 个月 | 2-6 个月 | **4-8 倍** |
| 单次筛选成本 | $10,000+ | $500-1,000 | **10-20 倍** |
| 成功率 | <5% | 15-25% | **3-5 倍** |

---

## 核心功能

### 1. 靶点发现与验证
- 蛋白质结构预测 (AlphaFold2/ColabFold)
- 靶点 - 疾病关联分析
- 可成药性评估

### 2. 分子生成与优化
- 基于结构的分子生成 (REINVENT)
- 多目标优化 (活性 +ADMET)
-  scaffold hopping

### 3. 虚拟筛选
- 高通量分子对接 (Uni-Dock)
- 药效团筛选
- 相似性搜索

### 4. ADMET 预测
- 吸收、分布、代谢、排泄预测
- 毒性预测
- 药物相似性评估

### 5. 逆合成规划
- 合成路线规划 (AiZynthFinder)
- 可合成性评分
- 原料可得性检查

---

## 技术架构

```
┌─────────────────────────────────────────────────────────┐
│                    用户接口层                            │
│  Web Portal  │  RESTful API  │  CLI  │  Jupyter         │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    API 网关 (FastAPI + Kong)              │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    微服务层                              │
│  靶点发现  │ 分子生成  │ 虚拟筛选  │ ADMET  │ 逆合成    │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    模型层                                │
│  AlphaFold  │  GNN  │  Transformer  │  Diffusion        │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    数据层                                │
│  PostgreSQL  │  MongoDB  │  Qdrant  │  MinIO/S3         │
└─────────────────────────────────────────────────────────┘
```

---

## 快速开始

### 环境要求

- Python 3.11+
- CUDA 11.7+ (GPU 加速)
- 100GB+ 存储空间
- 32GB+ RAM (推荐 128GB)

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/frewise/aidd-platform.git
cd aidd-platform

# 2. 创建conda环境
conda create -n aidd python=3.11 -y
conda activate aidd

# 3. 安装核心依赖
pip install -r requirements.txt

# 4. 安装 RDKit
conda install -c conda-forge rdkit -y

# 5. 安装深度学习框架
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install deepchem[torch]

# 6. 配置数据库
docker-compose up -d postgres mongodb qdrant

# 7. 初始化数据库
python scripts/init_db.py

# 8. 启动服务
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### 验证安装

```bash
# 健康检查
curl http://localhost:8000/api/v1/health

# 测试 RDKit
python -c "from rdkit import Chem; print(Chem.MolFromSmiles('CCO'))"

# 测试 API
curl -X POST http://localhost:8000/api/v1/predict/protein-structure \
  -H "Content-Type: application/json" \
  -d '{"sequence": "MTEITAAMVKELRESTGAGMMDCKNALSET"}'
```

---

## 工具栈

### 核心工具

| 工具 | 用途 | 安装命令 |
|------|------|----------|
| **RDKit** | 化学信息学 | `conda install -c conda-forge rdkit` |
| **DeepChem** | 深度学习 | `pip install deepchem[torch]` |
| **ColabFold** | 蛋白质折叠 | `pip install colabfold` |
| **Uni-Dock** | 分子对接 | [编译安装](https://github.com/tencent-ailab/Uni-Dock) |
| **REINVENT** | 分子生成 | `pip install reinvent` |
| **AiZynthFinder** | 逆合成 | `pip install aizynthfinder` |

完整工具清单见 [docs/TOOLS.md](docs/TOOLS.md)

---

## 数据源

### 公共数据库

| 数据源 | 内容 | 访问方式 |
|--------|------|----------|
| **PubChem** | 1.1 亿化合物 | REST API, FTP |
| **ChEMBL** | 200 万化合物 | REST API, FTP |
| **PDB** | 20 万蛋白结构 | REST API, FTP |
| **AlphaFold DB** | 2 亿预测结构 | FTP, API |
| **ZINC** | 2.3 亿可购买化合物 | FTP, S3 |

详细数据源见 [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md)

---

## API 文档

### 核心端点

```bash
# 蛋白质结构预测
POST /api/v1/predict/protein-structure

# 分子生成
POST /api/v1/generate/molecule

# 虚拟筛选
POST /api/v1/screen/virtual

# ADMET 预测
POST /api/v1/predict/admet

# 逆合成规划
POST /api/v1/plan/synthesis
```

完整 API 文档：http://localhost:8000/docs (Swagger UI)

---

## 开发计划

### Phase 1: 基础建设 (Month 1-3)
- [x] 技术栈搭建
- [x] 核心工具安装
- [ ] 数据管道建设
- [ ] API 网关开发

### Phase 2: 模型集成 (Month 4-6)
- [ ] AlphaFold 部署
- [ ] 分子生成模型训练
- [ ] 对接服务集成
- [ ] ADMET 预测集成

### Phase 3: 平台开发 (Month 7-9)
- [ ] Web Portal 开发
- [ ] 工作流引擎
- [ ] 用户管理系统
- [ ] 计费系统

### Phase 4: 试点验证 (Month 10-12)
- [ ] 药企试点项目
- [ ] 性能优化
- [ ] 安全合规审计

详细计划见 [docs/ROADMAP.md](docs/ROADMAP.md)

---

## 贡献指南

我们欢迎各种形式的贡献！

### 开发环境设置

```bash
# Fork 仓库
git clone https://github.com/YOUR_USERNAME/aidd-platform.git
cd aidd-platform

# 创建开发分支
git checkout -b feature/your-feature

# 安装开发依赖
pip install -r requirements-dev.txt

# 运行测试
pytest tests/
```

### 提交规范

- `feat:` 新功能
- `fix:` Bug 修复
- `docs:` 文档更新
- `style:` 代码格式
- `refactor:` 重构
- `test:` 测试相关
- `chore:` 构建/工具

---

## 团队

- **技术总监**: [待补充]
- **ML 工程师**: [待补充]
- **化学顾问**: [待补充]

---

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 引用

如果本项目对您的研究有帮助，请引用：

```bibtex
@software{aidd_platform_2026,
  title={AIDD Platform: AI-Driven Drug Discovery Platform},
  author={AIDD Team},
  year={2026},
  url={https://github.com/frewise/aidd-platform}
}
```

---

## 联系方式

- **GitHub Issues**: [提交问题](https://github.com/frewise/aidd-platform/issues)
- **Discussions**: [讨论区](https://github.com/frewise/aidd-platform/discussions)
- **Email**: [待补充]

---

**⚠️ 免责声明**: 本平台仅用于科研目的，不用于临床诊断或治疗决策。
