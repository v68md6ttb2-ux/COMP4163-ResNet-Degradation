# PART 1 演讲稿 — Chen Letian

**对应幻灯片：3–6　|　目标时长：2 分 00 秒　|　约 300 词**

---

## 幻灯片 3 ｜ 0:00 – 0:15

> Let me start with a question that should be impossible.
>
> Take two networks on CIFAR-10 — one with twenty layers, one with fifty-six.
> A fifty-six layer network *contains* a twenty layer network: you can set the
> extra thirty-six layers to compute the identity, and it becomes the shallow
> one. So it should be at least as accurate.
>
> In the paper we are reproducing, it isn't.

**Delivery**
- 语速放慢。「should be impossible」后停 1 秒。
- 不要在这一页解释太多，这是钩子。

---

## 幻灯片 4 ｜ 0:15 – 0:50

> This is our own reproduction. Three seeds per network, the paper's full
> recipe.
>
> Plain-20 reaches **0.43 percent** training error. Plain-56 reaches
> **2.47 percent** — two percentage points *worse*, with **more** parameters.
>
> That is the degradation problem. And the natural reading is that the
> optimiser cannot find a solution that we know exists.

**Delivery**
- 说到两个数字时，用鼠标指一下柱状图。
- 「two percentage points worse, with more parameters」——重读 *worse* 和 *more*，这是反直觉的核心。
- 右下角 `+2.04 pp` 可以顺手点一下。

---

## 幻灯片 5 ｜ 0:50 – 1:25

> Now — why do I keep saying *training* error?
>
> Because test error alone cannot tell two very different stories apart. If
> training error is low and test error is high, that is overfitting: a
> generalisation gap. If *both* go up, the network cannot even fit the data it
> has seen.
>
> Those are different failures with different fixes. In our runs the deeper
> network is worse on the training set as well — so this is an optimisation
> problem, not a generalisation one.

**Delivery**
- 这一页是整个汇报最重要的概念区分，慢讲。
- 「both」和「optimisation problem」加重。
- 如果现场有人走神，这页是唯一必须让他听懂的。

---

## 幻灯片 6 ｜ 1:25 – 2:00

> One more thing before we show results.
>
> The paper's Table 6 gives **one run** per network, and Figure 6 gives one
> curve per depth. That is enough to state the phenomenon — but not enough to
> say whether a gap between two networks is *real*.
>
> So we ran **three seeds** for every network. Every comparison you will see
> comes with its seed spread, and we only call a difference real when it
> exceeds that spread.
>
> Yiyang will now show you the pipeline we used.

**Delivery**
- 「one run」和「three seeds」对比要明显。
- 最后一句是交接，说完直接看向 Zhang Yiyang。

---

## 时间控制

| 段落 | 时间点 | 累计 |
|---|---|---|
| 幻灯片 3 | 0:00 | 0:15 |
| 幻灯片 4 | 0:15 | 0:50 |
| 幻灯片 5 | 0:50 | 1:25 |
| 幻灯片 6 | 1:25 | 2:00 |

超时的话，**先砍幻灯片 6 的前两句**（论文只有单次运行那段），直接说「so we ran three seeds for every network」。

---

## 需要背下来的三个数字

- **0.43** vs **2.47**（训练误差）
- **+2.04 pp**
- **3 seeds**

---

## 可能被问到

| 问题 | 回答要点 |
|---|---|
| 训练和测试同时上升，为什么就排除过拟合？ | 过拟合的定义是训练集拟合得好、测试集差。两个都差说明连训练集都没拟合好，问题在优化不在泛化。 |
| 论文为什么只有单次运行？ | 论文没说明，我们只能从 Table 6 和 Figure 6 的呈现方式推断。这正是我们加种子的原因。 |
| 56 层真的能模拟 20 层吗？ | 能。多出来的层设成恒等映射即可，参数量也够；难的是让优化器**学到**这个解。 |
