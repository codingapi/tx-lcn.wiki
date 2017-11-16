
# TxClient使用说明


### 4.0的插件机制

LCN 框架在4.0上做了很大的改动就是对于代码架构上，4.0以后提供了插件机制的扩展。目前可以使用的两个插件是tx-plugins-db、tx-plugins-nodb 分别是关系型数据库事务的支持和没有事务模块的事务支持。


在使用TxClient框架的时候需要先引用tx-client的maven包再就是db或者nodb的扩展包.

请大家尽量使用最新发布版本的包


下面是tx-client的maven包

```

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>tx-client</artifactId>
    <version>1.0.0</version>
</dependency>

```

然后是db和nodb的插件扩展包


```

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>tx-plugins-nodb</artifactId>
    <version>1.0.0</version>
</dependency>

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>tx-plugins-db</artifactId>
    <version>1.0.0</version>
</dependency>

```


在根据自己项目的rpc方式不同选择对应springcloud或者dubbo的扩展支持


```

<dependency>
	<groupId>com.codingapi</groupId>
	<artifactId>transaction-springcloud</artifactId>
	<version>1.0.0</version>
</dependency>


<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>transaction-dubbo</artifactId>
    <version>1.0.0</version>
</dependency>

```


### 演示demo

由于springcloud与dubbo在很多配置上有差异，因此详细的使用教程请参看对应版本的demo。


[springcloud版本](https://github.com/codingapi/springcloud-lcn-demo)

[dubbo版本](https://github.com/codingapi/dubbo-lcn-demo)



### 配置步骤 


1. 配置LCN的事务连接池

```

	@Bean
	public LCNTransactionDataSource dataSource() {
		DruidDataSource dataSource = new DruidDataSource();
		dataSource.setUrl(env.getProperty("spring.datasource.url"));
		dataSource.setUsername(env.getProperty("spring.datasource.username"));//用户名
		dataSource.setPassword(env.getProperty("spring.datasource.password"));//密码
		dataSource.setInitialSize(2);
		dataSource.setMaxActive(20);
		dataSource.setMinIdle(0);
		dataSource.setMaxWait(60000);
		dataSource.setValidationQuery("SELECT 1");
		dataSource.setTestOnBorrow(false);
		dataSource.setTestWhileIdle(true);
		dataSource.setPoolPreparedStatements(false);

		LCNTransactionDataSource dataSourceProxy = new LCNTransactionDataSource();
		dataSourceProxy.setDataSource(dataSource);
		dataSourceProxy.setMaxCount(10);
		return dataSourceProxy;
	}
	

```


2. 配置事务的切面，以及LCN的切面等级。LCN的切面等级必须要高于本地事务的等级。

```

@Aspect
@Component
public class TxTransactionInterceptor  implements Ordered {


    @Override
    public int getOrder() {
        return 1;
    }

    @Autowired
    private TxManagerInterceptor txManagerInterceptor;

    @Around("execution(* com.example.demo.service.impl.*Impl.*(..))")
    public Object around(ProceedingJoinPoint point)throws Throwable{
        return txManagerInterceptor.around(point);
    }
}


```

3. 配置tx.properties下TxManager的服务地址。


```

#txmanager地址
url=http://127.0.0.1:8899/tx/manager/

```




