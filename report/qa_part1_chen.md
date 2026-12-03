# PART 1 Q&A — Chen Letian

**覆盖幻灯片 1–6：退化现象、训练误差、论文证据、三种子**

> 原则：**会答就答到点上，不会答就说「这是我们没做的，我可以说明为什么」**。
> 不要硬编，编错一个数字比说不知道更糟。

---

## A. 概念类（最可能被问）

### Q1. 为什么 56 层网络「包含」20 层网络？

**A.** A residual block computes `y = F(x) + x`. If a group of layers should do
nothing, `F` can be driven to zero and the block passes its input through
unchanged. So extra layers can be appended without changing the function the
network computes — in principle the deeper model can do everything the
shallower one does.

（中文：残差块里 β 和 γ 可以把 F 压到 0，输出就等于输入）

**追问风险**：plain 网络里没有捷径，恒等映射**严格来说不能精确表示**（ReLU 会把负值截断）。若被追问：

> Strictly, with ReLU the identity is not exactly representable — a plain block
> cannot pass negative activations through untouched. The paper's argument is
> heuristic: the deeper network can at least approximate the identity, and in
> practice it is worse anyway. So the degradation cannot be explained by lack of
> capacity.

---

### Q2. 退化（degradation）和梯度消失有什么区别？

**A.** Vanishing gradients means the gradient signal becomes exponentially
small with depth, so the early layers barely update. Degradation is a
different symptom: the deeper network has a **higher training error** even
though the paper measures healthy gradient norms. In our reproduction the
gradient norms are smaller but not vanishing, and the deeper plain network is
still worse — so the two are not the same thing.

（中文：梯度消失是手段出问题，退化是结果出问题；我们用梯度范数排除了前者）

---

### Q3. 为什么一定要看**训练误差**？只看测试误差不行吗？

**A.** Test error alone cannot distinguish two explanations. Low training error
with high test error is overfitting. But if both are higher, the network cannot
even fit the data it was trained on — that is an optimisation failure, not a
generalisation gap. Those have different fixes, so we need the training error
to tell them apart.

---

### Q4. 更深、参数更多，为什么反而拟合得更差？

**A.** That is exactly the paradox the paper is about. More parameters mean more
capacity, so in principle a better fit is available. The fact that optimisation
does not find it is the degradation problem — it is a statement about the
optimiser, not about the model class.

---

## B. 方法类

### Q5. 你们说的「种子」具体改变了什么？

**A.** A seed controls the weight initialisation and the shuffling order of the
training data. The 45k/5k/10k split is computed once and never changes, so all
three seeds see the same validation and test images. That makes the spread we
report a fair measure of run-to-run variability.

---

### Q6. 为什么是三个种子，不是五个？

**A.** The paper runs ResNet-110 five times and reports a standard deviation, but
for the four networks we reproduce it reports nothing. Three is the minimum that
gives a spread, and it is what the course protocol asks for. Five would be
better but the marginal information is small compared with the compute.

---

### Q7. 三个种子够吗？会不会极差被低估？

**A.** It can be. With three samples the spread is noisy. But it is still enough
to make the key comparison: the degradation is 2.04 points against a 0.70-point
spread, which is nearly three times larger. Even a generous uncertainty on
three samples would not close that.

---

### Q8. 为什么训练误差有两种测法（running 和 eval mode）？

**A.** The running error is measured on the augmented batches the network is
actually training on, in training mode — it is what the optimiser sees. The
evaluation-mode error is measured on the un-augmented 45,000 images with batch
normalisation in inference mode — it is comparable across runs. We report both
because the paper does not say which one its Figure 6 uses.

---

### Q9. 逐像素均值是什么？为什么只在 45k 上算？

**A.** The paper subtracts a per-pixel mean image instead of dividing by a
standard deviation. Computing it on the training images only keeps the
validation and test sets untouched, so no information leaks from them.

---

## C. 关于论文证据（可能被追问）

### Q10. 你怎么知道论文只有单次运行？

**A.** We can't know — the paper does not say. What we can say is what it
reports: Table 6 gives one number per network with no spread, and Figure 6
gives one curve per depth. For ResNet-110 it explicitly gives five runs with
mean and standard deviation, which shows the authors knew how to report a
spread and chose not to for the others.

（中文：不要说「论文只有一次」，要说「论文只报告了一次」）

---

### Q11. 如果论文其实跑了多次只是没报告呢？

**A.** Then the numbers would be means rather than single runs, and our
comparison stands either way — but we would still lack the spread, which is the
thing we add. Our point is about what the evidence lets a reader check, not
about what the authors did.

---

## D. 挑战类

### Q12. 会不会是你们的实现有 bug，导致深层网络训不好？

**A.** That was the main risk, which is why we ran the pipeline check first:
ResNet-20 with the paper's full recipe reaches 8.71% at 64,000 iterations
against the paper's 8.75%. If the pipeline were broken, that number would not
land within 0.04 points. And the same code, unchanged, then produced the plain
networks.

---

### Q13. 深层网络更差，会不会只是学习率没调好？

**A.** That is a fair challenge, and it is exactly what our first controlled
experiment tests — Yiyang will show it. The short answer is that tuning each
depth separately reduces the gap by about a third, not to zero, and plain-56
cannot even train at 0.3 or 0.5 where plain-20 trains fine.

（中文：这题**交给后面的人**，你只给结论，别抢戏）

---

### Q14. 你们的 56 层网络和论文的 56 层是一回事吗？

**A.** Same architecture — `6n+2` layers, the same channel widths, identity
shortcuts with zero-padding, and 853,018 parameters, which matches the paper's
plain and residual networks having identical parameter counts.

---

### Q15. 这个现象在 ImageNet 上也有吗？

**A.** The paper reports it there too, but our reproduction is CIFAR-10 only.
We chose CIFAR because the networks are small enough for three seeds per
network in the time we had.

---

## E. 关于项目本身

### Q16. 你在项目中做了什么？

**A.** I did the paper extraction — the recipe, the evidence base, and the
digitisation of Figure 6 — wrote Milestone 1, and formulated the
pre-registered hypothesis that the later experiments test.

（中文：照实说，和贡献声明一致）

---

### Q17. 为什么选这个题目？

**A.** Because it is a negative result with a clean numerical signature: the
training error, not just the test error, goes the wrong way with depth. That
makes it checkable with modest compute and hard to dismiss as noise.

---

## 应对技巧

| 情况 | 怎么说 |
|---|---|
| 听不清问题 | 「Sorry, could you repeat that?」——比答错好 |
| 不会答 | 「We didn't test that. What I can tell you is …」然后给相邻的事实 |
| 问题是别人的部分 | 「That is in Yiyang's part — he will cover it in two minutes.」 |
| 被质疑数据 | 直接给数字和出处：「That figure comes from the 12 replication runs; the full per-seed table is on the backup slide.」 |
| 被问倒了 | 承认 + 说明会怎么验证：「We haven't checked that. If we did, I'd run …」 |

**绝对不要**：编数字、说「我们的论文说」（这是 He et al. 的论文，不是我们的）、不确定却点头。
