# PART 1 Q&A — Chen Letian（五问·大白话版）

**记法：听到关键词 → 想起那个数字 → 用自己的话说。**

---

## 1️⃣ 「退化和过拟合有什么不一样？」

> Overfitting means: **good on training data, bad on test data**.
>
> Here it is **bad on both**. The network failed at learning, not at
> generalising.

**中文**：过拟合是只会背题，考新题就露馅；我们是连背题都背不下来。
**记**：bad on **both**

---

## 2️⃣ 「会不会是你们代码有 bug？」

> We checked that first. With the paper's recipe, our ResNet-20 reaches
> **8.71%**. The paper says **8.75%**. That is a difference of **0.04**.
>
> If our code were broken, it would not match that closely. And the plain
> networks run on the same code.

**中文**：先验证管线，差 0.04 个百分点，说明代码没问题；同一份代码再跑 plain。
**记**：8.71 vs 8.75

---

## 3️⃣ 「深层更差，会不会只是学习率没调好？」

> We tested that in our first experiment. Each depth got its own best rate, and
> the gap **did not disappear** — it went from **2.04** to **1.27**. Tuning
> recovered about **a third**.
>
> Yiyang will show the details.

**中文**：调了，差距从 2.04 降到 1.27，只收回三分之一，没消失。
**记**：2.04 → 1.27（三分之一）→ 交给 Yiyang

---

## 4️⃣ 「为什么要跑三个种子？」

> The paper gives **one number** per network, with no spread. With one run you
> cannot tell whether a gap is real or just luck.
>
> We ran three seeds. The spread is **0.70**, and the degradation is **2.04** —
> almost **three times** bigger.

**中文**：论文一个数没有波动范围，看不出差距是真是假；我们三种子，波动 0.70，退化 2.04，差三倍。
**记**：2.04 是 0.70 的三倍

---

## 5️⃣ 「56 层怎么可能『包含』20 层？」

> A residual block adds its input to its output: **y = F(x) + x**.
>
> If the extra layers have nothing useful to learn, **F becomes zero**, and the
> input simply passes through. So the deep network can always do what the
> shallow one does — it just doesn't find that solution.

**中文**：残差块的输出是「学的部分 + 原输入」。多出来的层什么也不学，F 就是 0，输入直接传过去。
**记**：F → 0，输入原样传下去

**如果老师追问**（plain 网络里 ReLU 会砍掉负值，恒等映射做不到）：
> You're right that with ReLU the identity is not exact. But the deep net can
> get close to it, and it is worse anyway — so capacity is not the explanation.

**中文**：承认不完全精确，但至少能近似，而且实测就是更差，所以不是容量问题。

---

## 兜底三句

| 情况 | 说什么 |
|---|---|
| 不会答 | 「We didn't test that. But what I can tell you is …」 |
| 问到别人的部分 | 「That's Yiyang's part — he'll cover it.」 |
| 听不清 | 「Sorry, could you repeat that?」 |

**不能做**：编数字 · 说「我们的论文」 · 不确定却点头
