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

长连接新增cmd：

新增cmd作用：通过特定cmd_no下发给客户端清本地db重新获取

另外老版本向后兼容，对于不存在的cmd_no，显示更新到新版，或者显示content的title或者不显示，需要通过约定字段控制

？：服务端主动下发unacked的消息，或者补全相应消息

new ver1 TODO：

可靠性优化，已读未读判断：消息ack机制，客户端写库成功以后，给服务器ack，消息是否发生成功、通过补救措施主动下发unacked的msg，还可以为后续已读未读做准备；

sequence_id不连续，服务端尽量一致，确实出现id跳过情况，则客户端存入fake_id，保证客户端数据连续，如果服务端下发消息有之前作为fake_id的条目，则替换fake为normal

future:

长连接、短连接逻辑，以及网络情况变化的互相切换；

重试机制；

badge梳理；

长连接聊天；

pb；

小助手消息梳理


# 一、写扩散：
* 微信后台架构解析——读写扩散技术：https://blog.csdn.net/lyztyycode/article/details/79470638
* 读写扩散的解释：https://blog.csdn.net/AAA821/article/details/72550767
# 二、消息队列：
* 脉脉暂时都是使用的RabbitMQ： 
### RabbitMQ的应用场景以及基本原理介绍：
* https://blog.csdn.net/whoamiyang/article/details/54954780
### Python采用pika使用RabbitMQ：
* http://www.01happy.com/python-pika-rabbitmq-summary/
### 消息队列详解机器部署：
* https://blog.csdn.net/anzhsoft/article/details/19563091
### Appach kafka工作原理：
* https://www.ibm.com/developerworks/cn/opensource/os-cn-kafka/index.html
### kafka与RocketMQ落盘机制比较：
* https://www.jianshu.com/p/fd50befccfdd
### Redis实现消息队列及如何实现ack机制：（小企业，轻量级的）
https://juejin.im/entry/5a24e43ff265da432e5bd731

# 三、全局id的处理方式：
* 细聊分布式ID生成方法：（预计使用方式二，【主要思想：使用数据库递增id（可以跳跃来取具体见连接），使用当前时间作为id或再加工（雪花算法）】）
https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=403837240&idx=1&sn=ae9f2bf0cc5b0f68f9a2213485313127&scene=21#wechat_redirect

# 四、保证IM不丢消息设置：
* https://blog.csdn.net/wufaliang003/article/details/78638364

# 五、IM知识库集合：
* http://www.52im.net/thread-464-1-1.html

# 徐俊观点：
_解决一致性问题的核心点是：_

_采用全局自增ID生成器（确保有序，唯一，但不要求连续），为每条dialogue生成一个 gdid  （这里的每条以发送方角度来判定，比如一个100人群组，写扩散导致要写入100条dialogues，但是他们拥有同样的gdid）_

_服务端确保下发给客户端的每条dialogue，都带有自己的gdid和上一条相邻dialogue的gdid（即last_gdid）_

_客户端自行根据gdid/last_gdid进行丢消息的查询和解决_

_以上协议划分服务端和客户端的职责，以确保解耦合。_