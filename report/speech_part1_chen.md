# PART 1 演讲稿 — Chen Letian

**对应幻灯片：1–6　|　目标时长：2 分 20 秒　|　约 330 词**

> ⚠️ 注意：幻灯片第 2 页的路线图把 02 部分写成了 **Liu Yilin**、03 写成 **Zhang Yiyang**、04 写成 **Liu Chuanliang**，
> 这和之前的分工表不一致。**以幻灯片为准**，本稿的交接语已按幻灯片的安排写成交给 Liu Yilin。
> 如果实际讲的人是别人，把最后一句的名字改掉即可。

---

## 幻灯片 1 ｜ 封面 ｜ 0:00 – 0:15

> Good morning. We are group eleven, and our topic is the degradation problem
> in deep residual networks.
>
> We reproduced the CIFAR-10 experiments from He et al. 2016, and then ran two
> controlled experiments of our own.

**Delivery**
- 不要念姓名学号，幻灯片上有。
- 语速正常，站定，看向观众。
- 「two controlled experiments」是全场预告，稍微加重。

---

## 幻灯片 2 ｜ 路线图 ｜ 0:15 – 0:30

> We have four parts. First, the problem itself, which I will take. Then the
> pipeline we built. Then our reproduction and a learning-rate experiment.
> And finally a second experiment and what we can and cannot conclude.
>
> Let me start with the problem.

**Delivery**
- **不要逐条念四个标题**，一句话带过，观众自己能看。
- 最后一句是进入正题的开关，说完停半秒。

---

## 幻灯片 3 ｜ PART 1 分隔页 ｜ 0:30 – 0:40

> Here is the question, and it should be impossible.

**Delivery**
- 只有一句。停 1 秒，再翻页。
- 这一页不要多说，它的作用是把注意力拉回来。

---

## 幻灯片 4 ｜ 结果 ｜ 0:40 – 1:20

> Take two networks on CIFAR-10 — twenty layers and fifty-six layers.
>
> A fifty-six layer network *contains* a twenty layer one. You can set the
> extra thirty-six layers to compute the identity, and it becomes the shallow
> network. So it should be at least as accurate.
>
> In our reproduction, it isn't. Plain-20 reaches **0.43 percent** training
> error. Plain-56 reaches **2.47 percent**. Two percentage points worse — with
> more parameters.
>
> That is the degradation problem. And the natural reading is that the
> optimiser cannot find a solution we know exists.

**Delivery**
- 「contains」加重，这是整个论证的支点。
- 两个数字说完，用鼠标指一下柱状图。
- 「worse, with more parameters」——*worse* 和 *more* 都重读。

---

## 幻灯片 5 ｜ 概念区分 ｜ 1:20 – 1:55

> Now — why do I keep saying *training* error?
>
> Because test error alone cannot tell two very different stories apart. If
> training error is low and test error is high, that is overfitting: a
> generalisation gap. If **both** go up, the network cannot even fit the data it
> has seen.
>
> Those are different failures with different fixes. In our runs the deeper
> network is worse on the training set as well — so this is an optimisation
> problem, not a generalisation one.

**Delivery**
- **全场最重要的一页，放慢。**
- 「both」和「optimisation problem」重读。
- 讲完停 1 秒，让观众消化。

---

## 幻灯片 6 ｜ 我们补充了什么 ｜ 1:55 – 2:20

> One more thing before the results.
>
> The paper's Table 6 gives **one run** per network, and Figure 6 gives one
> curve per depth. That is enough to state the phenomenon, but not enough to
> tell whether a gap between two networks is *real*.
>
> So we ran **three seeds** for every network. Every comparison you will see
> comes with its seed spread, and we only call a difference real when it
> exceeds that spread.
>
> Yilin will now show you the pipeline.

**Delivery**
- 「one run」对「three seeds」，对比要明显。
- 最后一句是交接，说完直接看向 Liu Yilin。

---

## 时间控制

| 幻灯片 | 时间点 | 累计 | 内容 |
|---|---|---|---|
| 1 封面 | 0:00 | 0:15 | 问候 + 主题 |
| 2 路线图 | 0:15 | 0:30 | 四部分一句话 |
| 3 分隔页 | 0:30 | 0:40 | 抛出问题 |
| 4 结果 | 0:40 | 1:20 | 0.43 vs 2.47 |
| 5 概念 | 1:20 | 1:55 | 过拟合 vs 退化 |
| 6 种子 | 1:55 | 2:20 | 三种子 + 交接 |

**超时怎么砍**
1. 幻灯片 2 压到一句：「Four parts: the problem, the pipeline, our results, and two experiments.」
2. 幻灯片 6 砍掉论文证据那两句，直接说「so we ran three seeds for every network」。
3. **不要砍幻灯片 5**，那是全场唯一必须让观众听懂的概念。

---

## 需要背下来的

**三个数字**：0.43 / 2.47 / +2.04 pp
**两个词**：optimisation, not generalisation
**一个动作**：说完第 6 页，看向 Yilin

---

## 可能被问到

| 问题 | 回答要点 |
|---|---|
| 训练和测试同时上升，为什么就排除过拟合？ | 过拟合是训练集拟合得好、测试集差。两者都差说明连训练集都没拟合好，问题在优化不在泛化。 |
| 56 层真的能模拟 20 层吗？ | 能——多出来的层设成恒等映射即可。难的不是存在这个解，而是让优化器**找到**它。 |
| 论文为什么只有单次运行？ | 论文没说明。我们从 Table 6 和 Figure 6 的呈现方式推断，这正是我们加三个种子的原因。 |
| 你们的结果和论文差多少？ | 排序完全一致；三组在 0.4 pp 内；plain-56 的 1.13 pp 偏差在第六部分会说明，是训练集规模的问题。 |
