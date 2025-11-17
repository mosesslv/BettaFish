# BettaFish 外部API依赖

## API依赖概览

BettaFish依赖以下外部API服务：

1. **LLM API**（大语言模型）- 核心AI能力
2. **Tavily API** - 国际新闻搜索
3. **Bocha API** - 多模态内容搜索
4. **Playwright** - 浏览器自动化（间接依赖）

## 1. LLM API（大语言模型）

### 作用
为各个Agent提供智能推理能力，包括：
- 理解用户问题
- 生成搜索策略
- 分析搜索结果
- 生成报告内容
- 主持论坛讨论

### API标准
采用**OpenAI API标准**，兼容多个提供商：

#### 推荐提供商

**1. Kimi (Moonshot AI)**
- 模型：moonshot-v1-128k
- 优势：超长上下文（128k tokens）
- 适用场景：处理大量搜索结果、长文档分析
- 官网：https://platform.moonshot.cn/

**2. Gemini (Google)**
- 模型：gemini-1.5-pro
- 优势：多模态能力强、推理能力优秀
- 适用场景：复杂推理、多模态分析
- 官网：https://ai.google.dev/

**3. DeepSeek**
- 模型：deepseek-chat
- 优势：性价比高、代码能力强
- 适用场景：数据分析、结构化输出
- 官网：https://platform.deepseek.com/

**4. Qwen (阿里通义千问)**
- 模型：qwen-plus, qwen-max
- 优势：中文理解优秀、速度快
- 适用场景：中文舆情分析、关键词优化
- 官网：https://dashscope.aliyun.com/

### API配置

**配置文件**: `.env`

```ini
# QueryEngine LLM配置
QUERY_LLM_API_KEY=your_api_key
QUERY_LLM_BASE_URL=https://api.moonshot.cn/v1
QUERY_LLM_MODEL=moonshot-v1-128k

# MediaEngine LLM配置
MEDIA_LLM_API_KEY=your_api_key
MEDIA_LLM_BASE_URL=https://generativelanguage.googleapis.com/v1beta
MEDIA_LLM_MODEL=gemini-1.5-pro

# InsightEngine LLM配置
INSIGHT_LLM_API_KEY=your_api_key
INSIGHT_LLM_BASE_URL=https://api.deepseek.com/v1
INSIGHT_LLM_MODEL=deepseek-chat

# ReportEngine LLM配置
REPORT_LLM_API_KEY=your_api_key
REPORT_LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
REPORT_LLM_MODEL=qwen-plus

# ForumEngine主持人LLM配置
FORUM_HOST_LLM_API_KEY=your_api_key
FORUM_HOST_LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
FORUM_HOST_LLM_MODEL=qwen-max
```

### API调用示例

```python
from openai import OpenAI

# 初始化客户端（适用于所有OpenAI兼容API）
client = OpenAI(
    api_key=os.getenv("QUERY_LLM_API_KEY"),
    base_url=os.getenv("QUERY_LLM_BASE_URL")
)

# 调用
response = client.chat.completions.create(
    model=os.getenv("QUERY_LLM_MODEL"),
    messages=[
        {"role": "system", "content": "你是一个专业的舆情分析师"},
        {"role": "user", "content": "分析以下新闻..."}
    ],
    temperature=0.7,
    max_tokens=2000
)
```

### 成本估算

以一次完整分析为例（假设使用Kimi）：

| Agent | 调用次数 | 平均Tokens | 成本（元） |
|-------|---------|-----------|----------|
| QueryEngine | 5-10次 | 10k-20k | 0.05-0.15 |
| MediaEngine | 5-10次 | 10k-20k | 0.05-0.15 |
| InsightEngine | 8-15次 | 15k-30k | 0.08-0.20 |
| ReportEngine | 2-3次 | 20k-40k | 0.10-0.25 |
| ForumEngine | 3-5次 | 5k-10k | 0.02-0.06 |
| **总计** | **23-43次** | **60k-120k** | **0.30-0.81** |

注：价格基于2024年市场价格，实际成本因提供商和模型而异。

---

## 2. Tavily API - 国际新闻搜索

### 作用
为QueryEngine提供高质量的新闻搜索能力，专注于：
- 国际新闻报道
- 实时事件追踪
- 权威来源信息
- 深度研究文章

### API特点
- **智能搜索**: AI驱动的搜索结果排序
- **多种搜索类型**: 基础搜索、Q&A、话题搜索等
- **高质量来源**: 过滤低质量网站
- **实时性**: 支持最新新闻获取

### API配置

**配置文件**: `.env`

```ini
TAVILY_API_KEY=your_tavily_api_key
```

### 支持的搜索类型

#### 1. Basic Search（基础搜索）
```python
from tavily import TavilyClient

client = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))

response = client.search(
    query="某品牌新产品发布",
    search_depth="advanced",
    max_results=10
)
```

#### 2. Q&A Search（问答搜索）
```python
response = client.qna_search(
    query="某品牌的市场占有率是多少？"
)
# 返回直接答案
```

#### 3. News Search（新闻搜索）
```python
response = client.search(
    query="某品牌",
    topic="news",
    days=7,  # 最近7天
    max_results=20
)
```

#### 4. Topic Search（话题搜索）
```python
response = client.search(
    query="电动汽车市场",
    topic="general",
    include_domains=["reuters.com", "bloomberg.com"],
    max_results=15
)
```

#### 5. Financial Search（金融搜索）
```python
response = client.search(
    query="某公司股价",
    topic="finance",
    max_results=10
)
```

#### 6. Research Search（研究搜索）
```python
response = client.search(
    query="AI舆情分析技术",
    search_depth="advanced",
    include_answer=True,
    max_results=20
)
```

### API响应格式

```json
{
  "query": "搜索关键词",
  "results": [
    {
      "title": "文章标题",
      "url": "https://example.com/article",
      "content": "文章摘要...",
      "score": 0.95,
      "published_date": "2024-11-17"
    }
  ],
  "answer": "AI生成的答案（仅在include_answer=True时）"
}
```

### 成本估算

| 搜索类型 | 每次成本 | 每月免费额度 |
|---------|---------|------------|
| Basic Search | $0.001/次 | 1000次 |
| Advanced Search | $0.003/次 | 500次 |
| Q&A Search | $0.002/次 | 500次 |

一次完整分析（QueryEngine）约调用5-10次，成本约$0.01-0.03。

### 官方文档
https://docs.tavily.com/

---

## 3. Bocha API - 多模态内容搜索

### 作用
为MediaEngine提供多模态搜索能力，支持：
- 文本内容搜索
- 图片内容识别和搜索
- 视频内容解析和搜索
- 结构化信息卡片提取

### API特点
- **多模态融合**: 同时搜索文本、图片、视频
- **社交媒体优化**: 针对社交媒体内容优化
- **内容理解**: AI理解图片和视频内容
- **实时性**: 支持最新社交媒体内容

### API配置

**配置文件**: `.env`

```ini
BOCHA_API_KEY=your_bocha_api_key
BOCHA_API_BASE_URL=https://api.bochaai.com/v1
```

### 支持的搜索类型

#### 1. Basic Search（综合搜索）
```python
import requests

def bocha_search(query, search_type="basic"):
    url = f"{os.getenv('BOCHA_API_BASE_URL')}/search"
    headers = {
        "Authorization": f"Bearer {os.getenv('BOCHA_API_KEY')}",
        "Content-Type": "application/json"
    }
    data = {
        "query": query,
        "type": search_type,
        "max_results": 20
    }
    response = requests.post(url, headers=headers, json=data)
    return response.json()
```

#### 2. Image Search（图片搜索）
```python
response = bocha_search(
    query="某品牌产品",
    search_type="image"
)
# 返回相关图片及AI分析
```

#### 3. Video Search（视频搜索）
```python
response = bocha_search(
    query="某品牌评测",
    search_type="video"
)
# 返回相关视频及内容摘要
```

#### 4. News Search（新闻搜索）
```python
response = bocha_search(
    query="某品牌",
    search_type="news"
)
# 多模态新闻内容
```

#### 5. Topic Search（话题搜索）
```python
response = bocha_search(
    query="电动汽车",
    search_type="topic"
)
# 话题相关的多模态内容
```

### API响应格式

```json
{
  "query": "搜索关键词",
  "results": [
    {
      "type": "image",
      "url": "https://example.com/image.jpg",
      "source": "小红书",
      "description": "AI生成的图片描述",
      "sentiment": "positive",
      "published_date": "2024-11-17"
    },
    {
      "type": "video",
      "url": "https://example.com/video.mp4",
      "source": "抖音",
      "title": "视频标题",
      "description": "视频内容摘要",
      "duration": 60,
      "views": 10000,
      "sentiment": "neutral"
    },
    {
      "type": "text",
      "content": "文本内容",
      "source": "微博",
      "sentiment": "positive"
    }
  ]
}
```

### 成本估算

| 搜索类型 | 每次成本 | 每月免费额度 |
|---------|---------|------------|
| Basic Search | ¥0.01/次 | 500次 |
| Image Search | ¥0.02/次 | 300次 |
| Video Search | ¥0.03/次 | 200次 |

一次完整分析（MediaEngine）约调用5-10次，成本约¥0.10-0.30。

### 官方文档
https://docs.bochaai.com/

---

## 4. Playwright - 浏览器自动化

### 作用
为MindSpider爬虫系统提供浏览器自动化能力：
- 模拟真实用户行为
- 处理JavaScript动态加载内容
- 绕过简单的反爬机制
- 截图和视频录制

### 安装配置

```bash
# 安装Playwright
pip install playwright

# 安装浏览器
playwright install chromium
```

### 使用示例

```python
from playwright.async_api import async_playwright

async def crawl_page(url):
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto(url)

        # 等待内容加载
        await page.wait_for_selector(".content")

        # 提取内容
        content = await page.content()

        await browser.close()
        return content
```

### 不属于API费用
Playwright是开源软件，无使用费用，但需要：
- 服务器计算资源（运行浏览器）
- 网络带宽

---

## API密钥管理

### 安全最佳实践

1. **使用环境变量**
   - 所有API密钥存储在`.env`文件
   - `.env`文件添加到`.gitignore`
   - 从不在代码中硬编码密钥

2. **最小权限原则**
   - 为每个服务创建独立的API密钥
   - 设置合理的权限范围

3. **定期轮换**
   - 定期更换API密钥
   - 使用密钥管理服务（如AWS Secrets Manager）

4. **监控使用**
   - 监控API调用量
   - 设置用量警报
   - 检测异常使用

### 配置文件示例

**.env文件结构**:
```ini
# 数据库配置
DB_TYPE=postgresql
DB_HOST=localhost
DB_PORT=5432
DB_USER=bettafish
DB_PASSWORD=your_password
DB_NAME=bettafish_db

# QueryEngine配置
QUERY_LLM_API_KEY=sk-xxxxxxxxxxxxx
QUERY_LLM_BASE_URL=https://api.moonshot.cn/v1
QUERY_LLM_MODEL=moonshot-v1-128k
TAVILY_API_KEY=tvly-xxxxxxxxxxxxx

# MediaEngine配置
MEDIA_LLM_API_KEY=xxxxxxxxxxxxx
MEDIA_LLM_BASE_URL=https://generativelanguage.googleapis.com/v1beta
MEDIA_LLM_MODEL=gemini-1.5-pro
BOCHA_API_KEY=bocha-xxxxxxxxxxxxx

# InsightEngine配置
INSIGHT_LLM_API_KEY=sk-xxxxxxxxxxxxx
INSIGHT_LLM_BASE_URL=https://api.deepseek.com/v1
INSIGHT_LLM_MODEL=deepseek-chat

# ReportEngine配置
REPORT_LLM_API_KEY=sk-xxxxxxxxxxxxx
REPORT_LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
REPORT_LLM_MODEL=qwen-plus

# ForumEngine配置
FORUM_HOST_LLM_API_KEY=sk-xxxxxxxxxxxxx
FORUM_HOST_LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
FORUM_HOST_LLM_MODEL=qwen-max

# 其他配置
MAX_RETRIES=3
TIMEOUT=30
LOG_LEVEL=INFO
```

---

## 成本总结

### 单次完整分析成本估算

| 服务 | 成本 | 说明 |
|------|------|------|
| LLM API | ¥0.30-0.81 | 基于Kimi等服务 |
| Tavily API | $0.01-0.03 | 约¥0.07-0.21 |
| Bocha API | ¥0.10-0.30 | 多模态搜索 |
| **总计** | **¥0.47-1.32** | 单次分析 |

### 月度成本估算（基于使用量）

**轻度使用**（10次/天）:
- 每月分析次数：300次
- 月度成本：¥141-396

**中度使用**（50次/天）:
- 每月分析次数：1500次
- 月度成本：¥705-1980

**重度使用**（200次/天）:
- 每月分析次数：6000次
- 月度成本：¥2820-7920

### 成本优化建议

1. **使用免费额度**: Tavily和Bocha都提供免费额度
2. **选择性价比高的LLM**: DeepSeek等性价比高
3. **缓存结果**: 避免重复查询
4. **批量处理**: 减少API调用次数
5. **混合使用**: 简单任务用便宜模型，复杂任务用强模型

---

## API故障处理

### 重试机制

项目内置重试机制（utils/retry_helper.py）:
```python
@retry(max_attempts=3, backoff=2)
def call_api(url, params):
    """
    自动重试配置：
    - 最大尝试3次
    - 指数退避（2秒、4秒、8秒）
    - 记录每次失败
    """
    pass
```

### 降级策略

1. **LLM API失败**:
   - 切换到备用提供商
   - 降级到更简单的模型
   - 返回错误提示给用户

2. **搜索API失败**:
   - 使用缓存结果
   - 切换到备用搜索源
   - 跳过该Agent，继续其他Agent

3. **数据库连接失败**:
   - 重试连接
   - 使用连接池
   - 降级到只读模式

### 监控和告警

建议监控指标：
- API响应时间
- API成功率
- API用量
- 错误率

告警阈值：
- 响应时间 > 5秒
- 成功率 < 95%
- 错误率 > 5%

---

## 总结

BettaFish的外部API依赖设计具有以下特点：

1. **模块化**: 每个Agent可使用不同的LLM提供商
2. **灵活性**: 基于OpenAI标准，易于切换提供商
3. **可靠性**: 内置重试和降级机制
4. **经济性**: 支持多种价格档次的服务
5. **安全性**: 环境变量管理密钥，不暴露在代码中
