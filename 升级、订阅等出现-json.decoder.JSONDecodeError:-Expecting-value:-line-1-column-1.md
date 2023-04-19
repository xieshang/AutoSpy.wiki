# 现象
在升级、订阅等下载文件操作出现如下报错：
关键信息：
_json.decoder.JSONDecodeError: Expecting value: line 1 column 1_
```
auto_spy.cmd_update
  File "/usr/local/lib/python3.6/json/init.py", line 354, in loads
    return _default_decoder.decode(s)
  File "/usr/local/lib/python3.6/json/decoder.py", line 339, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
  File "/usr/local/lib/python3.6/json/decoder.py", line 357, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

# 原因
spy去请求更新列表或者订阅列表的时候，无法正确获取到需要的东西。
最终的原因就是网络不通。

存在两种情况：
查看"spy 设置 代理"，是否设置了代理，若设置了，说明该代理已经把你的目标库加入黑名单，无法提供代理功能，可尝试删除或替换；

以下是几种解决方法：
* 使用"spy 设置 代理 -" 删除代理，然后再尝试操作；
* 更换代理，使用"spy 设置 代理 https://....."指令进行更换
* 使用cf自建一个github代理：[自行百度](https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=1&rsv_idx=1&tn=baidu&wd=cloudflare%20%E5%8A%A0%E9%80%9F%20github%20&fenlei=256&oq=cloudflare%2520github%2520%25E4%25BB%25A3%25E7%2590%2586&rsv_pq=ea331b8e00037c7a&rsv_t=8cd38ESBpAMB9oT91EPHmg4wxMnkx8gz0dAklk8E3q3GeUOAkXrhIg1Jp8Y&rqlang=cn&rsv_enter=0&rsv_dl=tb&rsv_btype=t&inputT=5653&rsv_sug3=47&rsv_sug1=40&rsv_sug7=100&rsv_sug2=0&rsv_sug4=16031)