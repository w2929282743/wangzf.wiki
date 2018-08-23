# 采用 TCPCopy 导线上流量测试 TiDB
## TCPCopy仿真压力测试：
* https://www.cnblogs.com/zhengyun_ustc/p/tcpcopy.html
## 详细编译步骤（需要三台机器部署）:
  1. 在 online server(fred36, 10.19.28.246) 上部署 tcpcopy:
    * `git clone git://github.com/session-replay-tools/tcpcopy.git`
    * 没有 libpcap.h 的话先安装: `yum install libpcap-devel`
    * 如上图所示， tcpcopy 数据走的是 data link layer，所以加上相应的 pcap 参数： `./configure --single  --with-debug`
    * `make`
    * 在 ./objs 目录下找到 tcpcopy, 运行，如果说找不到 error log，创建一个满足它
    * `./objs/tcpcopy -h`

  2. 在 assistant server(fred48, 10.19.168.219) 上部署 intercept:
    * `git clone git://github.com/session-replay-tools/intercept.git`
    * 没有 libpcap.h 的话先安装: `yum install libpcap-devel`
    * `./configure --single --with-debug`
    * `make`
    * 在 ./objs 目录下找到 intercept, 运行，如果说找不到 error log，创建一个满足它
    * `./objs/intercept -h` 看到帮助信息

  3. 在 Target Server(du,10.19.34.171) 上修改 route 信息:
    * `route add -net 10.19.233.0 netmask 255.255.255.0 gw 10.19.168.219`

  4. 在 Assistant Server 上运行 Incept:
    * `./objs/intercept -i eth0 -F tcp and src port 8080`

  5. 在 online server 上运行 tcpcopy:
    * `./objs/tcpcopy -x 80-10.19.34.171:8080 -s 10.19.168.219 -c 10.19.233.0`


## 以上部署了从 fred36 的 80 拷贝流量到 du:8080，通过以下方式查看：
  * 访问 http://fred36
  * 在 du 机器上：
    * `python -m SimpleHTTPServer 8080`

  * 访问 fred36:80 的时候会发现 du:8080 端口收到了相同的请求.

## PS：
* 名词定义:
    * online server: msgdbm(10.9.2.234)
    * target server: tidb1(10.19.141.208)
    * assistant server: fred48(10.19.168.219)
    * 保证三台机器是通的
* 目的 ： 把 online server:3306 的流量复制一份到 target server:3306
* 步骤：
    * target server 执行:
        * route add -net 10.19.233.0 netmask 255.255.255.0 gw 10.19.168.219
    * assistant server 执行:
        * ./intercept -i eth0 -F tcp and src port 3306
    * online server 执行:
        * ./tcpcopy -x 3306-10.19.141.208:3306 -s 10.19.168.219 -c 10.19.233.0