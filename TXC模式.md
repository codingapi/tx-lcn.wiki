
## LCN分布式事务之 TXC模式


### 先说结论

TXC模式 使用降低事务隔离级别的方式，防止数据库连接不可以风险。

提供了一种新的提交方式，供使用方根据业务特点选择使用。

### LCN目前的方式是强一致   

现有模式即 [LCN原理](LCN原理) 中描述的流程。

此模式中，无论是正常提交 或 异常回滚，事务发起方和事务参与方若有数据库操作，他们将一直持有数据库连接，直到 txmanager 通知提交或是回滚。
   
当整个链路中出现某些问题，比如调用链中的某个服务响应缓慢，那么整个调用链上的所有数据库连接将一直被持有，持有时间大于那个慢服务的响应时间，或等于定义的超时时间。
   
由于数据库连接是有限资源。一直被占用是无法接受的，若有某个服务响应缓慢，有可能发生连接池占满，从而引起整个服务不可用。     
    
### TXC 模式

在LCN整体架构上，改变数据库提交方式。

现有模式中，数据库的连接占用情况：
![ ](static/LCN_connections.png) 


TXC模式中，数据库的连接占用情况：
![ ](static/mode_TXC_connections.png) 

TXC模式整体架构与原有保持一致，仅修改DB提交逻辑。

1. 在执行SQL前，对SQL解析，记录原值，和更新的值

2. 在txmanager 通知到来时，若通知提交，则不做任何事

   若通知回滚，则获取数据的现有值，与之前记录的SQL更新值比较，若相同就获取SQL原值，执行undo SQL
   若比较不相同，说明记录已被其他系统更改，不执行undo，记录ERROR日志，需要人工介入。

举例
```
原始数据 Table.name = "old"

业务执行 update Table set name = "new" where ...;

当txmanager通知回滚：
    查询 Table.name 现在的值
    若 等于 "new" 则执行 update Table set name = "old" where ...;
    若 不等于 "new" 则记录ERROR日志 等待人工介入
```

可以类比事务隔离级别。

原有模式 类比于 读已提交（read-committed）

TXC模式 类比于 读未提交（read-uncommitted）

### TXC 模式的使用

txc-client 4.2.0 版本之后可用

在事务发起方 @TxTransaction 注解 上指定 TXC模式：
```java
    @TxTransaction(isStart=true, mode = TxTransactionMode.TX_MODE_TXC)
    @Transactional
    public void a(){
        b();
    }
```
即可使用 TXC 模式

### 限制 和 建议


1. 目前只支持dubbo   
     其他待开发

2. 不支持同一条记录在一次事务中 被多个服务更新


3. 无事务补偿机制
    
4. @Transactional 代码块内不要与嵌套rpc，否则还是有DB连接占用时间长的风险

5. 建议：让SQL中的字段都是要变更的字段
   比如：用mybatis时，尽量使用 insertSelective  updateSelective；
        update尽量新new 对象，只填充要更改的字段。
   