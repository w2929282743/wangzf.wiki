# 资料推荐
1. 使用fiddler代理手机转发https请求：https://blog.csdn.net/sb___itfk/article/details/45250771
2. 推荐书籍《Fiddler调试权威指南》——Eric Lawrence
3. Fiddler Script：https://www.cnblogs.com/hushaojun/p/5644645.html

# 常见的用法分析：
### 1.将域名重定向。
* 例如：open.taou.com 默认DNS是指向106.75.23.100，但是测试环境的主机为10.9.11.112，此时应该Tools->Hosts，进入Host Remapping界面。在空白处：
* 10.9.11.112   open.taou.com
### 2.将https请求转化为http请求（或将http请求转为https请求）：
* 在函数体static function OnBeforeRequest(oSession: Session)中添加：oSession.fullUrl = "https" + oSession.fullUrl.Substring(oSession.fullUrl.IndexOf(':'));
### 3.想要修改请求的url，推荐一个一次性修改的方法（关闭重新打开fiddler就会失效的）。脚本方法修改参考资料推荐3。
* 使用左下角的命令行例如：open.taou.com/maimai/msg/v3...的请求想换成fred36/msg/v3。这时候输入："urlreplace  open.taou.com/maimai/msg   fred36/msg" 回车即可。（注意这个方法只能重定向一个，并且http与https是无法使用这种方式更改的）。想要恢复，输入："<code class="hljs">urlraplace</code>"，或者干脆关掉Fiddler重新打开就好啦。
### 4.修改请求结果的response：
* 我觉得这个使用AutoResponder就挺好的：AutoResponder->Add Rule ->在Rule Editor中使用正则匹配你想要修改返回结果的url（第一行）："regex:https://open.taou.com/maimai/msg/v31/get_msg_dlg.*"第二行是将返回结果重定向的本地目录，例如："D:\fiddler\get_msg_dlg_res.json",文件内容如何编辑，首先创建一个txt文件（get_msg_dlg_res.txt），将Fiddler原来的url的请求结果返回结果的TextView项复制(get_msg_dlg_res.txt),之后修改对应你想要修改的结果，最后将文件改为.json文件。选择该规则，勾选打开AutoResponder。之后发现匹配的返回的结果默认背景颜色与正常的请求颜色不同。根据返回结果可以看客户端的显示现象。
### 5.使用FiddlerScript修改respond的返回结果
* 这个你收先要清楚要修改的结果的目录结构，可以参考json和TextView的返回结果：然后注意结构中是字典数组等结构，例如想要修改get_msg_dlg中显示的待处理事项的显示文本，先匹配url，之后修改返回结果，如图所示（在方法onBeforeResponse方法体中加入以下内容）。：

 * if (oSession.uriContains('get_msg_dlg'))
 *      {
 *          oSession["ui-color"]="orange";   
 *          oSession["ui-bold"]="true";
 *          var str_response = oSession.GetResponseBodyAsString();
 *          var json_response = Fiddler.WebFormats.JSON.JsonDecode(str_response);
 *          json_response.JSONObject['specials'][0]['text'] = '4个请求待处理';
 *          var str_response_final = Fiddler.WebFormats.JSON.JsonEncode(json_response.JSONObject);
 *          oSession.utilSetResponseBody(str_response_final);`
 *      }


