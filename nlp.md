


# 自然语言处理  

## 理论  

***

## 技术  

***
### 理解单词  
* 分词(word segmentation)  
分词方法可以分为基于词典和基于统计两种方法，最新的方法是多种方法的混合。  
* 词性标注（Part-of-speech tagging）  
  * 词性标注方法  
词性标注主要分为基于规则的和基于统计的方法。最初采用的方法是隐马尔科夫生成式模型， 然后是判别式的最大熵模型、支持向量机模型，目前学术界通常采用结构感知器模型和条件随机场模型。随着深度学习技术的发展，研究者们也提出了很多有效的基于深层神经网络的词性标注方法。
  * 词性歧义消解  
  * 未知词词性识别
* 提取关键词  
* 提取实体  
  * 外国译名识别  
  * 中国人名识别  
  * 地名识别  
  * 机构名识别  
* 新词识别  
* 文字校对（Text-proofing）  

### 理解句子  
* 句法分析（Parsing)    
根据文法规则的来源不同，句法分析器的构建方法总体来说可以分为两大类：人工书写规则，从数据中自动学习规则。  
   * 依存句法分析  
依存语法存在一个共同的基本假设：句法结构本质上包含词和词之间的依存（修饰）关系。一个依存关系连接两个词，分别是核心词（head）和依存词（dependent）。依存关系可以细分为不同的类型，表示两个词之间的具体句法关系。数据驱动的依存句法分析方法主要有两种主流方法：基于图（ graph-based）的分析方法和基于转移（ transition-based）的分析方法。  
     * 基于图的依存句法分析方法  
     * 基于转移的依存句法分析方法    
     * 多模型融合的依存句法分析方法  
   * 短语结构句法分析  
* 情感分析  
* 问答系统（Question answering）  
* 机器翻译（Machine translation）  

### 理解篇章  
* 自动摘要（Automatic summarization）  
  * 单篇文摘  
  * 多篇文摘  
* 文本分类（Text categorization）  
对文档进行分类，一般需要经过两个步骤：（1）文本表示，以及（2）学习。文本表示将无结构化的文本内容转化成结构化的特征向量形式，作为分类模型的输入。在得到文本对应的特征向量后，就可以采用各种分类或聚类模型，根据特征向量训练分类器。  
  * 文本表示  
  * 学习分类  
  * 分类模型  
文本分类模型研究层出不穷，随着深度学习的发展，深度神经网络模型也在文本分类任务上取得了巨大进展。文本分类模型划分为以下三类
    * 基于规则的分类模型   
      * 决策树（Decision Tree）  
      * 随机森林（Random Forest）  
      * RIPPER算法
    * 基于机器学习的分类模型   
      * 贝叶斯分类器（Naïve Bayes）  
      * 线性分类器（逻辑回归Logistic Regression）  
      * 支持向量机（Support Vector Machine, SVM）  
      * 最大熵分类器  
    * 基于神经网络的方法   
      * 多层感知机（Multilayer Perceptron, MLP） 
前向神经网络：多层感知机（Multilayer Perceptron, MLP）是一种典型的前向神经网络。它能够自动学习多层神经网络，将输入特征向量映射到对应的类别标签上。  
      * 卷积神经网络（Convolutional Neural Network, CNN）  
      * 循环神经网络（Recurrent Neural Network, RNN）  
基于 CNN 和 RNN 的文本分类模型输入均为原始的词序列，输出为该文本在所有类别上的概率分布。词序列中的每个词项均以词向量的形式作为输入。  
      * 长短时记忆网络（LSTM）  

* 文本聚类  
  * 聚类算法  
    * k-means  
    * 层次聚类或谱聚类（spectral clustering）  
* 自然语言生成（Natural language generation）  
* 信息检索（Information retrieval, IR）  
  * 语义搜索（Semantic Search）  
* 信息抽取（Information extraction）  


***


## 需求  

***

## OCR文字识别  
## 文本检索  
## 新闻分类  
## 互联网观点挖掘  
## 垃圾邮件检测  
## 搜索引擎  
## OCR文字识别  

## 产品  

***

## [公司](https://github.com/xiansight/kb/wiki/nlpcompany)  