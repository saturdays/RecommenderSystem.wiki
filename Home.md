# Systems:
## 系统
1. 特征服务、样本流、延时标签
2. 模型训练服务，预估服务
3. 推荐服务流程：召回、粗排、精排、后处理
4. 高热池、社会化池、冷启动池 ...
## 召回模型
### 相似召回策略
1. 热门召回
2. 长期偏好
3. TF-IDF相关文章
### 协同召回
1. usercf, itemcf
### 向量化
1. word2vec：通过调节采样参数实现召回文章的分布
2. paragraph_vector：加入user个性化 https://cs.stanford.edu/~quocle/paragraph_vector.pdf
3. GraphEmbedding:  随机游走序列，可替换
4. FFM : （1）1:10负例采样。（2）建立索引时引入时长参数（3）早期打压召回文章数量，慢慢扩量
## 排序目标
1. 点击率
2. 有效点击率
3. 播放时长
4. 点赞、分享、评论
5. 目标融合
6. 多目标联合训练
## 后处理策略
1. 固定槽位
2. 类别打散
3. 热门加权
4. 冷启动策略
## 分析工具
1. FeatureImportance
2. 预估和直接指标alignment监控
3. UAUC计算
4. Doc Level的指标监控
## 模型结构
1. FM
2. FFM
3. 手工构造Field的FFM
4. WideDeep: 有手工交叉的LR项
5. DeepFM