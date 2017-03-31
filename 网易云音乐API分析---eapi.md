### 0. 状态
本 API 目前使用在客户端上，其交互地址有个特征 `eapi`   
尚未破解

### 1. 总览
所有交互需要指定两个参数：

| key   |      value          |
|:---:  |:---:                |
|referer|http://music.163.com |
|cookie |appver=3.5.1         |

交互参数只有一个 __params__，和 v2 接口类似，但加密密钥为客户端指定，目前还未破解。

返回的 JSON 数据<del>经过加密</del>，我还是太年轻了，只是个普通的 gzip 而已。


```
enkey:c28ehnekcid88neh
md5:nobody{$URL}use{$POST}md5forencrypt
```