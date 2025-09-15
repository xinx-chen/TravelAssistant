# 旅游路线推荐助手 PRD & 技术实现方案

## 一、产品需求文档 (PRD)

### 1.1 产品概述

**产品名称**: TravelRouteAssistant (旅游路线推荐助手)

**产品定位**: 基于AI的智能旅游路线规划平台，为用户提供个性化的旅游路线推荐、实时天气信息、POI推荐和路线优化服务。

**目标用户**: 
- 学生用户
- 普通旅行者

### 1.2 核心功能模块

#### 1.2.1 用户认证模块
- 用户注册/登录
- 用户信息管理
- 历史路线记录

#### 1.2.2 路线规划模块
- 智能路线生成
- 多种出行方式支持（驾车、步行）
- **自定义路线编辑**

#### 1.2.3 推荐模块
- 景点推荐
- 购物场所推荐

#### 1.2.4 天气服务模块
- 实时天气查询
- 天气预报
- 旅行建议

#### 1.2.5 地图展示模块
- 路线可视化
- 实时导航

#### 1.2.6 AI对话模块
- 自然语言路线规划
- 智能问答
- 个性化推荐

#### 1.2.7 导出分享模块
- 路线导出（PDF、图片）

### 1.3 用户故事

1. **作为个人 旅行者**，我希望能够输入目的地和偏好，系统自动为我生成最优观光路线和天气预报，节省路上的时间
3. **作为一个普通旅行者**，我希望能够保存我的旅行路线，和其他同行者共享
4. **作为一个用户**，我希望能够通过自然语言与AI助手对话，获得个性化路线建议

### 1.4 非功能性需求

- **性能**: 路线生成响应时间短
- **可用性**: 系统可用性高
- **安全性**: 用户数据加密存储
- **兼容性**: 支持主流浏览器，响应式设计

## 二、技术实现方案

### 2.1 技术架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   前端 (Vue3)   │    │  后端 (FastAPI)  │    │   外部服务API   │
│                 │    │                 │    │                 │
│ - Vue 3         │◄──►│ - FastAPI       │◄──►│ - 高德地图API   │
│ - Pinia         │    │                 │    │- 天气API       │
│ - Vue Router    │    │ - DeepSeek LLM  │    │ - DeepSeek API  │
│ - antdesignvue  │    │ - JWT Auth      │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   数据库层      │
                    │                 │
                    │ - mysql         │
                    │                 │
                    └─────────────────┘
```

### 2.2 前端技术栈

**核心框架**: Vue 3
**状态管理**: Pinia
**路由管理**: Vue Router
**UI组件库**: Ant Design Vue
**地图组件**: 高德地图 JavaScript API
**构建工具**: Vite
**样式处理**: CSS3 + Sass

**关键组件分析**:
- `RouteInputForm.vue`: 路线输入表单
- `RouteMap.vue`: 地图展示组件
- `RouteTimeline.vue`: 路线时间轴
- `POIList.vue`: POI列表展示
- `WeatherCard.vue`: 天气卡片
- `ExportButton.vue`: 导出功能

### 2.3 后端技术栈

**Web框架**: FastAPI
**数据库**: mysql
**缓存**: Redis
**认证**: JWT
**AI集成**: DeepSeek API

**核心模块分析**:
- `auth.py`: 用户认证路由
- `route.py`: 路线相关API
- `export.py`: 导出功能API
- `deepseek_agent.py`: AI对话代理
- `route_optimizer.py`: 路线优化算法
- `amap.py`: 高德地图服务集成
- `weather.py`: 天气服务集成

### 2.4 数据库设计

```sql
-- 用户表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 路线计划表
CREATE TABLE route_plans (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    title VARCHAR(200) NOT NULL,
    description TEXT,
    start_location JSON NOT NULL,
    end_location JSON NOT NULL,
    waypoints JSON,
    route_data JSON NOT NULL,
    preferences JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- POI表
CREATE TABLE pois (
    id SERIAL PRIMARY KEY,
    route_plan_id INTEGER REFERENCES route_plans(id),
    name VARCHAR(200) NOT NULL,
    category VARCHAR(50),
    location JSON NOT NULL,
    rating DECIMAL(2,1),
    description TEXT,
    images JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2.5 API设计

#### 2.5.1 认证相关API
```
POST /api/auth/register     # 用户注册
POST /api/auth/login        # 用户登录
POST /api/auth/refresh      # 刷新token
GET  /api/auth/profile      # 获取用户信息
```

#### 2.5.2 路线相关API
```
POST /api/routes/generate   # 生成路线
GET  /api/routes           # 获取用户路线列表
GET  /api/routes/{id}      # 获取特定路线详情
PUT  /api/routes/{id}      # 更新路线
DELETE /api/routes/{id}    # 删除路线
POST /api/routes/optimize  # 路线优化
```

#### 2.5.3 POI相关API
```
GET  /api/pois/search      # POI搜索
GET  /api/pois/recommend   # POI推荐
GET  /api/pois/{id}        # POI详情
```

#### 2.5.4 天气API
```
GET  /api/weather/current  # 当前天气
GET  /api/weather/forecast # 天气预报
```

#### 2.5.5 导出API
```
POST /api/export/pdf       # 导出PDF
POST /api/export/image     # 导出图片
POST /api/export/share     # 生成分享链接
```

### 2.6 AI集成方案

#### 2.6.1 DeepSeek集成
```python
# deepseek_agent.py
class DeepSeekAgent:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.client = DeepSeekClient(api_key)
    
    async def generate_route_plan(self, user_input: str, preferences: dict):
        """基于用户输入生成路线规划"""
        prompt = self._build_route_prompt(user_input, preferences)
        response = await self.client.chat_completion(prompt)
        return self._parse_route_response(response)
    
    async def chat_with_user(self, message: str, context: dict):
        """与用户进行对话"""
        prompt = self._build_chat_prompt(message, context)
        response = await self.client.chat_completion(prompt)
        return response
```

#### 2.6.2 路线优化算法
```python
# route_optimizer.py
class RouteOptimizer:
    def __init__(self, amap_service):
        self.amap_service = amap_service
    
    async def optimize_route(self, waypoints: List[dict], preferences: dict):
        """优化路线顺序"""
        # 使用遗传算法或TSP算法优化路线
        optimized_order = self._tsp_optimization(waypoints)
        route_details = await self._calculate_route_details(optimized_order)
        return route_details
    
    def _tsp_optimization(self, waypoints: List[dict]):
        """旅行商问题优化算法"""
        # 实现TSP算法
        pass
```

### 2.7 部署方案

#### 2.7.1 容器化部署
```dockerfile
# 前端Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
FROM nginx:alpine
COPY --from=0 /app/dist /usr/share/nginx/html
```

```dockerfile
# 后端Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### 2.7.2 Docker Compose配置
```yaml
version: '3.8'
services:
  frontend:
    build: .
    ports:
      - "80:80"
    depends_on:
      - backend
  
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/traveldb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: traveldb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### 2.8 性能优化方案

#### 2.8.1 前端优化
- 组件懒加载
- 图片懒加载
- 路由懒加载
- Webpack Bundle分析
- CDN静态资源加速

#### 2.8.2 后端优化
- Redis缓存热点数据
- 数据库连接池
- 异步处理
- API响应压缩
- 数据库索引优化

#### 2.8.3 缓存策略
```python
# 缓存装饰器
from functools import wraps
import redis

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def cache_result(expire_time=3600):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{hash(str(args) + str(kwargs))}"
            cached_result = redis_client.get(cache_key)
            
            if cached_result:
                return json.loads(cached_result)
            
            result = await func(*args, **kwargs)
            redis_client.setex(cache_key, expire_time, json.dumps(result))
            return result
        return wrapper
    return decorator
```

### 2.9 安全方案

#### 2.9.1 认证安全
- JWT Token认证
- Token刷新机制
- 密码加密存储
- API访问限流

#### 2.9.2 数据安全
- SQL注入防护
- XSS攻击防护
- CSRF防护
- 敏感数据加密

### 2.10 监控和日志

#### 2.10.1 日志系统
```python
import logging
from logging.handlers import RotatingFileHandler

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s %(levelname)s %(name)s %(message)s'
)

# 文件日志
file_handler = RotatingFileHandler(
    'app.log', maxBytes=10485760, backupCount=5
)
logging.getLogger().addHandler(file_handler)
```

#### 2.10.2 性能监控
- API响应时间监控
- 数据库查询性能
- 内存使用监控
- 错误率统计

## 三、开发计划

### 3.1 开发里程碑

**Phase 1 (2周)**: 基础架构搭建
- 前后端项目初始化
- 数据库设计和创建
- 基础认证功能

**Phase 2 (3周)**: 核心功能开发
- 路线规划功能
- 地图集成
- POI推荐

**Phase 3 (2周)**: AI功能集成
- DeepSeek API集成
- 智能对话功能
- 路线优化算法

**Phase 4 (2周)**: 完善和优化
- 天气服务集成
- 导出功能
- 性能优化

**Phase 5 (1周)**: 测试和部署
- 功能测试
- 性能测试
- 生产环境部署

### 3.2 技术风险评估

**高风险**:
- 第三方API稳定性
- AI模型响应质量
- 大量并发处理

**中风险**:
- 地图数据准确性
- 路线优化算法效果
- 用户体验一致性

**低风险**:
- 基础CRUD功能
- 用户认证
- 前端界面开发

这个方案为您的旅游路线推荐助手提供了完整的产品规划和技术实现路径。您可以根据实际需求调整优先级和功能范围。