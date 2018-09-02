# nginx支持lua，可以参考官方教程：

* https://github.com/openresty/lua-nginx-module#installation

* 另外这个教程也比较推荐：

* http://blog.51cto.com/zhengmingjing/1922938

* 关于支持gzip解压缩，又是另一个话题，参考这篇教程：

* https://imququ.com/post/how-to-compress-http-request-body.html

* 上边的教程中特别提到了 Zlib 库的 FFI 版，不了解的人在这里特别容易走弯路，比如我。

* zlib库下载地址：https://luapower.com/zlib/download，解压后copy对应位置即可。