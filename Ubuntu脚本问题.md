### 由于Ubuntu默认是使用sh连接到dash的，与该bash脚本有部分相互不兼容，可能在执行脚本时会出先如下报错：
`[: XXXX: unexpected operator`
### 解决办法：
`sudo dpkg-reconfigure dash` </br>
### 运行该命令，选择no。即可。
