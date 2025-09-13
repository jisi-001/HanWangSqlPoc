# 汉王e脸通综合管理平台 queryDoorsByUserId.do/queryUsersByDoorId.do SQL注入

参数：

```
optional arguments:
  -h, --help            show this help message and exit
  -u URL, --url URL     请输入待检测的URL
  -f FILE, --file FILE  请输入一行一个URL的文件地址
```

样例：

```
单个检测：
python .\HanWang_SQL_POC.py -u URL
多个检测：
python .\HanWang_SQL_POC.py -f urls.txt
```

fofa

```
body="async src=\"/pwacompat.min.js" && body="minimum-scale=1" && body="window.routerBase"||title="汉王智慧园区"
```

