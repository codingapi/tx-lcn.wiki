
## TxManager集群说明

可通过两种方式，方式一用nginx做负载均衡 

原理图:

![ ](static/district.png)

1. 配置Redis集群

2. 配置TM服务
部署多分tm，然后修改各个配置文件的eureka.client.serviceUrl.defaultZone，指向各服务的tm地址中间用"，"分割。

例如： http://192.168.1.101:8761/eureka/,http://192.168.1.102:8761/eureka/,http://192.168.1.103:8761/eureka/

3. 配置nginx负载均衡

负载均衡TM服务。

4. 修改各事务模块的tx.properties配置文件url地址参数为nginx负载均衡的地址。


方式二通过服务发现的方式去实现，通过修改tx-manager的url地址改为服务名称，然后在复写`TxManagerHttpRequestService`的方式实现。

