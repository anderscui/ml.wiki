日常生活中的推荐：电影/书籍/餐厅：朋友/同事；

--

我们为什么需要推荐？信息过载（overloading）

还有其它方法吗？搜索引擎

--

推荐系统 vs. 搜索引擎

推荐系统：push；
搜索引擎：pull；

--

常见的推荐系统应用（Amazon，豆瓣（电台，豆瓣猜），Last.fm，大众点评（虽然比较烂），Reddit/Hacker News）

各应用的screenshots

--

由上述各应用可帮助了解：

推荐系统概览 （基本术语）


--

目前已经有大量应用，它们的前身是什么？

推荐系统简史 （领域内第一篇论文）

1. Tapestry
2. GroupLens
3. ...
4. Amazon
5. Netflix
6. ...

--

到底什么是好的推荐系统？

各种评测介绍

--

基本方法：

1. 非个性化；豆瓣TOP 250；（link）
2. CBF；电影/文档推荐，Excel例子；
3. UserCF（Collaborative Filtering）；
4. ItemCF；（基于邻域，第二篇论文）

CF基本模型：

![Basic Model](http://www.mathackers.com/wp-content/uploads/2015/06/rec_sys_basic_model.png)

--

哈利波特问题？

--

其它思路与方法

Tag（TFIDF）
社交网络：Trust；

-- 

主要问题和挑战：

1. 冷启动；
2. 时间效应；
3. 地理位置上下文；

--

重点：

1. UserCF；
2. ItemCF；
3. MovieLens；
4. Pearson/Cosine；
5. TFIDF
6. ...

--

参考：

1. Coursera
2. 推荐系统实践
3. 集体智慧编程 第二章
