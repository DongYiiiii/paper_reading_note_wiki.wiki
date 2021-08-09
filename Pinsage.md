# Graph Convolutional Neural Networks forWeb-Scale Recommender Systems
## 1.文章介绍
文章是由Rex Ying第一作者，来自于Pinterest，作者h指数为16，并且也是与stanford大学联合发表，目前文章在谷歌学术引用次数1062次。

## 2.文章动机
为了让图结构的深度学习能够运用在十亿级别的物品和用户的场景下。作者设计了一种新的基于GCN的算法PinSage，这一算法将随机游走和GCN结合生成节点的embedding，这种embedding有效融合了图结构与节点特征信息。

为什么原始的GCN很难应用于大型的实际数据上，因为基于GCN的方法需要在训练中对整张图做拉普拉斯处理，并且潜在的图有上十亿的节点，并且图的结构永远都在变化。

文章的贡献总结为以下几点：