# 参数传入*args 与 **kwargs：
https://blog.csdn.net/pythondafahao/article/details/79616294
# PS：
1. 注意如果方法def test(*args, **kwargs):传入这样的参数test(1,2,3,4, *{"a":111,"b":222})，结果会是：(1, 2, 3, 4, 'a', 'b')没错，value会被吃掉哦。
2. python通过Post的方式上传文件：https://blog.csdn.net/five3/article/details/74913742
