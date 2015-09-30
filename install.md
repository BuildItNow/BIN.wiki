# 准备软件
* **<a href="https://nodejs.org" target="_blank">NodeJS</a>**<br/>
开发中的资源服务器
* **<a href="http://www.sublimetext.com/" target="_blank">Sublime</a>**<br/>
代码编辑器
* **<a href="http://www.google.cn/chrome/browser/" target="_blank">Chrome</a>**<br/>
开发和调试中使用

# 创建目录
project<br/>
　+ web-app<br/>
　+ web-server<br/>

# 下载BIN资源
* 下载**<a href="https://github.com/BuildItNow/BIN" target="_blank">BIN</a>**框架代码，将bin,config,index.html拷贝到web-app里面
* 下载**<a href="https://github.com/BuildItNow/BIN_Tools" target="_blank">BIN_Tools</a>**资源，将web-server中的内容拷贝到web-server里面

# 目录结构
project<br/>
　+ web-app<br/>
　　　+ bin<br/>
　　　　config<br/>
　　　　index.html<br/>
　+ web-server<br/>
　　　+ node_modules<br/>
　　　　server.js<br/>
　　　　server-demo.js

# 运行
* 将目录cd到web-server下面，运行_node server_命令启动node服务器
* 打开Chrome，F12进入开发者模式，访问_localhost:8080_
* 这个时候，会在页面顶部有两个按钮，这分别是BIN的两个测试按钮(黑色：调试窗口切换，绿色：模拟Android返回键)，在Console下会打印出启动信息
![运行结果](http://www.bit-now.com/BINImages/0.jpg)