# AIDD Platform - 工具栈详细清单

## 化学信息学基础

### RDKit
- **用途**: 分子操作、描述符计算、指纹生成
- **安装**: `conda install -c conda-forge rdkit`
- **GitHub**: https://github.com/rdkit/rdkit
- **官网**: https://www.rdkit.org
- **文献**: J. Chem. Inf. Model. 2006
- **版本**: 2023.9.5

### Open Babel
- **用途**: 化学文件格式转换
- **安装**: `conda install -c conda-forge openbabel`
- **官网**: https://openbabel.org
- **文献**: J. Cheminformatics 2011

### CDK (Chemistry Development Kit)
- **用途**: Java 化学工具包
- **安装**: Maven 依赖
- **官网**: https://cdk.github.io
- **文献**: J. Cheminformatics 2019

---

## 深度学习框架

### DeepChem
- **用途**: 药物发现深度学习库
- **安装**: `pip install deepchem[torch]`
- **官网**: https://deepchem.io
- **GitHub**: https://github.com/deepchem/deepchem
- **文献**: arXiv:1907.08711
- **版本**: 2.7.2

### PyTorch
- **用途**: 深度学习框架
- **安装**: `pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118`
- **官网**: https://pytorch.org
- **文献**: arXiv:1912.01703

### PyTorch Geometric (PyG)
- **用途**: 图神经网络库
- **安装**: `pip install torch-geometric`
- **官网**: https://pytorch-geometric.readthedocs.io
- **GitHub**: https://github.com/pyg-team/pytorch_geometric
- **文献**: arXiv:1903.02428

### DGL (Deep Graph Library)
- **用途**: 图神经网络框架
- **安装**: `pip install dgl torch`
- **官网**: https://dgl.ai
- **文献**: arXiv:2003.02428

---

## 蛋白质结构预测

### ColabFold
- **用途**: 快速蛋白质结构预测
- **安装**: `pip install colabfold`
- **GitHub**: https://github.com/sokrypton/ColabFold
- **文献**: Nature Methods 2022
- **版本**: 1.5.5

### AlphaFold2
- **用途**: 高精度蛋白质结构预测
- **安装**: Docker 部署或源码编译
- **GitHub**: https://github.com/deepmind/alphafold
- **官网**: https://alphafold.ebi.ac.uk
- **文献**: Nature 2021

### ESMFold
- **用途**: 快速蛋白质折叠 (基于语言模型)
- **安装**: `pip install esm`
- **GitHub**: https://github.com/facebookresearch/esm
- **文献**: Science 2023

---

## 分子对接

### AutoDock Vina
- **用途**: 分子对接
- **安装**: `conda install -c conda-forge autodock-vina`
- **官网**: https://autodock.scripps.edu
- **文献**: J. Comput. Chem. 2010

### Uni-Dock
- **用途**: 高通量分子对接 (腾讯 AI Lab)
- **安装**: 源码编译
- **GitHub**: https://github.com/tencent-ailab/Uni-Dock
- **文献**: Nature 2023

### GNINA
- **用途**: 深度学习分子对接
- **安装**: 源码编译
- **GitHub**: https://github.com/gnina/gnina
- **文献**: J. Cheminformatics 2021

---

## 分子生成与优化

### REINVENT
- **用途**: 强化学习分子生成
- **安装**: `pip install reinvent-community`
- **GitHub**: https://github.com/MolecularAI/REINVENT
- **文献**: J. Cheminformatics 2019
- **版本**: 4.0.0

### SyntheMol
- **用途**: 抗生成分子生成
- **安装**: `pip install synthemol`
- **GitHub**: https://github.com/MolecularAI/SyntheMol
- **文献**: Nature 2023

### GuacaMol
- **用途**: 分子生成基准测试
- **安装**: `pip install guacamol`
- **GitHub**: https://github.com/BenevolentAI/guacamol
- **文献**: J. Cheminformatics 2019

---

## 逆合成规划

### AiZynthFinder
- **用途**: 逆合成路线规划
- **安装**: `pip install aizynthfinder`
- **GitHub**: https://github.com/MolecularAI/aizynthfinder
- **文献**: J. Cheminformatics 2020
- **版本**: 4.4.0

### ASKCOS
- **用途**: 合成可行性分析
- **安装**: Docker 部署
- **官网**: https://askcos.mit.edu
- **文献**: Nature Protocols 2022

### RDChiral
- **用途**: 反应模板手性处理
- **安装**: `pip install rdchiral`
- **GitHub**: https://github.com/connorcoley/rdchiral
- **文献**: J. Chem. Inf. Model. 2019

---

## ADMET 预测

### ADMETlab 2.0
- **用途**: ADMET 性质预测
- **安装**: Web API 或本地部署
- **官网**: https://admetmesh.scbdd.com
- **文献**: Nucleic Acids Res. 2022

### SwissADME
- **用途**: 药物相似性预测
- **官网**: http://www.swissadme.ch
- **文献**: Sci. Rep. 2017

### ProTox-II
- **用途**: 毒性预测
- **官网**: https://tox.charite.de
- **文献**: Bioinformatics 2019

---

## 辅助工具

### KNIME
- **用途**: 可视化工作流
- **官网**: https://www.knime.com
- **类型**: 桌面应用

### JupyterLab
- **用途**: 交互式分析
- **安装**: `pip install jupyterlab`
- **官网**: https://jupyter.org

### Streamlit
- **用途**: 快速 Web 应用开发
- **安装**: `pip install streamlit`
- **官网**: https://streamlit.io
- **版本**: 1.29.0

### MLflow
- **用途**: 实验跟踪与模型管理
- **安装**: `pip install mlflow`
- **官网**: https://mlflow.org
- **版本**: 2.9.2

### Weights & Biases
- **用途**: 模型训练监控
- **安装**: `pip install wandb`
- **官网**: https://wandb.ai
- **版本**: 0.16.2

---

## 数据库与存储

### PostgreSQL
- **用途**: 结构化数据存储
- **安装**: `docker run -d postgres:15`
- **官网**: https://www.postgresql.org

### MongoDB
- **用途**: 非结构化数据存储
- **安装**: `docker run -d mongo:7`
- **官网**: https://www.mongodb.com

### Qdrant
- **用途**: 向量相似度搜索
- **安装**: `docker run -d qdrant/qdrant`
- **官网**: https://qdrant.tech
- **GitHub**: https://github.com/qdrant/qdrant

### MinIO
- **用途**: 对象存储 (S3 兼容)
- **安装**: `docker run -d minio/minio server /data`
- **官网**: https://min.io

---

## 部署与监控

### Docker
- **用途**: 容器化
- **官网**: https://www.docker.com

### Kubernetes
- **用途**: 容器编排
- **官网**: https://kubernetes.io

### Prometheus
- **用途**: 监控与告警
- **安装**: `pip install prometheus-client`
- **官网**: https://prometheus.io

### Grafana
- **用途**: 可视化监控
- **安装**: Docker 部署
- **官网**: https://grafana.com

---

## MCP 工具 (Agent Reach)

### mcporter
- **用途**: MCP 路由器
- **安装**: `npm install -g mcporter`
- **版本**: 0.7.3

### xreach-cli
- **用途**: Twitter/X 搜索
- **安装**: `npm install -g xreach-cli`
- **版本**: 0.3.0

### gh CLI
- **用途**: GitHub 命令行工具
- **安装**: `npm install -g gh`
- **官网**: https://cli.github.com
- **版本**: 2.8.9

---

*最后更新*: 2026-03-04  
*版本*: v1.0
