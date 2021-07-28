# Billion-scale Commodity Embedding for E-commerce Recommendation in Alibaba 

## 文章介绍
  文章是阿里、香港科技大学联合发在18年KDD会议上，目前谷歌学术引用次数达191次。

## 文章动机
  淘宝的推荐系统面对着三大挑战：
  * 可扩展性
  * 稀疏性
  * 冷启动问题
  
  本篇文章就是为了解决这三大问题而提出的。文章首先从用户的行为历史数据中**构建了一个基于物品的图**，能够得到所有物品的embeddings，利用embeddings可以计算出物品之间的相似性。**side information 用于解决上面提到的稀疏性和冷启动问题**。文章提出了**两种将物品的embeddings和相应side information结合方法**。


***
