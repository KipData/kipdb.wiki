* Level 0内存化
* 多Table实现：SkipTable, SSTable(已有)

## Level 0内存化
参考论文：[WAL-assisted Tiering: Painlessly Improving Your Favorite Log-Structured KV Store Instead of Building a New One](https://dl.acm.org/doi/10.1145/3422575.3422802)

通过扩大WAL的作用范围，将Level 0-1等上层易触发Compaction的SSTable存储于DRAM中，平衡现在DRAM价格的下跌以及文中块DRAM的数据安全，在优化主要持久层读取性能瓶颈的Level 0同时，避免Level 0与Level 1频繁的多(相较于下层Level)文件Major Compaction而避免写流量。
提高Level 0的读取速度并减少其产生Major Compaction时产生的大量冗余写流量，对SSD存储场景影响较大(可以提高使用寿命)

对应PR: https://github.com/KipData/KipDB/pull/25

## 多Table实现
参考论文：[UniKV: Toward High-Performance and Scalable KV Storage in Mixed Workloads via Unified Indexing](https://ieeexplore.ieee.org/document/9101876)

Tips：仅参考Level 0的优化，忽略论文中对其他层的读放大优化

缓解L0层的读放大，提升L0层的查找性能。建立在Level 0内存化的基础上，通过实现SkipTable(使用SkipList作为类SSTable实现)用于重复利用Immutable并提供有序化以提高原HashTable导致的范围读取性能。
提供多实现，以支持SSTable拓展(例：SkipTable)

Task:
* 当前SSTable抽离逻辑，将对应API抽象为trait: Table
* Table基本API：
  * query
  * len
  * size_of_disk
  * gen
  * level
* Loader支持多Table类型生成(Tips: 改名为Table,且取出IoType::Mem类型)
* 新增SkipTable: 基于内存的Table，以Immut Memtable作为Inner，进行实现(Tips: 可复用MemIter)

## Seek Compaction
根据SSTable的seek/query miss触发的Major Compaction, 对查询场景进行优化

Tips: 参考[LevelDB Seek Compaction](http://blog.mrcroxx.com/posts/code-reading/leveldb-made-simple/9-compaction/#24-size-compaction%E7%9A%84%E8%A7%A6%E5%8F%91:~:text=SignalAll()%3B%0A%7D-,2.5%20Seek%20Compaction%E7%9A%84%E8%A7%A6%E5%8F%91,-%E5%9C%A8%E4%BB%8B%E7%BB%8DSeek)，复用目前Major Compaction代码并进行Sized/Seek对应的Compaction方法进行重命名

## Minor Compaction SSTable下沉优化
当Minor产生的SSTable放置到Level 0时进行Level 1对应SSTable的数据范围检测，判断是否冲突，若未冲突则直接下沉到Level 1

参考资料：[Minor Compaction范围的确定](http://blog.mrcroxx.com/posts/code-reading/leveldb-made-simple/9-compaction/#26-manual-compaction%E7%9A%84%E8%A7%A6%E5%8F%91:~:text=%E7%94%B1%E4%BA%8Elevel%200%E4%B8%ADSSTable%E9%97%B4%E5%8F%AF%E8%83%BD%E5%AD%98%E5%9C%A8overlap%EF%BC%8C%E5%8F%91%E7%94%9F%E5%9C%A8level%200%3D%3E1%E7%9A%84Major%20Compaction%E5%BC%80%E9%94%80%E7%9B%B8%E5%AF%B9%E8%BE%83%E5%A4%A7%E3%80%82%E4%B8%BA%E4%BA%86%E5%B0%BD%E5%8F%AF%E8%83%BD%E9%81%BF%E5%85%8Dlevel%200%3D%3E1%E7%9A%84Major%20Compaction%E5%BC%80%E9%94%80%E5%B9%B6%E9%81%BF%E5%85%8D%E4%B8%80%E4%BA%9B%E5%BC%80%E9%94%80%E8%BE%83%E5%A4%A7%E7%9A%84Manifest%E6%96%87%E4%BB%B6%E6%93%8D%E4%BD%9C%EF%BC%8CLevelDB%E4%BC%9A%E5%B0%86Minor%20Comapction%E4%BA%A7%E7%94%9F%E7%9A%84MemTable%E5%B0%BD%E5%8F%AF%E8%83%BD%E6%8E%A8%E8%87%B3%E6%9B%B4%E9%AB%98level%E3%80%82)

