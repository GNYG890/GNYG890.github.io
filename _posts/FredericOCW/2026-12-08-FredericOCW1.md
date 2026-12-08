---
layout: post
title: "이론 물리학의 기하학적 구조에 대한 강의 - 명제와 술어의 논리"
date: 2026-12-08
categories:
tags: [수리물리학]
---

# 1.1 명제 논리 (Propositional logic)
**핵심어:**  `명제 (proposition)`, `단항 연산자 (unary operator)`, `이진 연산자 (binary operator)`

정의: **명제**(proposition) p는 참(True) 혹은 거짓(False) 이외의 다른 값은 가지지 않는 **변수**이다.

정의: 항상 참인 명제는 **동어반복**(tautology), 항상 거짓은 명제는 **모순**(contradiction)이라고 한다.

**논리 연산자**(logical operator)를 이용해서 새로운 명제를 만드는 것이 가능하다.

하나의 명제에 작용해 다른 명제를 도출하는 논리 연산자를 **단항 연산자**(unary operator)라고 한다.

$$
\begin{array}{c||c|c|c|c}
p & \neg p & \text{id}(p) & \top p & \bot p \\
\hline
\text{F} & \text{T} & \text{F} & \text{T} & \text{F} \\
\text{T} & \text{F} & \text{T} & \text{T} & \text{F}
\end{array}
$$

$\neg$은 부정 연산자, id는 항등 연산자, $\top$은 동어반복 연산자, $\bot$는 모순 연산자이다.

두 명제간 연산을 수행해 새로운 명제를 도출하는 **이진 연산자**(binary operator)도 있다.

$$
\begin{array}{c|c||c|c|c}
p & q & p \land q & p \lor q & p \veebar q \\
\hline
\text{F} & \text{F} & \text{F} & \text{F} & \text{F} \\
\text{F} & \text{T} & \text{F} & \text{T} & \text{T} \\
\text{T} & \text{F} & \text{F} & \text{T} & \text{T} \\
\text{T} & \text{T} & \text{T} & \text{T} & \text{F}
\end{array}
$$

$$
\begin{array}{c|c||c|c}
p & q & p \Rightarrow q & p \Leftrightarrow q \\
\hline
\text{F} & \text{F} & \text{T} & \text{T} \\
\text{F} & \text{T} & \text{T} & \text{F} \\
\text{T} & \text{F} & \text{F} & \text{F} \\
\text{T} & \text{T} & \text{T} & \text{T}
\end{array}
$$

**정리:** $p, q$가 명제라고 하자. 그러면 다음이 성립한다.

$$
(p \Rightarrow q) \Leftrightarrow ((\neg q) \Rightarrow (\neg p))
$$

# 1.2 술어논리 (Predicate logic)


# 1.3 공리체계와 증명의 정리 (Axiomatic systems and theory of proofs)