# 脉脉重构IM服务端策略处理：
服务端策略：
存储方案：
暂定tidb存储

写扩散方式

异步队列化入库，消息先进入缓存，进入缓存成功以后，进入写库队列

* 缓存策略（未读消息、近一个月消息进缓存）：

    缓存为了保序，对于单个u取gdid上锁，落缓存和异步落盘队列之后锁打开，保证每个u的消息都是按照gdid递增；

    缓存1：以u为key，对话列表根据最后消息时间有序缓存，客户端限1000个对话列表，服务端缓存这1000个，保持一致，具体淘汰机制与客户端协调

    缓存2：以u-mid为key，缓存dlg列表，根据需求，缓存一定时间的消息列表作为热数据，根据时间淘汰过期消息内容

    缓存3：以u为key，缓存未读msg列表，时间倒序

* 接口策略：取单个对话、群消息列表的接口，每一条消息都有last_gdid，从db或者缓存里面取出来之后，拼装这个结构
* gdid逻辑：全局did生成器，调研之后，按如下这个方式实现
  研发 > 服务器新逻辑梳理 > image2018-10-16_23-58-29.png
* 这样所有消息的gdid都唯一，保证递增，落盘之前进缓存，以及落盘之后，都有gdid保证消息序列并且有last_did
* 启用tcpkeepalive的长连接


# 一、写扩散：
* 微信后台架构解析——读写扩散技术：https://blog.csdn.net/lyztyycode/article/details/79470638
# 二、消息队列：
* 脉脉暂时都是使用的RabbitMQ： 
### RabbitMQ的应用场景以及基本原理介绍：
* https://blog.csdn.net/whoamiyang/article/details/54954780
### Python采用pika使用RabbitMQ：
* http://www.01happy.com/python-pika-rabbitmq-summary/
### 消息队列详解机器部署：
* https://blog.csdn.net/anzhsoft/article/details/19563091

# 三、全局id的处理方式：
* 细聊分布式ID生成方法：（预计使用方式二）
https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=403837240&idx=1&sn=ae9f2bf0cc5b0f68f9a2213485313127&scene=21#wechat_redirect