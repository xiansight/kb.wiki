# 深度学习  

## 一、理论  

***
### 深度学习发展历史过程  
* 感知机  
心理学家弗兰克· 罗森布拉特(Frank Rosenblatt)构想了感知机。  
* 神经网络  
准确的说应该是「人工神经网络（ANN，Artificial Neural Networks）」就是多层感知机（今天感知机通常被称为神经元）而已，只不过在这个阶段，只有一层——输出层。  
* 联结主义（Connectionism）  
* 反向传播BP的基本思想  
反向传播由上世纪60年代早期多位研究人员提出，70年代，由Seppo Linnainmaa引入电脑运行，但是，Paul Werbos在1974年的博士毕业论文中深刻分析了将之用于神经网络方面的可能性，成为美国第一位提出可以将其用于神经网络的研究人员。我们可以利用微积分将一些导致输出层任何训练集误差的原因分配给前一隐藏层的每个神经元，如果还有另外一层隐藏层，我们可以将这些原因再做分配，以此类推——我们在反向传播这些误差。而且，如果修改了神经网络（包括那些隐藏层）任一权重值，我们还可以找出误差会有多大变化，通过优化技巧（时间长，典型的随机梯度下降）找出最小化误差的最佳权值。不幸的是，科学圈里几乎无人知道Werbo的研究。1982年，Parker重新发现了这个研究办法并于1985年在M.I.T上发表了一篇相关报道。就在Parker报道后不久，Rumelhart, Hinton和Williams也重新发现了这个方法，他们最终成功地让这个方法家喻户晓，也主要归功于陈述观点的框架非常清晰。这三位作者没有止步于介绍新学习算法，而是走得更远。同年，他们发表了更有深度的文章《Learning internal representations by error propagation》。神经网络也因此重新复活了。  
* 神经网络获得视觉  
1989年，Yann LeCunn在AT&T Bell实验室验证了一个反向传播在现实世界中的杰出应用，即「反向传播应用于手写邮编识别（Backpropagation Applied to Handwritten Zip Code Recognition）」。  
* 卷积神经网络（CNNs/ConvNets）  
卷积的思想最开始被称作「权值共享」，也在1986年Rumelhart、Hinton和Williams关于反向传播的延伸分析中得到了切实讨论。LeCun也在贝尔实验室继续支持卷积神经网络，其相应的研究成果也最终在上世纪90年代中期成功应用于支票读取。    
* 神经网络进入无监督学习时期  



## 二、技术  
***

### 算法  
* 多层感知器（MLP）  
* 卷积神经网络（[CNN](https://github.com/xiansight/kb/wiki/cnn)）  
* 递归神经网络（[RNN](https://github.com/xiansight/kb/wiki/rnn)）  
* 长短期记忆网络（LSTM）  
* 序列-序列模型  
* 浅层神经网络  
  * word2vec  

### 编程语言  
* [Python](https://github.com/xiansight/kb/wiki/python)  


### 框架技术  
* [tensorflow](https://github.com/xiansight/kb/wiki/tensorflow)  
* Caffe  
* Keras    
* MXNet  


## 三、需求  
***

* 语音  
* 图像  
  * 人脸识别  
从人脸识别到万物识别，再到机器眼，三步走。  
* NLP  
## 四、产品  
***


## 五、公司  
***

## 六、专家  
***

## 七、开源项目  
***  

## 八、技术测评  
* TRECVID  
<http://trecvid.nist.gov>  
TRECVID是视频检索领域最权威的国际评测，由美国国家标准技术局（National Institute of Standards and Technology, NIST）组织，得到了包括美国国防部高级研究计划局 (DARPA) 在内的美国多个政府部门的支持，代表国际视频相关技术的领先水平。  
* RoboCup  
RoboCup 是目前全球规模最大、水平最高、影响最广的机器人专业赛事，其机器人足球项目被分为仿真组、小型组、大型组、标准平台组和人形组五个组别，代表了未来几年双足人形机器人进行足球比赛的技术方向。  
  
 