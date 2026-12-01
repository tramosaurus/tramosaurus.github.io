---
title: "ENGR 21 - Chapter 7 Part 1 Homework Answers"
date: "2026-12-01"
author: "T. Dang"
---

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']],
    macros: {
      // Standard Steinmetz-style phasor angle with an extending overline
      phase: ['{\\enclose{phasorangle}{#1}}', 1]
    }
  },
  loader: {
    load: ['[tex]/enclose']
  }
};
</script>
<script id="MathJax-script" async src="https://jsdelivr.net"></script>

Answers are for problems assigned from the following resource:

{{ site.e21 }}

## Homework Answers

<details markdown="1">
<summary>Problem 7.13</summary>

1. $\mathbf{z}_1=7.21e^{-j33.69^{\circ}}$ <br> $\mathbf{z}_2=2.24e^{j153.43^{\circ}}$
2. $\lvert\mathbf{z}_1\rvert=4.21$
3. $\mathbf{z}_1\mathbf{z}_2=16.15e^{j119.74^{\circ}}$
4. $\frac{\mathbf{z}_1}{\mathbf{z}_2}=3.22^{j172.88^{\circ}}$
5. $\mathbf{z}_1^2=51.89e^{-j69.38^{\circ}}$ <br> $\lvert\mathbf{z}_1\rvert^2=51.98$
6. $\frac{\mathbf{z}_1}{\mathbf{z}_1-\mathbf{z}_2}=0.76e^{-j1.69^{\circ}}$

</details>

<details markdown="1">
<summary>Problem 7.18</summary>

1. $\mathbf{A}=5.38e^{-j89.05^{\circ}}$
2. $\mathbf{B}=42.50e^{-j161.99^{\circ}}$
3. $\mathbf{C}=1$
4. $\mathbf{D}=26.83e^{-j63.43^{\circ}}$
5. $\mathbf{E}=j16$

</details>

<details markdown="1">
<summary>Problem 7.27</summary>

1. $v_1(t)=11.95\cos{(6t+59.0^{\circ})}$
2. $v_2(t)=5.49\cos{(1000t-18.0^{\circ})}$
3. $v_3(t)=-3.46\sin{(377t)}$
4. $v_4(t)=14.14\cos{(800t-45^{\circ})}$

</details>

<details markdown="1">
<summary>Problem 7.32</summary>

$v_{ab}(t)=-0.42\cos{(300t-6.35^{\circ})}\text{ V}$

</details>

<details markdown="1">
<summary>Problem 7.33</summary>

$i_a(t)=1.35\cos{(200t-58.16^{\circ})}\text{ A}$

</details>

<details markdown="1">
<summary>Problem 7.34</summary>

1. $\mathbf{Z}_1=(2.7-j18.5)\text{ }\Omega$
2. $\mathbf{Z}_2=(98.5+j1524.0)\text{ }\Omega$
3. $\mathbf{Z}_3=(69.2-j64.4)\text{ }\Omega$
4. $\mathbf{Z}_4=(20-j20)\text{ }\Omega$
5. $\mathbf{Z}_5=(12.67-j10.98)\text{ }\Omega$

</details>

<details markdown="1">
<summary>Problem 7.39</summary>

1. $\mathbf{Z}=(5.077-j1.385)\text{ }\Omega$
2. $\mathbf{I}=2.28e^{j15.30^{\circ}}$
3. $i(t)=2.28\cos{(10^4t+15.30^{\circ})}\text{ A}$

</details>

<details markdown="1">
<summary>Problem 7.45</summary>

$\omega=200\text{ rad/s}$ or $\omega=292.8\text{ rad/s}$

</details>

## In-Class Example Answers

<details markdown="1">
<summary>Example 7.1</summary>

1. $1 \text{ kHz}$
2. $2000\pi \text{ rad/s}$
3. $i(t)=20\cos{(2000\pi t+60^{\circ})}$

</details>

<details markdown="1">
<summary>Example 7.2</summary>

1. $16.67 \text{ ms}$
2. $60 \text{ Hz}$
3. $-25.1 \text{ mV}$

</details>

<details markdown="1">
<summary>Example 7.3</summary>

1. You will need to use the following identity: $$ cos(x \pm y)=\cos x \cos y \mp \sin x \sin y$$ as well as creating a pseudo-right triangle to recombine the $\sin$ and $\cos$ terms.
2. You'll want to use the rectangular form ($x+jy$) when adding, and polar form ($y_m \phase{\phi}$) when converting from the phase domain to time domain.

For both parts, the answer will be: $$ y_1+y_2 =44.72 \cos{(\omega t+33.43^\circ)} $$

</details>

<details markdown="1">
<summary>Example 7.4</summary>

1. $i_s=8\cos{(200,000t)} \rightarrow \mathbf{I} = 8 \phase{0^\circ}$ <br> $10 \text{ } \Omega \rightarrow 10\text{ } \Omega$ <br> $6 \text{ } \Omega \rightarrow 6 \text{ } \Omega$ <br> $40 \text{ }\mu\text{H} \rightarrow j8 \text{ } \Omega$ <br> $1 \text{ } \mu\text{F} \rightarrow -j5 \text{ } \Omega$
2. $v=40\cos{(200,000t-36.870^\circ)} \text{ V}$ <br> $i_1=4\cos{(200,000t-36.870^\circ)} \text{ A}$ <br> $i_2=4\cos{(200,000t-90^\circ)} \text{ A}$ <br> $i_3=8\cos{(200,000t-53.130^\circ)} \text{ A}$

</details>

<details markdown="1">
<summary>Example 7.5</summary>

{{ site.fixme }}

</details>

<details markdown="1">
<summary>Example 7.6</summary>

$R=\frac{1}{3} \text{ } \Omega$

</details>