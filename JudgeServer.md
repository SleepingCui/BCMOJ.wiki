> [!WARNING]
> **该版本已过时!**





## 1.Introduction
BCMOJ Judge Server 是一个用于在线编程评测的系统，主要功能包括：

- 以json形式通过socket服务器接收用户提交的代码

- 进行安全检测

- 编译和执行代码

- 对比输出结果

- 以json形式返回评测结果

## 2.项目架构
### 目录结构
```text
Judger/
    ├── directory_tree.txt
    ├── pom.xml
    └── tree.py
    src/
        main/
            java/
                org/
                    bcmoj/
                        └── Main.java
                        judger/
                            └── Judger.java
                        judgeserver/
                            ├── JudgeServer.java
                            └── SecurityCheck.java
                        netserver/
                            ├── JCFSocketServer.java
                            └── JsonValidator.java
                        utils/
                            ├── ConfigProcess.java
                            └── KWFileWriter.java
            resources/
                └── log4j2.xml
```
### 组件图
```mermaid
graph LR
    A[Client App] <--> B[Network Server]
    B <--> C[Judge Server]
    B --> D[JSON Validator]
    B --> E[Security Check]
    
```
### 模块说明
| 模块            | 功能                         |
| --------------- | ---------------------------- |
| Main            | 系统入口，处理启动参数和配置 |
| JCFSocketServer | 网络服务，处理客户端连接     |
| JudgeServer     | 评测服务核心                 |
| Judger          | 代码编译和运行控制           |
| SecurityCheck   | 代码安全检查                 |
| JsonValidator   | 验证评测配置                 |
| ConfigProcess   | 配置管理                     |
| KWFileWriter    | 关键词文件管理               |

## 3.工作流程
### 评测流程

```mermaid
sequenceDiagram
    participant Client
    participant NetworkServer
    participant JudgeServer
    participant Judger
    participant SecurityCheck
    
    Client->>NetworkServer: 提交代码和评测配置
    NetworkServer->>JsonValidator: 验证配置
    JsonValidator-->>NetworkServer: 验证结果
    NetworkServer->>JudgeServer: 开始评测
    JudgeServer->>SecurityCheck: 安全检查
    SecurityCheck-->>JudgeServer: 检查结果
    JudgeServer->>Judger: 编译代码
    JudgeServer->>Judger: 执行测试用例
    Judger-->>JudgeServer: 评测结果
    JudgeServer-->>NetworkServer: 返回结果
    NetworkServer-->>Client: 返回评测结果
```

### 状态转换

```mermaid
stateDiagram-v2
    [*] --> 等待提交
    等待提交 --> 接收文件: 收到提交
    接收文件 --> 安全检查: 文件接收完成
    安全检查 --> 编译代码: 安全
    安全检查 --> 拒绝提交: 不安全
    编译代码 --> 执行测试: 编译成功
    编译代码 --> 编译错误: 编译失败
    执行测试 --> 结果比对: 执行完成
    结果比对 --> 评测完成
    评测完成 --> 等待提交
```
## 4. 关键设计

### 安全机制
1. **代码静态分析**：
   - 使用关键词匹配（如system、exec等）
   - 支持正则表达式检测复杂模式
   - 可配置的关键词列表

2. **运行隔离**：
   - 限制执行时间
   - 自动清理临时文件
   - 进程资源控制

### 评测配置

JSON格式配置示例:
```json
{
  "timeLimit": 1000,
  "securityCheck": true,
  "checkpoints": {
    "1_in": "input1",
    "1_out": "output1",
    "2_in": "input2", 
    "2_out": "output2"
  }
}
```
返回结果示例:
```json
{"1_res":-4,"1_time":0.0,"2_res":-4,"2_time":0.0}
```
### 错误处理

| 错误码 | 含义         |
| ------ | ------------ |
| -5     | Security Check Failed |
| -4     | Compile Error     |
| -3     | Wrong Answer     |
| 2      | Real Time Limit Exceeded |
| 4      | Runtime Error   |
| 5      | System Error     |
| 1      | Accepted         |

## 5. 部署与配置

### 启动参数示例

```bash
java -jar Judger.jar \
  --host=0.0.0.0 \
  --port=8080 \
  --kwfile=keywords.txt \
  [--config=config.properties]
```

### 配置文件示例

默认config.properties:
```
ServerIP=0.0.0.0
ServerPort=8080
KeywordsFile=keywords.txt
```

## 6. 扩展性设计

1. **可插拔的安全检查**：通过修改keywords.txt添加新规则
2. **多语言支持**：可扩展Judger类支持更多编译器
3. **分布式评测**：网络服务与评测服务分离设计