# LLMchatbot开发文档

## 环境搭建

## 创建vue3项目

```bash
# 使用Vite创建Vue3项目
npm create vue@latest LLMchatbot

# 选择环境
Vue Router
Pinia
Eslint
Prettier

#到项目目录，安装依赖
npm install
```

安装依赖

```bash
# 安装核心依赖
npm install vue-router@4 pinia axios ant-design-vue

# 安装markdown相关依赖
npm install marked highlight.js
```

## 项目结构搭建

**项目目录结构**：

```bash
src/
├── components/
│   ├── Sidebar.vue      # 侧边栏组件
│   ├── Content.vue      # 对话内容区
│   ├── MessageItem.vue      # 消息项组件
│   └── MarkdownRenderer.vue # Markdown渲染组件
├── stores/
│   ├── chat.js             # 聊天状态管理
│   └── api.js              # API状态管理
├── utils/
│   ├── api.js              # API封装
│   ├── storage.js          # 本地存储工具
│   └── markdown.js         # Markdown工具
├── views/
│   └── ChatView.vue        # 主聊天页面
└── App.vue
```

## 状态管理（Pinia）

### 1、创建聊天状态管理chat.js

```js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useChatStore = defineStore('chat', () => {
  // 状态
  const conversations = ref([])
  const currentConversationId = ref(null)
  const messages = ref([])
  const isLoading = ref(false)

  // 计算属性
  const currentConversation = computed(() => {
    return conversations.value.find(conv => conv.id === currentConversationId.value)
  })

  const currentMessages = computed(() => {
    return messages.value.filter(msg => msg.conversationId === currentConversationId.value)
  })

  // 方法
  const createConversation = () => {
    const newConv = {
      id: Date.now().toString(),
      title: '新对话',
      createdAt: new Date(),
      updatedAt: new Date()
    }
    conversations.value.unshift(newConv)
    currentConversationId.value = newConv.id
    return newConv
  }

  const addMessage = (message) => {
    const newMessage = {
      id: Date.now().toString(),
      conversationId: currentConversationId.value,
      content: message.content,
      role: message.role, // 'user' or 'assistant'
      timestamp: new Date()
    }
    messages.value.push(newMessage)
    return newMessage
  }

  const updateMessage = (messageId, content) => {
    const message = messages.value.find(msg => msg.id === messageId)
    if (message) {
      message.content = content
    }
  }

  const deleteConversation = (convId) => {
    conversations.value = conversations.value.filter(conv => conv.id !== convId)
    messages.value = messages.value.filter(msg => msg.conversationId !== convId)
    if (currentConversationId.value === convId) {
      currentConversationId.value = conversations.value[0]?.id || null
    }
  }

  const setCurrentConversation = (convId) => {
    currentConversationId.value = convId
  }

  return {
    conversations,
    currentConversationId,
    messages,
    isLoading,
    currentConversation,
    currentMessages,
    createConversation,
    addMessage,
    updateMessage,
    deleteConversation,
    setCurrentConversation
  }
})
```

**作用：**

- 管理所有聊天对话和消息
- 跟踪当前活跃的对话
- 提供对话和消息的 CRUD 操作

### 2、创建API状态管理api.js

```js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useApiStore = defineStore('api', () => {
  const apiKey = ref(localStorage.getItem('deepseek_api_key') || '')
  const baseURL = ref('https://api.deepseek.com/v1')

  const setApiKey = (key) => {
    apiKey.value = key
    localStorage.setItem('deepseek_api_key', key)
  }

  const clearApiKey = () => {
    apiKey.value = ''
    localStorage.removeItem('deepseek_api_key')
  }

  return {
    apiKey,
    baseURL,
    setApiKey,
    clearApiKey
  }
})
```

useApiStore - API 配置管理

**作用：**

- 管理 DeepSeek API 的配置信息
- 持久化存储 API Key（localStorage）
- 提供 API 配置的增删改查方法

**为什么独立出来：**

- **单一职责**：只负责 API 相关配置
- **复用性**：多个组件都可能需要 API 配置
- **安全性**：统一管理敏感信息（API Key）

## API封装

### 创建API工具utils/api.js

```js
import axios from 'axios'
import { useApiStore } from '@/stores/api'

// 创建axios实例
const apiClient = axios.create({
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json'
  }
})

// 请求拦截器
apiClient.interceptors.request.use(
  (config) => {
    const apiStore = useApiStore()
    if (apiStore.apiKey) {
      config.headers.Authorization = `Bearer ${apiStore.apiKey}`
    }
    config.baseURL = apiStore.baseURL
    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

// 响应拦截器
apiClient.interceptors.response.use(
  (response) => {
    return response
  },
  (error) => {
    console.error('API Error:', error)
    return Promise.reject(error)
  }
)

// SSE流式请求
export const streamChat = async (messages, onMessage, onError, onComplete) => {
  const apiStore = useApiStore()
  
  try {
    const response = await fetch(`${apiStore.baseURL}/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${apiStore.apiKey}`
      },
      body: JSON.stringify({
        model: 'deepseek-chat',
        messages: messages,
        stream: true
      })
    })

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }

    const reader = response.body.getReader()
    const decoder = new TextDecoder()

    while (true) {
      const { done, value } = await reader.read()
      
      if (done) {
        onComplete?.()
        break
      }

      const chunk = decoder.decode(value)
      const lines = chunk.split('\n')

      for (const line of lines) {
        if (line.startsWith('data: ')) {
          const data = line.slice(6)
          
          if (data === '[DONE]') {
            onComplete?.()
            return
          }

          try {
            const parsed = JSON.parse(data)
            const content = parsed.choices?.[0]?.delta?.content
            
            if (content) {
              onMessage?.(content)
            }
          } catch (e) {
            // 忽略解析错误
          }
        }
      }
    }
  } catch (error) {
    onError?.(error)
  }
}

export default apiClient
```

整体架构:

创建了一个完整的 HTTP 客户端，用于与 DeepSeek AI API 进行通信，包含两种请求方式：
1. **传统的 HTTP 请求**（使用 axios）
2. **流式请求**（使用原生 fetch + SSE）

1. Axios 实例配置

基础配置

```javascript
const apiClient = axios.create({
  timeout: 30000,  // 30秒超时
  headers: {
    'Content-Type': 'application/json'
  }
})
```

**作用：**
- 统一配置所有请求的默认参数
- 避免每次请求都要重复设置相同的配置

2. 请求拦截器（Request Interceptor）

```javascript
apiClient.interceptors.request.use(
  (config) => {
    const apiStore = useApiStore()
    if (apiStore.apiKey) {
      config.headers.Authorization = `Bearer ${apiStore.apiKey}`
    }
    config.baseURL = apiStore.baseURL
    return config
  }
)
```

**核心功能：**
- **自动注入认证信息**：每个请求都会自动添加 API Key
- **动态设置 baseURL**：从 Pinia store 中获取最新的 API 地址
- **统一处理**：所有请求都会经过这个拦截器

#### **为什么这样设计？**

```javascript
// 不用拦截器的话，每次请求都要这样写：
axios.post('https://api.deepseek.com/v1/chat', data, {
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json'
  }
})

// 使用拦截器后，只需要：
apiClient.post('/chat', data)  // 自动添加认证和baseURL
```

3. 响应拦截器（Response Interceptor）

```javascript
apiClient.interceptors.response.use(
  (response) => {
    return response  // 成功时直接返回
  },
  (error) => {
    console.error('API Error:', error)
    return Promise.reject(error)  // 失败时记录日志并抛出错误
  }
)
```

**作用：**
- **统一错误处理**：所有 API 错误都会在这里被捕获和记录
- **可扩展性**：未来可以在这里添加错误重试、用户提示等逻辑

4. 流式聊天请求（SSE - Server-Sent Events）

#### 为什么需要流式请求？

**传统请求 vs 流式请求：**

```javascript
// 传统请求：等待完整响应
const response = await apiClient.post('/chat', { messages })
console.log(response.data.content)  // 一次性显示完整回答

// 流式请求：实时显示生成过程
streamChat(messages, 
  (chunk) => console.log(chunk),  // 实时显示每个字符
  (error) => console.error(error),
  () => console.log('完成')
)
```

**用户体验对比：**
- **传统方式**：用户等待 10 秒 → 突然显示完整答案
- **流式方式**：用户看到答案逐字生成 → 类似 ChatGPT 的体验

流式请求实现详解

1. 发起请求

```javascript
const response = await fetch(`${apiStore.baseURL}/chat/completions`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${apiStore.apiKey}`
  },
  body: JSON.stringify({
    model: 'deepseek-chat',
    messages: messages,
    stream: true  // 关键：启用流式响应
  })
})
```

2. 读取流数据

```javascript
const reader = response.body.getReader()  // 获取可读流
const decoder = new TextDecoder()         // 解码器：字节 → 字符串

while (true) {
  const { done, value } = await reader.read()  // 读取数据块
  
  if (done) break  // 流结束
  
  const chunk = decoder.decode(value)  // 解码数据块
  // 处理数据...
}
```

3. 解析 SSE 格式

```javascript
const lines = chunk.split('\n')

for (const line of lines) {
  if (line.startsWith('data: ')) {  // SSE 格式：data: {json}
    const data = line.slice(6)      // 去掉 "data: " 前缀
    
    if (data === '[DONE]') {        // 流结束标记
      onComplete?.()
      return
    }

    try {
      const parsed = JSON.parse(data)
      const content = parsed.choices?.[0]?.delta?.content
      
      if (content) {
        onMessage?.(content)  // 调用回调函数，传递新内容
      }
    } catch (e) {
      // 忽略解析错误（可能是不完整的数据块）
    }
  }
}
```

SSE 数据格式示例

**服务器发送的数据：**

```
data: {"choices":[{"delta":{"content":"你"}}]}

data: {"choices":[{"delta":{"content":"好"}}]}

data: {"choices":[{"delta":{"content":"，"}}]}

data: {"choices":[{"delta":{"content":"我"}}]}

data: {"choices":[{"delta":{"content":"是"}}]}

data: [DONE]
```

**客户端接收处理：**

```javascript
// 第一个数据块
onMessage("你")    // 显示：你

// 第二个数据块  
onMessage("好")    // 显示：你好

// 第三个数据块
onMessage("，")    // 显示：你好，

// ... 依此类推
```

5. 使用示例

#### 在组件中使用
```vue
<script setup>
import { streamChat } from '@/api/client'
import { useChatStore } from '@/stores/chat'

const chatStore = useChatStore()

const sendMessage = async (userMessage) => {
  // 添加用户消息
  chatStore.addMessage({
    content: userMessage,
    role: 'user'
  })
  
  // 创建 AI 消息占位符
  const aiMessage = chatStore.addMessage({
    content: '',
    role: 'assistant'
  })
  
  // 准备消息历史
  const messages = chatStore.currentMessages.map(msg => ({
    role: msg.role,
    content: msg.content
  }))
  
  // 发起流式请求
  await streamChat(
    messages,
    // 收到新内容时
    (chunk) => {
      aiMessage.content += chunk  // 累加内容
    },
    // 发生错误时
    (error) => {
      console.error('聊天错误:', error)
      aiMessage.content = '抱歉，发生了错误'
    },
    // 完成时
    () => {
      console.log('AI 回答完成')
    }
  )
}
</script>
```

6. 技术优势

性能优势

- **内存效率**：流式处理，不需要等待完整响应
- **用户体验**：实时显示，减少等待感知时间
- **网络优化**：可以更早开始处理数据

架构优势

- **关注点分离**：API 逻辑与业务逻辑分离
- **可复用性**：多个组件可以共享同一个 API 客户端
- **可维护性**：统一的错误处理和配置管理

扩展性

```javascript
// 可以轻松添加新的 API 方法
export const getModels = () => {
  return apiClient.get('/models')
}

export const uploadFile = (file) => {
  const formData = new FormData()
  formData.append('file', file)
  return apiClient.post('/files', formData, {
    headers: { 'Content-Type': 'multipart/form-data' }
  })
}
```

#### SSE数据格式

**SSE（Server-Sent Events）** 是一种**服务器向客户端推送数据的技术**，允许服务器主动向浏览器发送数据流。

基本特点

- **单向通信**：只能服务器 → 客户端（与 WebSocket 双向通信不同）
- **基于 HTTP**：使用标准 HTTP 连接
- **自动重连**：连接断开时浏览器会自动重连
- **文本格式**：只能传输文本数据

SSE 数据格式规范

1. 基本格式

```
field: value\n
field: value\n
\n
```

**关键点：**

- 每行格式：`字段名: 值`
- 每行以 `\n` 结尾
- 消息以空行 `\n\n` 分隔

2. 标准字段

data 字段（最重要）

```
data: Hello World
data: This is a message
```

**多行 data：**

```
data: {
data:   "message": "Hello",
data:   "user": "Alice"
data: }
```

event 字段（事件类型）

```
event: message
data: Hello World

event: notification
data: New notification
```

id 字段（消息ID）

```
id: 123
data: Message with ID

id: 124
data: Another message
```

retry 字段（重连间隔）

```
retry: 3000
data: Reconnect after 3 seconds if connection lost
```

3. 完整示例

```
id: 1
event: chat
data: {"role": "assistant", "content": "你好"}

id: 2
event: chat  
data: {"role": "assistant", "content": "我是AI助手"}

id: 3
event: end
data: [DONE]
```

**AI 聊天中的 SSE 格式**

DeepSeek API 的实际格式

```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"你"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"好"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"！"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"deepseek-chat","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

数据结构解析

```javascript
// 每个数据块的 JSON 结构
{
  "id": "chatcmpl-123",           // 请求ID
  "object": "chat.completion.chunk", // 对象类型
  "created": 1677652288,          // 创建时间戳
  "model": "deepseek-chat",       // 使用的模型
  "choices": [                    // 选择数组
    {
      "index": 0,                 // 选择索引
      "delta": {                  // 增量内容
        "content": "你"           // 本次新增的内容
      },
      "finish_reason": null       // 完成原因（null表示未完成）
    }
  ]
}
```

客户端解析实现

1. 原生 JavaScript 解析

```javascript
// 解析 SSE 流
async function parseSSEStream(response) {
  const reader = response.body.getReader()
  const decoder = new TextDecoder()
  
  let buffer = ''  // 缓存不完整的数据
  
  while (true) {
    const { done, value } = await reader.read()
    
    if (done) break
    
    // 解码并添加到缓存
    buffer += decoder.decode(value, { stream: true })
    
    // 按行分割
    const lines = buffer.split('\n')
    
    // 保留最后一行（可能不完整）
    buffer = lines.pop() || ''
    
    // 处理完整的行
    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6)  // 去掉 "data: "
        
        if (data === '[DONE]') {
          return  // 流结束
        }
        
        try {
          const parsed = JSON.parse(data)
          const content = parsed.choices?.[0]?.delta?.content
          
          if (content) {
            console.log('新内容:', content)
          }
        } catch (error) {
          console.warn('解析错误:', error)
        }
      }
    }
  }
}
```

2. 使用 EventSource API

```javascript
// 浏览器原生 SSE 支持
const eventSource = new EventSource('/api/chat-stream')

eventSource.onmessage = function(event) {
  const data = JSON.parse(event.data)
  console.log('收到消息:', data)
}

eventSource.onerror = function(event) {
  console.error('SSE 错误:', event)
}

// 监听特定事件类型
eventSource.addEventListener('chat', function(event) {
  const data = JSON.parse(event.data)
  console.log('聊天消息:', data)
})
```

不同场景的 SSE 格式

1. 简单文本流

```
data: Hello
data: World
data: !

data: [DONE]
```

2. JSON 数据流

```
data: {"type": "start", "message": "开始生成"}

data: {"type": "content", "text": "这是"}

data: {"type": "content", "text": "生成的"}

data: {"type": "content", "text": "内容"}

data: {"type": "end", "message": "生成完成"}
```

3. 多事件类型

```
event: message
data: 普通消息

event: notification
data: {"title": "通知", "body": "有新消息"}

event: error
data: {"code": 500, "message": "服务器错误"}
```

4. 带 ID 的消息（支持断线重连）

```
id: msg-001
data: 第一条消息

id: msg-002  
data: 第二条消息

id: msg-003
data: 第三条消息
```

SSE vs 其他技术对比

| 技术          | 通信方向              | 协议      | 复杂度 | 适用场景               |
| ------------- | --------------------- | --------- | ------ | ---------------------- |
| **SSE**       | 单向（服务器→客户端） | HTTP      | 简单   | **实时推送、聊天显示** |
| **WebSocket** | 双向                  | WebSocket | 中等   | 实时聊天、游戏         |
| **长轮询**    | 双向                  | HTTP      | 简单   | 简单推送               |
| **短轮询**    | 双向                  | HTTP      | 最简单 | 低频更新               |

## Markdown渲染工具

### 创建Markdown工具markdown.js

```js
import { marked } from 'marked'
import hljs from 'highlight.js'
import 'highlight.js/styles/github.css'

// 配置marked
marked.setOptions({
  highlight: function(code, lang) {
    if (lang && hljs.getLanguage(lang)) {
      try {
        return hljs.highlight(code, { language: lang }).value
      } catch (err) {}
    }
    return hljs.highlightAuto(code).value
  },
  langPrefix: 'hljs language-',
  breaks: true
})

export const renderMarkdown = (content) => {
  return marked(content)
}

export const copyToClipboard = async (text) => {
  try {
    await navigator.clipboard.writeText(text)
    return true
  } catch (err) {
    // 降级方案
    const textArea = document.createElement('textarea')
    textArea.value = text
    document.body.appendChild(textArea)
    textArea.select()
    document.execCommand('copy')
    document.body.removeChild(textArea)
    return true
  }
}
```

## 组件开发

### md渲染组件MarkdownRenderer.vue



### 消息项组件 `src/components/MessageItem.vue`



### 侧边栏组件



### 内容区域组件

## 主页面和路由

### 主聊天页面ChatView.vue

```vue
<template>
  <div class="chat-view">
    <ChatSidebar />
    <ChatContent />
  </div>
</template>

<script setup>
import ChatSidebar from '@/components/ChatSidebar.vue'
import ChatContent from '@/components/ChatContent.vue'
</script>

<style scoped>
.chat-view {
  display: flex;
  height: 100vh;
}
</style>
```

### 路由



### 主应用文件main.js

### 根组件



## 本地存储持久化

### 创建存储工具 `src/utils/storage.js`

### 更新聊天状态管理以支持持久化

在 `src/stores/chat.js` 中添加持久化逻辑：

## 优化增强功能

# 问题：

### 1. **主要问题：流式内容没有显示**

**消息更新的数据结构不匹配**