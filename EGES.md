# Billion-scale Commodity Embedding for E-commerce Recommendation in Alibaba 

## 1.文章介绍
  文章是阿里、香港科技大学联合发在18年KDD会议上，目前谷歌学术引用次数达191次。

## 2.文章动机
  淘宝的推荐系统面对着三大挑战：
  * 可扩展性：尽管很多现有方法在百万级别的数据上能够很好运作，但是他们在十亿、二十亿级别淘宝用户上不可行。
  * 稀疏性：庞大的用户群体，庞大的物品集合，每个用户仅仅和很少一部分商品有关联。
  * 冷启动问题：淘宝上每小时都会有数百万的商品上传，这部分商品和用户没有任何历史数据。
  
  本篇文章就是为了解决这三大问题而提出的。文章首先从用户的行为历史数据中**构建了一个基于物品的图**，能够得到所有物品的embeddings，利用embeddings可以计算出物品之间的相似性。**side information 用于解决上面提到的稀疏性和冷启动问题**。文章提出了**两种将物品的embeddings和相应side information结合方法**。

![EGES_1](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_1.png)  

**文章会反复提到几个词，这里需要注意：**
   * BGE:是指利用现有的图嵌入方法（Node2vec，DeepWalk，LINE）来学到的每个物品的embedding。
   * GES:是指利用带有side information的图嵌入来提高嵌入向量的质量，从而能解决冷启动问题。
   * EGES:在GES上对side information引入权重。

## 3.具体方法
### 3.1从用户行为中构建物品图
   ![EGES_2](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_2.png)
   如图片2a所示，如果物品D和物品A在一个session中出现，那么就用一个有向边连接起来。基于每条边e_ij都给予一个权重，权重是这两个相连的物品在所有用户行为历史中相中出现的频率。在提取用户行为序列时需要除噪声，以下行为会被当作噪声：
   * 一次点击后停留不足一秒。
   * 脏用户，在短时间内过度活跃的用户。
   * 删除了与标识符相关的物品。（同一标识符在长期序列的更新后可能会完全不一样）

### 3.2基础图嵌入
![EGES_3](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_3.png)

定义这个带有权重的有向图为G=(V,E),M代表G的权重矩阵，M_ij代表由结点i到结点j的边的权重。首先通过随机游走（随机游走概率计算公式如图3所示）获得Fig 2(c)的节点序列，接着利用skip-gram算法能够学习到每个节点的embedding，为了扩大所得序列中两个节点共同出现的概率，优化目标如下所示：

![EGES_4](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_4.png)

![EGES_5](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_5.png)

![EGES_6](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_6.png)

### 3.3带有side information的图嵌入
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_7.png" width="500" height="550" align=center alt="EGES_7"/>
</div>

   side information 指的是物品的种类，商店，价格等等，作者的想法就是那些side information相似的item，他们最终embedding在向量空间中应该考的更近。
   使用w表示物品v的向量，(w_v)^0表示物品v的向量，使用（w_v）^s表示物品v的第s种类型side information的embedding，则对物品v来说，就有n+1个向量，每个向量维度为d。

![EGES_8](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_8.png)

   这样将每个side information做了一个平均池化的操作，也可以使得具有相似的side information的item在嵌入向量空间更相近。

### 3.4将权重引入区分不同side information的重要性
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_9.png" width="280" height="120" align=center alt="EGES_9"/>
</div>
用指数是为了保证每个side information的贡献是大于0的，上面公式就是可以看作每个side information占所有side information比。

## 4.实验
### 4.1数据集
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_10.png" width="620" height="224" align=center alt="EGES_10"/>
</div>

### 4.2离线实验
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_11.png" width="425" height="212" align=center alt="EGES_11"/>
</div>

* GES 和 EGES 都比 BGE 要好很多，也就是side information在这种link prediction问题上是有益于这一任务的，而且在淘宝上的增益效果要明显大于亚马逊，这是因为淘宝的side information种类更多。
* EGES 在效果上又要比 GES 要好，但是淘宝的增益幅度要低于亚马逊，文章解释这是因为淘宝效果在GES本身已经很高了，所以增益幅度没有亚马逊大。

### 4.3在线A/B Test实验
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_12.png" width="510" height="480" align=center alt="EGES_12"/>
</div>
其中Base方法代表着基于物品的协同过滤方法。这是在2017年11月取的七天的实验结果。
* EGES 和 GES 一直都高于 Base 和 BGE 证明了融入side information的有效性。
* 一个手工调整好的神经网络架构要优于BGE。

### 4.4Case Study
![EGES_13](https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_13.png)  

可以看到乒乓球球鞋和羽毛球球鞋embedding靠的很近，而喜欢足球的离得较远。

<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_14.png" width="527" height="439" align=center alt="EGES_14"/>
</div>

看出基于EGES选择出的相似商品很类似

<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_15.png" width="510" height="350" align=center alt="EGES_15"/>
</div>

可以看出权重部分，除了商品本身embedding重要以外，还有店铺的重要性也很高。


## 5.系统和具体操作
<div align=center>
<img src="https://github.com/DongYiiiii/paper_reading_note_wiki/blob/master/picture/EGES_16.png" width="556" height="375" align=center alt="EGES_16"/>
</div>









