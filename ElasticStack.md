# Elastic Stack 相关技术

# 目录

<!-- TOC depthFrom:2 -->

- [1. 概述](#1-概述)
    - [1.1. 认知](#11-认知)
    - [1.2. 特性](#12-特性)
- [2. `ElasticSearch`](#2-elasticsearch)
    - [2.1. 集群](#21-集群)
        - [2.1.1. 集群与节点（cluster）](#211-集群与节点cluster)
        - [2.1.2. 客户端](#212-客户端)
    - [2.2. `API`](#22-api)
        - [2.2.1. `cat APIs`](#221-cat-apis)
        - [2.2.2. `Document APIs`](#222-document-apis)
            - [2.2.2.1. `reindex`](#2221-reindex)
        - [2.2.3. `Search APIs`](#223-search-apis)
    - [2.3. 数据结构](#23-数据结构)
        - [2.3.1. `Index`](#231-index)
            - [2.3.1.1. 原理](#2311-原理)
            - [2.3.1.2. `alias`](#2312-alias)
            - [2.3.1.3. `setting`](#2313-setting)
        - [2.3.2. `Mapping`](#232-mapping)
            - [2.3.2.1. `type`](#2321-type)
            - [2.3.2.2. `Field datatypes`](#2322-field-datatypes)
        - [2.3.3. `Meta-Fields`](#233-meta-fields)
        - [2.3.4. `Mapping parameters`](#234-mapping-parameters)
        - [2.3.5. `Analysis`](#235-analysis)
    - [2.4. 数据查询与聚合](#24-数据查询与聚合)
        - [2.4.1. `Search`](#241-search)
            - [2.4.1.1. `score`](#2411-score)
            - [2.4.1.2. `match`与`term`](#2412-match与term)
            - [2.4.1.3. `from`+`size`](#2413-fromsize)
            - [2.4.1.4. `Highlighting`](#2414-highlighting)
        - [2.4.2. `Query`](#242-query)
            - [2.4.2.1. `scroll query`](#2421-scroll-query)
            - [2.4.2.2. `geo queries`](#2422-geo-queries)
        - [2.4.3. `Suggesters`](#243-suggesters)
        - [2.4.4. `Aggregates`](#244-aggregates)
    - [2.5. 解决方案](#25-解决方案)
- [3. 参考文献](#3-参考文献)

<!-- /TOC -->

## 1. 概述

### 1.1. 认知

`Elastic Stack` 主要包括 `ElasticSearch`、`Logstash`、`Kibana`、`Beats`等产品。具体的产品矩阵，见[Products][] 。

主要围绕`ElasticSearch`（以下简称`ES`），说明工作原理和使用方法。其他产品，有应用则说明，无则不再赘述。

官方对于`ElasticSearch`的说明如下（[Products » Elasticsearch][]）:

> Elasticsearch is a distributed, RESTful search and analytics engine capable of solving a growing number of use cases.
> As the heart of the Elastic Stack, it centrally stores your data so you can discover the expected and uncover the unexpected.

Elasticsearch是一个分布式RESTful搜索和分析引擎，能够解决越来越多的用例。
作为Elastic Stack的核心，它集中存储您的数据，以便您可以发现预期并发现意外情况。

**我的认知**

`ElasticSearch`是一个 `分布式` 、`非关系型` 、 `支持RestFul` 、 `近实时` 、 `耗时在ms级` 、`Json结构` 的 `文档级` `全文搜索引擎`。

支持但不限于：

- 数据存储
- 全文检索
- 数据查询
- 数据聚合
- LBS查询

### 1.2. 特性

`ElasticSearch`异于其他`DB`的特征，难以评价、分辨这些特征是优点、亦或是缺点。

- 版本

## 2. `ElasticSearch`

### 2.1. 集群

> [基础概念][Basic Concepts]

#### 2.1.1. 集群与节点（cluster）

- 集群安装与配置
    - [集群安装说明][]
    - 集群发现与治理
    - 集群内通信端口
    - 集群对外通信端口
    - 资源分配（内存分配、JVM版本）
    - 版本升级
    - `x-pack` 授权与安装
- 节点类型与数量
    - [Elasticsearch Reference [6.1] » Modules » Node][Node]
    - *master脑裂*
    - [Elasticsearch集群的脑裂问题](http://blog.csdn.net/cnweike/article/details/39083089)
    - [关于Elasticsearch集群脑裂brain-split的预防与解决](http://blog.csdn.net/wuyzhen_csdn/article/details/73744233)
    - master 功能与资源配置
- date数据容灾
    - master 节点数量、节点内存
    - date 物理机分离，多机部署，使用复制分片
    - docker部署
- 复制分片（replicas）数量
- 分片数量与分页
- 分布式文档存储
    - [Elasticsearch: 权威指南 » 基础入门 » 分布式文档存储](https://www.elastic.co/guide/cn/elasticsearch/guide/current/distributed-docs.html) 

#### 2.1.2. 客户端

### 2.2. `API`

#### 2.2.1. `cat APIs`

#### 2.2.2. `Document APIs`

##### 2.2.2.1. `reindex`

- 根据源数据中`@timestamp`重建索引到对应时间下；当然，需要事先使用`index template`创建对应模板

```JSON
{
    source: { // 源数据索引
      // host: '', // 源数据地址
      // username: '', // basic auth账号密码
      // password: '',
      index: SourceIndexName,
      // query: { // 查询条件
      // },
      size: 1, // 每次scroll的数量
    },
    dest: {
      index: TargetIndexName,
      type: 'doc',
    },
    script: { // 执行脚本
      lang: 'painless',
      source: "def dateString = ctx._source['@timestamp'].toString(); " +
        'def inputFormat = new SimpleDateFormat("yyyy-MM-dd");' +
        'def myDate = inputFormat.parse(dateString);' +
        "def outputFormat = new SimpleDateFormat('yyyyMM');" +
        'def formatTime = outputFormat.format(myDate);' +
        "ctx._index = 'access-logger-' + (formatTime);",
    },
};
```

#### 2.2.3. `Search APIs`

### 2.3. 数据结构

- 业务能力
    - 非关系
        - 字段冗余
        - JSON数据格式
- 非实时数据（库存、价格）
    - 数据统计延迟

#### 2.3.1. `Index`

##### 2.3.1.1. 原理

- 倒排索引

##### 2.3.1.2. `alias`

##### 2.3.1.3. `setting`

- `routing`

#### 2.3.2. `Mapping`

- 只增不可删改

##### 2.3.2.1. `type`

- [Removal of mapping types][]
  
##### 2.3.2.2. `Field datatypes`

- [字段类型(field type)](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html)

#### 2.3.3. `Meta-Fields`

- _source

#### 2.3.4. `Mapping parameters`

- store

#### 2.3.5. `Analysis`

- Analyzers
- Tokenizers
    - 中文分词（IK、jieba）
    - 拼音分词（pinyin）

### 2.4. 数据查询与聚合

#### 2.4.1. `Search`

##### 2.4.1.1. `score`

- [How scoring works in Elasticsearch](https://www.compose.com/articles/how-scoring-works-in-elasticsearch/)
- tf-idf
- BM25，[BM25 The Next Generation of Lucene Relevance](http://opensourceconnections.com/blog/2015/10/16/bm25-the-next-generation-of-lucene-relevation/)

##### 2.4.1.2. `match`与`term`

- [elasticsearch 查询（match和term）](https://www.cnblogs.com/yjf512/p/4897294.html)
- [suggest & search](https://github.com/diandainfo/ess_api/blob/master/doc/elasticsearch/search/readme.md#3-suggest)

##### 2.4.1.3. `from`+`size`

- [Elasticsearch Reference [6.1] » Search APIs » Request Body Search » From / Size](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-from-size.html)
- `max_result_window`

##### 2.4.1.4. `Highlighting`

- [Elasticsearch Reference [6.1] » Search APIs » Request Body Search » Highlighting](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-highlighting.html)

#### 2.4.2. `Query`

##### 2.4.2.1. `scroll query`

##### 2.4.2.2. `geo queries`

#### 2.4.3. `Suggesters`

#### 2.4.4. `Aggregates`

- 解决问题：多维度聚合、top级查询
- [top级聚合：Elasticsearch Reference [6.1] » Aggregations » Metrics Aggregations » Top Hits Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics-top-hits-aggregation.html)
- [sum聚合：Elasticsearch Reference [6.1] » Aggregations » Metrics Aggregations » Sum Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics-sum-aggregation.html)
- [子查询、交叉维度聚合：Elasticsearch Reference [6.1] » Aggregations » Bucket Aggregations » Children Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-children-aggregation.html)

### 2.5. 解决方案

## 3. 参考文献

> [《搜索实现的简单说明》](https://github.com/occultskyrong/blog/blob/master/public/docs/elastic_stack/search.md)
>
> [elastic中文社区](http://elasticsearch.cn/)
>
> [elastic/elasticsearch-definitive-guide](https://github.com/elastic/elasticsearch-definitive-guide)
>
> [《Elasticsearch: 权威指南》](http://106.186.120.253/preview/foreword_id.html)
>
> [Elasticsearch 权威指南（中文版）](http://es.xiaoleilu.com/)
>
> 《Elasticsearch服务器开发(第2版)》(实体书)
>

---

<!-- elastic.co -->
[Products]: https://www.elastic.co/products
[Products » Elasticsearch]: https://www.elastic.co/products/elasticsearch
[Removal of mapping types]: https://www.elastic.co/guide/en/elasticsearch/reference/current/removal-of-types.html
<!-- elastic.co/guide -->

<!-- GitHub -->

<!-- CSDN -->

[Basic Concepts]:https://www.elastic.co/guide/en/elasticsearch/reference/6.1/_basic_concepts.html
[集群安装说明]: https://github.com/diandainfo/search_api_server/blob/master/doc/Installation.md#elasticsearch
[Node]: https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-node.html#modules-node
