> [!IMPORTANT]
> 该页面未完成!


## 1. 完整系统流程图
```mermaid
flowchart TD
    A[用户浏览器] -->|提交代码| B[Flask Web服务器]
    B -->|保存记录| C[(MySQL数据库)]
    B -->|转发请求| D[Java判题服务器]
    D -->|获取测试用例| C
    D --> E{安全检查}
    E -->|安全| F[编译代码]
    E -->|危险| G[返回错误]
    F --> H[执行测试用例]
    H --> I[结果比对]
    I --> J[生成报告]
    J -->|存储结果| C
    J -->|返回结果| B
    B -->|显示结果| A
```

## 2. 组件交互时序图
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Flask
    participant MySQL
    participant JudgeServer
    
    User->>Frontend: 提交代码和问题ID
    Frontend->>Flask: POST /submit
    Flask->>MySQL: 保存提交记录
    Flask->>JudgeServer: 发送评测任务
    JudgeServer->>MySQL: 获取测试用例
    JudgeServer->>JudgeServer: 安全检测
    JudgeServer->>JudgeServer: 编译执行
    JudgeServer->>MySQL: 保存结果
    JudgeServer->>Flask: 返回结果
    Flask->>MySQL: 更新状态
    Flask->>Frontend: 返回报告
    Frontend->>User: 显示结果
```

## 3. 架构说明
### 3.1 前端组件
```mermaid
classDiagram
    class CodeEditor {
        +String language
        +String code
        +submitCode()
    }
    class ProblemView {
        +String description
        +renderProblem()
    }
    CodeEditor --> ProblemView
```

### 3.2 数据库设计
```mermaid
classDiagram
    %% Database Schema Diagram for Online Judge System
    direction TB

    class User {
        +Integer userid
        +String username
        +String email
        +String passwd
        +String usergroup
        +String avatar
    }

    class Problem {
        +Integer problem_id
        +String title
        +String description
        +Integer time_limit
    }

    class JudgeResult {
        +Integer result_id
        +Integer userid
        +Integer problemid
        +DateTime time
        +String filepath
    }

    class CheckpointResult {
        +Integer result_id
        +Integer checkpoint_id
        +Integer result
        +Float time
    }

    class Example {
        +Integer example_id
        +Integer problem_id
        +Text input
        +Text output
    }

    %% Relationships (corrected syntax)
    User "1" *-- "many" JudgeResult : submits
    Problem "1" *-- "many" JudgeResult : receives
    Problem "1" *-- "many" Example : has
    JudgeResult "1" *-- "many" CheckpointResult : contains

    %% Field-level relationships
    User <|-- JudgeResult : userid
    Problem <|-- JudgeResult : problemid
    Problem <|-- Example : problem_id
    JudgeResult <|-- CheckpointResult : result_id
```
