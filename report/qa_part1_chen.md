# PART 1 Q&A — Chen Letian（精简版·五问）

**覆盖幻灯片 1–6。只记这五条，每条记一个关键数字。**

---

## 1️⃣ 退化和过拟合有什么区别？为什么看训练误差？

> If training error is low and test error is high, that is overfitting — a
> generalisation gap. Here **both go up**. The deeper network cannot even fit
> the data it was trained on, so this is an **optimisation** problem, not a
> generalisation one.

**记**：both go up → optimisation, not generalisation

---

## 2️⃣ 会不会是你们的代码有 bug，把深层网络训坏了？

> That was our main worry, so we checked the pipeline first: ResNet-20 with the
> paper's full recipe reaches **8.71%** against the paper's **8.75%**. If the
> code were broken, it would not land within **0.04** points — and the plain
> networks come from the same unchanged code.

**记**：8.71 vs 8.75，差 0.04

---

## 3️⃣ 深层更差，会不会只是学习率没调好？

> That is exactly what our first controlled experiment tests, and Yiyang will
> show it in a few minutes. Short answer: tuning each depth separately removes
> about **a third** of the gap, not all of it.

**记**：只买回三分之一 → 交给后面的人，别抢答

---

## 4️⃣ 为什么跑三个种子？论文不是也给了数字吗？

> The paper reports **one number** per network in Table 6 with no spread — only
> ResNet-110 gets five runs and a standard deviation. Without a spread you
> cannot tell whether a gap between two networks is real. Our three seeds give
> **0.70** on plain-56, against a **2.04**-point degradation.

**记**：2.04 对 0.70——差三倍

---

## 5️⃣ 56 层怎么可能"包含" 20 层？

> A residual block computes `y = F(x) + x`. If extra layers should do nothing,
> `F` goes to zero and the input passes through unchanged. So the deeper network
> can do everything the shallower one can — it just fails to find it.

**记**：F → 0 就是恒等

**追问**（如果老师较真）：
> Strictly, with ReLU the identity is not exact for negative inputs. The
> argument is heuristic — the deeper net can at least approximate it, and it is
> worse anyway, so capacity is not the explanation.

---

## 万能兜底

| 情况 | 一句话 |
|---|---|
| 不会答 | 「We didn't test that. What I can tell you is …」然后给相邻事实 |
| 问到别人的部分 | 「That's Yiyang's part — he'll cover it.」 |
| 听不清 | 「Sorry, could you repeat that?」 |
| **绝不能做** | 编数字 / 说「我们的论文」/ 不确定却点头 |
