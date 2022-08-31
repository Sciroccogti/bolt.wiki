## 用 PQ 做乘法

乘法： $A\cdot B$，$B$ 固定，$A$ 一般不固定
- $a$ 是 $A$ 的行，$b$ 是 $B$ 的列

1. 学习：将 $A$ 或训练集 $\widetilde{A}$ 按列分为 `C` 个子空间，在每个子空间中按行进行聚类，得到 `K` 个 *prototype*
2. 编码 `g(a)`：在各子空间中，找到跟 `a` 最像的 *prototype*，每个 `a` 用 $C\log_2(K)$ bit 来存储其对应的 *prototype*
   - 每个子空间 $\log_2(K)$ bit，共 $C$ 个子空间
3. 建表 `h(B)`：预先计算 $b$ 与各个 *prototype* 的内积，存储在 `C` 个 LUT 中，每个 LUT 长度为 `K`
   - 每个 `b` 都要 `C` 个长度为 `K` 的 LUT
4. 聚集：在每个子空间里算出 $b$ 与 $a$ 相近的 *prototype* 的乘积，然后相加

`ncentroid` 应该就是 `K`

`ncodebook` 应该就是子空间数 `C`