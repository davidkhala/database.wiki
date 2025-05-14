https://developer.aliyun.com/article/766285
- Replacing Apache Solr
  - 特别是后面 ELK 这个概念的流行，几乎完全忘记了 Solr 的存在
- Wrap Lucene
  - > 完美封装了 Lucene 核心库，设计了友好的 Restful-API
- > 若数据无需严格事务机制隔离，可以采用 Elasticsearch 替代
  - Relational 设计上侧重了读写性能平衡
- Elastic 产品本身没有设计时间序列这个领域
  - 数值类型上不像时间序列数据库做过特别处理
  - 但是随着 ELK 的流行，很多公司采用 ELK 来构建监控体系（生态优势和使用便利性）
# Integration
- https://developer.aliyun.com/article/763314?groupCode=es