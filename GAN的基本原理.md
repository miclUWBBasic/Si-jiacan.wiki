GAN基本原理参考的内容：
1. https://www.zhihu.com/question/63493495/answer/253693995
2. https://www.zhihu.com/topic/20070859/hot
3. https://www.leiphone.com/news/201706/ty7H504cn7l6EVLd.html

最简单的一个基于[deep learning工具箱](https://github.com/miclUWBBasic/Si-jiacan/wiki/Deep-learning%E5%B7%A5%E5%85%B7%E7%AE%B1%E7%9A%84%E4%BD%BF%E7%94%A8)工具的使用的资料可以查阅：http://blog.csdn.net/on2way/article/details/50390018
主要符号说明：
![主要符号说明](https://pic3.zhimg.com/v2-bf3fc922c94d8869c4a15cdc8eebb0f8_r.jpg)

目标公式：
 ![主要公式](https://static.leiphone.com/uploads/new/article/740_740/201706/59351342e5fcf.png?imageMogr2/format/jpg/quality/90)       

这个公式既然是最大最小的优化，那就不是一步完成的，其实对比我们的分析过程也是这样的，这里现优化D，然后在取优化G，本质上是两个优化问题，把拆解就如同下面两个公式：

优化D：![优化D](https://static.leiphone.com/uploads/new/article/740_740/201706/593513bbbbd0c.png?imageMogr2/format/jpg/quality/90)

优化G: ![优化G](https://static.leiphone.com/uploads/new/article/740_740/201706/593513da069b0.png?imageMogr2/format/jpg/quality/90)


