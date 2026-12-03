# 大量数据中的快速检索

《高级算法设计与分析》课程大作业问题 1。项目将实现一个 Python 命令行工具，读取参考对象和查询的 TSV 文件，按共同特征数返回 Top-k。直接扫描作为基线，排序索引通过二分查找定位候选。

## 开始协作

1. 阅读[五人分工与 Agent 执行指南](./%E9%97%AE%E9%A2%981_%E4%BA%94%E4%BA%BA%E5%88%86%E5%B7%A5%E4%B8%8EAgent%E6%89%A7%E8%A1%8C%E6%8C%87%E5%8D%97.md)，查看共用接口和可复制的启动指令。
2. 打开下表中自己的 Issue，按建议分支开始工作。李程浩先提交共用接口和小样例，其他成员按接口并行开发。
3. 在 PR 描述中关联 Issue，并附上运行记录。完成两种算法的全量对拍后再测性能。

| Issue | 负责人 |
| --- | --- |
| [#1 实现命令行、TSV 接口与项目集成](https://github.com/rootrisk/feature-overlap-search/issues/1) | 李程浩（组长） |
| [#2 实现直接扫描基线](https://github.com/rootrisk/feature-overlap-search/issues/2) | 唐宇天 |
| [#3 实现排序索引与二分检索](https://github.com/rootrisk/feature-overlap-search/issues/3) | 郑敦凯 |
| [#4 建立正确性测试、全量对拍与 CI](https://github.com/rootrisk/feature-overlap-search/issues/4) | 古哲 |
| [#5 运行性能实验并分析时间与内存](https://github.com/rootrisk/feature-overlap-search/issues/5) | 刘恒星 |

## 配套数据

从课程数据包取得 `student_data/01_search/`，放在项目检出目录。使用课程小样例验证输出格式，再对 `medium_10k` 和 `large_100k` 运行正确性和性能实验。CLI 与实际运行命令由 Issue #1 补齐。
