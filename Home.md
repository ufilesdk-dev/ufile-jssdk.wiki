### [常见问题]
### 1、跨域访问问题
       a、在调试阶段，可能会遇到浏览器报错，类型 No 'Access-Control-Allow-Origin" header； 那么就是发生了跨域访问的问题。
       b、原理是这样的： 你的页面，是ip1（页面）， 需要用js 访问 ip2 的资源（token server）， 浏览器出于安全考虑会报上述错误。
       c、解决方式：  ip2 的机器，在回复的头部，需要带上允许跨域访问 的返回值， ip1 的浏览器，才允许调用
       d、apache-httpd 解决方案：httpd.conf 配置里，针对需要跨域访问的路径，做对应的配置
####      配置方法一：
       <Directory "/usr/local/允许跨域访问的资源目录">
       Header add Access-Control-Allow-Origin "http://www.b.com"
       Header add Access-Control-Allow-Origin "http://www.c.com"
       Header set Access-Control-Allow-Methods "GET, POST"
       </Directory>

####      配置方法二：
       <Directory "/usr/local/允许跨域访问的资源目录">
       Header add Access-Control-Allow-Origin "*"
       Header set Access-Control-Allow-Methods "GET, POST"
       </Directory>

#### 参考：
       https://blog.csdn.net/CareChere/article/details/52281246
       https://blog.csdn.net/vaintwyt/article/details/46954293