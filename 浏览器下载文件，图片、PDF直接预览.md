最近做项目时，发现点击 URL，浏览器始终默认下载文件，而不是预览。

## 解决方案

修改文件的响应头

### 1. 移除 Content-Disposition 字段

说明：一个可以让客户端下载文件并建议文件名的头部。文件名需要用双引号包裹。

例子：`Content-Disposition: attachment; filename="filename.ext"`

### 2. 设置 Content-Type 字段

说明：当前内容的 MIME 类型

例子：`Content-Type: text/html; charset=utf-8`

## 参考

- [JAVA读取文件流，设置浏览器下载或直接预览](https://blog.csdn.net/KokJuis/article/details/79576472)
- [HTTP头字段](https://zh.wikipedia.org/wiki/HTTP%E5%A4%B4%E5%AD%97%E6%AE%B5)