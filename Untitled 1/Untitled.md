#   
浅谈矢量网络分析仪校准件里的核心部件负载

Original 波络科技 波络科技 _2024-03-29 12:03_ _广东_

校准套件里的精密负载直接影响校准后测试反射的指标如Return Loss，SWR，smith圆图的阻抗等。国外网站有提如何去测试回波损耗42dB的精密负载。我们深度为您解读里面的know how！  
  
其实，精密负载实现的难度在于其分布参数的影响。其等效电路可以理解为一个简单的电阻和电感的串联。

![Image](https://mmbiz.qpic.cn/mmbiz_png/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vIUtgEUs0sCDsFQQhWFkiczrIldIcVic9VJjFsGFGpr2rdYuDjCPfsY43Q/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

理想的负载应该是纯阻，比如通常通信领域用的50欧或有线电视领域的75欧。

Ls应该为0。但实际的负载内部悬置微带线的电阻片（我们标题图片里拆解的右边的小片片）不可避免存在等效的串联电感。直接的后果就是随着频率的升高，感抗也会变大。

所以，简单判断负载是否损坏，可以用万用表测内芯和外壳间的电阻。但如果要知道负载的高频性能，就必须用高频的连续波去激励。直流的万用表就无能为力了。  

接下来我们就用矢量网络分析仪来深度评估负载的性能。

最简单的就是把校准件直接和网络仪连接（我们用的是母头3.5mm的负载，网络仪端口正好是3.5mm公头，中间无任何转接）

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vIhWvynkh1BWDae1DNaib3xjJic6rTOnIT5yEaXgd176rDBL7MFa7rCy7Q/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

可以看出，没做任何校准，20GHz以内SWR在1.08以下，说明仪表本身核心方向性的性能还是不错的。  

接下来，我们用open，short，load做校准，最后一步校准连接Load并保持不动，直接测试Load。相当于Load既当运动员又当裁判。  

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vIaicG8sqc0ZRicwsBzf8dYr2kH7AzyyKLca8WZibCoBTshj9IQcDEtB0Cg/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)  

可以看到，结果非常漂亮。SWR几乎在1.002一下。

接下来，我们把Load旋松再旋紧。

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vIXE8JxqwDFtch2cyoghP8txicqticRBgE3rhGZ6vA5mWtMguA0FA9Yoxg/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

得到的是黄色的测试曲线，Memory的红线是上一张图片的。  

Load既当运动员又当裁判，即使重新旋紧，结果还是不错的。

那我们要如何去精准的知道Load的实际性能?  

答案很简单，我们需要一个校准精度级别高于该负载的校准件，校准后再去测该负载。  

通常来讲，刚才我们做的校准只是SOLT里单端口的OSL校准。里面的负载本身是不够精准的，更精准的校准有带滑动负载的校准，Ecal校准，TRL校准。  

滑动负载的校准原理很简单，就是把负载改变5个相位值，相当于负载在smith圆图以中心为圆心，画一个圆，圆上有五个校准点，通过算法把误差修正到smith圆图的中心。

我们后面有一张图可以清楚看到，负载的实际性能就是在smith圆图靠近中心的位置，越靠近，说明负载性能越好。  

接下来，我们用校准精度更高的校准，再来测刚才的Load。

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vI9shSkJic3clVdgYVmp9cnFp2u0Ov1z68euyQnnB92TtcqJEEu2cSLQQ/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

这下，Load的性能现原形了。

不过，大厂的Load确实性能不错，即使到20GHz，SWR最大才1.03左右。

反观我们的国产校准件，这个频段普遍给的SWR也就1.055.（红线是自己校准测自己存的memory线）

由于SWR只是一个标量值，我们切换到smith圆图去看R和X的状况。

![Image](https://mmbiz.qpic.cn/mmbiz_jpg/f1JDmTS0ciaIm9eiaR1uwajicUCayQlT8vItDaIvk866ia1xYSdlWoxTH6RJGKkL16AhDeZBOu7DIalfspXNFleAVA/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

中间的红点就是Load自己校准测自己，理想化的状况。我们希望的最好的负载理想中应该是这样。  

黄线是把smith圆图每格坐标打到50mu的结果，正如前面所提到，还真是分布在小圆圈以内。  

好了，我们来总结一下：负载可以等效为Rs和Ls的串联。如果要准确评估精密的Load。必须用精度更高的校准方法校准后去评估。  

我们的经验，如果用85052D校准后去测一个Load，Load的性能会偏好很多。  

为了得到Load的真实性能，我们采用精度级别更高的校准。更严苛的去测试我们的Load。通常拿到我们的Load，会比较放心去用。  

  
