# 排序索引与二分检索

贡献人 郑敦凯，负责 Issue [#3](https://github.com/rootrisk/feature-overlap-search/issues/3) 的 `algorithms/index.py` 和本小节。

## 方法

索引把每个参考对象展开为若干条 `(特征, ref_id)` 倒排记录，再按特征字典序排序。查询时对每个查询特征用两次二分查找定位相同特征的连续区间，遍历区间把分数累加到对应参考对象，最后按 `(-overlap, ref_id)` 排序取前 `k` 个。索引在 `build` 阶段构建一次，供该批查询重复使用。

`build(references)` 不修改传入的记录，返回 `IndexState`。其中 `features` 是按特征排序的投稿记录特征数组，`ref_ids` 是与之等长的参考对象 ID 数组。两个数组分开存放，使二分查找只比较特征，区间内再按位置读取 ID，避免为每条投稿复制二元组。

```text
build(references):
    postings ← 空列表
    for (ref_id, F) in references:
        for f in F:
            postings.append((f, ref_id))
    按特征字典序稳定排序 postings
    return (features = postings 中全部特征,
            ref_ids  = postings 中全部 ID)

search(state, Q, k):
    scores ← 空映射
    for f in Q:
        left  ← lower_bound(state.features, f)
        right ← upper_bound(state.features, f)
        for i in [left, right):
            scores[state.ref_ids[i]] += 1
    ranked ← 把 scores 转成 (ref_id, overlap) 并按 (-overlap, ref_id) 排序
    return ranked 的前 k 项
```

`search` 只在特征命中时写入映射，因此结果天然只包含正分候选；无正分候选的查询返回空列表，由 `write_results` 省略数据行。

## 正确性

对任意查询特征 $f$，排序后的投稿记录中所有满足 `feature == f` 的记录构成一个连续区间。`bisect_left` 和 `bisect_right` 分别给出该区间的左右端点，遍历区间即可恰好访问所有含特征 $f$ 的参考对象。每个参考对象 $r$ 的累计分数等于查询特征集合 $Q$ 中满足 $f \in F_r$ 的特征个数，即 $\lvert Q \cap F_r \rvert$。由于特征在 `frozenset` 中唯一，每个共同特征只贡献一次。最后按统一排序键取前 `k` 个，与直接扫描的结果一致。

## 复杂度

设参考对象数为 $N$，投稿总数为 $M=\sum_r \lvert F_r\rvert$，单条查询的特征数为 $q$，查询特征 $f$ 的命中区间长度为 $h_f$，正分候选数为 $c$。

- **构建**　生成 $M$ 条记录并排序，时间 $O(M\log M)$，额外空间 $O(M)$，用于两个平行数组。
- **二分定位**　每个查询特征两次二分，共 $O(q\log M)$。
- **区间遍历与计分**　总代价 $O\!\left(\sum_f h_f\right)$，即所有命中记录的条数。
- **候选排序**　对 $c$ 个候选排序，$O(c\log c)$，最坏 $O(N\log N)$。
- **单次查询**　$O\!\left(q\log M+\sum_f h_f+c\log c\right)$；整批查询复用同一索引。

高频特征的命中区间很长，会主导区间遍历成本，极端情况下（所有对象共享某特征）退化为接近直接扫描。低频特征则因二分跳过了大量无关记录。因此索引的收益取决于查询特征的长度分布和特征频率的偏斜程度。若需要进一步优化，可在构建时缓存每个特征的区间端点（额外 $O(U)$ 空间，$U$ 为不同特征数），以空间换时间。

## 验收记录

已完成的本地验证：

1. 手算边界用例全部通过：共享多个特征、同分按 ID 排序并截断到 `k=1`、特征位于索引首尾、查询特征不存在、候选少于 `k`、`k=0`、空查询，以及 `build` 不改变输入顺序和内容。
2. 随机对拍：300 轮、每轮 20 条查询，与内存中的朴素扫描逐条比较，结果完全一致。
3. 接入 Issue #1 的 CLI 后，用课程小样例运行 `--algo index`，输出与 `examples/expected.tsv` 完全一致：

```bash
python main.py search --db examples/reference.tsv --query examples/queries.tsv --algo index --k 4 --out index-results.tsv
diff -u examples/expected.tsv index-results.tsv
```

4. 小规模干跑：合成 10,000 个参考对象（共 73,860 条投稿）和 200 条查询，与朴素扫描结果一致；本机一次运行中 `build` 约 0.07 秒，整批索引查询约 0.52 秒，朴素扫描约 1.17 秒。该数据为合成样例，不作为正式实验结论。

待测事项：

- `student_data/01_search/medium_10k` 和 `large_100k` 的正式对拍与耗时、内存数据尚未取得课程数据包，需在数据就位后用 Issue #4 的 `tests/compare_results.py` 和 Issue #5 的基准脚本补测。
- 与唐宇天的 `feat/scan` 分支合并后，需要在同一检出中运行两种算法完成全量对拍。

## 答辩提纲（1 分 45 秒）

- 用一条查询说明排序后的投稿记录如何形成连续区间，现场指出二分得到的左右端点。
- 演示区间内累计计分，以及同分时按 `ref_id` 升序的排序规则。
- 对照复杂度说明建库成本、单次查询成本，以及高频特征使索引退化为扫描的原因。
