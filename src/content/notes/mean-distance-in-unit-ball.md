---
title: '単位球の中に一様ランダムに取った $2$ 点の距離の期待値は $\frac{36}{35}$ で、ラプラシアンで $1/g$ の積分に帰着させて求められる'
date: 2026-12-10
tags: [math, analysis]
long: true
---

単位円板や単位球の中から、面積・体積に基づいて一様ランダムに点を取ったときの「距離の期待値」を、置換積分で計算していく。まず原点からの距離を 2 次元・3 次元で求め、次に単位球内の定点 $q$ からの距離、最後に $2$ 点とも動かした場合を求める。

結論は次のとおり。

| 問題 | 期待値 |
| --- | --- |
| 単位円板内の点と原点の距離 | $\dfrac{2}{3}$ |
| 単位球内の点と原点の距離 | $\dfrac{3}{4}$ |
| 単位球内の点と、原点から距離 $s$ の定点 $q$ との距離 | $\dfrac{3}{4} + \dfrac{s^2}{2} - \dfrac{s^4}{20}$ |
| 単位球内の独立な $2$ 点の距離 | $\dfrac{36}{35}$ |

定点 $q$ からの距離の積分は球座標でそのまま計算することもできるが、ここではせっかくなのでラプラシアンを使って解いてみる。ラプラシアンをかけると被積分関数 $g$ が $2/g$ に変わり、$1/g$ の積分ならよく知られた方法で計算できる。これを利用して、元の積分を微分方程式を解く形で復元する。

## 単位円板：原点からの距離の期待値は $2/3$

$\mathbb{R}^2$ 上の点 $p = (x, y)$ と原点 $o = (0, 0)$ を考え、$f(p)$ を $p$ と $o$ の距離とする。つまり

$$
f(x, y) = \sqrt{x^2 + y^2}
$$

である。単位円板を $U$ とし、$U$ 内で面積に基づいて一様ランダムに点を取ったときの $f$ の期待値を求めたい。計算すべきは

$$
\frac{\iint_U f(x, y)\,dx\,dy}{\iint_U dx\,dy}
$$

である。

### 極座標でパラメータ表示する

$U$ を次の写像でパラメータ表示（媒介変数表示）する。

$$
\begin{aligned}
\Phi : [0, 1] \times [0, 2\pi] &\to U \\
(r, \theta) &\mapsto (r\cos\theta,\ r\sin\theta)
\end{aligned}
$$

すると $f \circ \Phi$ は $(r, \theta) \mapsto r$ になる。

置換積分では、$(x, y) = \Phi(r, \theta)$ と置いたとき

$$
dx\,dy = |\det D\Phi|\,dr\,d\theta
$$

と置き換える。$\Phi$ は $2$ 変数で $2$ 成分の写像なので、その微分 $D\Phi$ は $2 \times 2$ 行列（ヤコビ行列）を値にとる関数になる。

$$
D\Phi =
\begin{pmatrix}
\partial x/\partial r & \partial x/\partial \theta \\
\partial y/\partial r & \partial y/\partial \theta
\end{pmatrix}
=
\begin{pmatrix}
\cos\theta & -r\sin\theta \\
\sin\theta & r\cos\theta
\end{pmatrix}
$$

行列式は $\det D\Phi = r\cos^2\theta + r\sin^2\theta = r$ である。

なお $\Phi$ は $r = 0$ や $\theta = 0, 2\pi$ のところで単射でないが、そこは面積 $0$ の集合なので積分には影響しない。

### 分子と分母を計算する

分子は

$$
\begin{aligned}
\int_0^{2\pi}\!\int_0^1 (f \circ \Phi)(r, \theta)\, r\,dr\,d\theta
&= \int_0^{2\pi} d\theta \int_0^1 r^2\,dr \\
&= 2\pi \cdot \frac{1}{3} = \frac{2\pi}{3}.
\end{aligned}
$$

分母（$U$ の面積）も同様に

$$
\begin{aligned}
\int_0^{2\pi}\!\int_0^1 r\,dr\,d\theta
&= \int_0^{2\pi} d\theta \int_0^1 r\,dr \\
&= 2\pi \cdot \frac{1}{2} = \pi.
\end{aligned}
$$

よって期待値は $\dfrac{2\pi/3}{\pi} = \dfrac{2}{3}$ である。

## 単位球：原点からの距離の期待値は $3/4$

次は 3 次元版である。単位球（内部を含む）を $B$ とし、

$$
f(x, y, z) = \sqrt{x^2 + y^2 + z^2}
$$

とする。$B$ 内で体積に基づいて一様ランダムに点を取ったときの $f$ の期待値

$$
\frac{\iiint_B f\,dx\,dy\,dz}{\iiint_B dx\,dy\,dz}
$$

を求める。

### 球座標とヤコビアン

$B$ を次のようにパラメータ表示する。$\varphi$ は緯度にあたる角で、$-\pi/2$ から $\pi/2$ まで動く。

$$
\begin{aligned}
\Phi : [0, 1] \times [0, 2\pi] \times \left[-\frac{\pi}{2}, \frac{\pi}{2}\right] &\to B \\
(r, \theta, \varphi) &\mapsto (r\cos\theta\cos\varphi,\ r\sin\theta\cos\varphi,\ r\sin\varphi)
\end{aligned}
$$

$3$ 変数で $3$ 成分の写像なので、微分 $D\Phi$ は $3 \times 3$ 行列を値にとる関数になる。

$$
D\Phi =
\begin{pmatrix}
\cos\theta\cos\varphi & -r\sin\theta\cos\varphi & -r\cos\theta\sin\varphi \\
\sin\theta\cos\varphi & r\cos\theta\cos\varphi & -r\sin\theta\sin\varphi \\
\sin\varphi & 0 & r\cos\varphi
\end{pmatrix}
$$

3 行目で余因子展開する。$(3, 2)$ 成分は $0$ なので、$(3, 1)$ 成分 $\sin\varphi$ と $(3, 3)$ 成分 $r\cos\varphi$ に掛かる小行列式 $M_{31}$, $M_{33}$ だけ計算すればよい。

$$
\begin{aligned}
M_{31}
&= (-r\sin\theta\cos\varphi)(-r\sin\theta\sin\varphi) \\
&\qquad - (-r\cos\theta\sin\varphi)(r\cos\theta\cos\varphi) \\
&= r^2(\sin^2\theta + \cos^2\theta)\cos\varphi\sin\varphi \\
&= r^2\cos\varphi\sin\varphi, \\[4pt]
M_{33}
&= (\cos\theta\cos\varphi)(r\cos\theta\cos\varphi) \\
&\qquad - (-r\sin\theta\cos\varphi)(\sin\theta\cos\varphi) \\
&= r(\cos^2\theta + \sin^2\theta)\cos^2\varphi \\
&= r\cos^2\varphi.
\end{aligned}
$$

符号はどちらも $+$ なので、

$$
\begin{aligned}
\det D\Phi
&= \sin\varphi \cdot M_{31} + r\cos\varphi \cdot M_{33} \\
&= r^2\cos\varphi\sin^2\varphi + r^2\cos^3\varphi \\
&= r^2\cos\varphi.
\end{aligned}
$$

$\varphi \in [-\pi/2, \pi/2]$ では $\cos\varphi \ge 0$ なので、絶対値を付けてもそのままである。

### 分子と分母を計算する

被積分関数が $r$ と $\varphi$ の関数の積に分かれるので、積分も変数ごとに分かれる。

$$
\begin{aligned}
\iiint_B f\,dx\,dy\,dz
&= \int_{-\pi/2}^{\pi/2}\!\int_0^{2\pi}\!\int_0^1 r^3\cos\varphi\,dr\,d\theta\,d\varphi \\
&= \int_0^1 r^3\,dr \int_0^{2\pi} d\theta \int_{-\pi/2}^{\pi/2} \cos\varphi\,d\varphi \\
&= \frac{1}{4} \cdot 2\pi \cdot 2 = \pi.
\end{aligned}
$$

分母（$B$ の体積）も同様に

$$
\begin{aligned}
\iiint_B dx\,dy\,dz
&= \int_0^1 r^2\,dr \int_0^{2\pi} d\theta \int_{-\pi/2}^{\pi/2} \cos\varphi\,d\varphi \\
&= \frac{1}{3} \cdot 2\pi \cdot 2 = \frac{4\pi}{3}.
\end{aligned}
$$

よって期待値は $\dfrac{\pi}{4\pi/3} = \dfrac{3}{4}$ である。

## 単位球内の定点 $q$ からの距離

次の問題に進む。$B$ 内に定点 $q = (a, b, c)$ を取り、$g(p)$ を $p$ と $q$ の距離とする。

$$
g(x, y, z) = \sqrt{(x - a)^2 + (y - b)^2 + (z - c)^2}
$$

$B$ 内で一様ランダムに点 $p$ を取ったときの $g$ の期待値を求めたい。分母は先ほどと同じ $4\pi/3$ なので、問題は分子

$$
\iiint_B g\,dx\,dy\,dz
$$

である。実はこの積分は、あとのステップ 2 で $1/g$ に対して行うのと同じ置換（$q$ を $z$ 軸上に置き、$t = \sin\varphi$ と置く）を使えば、そのまま計算できる。ただここでは、せっかくなので別の道具を使って解いてみたい。$g$ の積分を、計算しやすい $1/g$ の積分に結びつけられるのがこの方法の面白いところである。天下り的に次の 2 つの道具を使う。

- $\iiint_B \dfrac{1}{g}\,dx\,dy\,dz$ なら、よく知られた方法で計算できる。これは物理では重力ポテンシャルにあたる量で、そのことは最後の節で触れる。
- $g$ に「ある変換」を施すと $1/g$ の定数倍になる。

その変換は積分と交換できる（証明は割愛する）。だから「$g$ の積分の変換」は「$g$ の変換の積分」、つまり $1/g$ の積分になり、計算できる。あとは逆変換すれば $g$ の積分が求まる。

ただしこの変換はフーリエ変換のように素直に逆変換できるものではなく、微分に近い。微分したあとに元に戻そうとしても定数項が消えているのと同じで、戻すときには積分にあたる操作をしたうえで、消えた部分を別の条件から復元する必要がある。

全体は次の 3 ステップになる。

1. 変換で $g$ を $1/g$ にできることを確かめる
2. $1/g$ の $B$ での積分を求める
3. 変換後の結果から $g$ の積分を復元する

### ステップ 1：ラプラシアンで $g$ を $2/g$ にする

変換として、$q$ の座標についてのラプラシアン

$$
\Delta = \frac{\partial^2}{\partial a^2} + \frac{\partial^2}{\partial b^2} + \frac{\partial^2}{\partial c^2}
$$

を考える。$p = (x, y, z)$ は積分変数で、$\Delta$ は $q = (a, b, c)$ に作用する。

$g$ は $2$ 乗和の平方根なので、中身を別の文字で置いて合成関数の微分として扱うのが楽である。

$$
h = (x - a)^2 + (y - b)^2 + (z - c)^2
$$

と置く。$\dfrac{\partial h}{\partial a} = -2(x - a)$、$\dfrac{\partial^2 h}{\partial a^2} = 2$ で、$b$, $c$ も同様だから $\Delta h = 2 + 2 + 2 = 6$ である。

次に $g = \sqrt{h}$ について、合成関数の微分より

$$
\frac{\partial g}{\partial a} = \frac{1}{2\sqrt{h}} \cdot \frac{\partial h}{\partial a} = -\frac{x - a}{g}.
$$

もう一度 $a$ で微分すると、商の微分により

$$
\frac{\partial^2 g}{\partial a^2}
= \frac{g - (x - a)^2/g}{g^2}
= \frac{g^2 - (x - a)^2}{g^3}.
$$

$b$, $c$ も同様なので、$g^2 = h$ を使って

$$
\begin{aligned}
\Delta g
&= \frac{3g^2 - \bigl((x - a)^2 + (y - b)^2 + (z - c)^2\bigr)}{g^3} \\
&= \frac{3g^2 - g^2}{g^3} = \frac{2}{g}.
\end{aligned}
$$

したがって、$\Delta$ と積分を交換して

$$
\begin{aligned}
\Delta \iiint_B g\,dx\,dy\,dz
&= \iiint_B \Delta g\,dx\,dy\,dz \\
&= \iiint_B \frac{2}{g}\,dx\,dy\,dz.
\end{aligned}
$$

これでステップ 1 が完了した。

### ステップ 2：$1/g$ の積分を求める

$B$ は原点まわりの回転で変わらないので、積分の値は $q$ と原点の距離

$$
s = \sqrt{a^2 + b^2 + c^2}
$$

だけで決まる。そこで $q = (0, 0, s)$ の場合だけ考えれば十分である。このとき

$$
\begin{aligned}
g &= \sqrt{x^2 + y^2 + (z - s)^2} = \sqrt{x^2 + y^2 + z^2 - 2zs + s^2}, \\
g \circ \Phi &= \sqrt{r^2 - 2rs\sin\varphi + s^2}
\end{aligned}
$$

となる。よって

$$
\begin{aligned}
&\iiint_B \frac{1}{g}\,dx\,dy\,dz \\
&\quad= \int_{-\pi/2}^{\pi/2}\!\int_0^{2\pi}\!\int_0^1 \frac{r^2\cos\varphi}{\sqrt{r^2 - 2rs\sin\varphi + s^2}}\,dr\,d\theta\,d\varphi.
\end{aligned}
$$

被積分関数は $\theta$ を含まないので、$\theta$ の積分は外に出て $2\pi$ になる。

残りは $t = \sin\varphi$ と置換する。$dt = \cos\varphi\,d\varphi$ で、$\varphi$ が $-\pi/2$ から $\pi/2$ まで動くと $t$ は $-1$ から $1$ まで動くので、

$$
\begin{aligned}
&\int_{-\pi/2}^{\pi/2}\!\int_0^1 \frac{r^2\cos\varphi}{\sqrt{r^2 - 2rs\sin\varphi + s^2}}\,dr\,d\varphi \\
&\quad= \int_0^1 r^2 \int_{-1}^{1} \frac{dt}{\sqrt{r^2 + s^2 - 2rst}}\,dr.
\end{aligned}
$$

内側の積分は、$\alpha = r^2 + s^2$、$\beta = 2rs$ と置くと見やすい（$r, s > 0$ とする）。

$$
\int \frac{dt}{\sqrt{\alpha - \beta t}} = -\frac{2}{\beta}\sqrt{\alpha - \beta t}
$$

より、内側の積分は

$$
\begin{aligned}
&-\frac{2}{\beta}\left(\sqrt{\alpha - \beta} - \sqrt{\alpha + \beta}\right) \\
&\quad= -\frac{1}{rs}\left(\sqrt{(r - s)^2} - \sqrt{(r + s)^2}\right) \\
&\quad= \frac{1}{rs}\bigl(|r + s| - |r - s|\bigr).
\end{aligned}
$$

これに $r^2$ を掛けて $r$ で積分すると、$r < s$ では $|r + s| - |r - s| = 2r$、$r > s$ では $2s$ なので

$$
\begin{aligned}
&\frac{1}{s}\int_0^1 r\bigl(|r + s| - |r - s|\bigr)\,dr \\
&\quad= \frac{1}{s}\left(\int_0^s 2r^2\,dr + \int_s^1 2sr\,dr\right) \\
&\quad= \frac{1}{s}\left(\frac{2}{3}s^3 + s(1 - s^2)\right)
= 1 - \frac{s^2}{3}.
\end{aligned}
$$

$\theta$ の分の $2\pi$ を掛けて

$$
\iiint_B \frac{1}{g}\,dx\,dy\,dz = 2\pi\left(1 - \frac{s^2}{3}\right).
$$

$s = 0$ のときは上の途中式で $s$ で割っているが、結果は $s \to 0$ の極限と一致する（直接計算しても $\int_B 1/f = 4\pi \int_0^1 r\,dr = 2\pi$）。

ステップ 1 と合わせると、

$$
\Delta \iiint_B g\,dx\,dy\,dz = 4\pi\left(1 - \frac{s^2}{3}\right)
$$

が分かった。

### ステップ 3：逆変換で $g$ の積分を復元する

$\Delta F = 4\pi\left(1 - \dfrac{s^2}{3}\right)$ を満たす $F$ を探す。$\Delta$ は線型なので、右辺の $1$ と $s^2$ のそれぞれについて、$\Delta$ をかけるとそれになる関数が分かればよい。

**$1$ の項。** ステップ 1 で $\Delta h = 6$ を求めた。$h$ を $x = y = z = 0$ で評価すると $a^2 + b^2 + c^2 = s^2$ になるので、$\Delta s^2 = 6$ である。

**$s^2$ の項。** ここも天下りだが、$\Delta h^2$ を計算してみる。

$$
\frac{\partial h^2}{\partial a} = 2h \cdot (-2)(x - a) = -4h(x - a),
$$

$$
\frac{\partial^2 h^2}{\partial a^2} = -4\left(-2(x - a)^2 - h\right) = 8(x - a)^2 + 4h.
$$

$b$, $c$ も同様に足し合わせて

$$
\Delta h^2 = 8\bigl((x - a)^2 + (y - b)^2 + (z - c)^2\bigr) + 12h = 20h.
$$

$x = y = z = 0$ で評価すると $\Delta s^4 = 20s^2$ である。

以上から

$$
\Delta\left(4\pi\left(\frac{s^2}{6} - \frac{s^4}{60}\right)\right) = 4\pi\left(1 - \frac{s^2}{3}\right)
$$

となり、特殊解 $\dfrac{2}{3}\pi s^2 - \dfrac{\pi}{15}s^4$ が得られた。

**積分定数にあたる部分。** ただし、$\Delta C = 0$ を満たす $C$ を足す自由度がまだ残っている。求めたい積分は $s$ だけの関数（球対称）なので、$C$ も球対称である。$3$ 次元で球対称な調和関数は $k_1 + \dfrac{k_2}{s}$ の形に限られる。$1/s$ は $s = 0$ で発散するが、求めたい積分は $q$ が原点にあるときも有限で連続なので、$C$ は定数だけになる（詳細は割愛する）。よって

$$
\iiint_B g\,dx\,dy\,dz = C + \frac{2}{3}\pi s^2 - \frac{\pi}{15}s^4
$$

で、$C$ は定数である。

**定数を決める。** $q$ が原点、つまり $s = 0$ のとき $g = f$ なので、この積分は先ほど求めた $\pi$ に一致するはずである。よって $C = \pi$ で、

$$
\iiint_B g\,dx\,dy\,dz = \pi + \frac{2}{3}\pi s^2 - \frac{\pi}{15}s^4.
$$

分母 $4\pi/3$ で割ると、定点 $q$ からの距離の期待値は

$$
\frac{3}{4} + \frac{s^2}{2} - \frac{s^4}{20}
$$

である。$s = 0$ で $3/4$ に戻り、$q$ が球面上（$s = 1$）にあるときは $6/5$ になる。

## 単位球内の $2$ 点：距離の期待値は $36/35$

最後に、$B$ 内で $2$ 点 $p, q$ を独立に一様ランダムに取ったときの距離の期待値を求める。

$q = (a, b, c)$ を固定したときの期待値は、$s = \sqrt{a^2 + b^2 + c^2}$ として $\dfrac{3}{4} + \dfrac{s^2}{2} - \dfrac{s^4}{20}$ だった。あとはこれを $q$ について平均すればよい。$q$ を球座標 $(r, \theta, \varphi)$ で表すと $s = r$ なので、

$$
\begin{aligned}
&\iiint_B \left(\frac{3}{4} + \frac{s^2}{2} - \frac{s^4}{20}\right) da\,db\,dc \\
&\quad= \int_{-\pi/2}^{\pi/2}\!\int_0^{2\pi}\!\int_0^1 \left(\frac{3}{4} + \frac{r^2}{2} - \frac{r^4}{20}\right) r^2\cos\varphi\,dr\,d\theta\,d\varphi \\
&\quad= \left(\frac{3}{4} \cdot \frac{1}{3} + \frac{1}{2} \cdot \frac{1}{5} - \frac{1}{20} \cdot \frac{1}{7}\right) \cdot 2\pi \cdot 2 \\
&\quad= \frac{48}{140} \cdot 4\pi.
\end{aligned}
$$

分母は $q$ の動く範囲の体積 $4\pi/3$ である。$p$ についての平均はすでに前の問題で分母 $4\pi/3$ で割って済ませているので、ここで割るのは $q$ の分だけでよい。よって

$$
\frac{\frac{48}{140} \cdot 4\pi}{\frac{4\pi}{3}} = \frac{144}{140} = \frac{36}{35}
$$

となり、単位球内の $2$ 点間の距離の期待値は $\dfrac{36}{35}$ である。

## 付録：$1/g$ の積分と重力ポテンシャル

ステップ 2 で計算した $\iiint_B \dfrac{1}{g}\,dx\,dy\,dz$ は、密度が一様な球が点 $q$ の位置につくる重力ポテンシャル（から符号と定数倍を除いたもの）にあたる。電荷なら静電ポテンシャルである。ニュートン以来よく調べられてきた量で、計算の途中や結果にも物理的な意味が読み取れる。

### 内側の積分は殻定理そのもの

ステップ 2 の内側の積分に、$\theta$ の分の $2\pi$ と $r^2$ を掛けたもの

$$
2\pi r^2 \cdot \frac{1}{rs}\bigl(|r + s| - |r - s|\bigr)
$$

は、半径 $r$ の一様な球殻が点 $q$ につくる重力ポテンシャルにあたる。

| $q$ の位置 | 値 | 意味 |
| --- | --- | --- |
| 殻の内側（$s < r$） | $4\pi r$ | $s$ によらず一定 |
| 殻の外側（$s > r$） | $\dfrac{4\pi r^2}{s}$ | 殻の質量がすべて中心に集まっているときと同じ |

これはニュートンの**殻定理**である。$t = \sin\varphi$ の置換は、殻定理を積分で示すときにおなじみの計算そのものになっている。

### 球の内部では重力が中心からの距離に比例する

結果の $2\pi\left(1 - \dfrac{s^2}{3}\right)$ は、球の内部で $s$ の 2 次式になっている。ポテンシャルを微分したものが力なので、点 $q$ が受ける重力は中心からの距離 $s$ に比例する。地球の中心を貫くトンネルに物を落とすと単振動する、という有名な話はこれにあたる。

### 2 次元ではこうはいかない

ここまで素直に計算できるのは 3 次元ならではでもある。2 次元の重力ポテンシャルは $1/g$ ではなく $\log g$ に比例するので、2 次元で $1/g$ を積分しても殻定理のようなきれいな性質は出てこない。実際、単位円板内の定点からの距離の期待値は楕円積分を含み、初等関数では書けない。ただし 2 点とも動かして平均すると、$\dfrac{128}{45\pi}$ という初等的な値になる。
