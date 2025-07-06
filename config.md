# 配置说明

## 环境变量配置

请在项目根目录创建 `.env` 文件，内容如下：

```env
# SiliconFlow API配置
SILICONFLOW_API_KEY=your_api_key_here
SILICONFLOW_API_URL=https://api.siliconflow.cn/v1/chat/completions
MODEL_NAME=Qwen/Qwen2-VL-72B-Instruct

# 服务器配置
PORT=3000
```

## 获取API密钥

1. 访问 [SiliconFlow官网](https://siliconflow.cn)
2. 注册并登录账户
3. 在控制台中创建API密钥
4. 将密钥替换上述配置中的 `your_api_key_here`

## 启动步骤

1. 安装依赖：`pip install -r requirements.txt`
2. 配置环境变量：创建 `.env` 文件并填入API密钥
3. 启动应用：`python run.py` 或 `python app.py`
4. 访问：http://localhost:3000 