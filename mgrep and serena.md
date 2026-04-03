# mgrep

### 1. mgrep原理

本质上是做了RAG中的R，检索的部分

1. 文件采集和同步：使用Node.js的fs.watch来监听的代码是否变更
2. 将代码内容分块：使用AST（抽象语法树）解析后的逻辑来确定chunk的边界
3. 向量化：使用了multimodal embeddings，不是传统的单向量embeddings，而是 multimodal late-interaction retrieval，也就是一个代码块用多个向量表示
4. 语义召回粗排召回：官方没有公开召回使用的算法
5. 精排召回：使用MaxSim打分，query token vectors 与 document token vectors 做相似度匹配，再聚合
6. 返回结果：返回的是相对路径+上下文提示





### 2. mgrep实现

mgrep是一个cli外壳+后台文件同步+云端语义索引+云端语义检索

开源的mgrep代码库中主要是本地cli和代码同步层，关键的索引、语义检索、重排的能力主要是在mixedbread的云端

开源代码只有命令行工具+文件监听与同步+配置认证+agent集成和api调用的代码

由于mgrep核心能力都在云端，在公司内部使用mgrep会比较困难，也没法直接移植



仿照mgrep实现一个类似功能的工具，从监听（node fs.watch）、语义解析（AST）、向量化、向量数据库（es本身）、重排序，都有开源的算法或者技术

难点在于：

1. 单向量embedding和多向量embedding的选型，单向量实现比较容易，多向量会更适合代码的场景，但是实现起来需要根据论文有算法上的优化
2. elasticsearch的代码库比较庞大，在大规模的代码文件上建立索引不确定是否会有性能或者实现上的问题
3. 在elasticsearch大代码库中的语义召回效果不确定是否精确
4. 实现的时间成本需要考虑，最小化的demo大概需要开发两三周





### 3. serena原理

Serena把 IDE/LSP 那套“符号级代码理解能力”包装成一组可调用工具，让 LLM 像一个会用 IDE 的开发者一样找代码、追引用、做修改

Serena 对外主要以 MCP server 的形式提供能力，也能以命令行方式运行，支持通过 stdio 或 streamable HTTP 模式接入客户端

Serena 自己不负责决策，它只暴露工具

真正做任务分解、工具选择、上下文整合的是外部 LLM



1. 连接项目：接入LSP或者JetBrains 能力
2. 提取代码结构信息：识别类、函数、方法、引用、类型层级等符号信息
3. 把这些能力暴露为工具：找 symbol、找 references、读 symbol 内容、做符号级编辑
4. 由 LLM 编排工具调用：LLM 决定先找什么、再读什么、是否运行 shell 命令做验证



### 4. serena实现

Serena 的代码分析能力主要建立在两类后端上：

1. LSP（Language Server Protocol）语言服务器
2. JetBrains IDE 插件能力

借助现成语言服务器/IDE 索引，获取符号、定义、引用、层级等结构化信息，再把这些能力组织成适合 agent 调用的工具

关心的是这个类定义在哪、这个方法被谁引用、这个符号属于哪个命名空间、这个改动应该插到哪个符号内部，而不是通过grep搜字符串、读取整个文件塞给大模型



可以使用的工具：

- find_symbol 找类、函数、方法
- find_referencing_symbols 找引用链
- get_symbols_overview 看文件/目录结构
- search_for_pattern 做字符串或正则补充搜索



Serena 本身可以在公司内部部署，并且不必依赖其他第三方在线服务



### 5. ES agent中集成的可能性

从场景上来说，如果是报错场景，在能获取日志的情况下，使用关键词用serena的能力找到报错代码会比mgrep合适很多，语义上的搜索在elasticsearch大代码库中的效果不能确定

从实现上来说，serena的开源代码可以直接部署，而mgrep核心算法不开源，需要自己开发









### 附录

#### 1 抽象语法树

比如AST把这段代码变成了“结构化的程序节点”：

```java
public class UserService {
    public User findUser(String id) {
        if (id == null) {
            throw new IllegalArgumentException("id is null");
        }
        return repository.find(id);
    }
}
```

> - ClassDeclaration: UserService
>   - MethodDeclaration: findUser
>     - Parameter: id
>     - IfStatement
>       - Condition: id == null
>       - ThrowStatement
>     - ReturnStatement



#### 2 multi-vetor

使用的是ColBERT这个文章里的MaxSim

文档时变成多个小向量

好处是：

```java
if (indexShardRoutingTable.primaryShard().started() == false) {
    throw new IllegalStateException("primary shard is not started");
}
```

单向量做法会把整段压成 1 个向量

多向量做法更像是保留很多局部表示，比如与这些局部语义有关的多个向量：
	•	primary shard
	•	started
	•	IllegalStateException
	•	not started
	•	这段判断逻辑整体

这样，当查询是：
	•	“谁会因为 primary shard 没启动而抛异常”

系统就不只是拿“整段平均意思”去比，而是能用多个局部匹配共同决定相关性。
这就是 multi-vector 的价值：保留细粒度信息



