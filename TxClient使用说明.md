
# TxClient使用说明


## 配置LCN的maven包

```

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>tx-client</artifactId>
    <version>{lcn.last.version}</version>
</dependency>

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>tx-plugins-db</artifactId>
    <version>{lcn.last.version}</version>
</dependency>

```


再根据项目的rpc方式不同选择对应springcloud/dubbo/motan的扩展支持


```

<dependency>
	<groupId>com.codingapi</groupId>
	<artifactId>transaction-springcloud</artifactId>
	<version>{lcn.last.version}</version>
</dependency>


<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>transaction-dubbo</artifactId>
    <version>{lcn.last.version}</version>
</dependency>

<dependency>
    <groupId>com.codingapi</groupId>
    <artifactId>transaction-motan</artifactId>
    <version>{lcn.last.version}</version>
</dependency>


```


### 配置步骤 


## 配置tx-manager的url地址。有两种方式

方式一：
使用默认方式是添加tx.properties文件，内容如下

```

#txmanager地址
url=http://127.0.0.1:8899/tx/manager/

```
方式二：
自定义url的配置.

1. 编写配置文件到application.properties文件下key`tm.manager.url`如`tm.manager.url=http://127.0.0.1:8899/tx/manager/`。

2. 复写读取配置文件的类`TxManagerTxUrlService`。

```

import com.codingapi.tx.config.service.TxManagerTxUrlService;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;


@Service
public class TxManagerTxUrlServiceImpl implements TxManagerTxUrlService{


    @Value("${tm.manager.url}")
    private String url;

    @Override
    public String getTxUrl() {
        System.out.println("load tm.manager.url ");
        return url;
    }
}

```

## 配置dubbo:consumer （dubbo与motan框架下） 
   
`<dubbo:consumer  filter="transactionFilter" />`



## FQA

1. springcloud下在使用feign的hystrix时需要设置策略为信号量模式.

```

feign.hystrix.enabled=true


# 关于springcloud-hystrix机制 http://www.jianshu.com/p/b8d21248c9b1
hystrix.command.default.execution.isolation.strategy= SEMAPHORE
hystrix.command.default.execution.isolation.thread.timeoutInMilliseconds=5000


```

2. 如何将tx-manager的访问地址设置为服务发现的方式.

复写`TxManagerHttpRequestService`自定义方法方式.

```

import com.codingapi.tx.netty.service.TxManagerHttpRequestService;
import com.lorne.core.framework.utils.http.HttpUtils;
import org.springframework.stereotype.Service;


@Service
public class TxManagerHttpRequestServiceImpl implements TxManagerHttpRequestService{

    @Override
    public String httpGet(String url) {
        System.out.println("httpGet-start");
        String res = HttpUtils.get(url);
        System.out.println("httpGet-end");
        return res;
    }

    @Override
    public String httpPost(String url, String params) {
        System.out.println("httpPost-start");
        String res = HttpUtils.post(url,params);
        System.out.println("httpPost-end");
        return res;
    }
}

```


### 演示demo

由于springcloud与dubbo在很多配置上有差异，因此详细的使用教程请参看对应版本的demo。


[springcloud版本](https://github.com/codingapi/springcloud-lcn-demo)

[dubbo版本](https://github.com/codingapi/dubbo-lcn-demo)

[motan版本](https://gitee.com/zfvipCase/motan-lcn-demo)