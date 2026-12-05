# Rucbase 存储层实现

基于中国人民大学 Rucbase 教学框架的 C++17 个人工程项目。我在存储管理实验中实现了磁盘页读写、缓冲池和定长记录管理，覆盖从文件偏移定位到跨页扫描的存储链路。项目记录时间为 2024 年 12 月。

## 实现模块

| 模块 | 实现内容 |
| --- | --- |
| [磁盘管理](src/storage/disk_manager.cpp) | 按页号和页大小定位文件偏移，通过 POSIX 接口读写页面，分配页号并管理文件描述符。 |
| [缓冲池](src/storage/buffer_pool_manager.cpp) | 用页表映射逻辑页到内存帧，优先分配空闲帧。通过 pin/unpin、脏页标记和淘汰回写管理页面。 |
| [LRU 替换](src/replacer/lru_replacer.cpp) | 用链表与哈希索引管理可淘汰帧。页面被固定时移出候选列表，取消固定后重新进入列表。 |
| [记录管理](src/record/rm_file_handle.cpp) | 用位图标记记录槽位，维护空闲页链表，通过页号和槽位号定位记录并执行增删改查。 |
| [记录扫描](src/record/rm_scan.cpp) | 根据位图跳过空槽，跨页遍历有效记录。 |

## 阅读与集成

五个源文件沿用上游目录结构，可结合 [Rucbase 存储管理实验文档](https://github.com/ruc-dbsys/rucbase-lab/blob/7d2e1451242a9fa7cf0b8bf7b54ca9193f6e95d8/docs/Rucbase-Lab1%5B%E5%AD%98%E5%82%A8%E7%AE%A1%E7%90%86%E5%AE%9E%E9%AA%8C%E6%96%87%E6%A1%A3%5D.md) 阅读。集成时将这些实现放入兼容的 Rucbase 框架，使用框架提供的头文件和构建配置。源文件保留归档编码。若中文注释显示乱码，可在本地编辑器中用 GB18030 重新打开相应文件。

## 项目背景与许可

Rucbase 由中国人民大学数据库教学团队开发。本项目对应上游存储管理实验中的缓冲池与记录管理两项任务。数据库设计赛可作为了解同类数据库内核工程的背景。 [Rucbase 上游框架](https://github.com/ruc-dbsys/rucbase-lab) · [2024 年全国大学生计算机系统能力大赛数据库管理系统设计赛](https://gitlab.eduxiji.net/csc1/csc-db/db2024)

源码沿用原文件的版权声明和 [木兰宽松许可证第 2 版](LICENSE)。
