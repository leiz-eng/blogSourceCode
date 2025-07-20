---
title: arduino 学习（6）
date: 2023-08-15 17:33:08
tags: [编程]
---
学习了这么久Arduino想要做一个project，目前有的硬件设备：
1. Arduino UNO R3
<!-- more -->
![2023-08-15T194501](2023-08-15T194501.png)

2. 传感器扩展板
![2023-08-15T173649](2023-08-15T173649.png)  
https://www.openjumper.com/doc/ojxm10-sensors-shield  
如上参考。
3. 12864 IIC LCD
4. DS1307 时钟
5. 人体感应器模块
6. 蜂鸣器
7. 继电器
8. 直流电机小风扇
9. 红外接收器
10. 红外遥控器
11. 

项目0：
RTC LCD 使用DS1307 搭配12864屏幕 数字时钟
已上传github
https://github.com/leiz-eng/Arduino-Digital-Clock  

<iframe src="//player.bilibili.com/player.html?aid=617369740&bvid=BV1784y1o7Fy&cid=1234969999&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" height="600px" width = "100%" allowfullscreen="true"> </iframe>

项目1：
红外遥控控制直流电机小风扇+3W LED，并且遥控伴随蜂鸣器声音。
https://github.com/leiz-eng/Arduino-Sensors  

<iframe src="//player.bilibili.com/player.html?aid=617292384&bvid=BV1y84y1f7BR&cid=1235768735&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" height="600px" width = "100%"> </iframe>

后续增加了对舵机和超声波传感器的控制，并且使用了protothreads来模拟多线程操作，防止delay函数影响其他功能。关于对protothreads的理解，
可以参考如下链接  
https://blog.csdn.net/qq_26226375/article/details/128833842  
以及protothreads的官方examples，在arduino ide中可以找到。
  
<iframe src="//player.bilibili.com/player.html?aid=447560286&bvid=BV1Tj411q7GD&cid=1244229603&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" height="600px" width = "100%"> </iframe>


项目2：
8x8点阵 动画展示
https://github.com/leiz-eng/Arduino-8x8-matrix

<iframe src="//player.bilibili.com/player.html?aid=359781163&bvid=BV1jX4y1x7um&cid=1236588888&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" height="600px" width = "100%"> </iframe>

项目3：
