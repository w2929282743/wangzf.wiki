### 使用 "python test1.py var1 var2 var3"带参数执行（简单例子）。
* 其中argv[0]表示第一个该py文件的文件名，此例子argv[0]为test1.py 非路径
* `from sys import argv`

* `print "one:", argv[0]`
* `print "two:", argv[1]`
* `print "three:", argv[2]`
* `print "four:", argv[3]`

### python调用shell命令(包括linux命令adb shell等等)：
* 详细见：https://www.jianshu.com/p/5d999a668e79
* `import os`
* `os.system(command)`

### 文件夹创建，文件的创建，读取，写入。判断是否存在。
* `from sys import argv`
* `from os.path import exists`
* `import os`

* `file1 = argv[1]`
* `file2 = argv[2]`
* `#可以检测文件路径或者文件是否存在，返回True或False`
* `print "Is the" + str(file1) + "exist:" + str(exists(file1))`
* `print "Is the" + str(file2) + "exits:" + str(exists(file2))`
* `#打开并读取文件，数据存在indata中`
* `input = open(file1)`
* `indata = input.read()`
* `以下方法是创建目录的，对就是创建一个文件夹`
* `#if not exists(file2):`
* `#	os.makedirs(file2)`

* `#打开指定文件，如果不存在自动创建，将目标数据indata导入到该文件中看来`
* `output = open(file2, 'w')`
* `output.write(indata)`

* `#最后关闭文件的输入输出流`
* `output.close()`
* `input.close()`