> [!WARNING]
> **该版本已过时!**

## 1. 系统架构总览
```mermaid
graph TD
    A[用户浏览器] --> B[Flask Web服务]
    B --> C[MySQL数据库]
    B --> D[评测服务]
    D --> E[安全沙箱]
    B --> F[日志系统]
    C --> G[用户数据]
    C --> H[题目数据]
    C --> I[评测结果]
```

### 核心组件说明
- **Flask Web服务**：处理HTTP请求和业务逻辑
- **MySQL数据库**：通过SQLAlchemy ORM管理数据
- **评测服务**：独立进程处理代码评测
- **安全沙箱**：隔离运行用户提交的代码
- **日志系统**：记录系统运行状态和用户操作

## 2. 数据库设计
```mermaid
erDiagram
    USER {
        int userid PK
        string username
        string email
        string passwd
        string usergroup
    }
    PROBLEM {
        int problem_id PK
        string title
        text description
        int time_limit
    }
    JUDGE_RESULT {
        int result_id PK
        int userid FK
        int problemid FK
        datetime time
        string filepath
    }
    CHECKPOINT_RESULT {
        int result_id PK,FK
        int checkpoint_id PK
        int result
        float time
    }
    EXAMPLE {
        int example_id PK
        int problem_id FK
        text input
        text output
    }
    USER ||--o{ JUDGE_RESULT : submits
    PROBLEM ||--o{ JUDGE_RESULT : has_results
    PROBLEM ||--o{ EXAMPLE : has
    JUDGE_RESULT ||--o{ CHECKPOINT_RESULT : contains
```

### 表关系说明
1. **用户系统**：支持多角色（admin/teacher/user）
2. **题目管理**：包含时间限制和示例测试用例
3. **评测结果**：记录每个提交的详细检查点结果

## 3. 代码评测流程
```mermaid
sequenceDiagram
    participant User
    participant Web
    participant Judge
    participant DB
    
    User->>Web: 提交代码文件
    Web->>DB: 保存临时文件(1)
    Web->>Judge: 发送评测请求(2)
    Judge->>Judge: 安全沙箱执行(3)
    Judge->>Web: 返回JSON结果(4)
    Web->>DB: 存储评测结果(5)
    Web->>User: 显示结果页面(6)
```

### 关键步骤解析
1. **文件处理**：使用`secure_filename`防止路径遍历攻击
2. **Socket通信**：自定义协议（长度前缀+二进制数据）
3. **安全沙箱**：
   - 限制系统调用
   - 设置CPU/内存限制
   - 使用容器隔离
4. **结果存储**：记录每个测试点的通过状态和耗时

## 4. 权限控制系统
```mermaid
stateDiagram-v2
    [*] --> 未登录
    未登录 --> 普通用户: 注册/登录
    普通用户 --> 教师: 管理员授权
    教师 --> 管理员: 权限升级
    
    state 普通用户 {
        提交代码
        查看结果
    }
    
    state 教师 {
        管理题目
        查看所有提交
    }
    
    state 管理员 {
        用户管理
        系统配置
    }
```

### 权限验证实现
```python
# 装饰器实现权限检查
def admin_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if session.get('usergroup') != 'admin':
            abort(403)
        return f(*args, **kwargs)
    return decorated
```

## 5. 日志系统架构
```mermaid
classDiagram
    class Logger {
        +setup_logging(app)
        +RotatingFileHandler
        +ColoredFormatter
    }
    
    class RequestFilter {
        +filter(record)
    }
    
    class ContextVar {
        +log_route_context
    }
    
    Logger --> RequestFilter : 使用
    RequestFilter --> ContextVar : 获取上下文
```

### 日志特性
- **多级日志**：DEBUG/INFO/WARNING/ERROR
- **上下文感知**：记录请求路由信息
- **日志轮转**：按日期分割，最大10MB/文件
- **彩色输出**：终端区分不同级别日志

## 6. 配置管理系统
```mermaid
flowchart LR
    A[config.yml] --> B[ConfigManager]
    B --> C[数据库配置]
    B --> D[邮件配置]
    B --> E[评测服务配置]
    B --> F[应用设置]
    
    subgraph 热加载机制
        B -->|监控文件变化| A
        A -->|自动重载| B
    end
```

### 配置项
见[配置](https://github.com/SleepingCui/BCMOJ/wiki/%E9%85%8D%E7%BD%AE)

## 7. 异常处理机制
```mermaid
graph LR
    A[请求进入] --> B{路由存在?}
    B -->|是| C[执行视图]
    B -->|否| D[返回404]
    C --> E{发生异常?}
    E -->|否| F[正常响应]
    E -->|是| G[异常捕获]
    G --> H[记录日志]
    H --> I[用户友好提示]
```

### 关键异常类型
1. **数据库错误**：自动回滚事务
2. **评测超时**：终止评测进程
3. **文件操作**：权限检查+异常捕获
4. **网络通信**：重试机制+超时设置
