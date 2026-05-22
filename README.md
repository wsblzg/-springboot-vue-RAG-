# 窑创未来：柴烧非遗智能生成与数字表达平台

本仓库包含三个部分：

- `vue/`：前端页面，包含非遗展示、3D导览、数字藏品、智能问答与图片辅助鉴赏页面。
- `springboot/`：后端服务，提供用户、藏品、商城、AI问答、图片辅助鉴赏等接口。
- `RAG-Agent/`：柴烧非遗知识库 RAG 服务，用于检索本地资料并生成基于资料的回答。

## 安全说明

仓库已脱敏，不包含真实数据库密码、JWT 密钥、OSS 密钥、讯飞密钥、NVIDIA 密钥、Embedding/LLM 密钥。

请根据以下示例文件自行配置：

- `springboot/.env.example`
- `vue/.env.example`
- `RAG-Agent/.env.example`

不要把真实 `.env`、日志、向量库、模型文件、构建产物提交到仓库。

## 运行方式概览

### Spring Boot

```bash
cd springboot
mvn spring-boot:run
```

或打包：

```bash
mvn -DskipTests package
java -jar target/springboot-0.0.1-SNAPSHOT.jar
```

### Vue

```bash
cd vue
npm install
npm run dev
```

### RAG-Agent

```bash
cd RAG-Agent
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Docker 方式可参考 `RAG-Agent/Docker-README.md`。