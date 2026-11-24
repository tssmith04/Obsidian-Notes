8/18
Data is
- numbers/information typically on a computer
- information on how it was collected (and what it represents)
From data we then generate/formulate a model. A model is a collection of probability distributions represented as $\{ P_{\theta} \}_{\theta \in \Theta}$.
The way to think about it is that these distributions could be somehow used to generate the data.
For example, take a random sample of US voters and ask them if they like cats or dogs more; the data generating process/randomness in distributions here is through the sample.
In modeling we view how the data generating process produces data. Drawn on board as $$
data\;generating\;process \to^{P_{\theta}}data
$$
Statistical inference works as an inverse where you are given the data and want to find the probability distributions that explain the data generating process. Drawn on board as $$
data\to^{statistica\;inference}data\;generating\;process
$$
Where statistical inference is defined as find $\theta$ that is most in agreement with the data.
This class is not about selecting the data generating process/model or how to communicate findings. Mathematical statistics is about statistical inference, so studying the inverse problem of finding the best fitting probability distribution and proving that its good.

Will be learning about:
- Point estimation is about finding one parameter
- Confidence intervals is about finding a set (for uncertainty quantification).
- Hypothesis testing
- Prediction

Notation
- $\mathcal{X}=(X_{1},\dots,X_{n})$ for data
- $\{ f(x|\theta) \}_{\theta \in\Theta}$ for model
- $\mathbb{E}_{\theta}X=\int xf(x|\theta)dx$

Probability theory will be the main tool used

Whereas ML is about prediction, statistics is really about uncertainty quantification which is done using probabilistic language.

Schools of statistics
- Frequentist - relative frequency and repeated experiments (a lot of what we do in this class; think repeated experiments e.g. flipping a coin a bunch and seeing it converges to 1/2 then claiming the coin has probability 1/2 of heads/tails)
	- Confidence Interval
	- Hypothesis Testing (typically)
- Bayesian - subjective beliefs tested on behavior (trying to make sense of the probability e.g. "I believe this will happen with probability 3/4"; a little more "subjective"; One way to think about it though is that if I believe something will happen with probability p, then I should be willing to take bets at that probability payout.)
	- Posterior
	- Credible set
- Fisherian - engineering (understanding the inner working)
	- inner properties of experiment
		- symmetries

8/20
## Basic language of Mathematical Statistics
**Data**: $\mathcal{X}=(X_{1},\dots,X_{n})$ which is a collection of random variables
**Model**: $\{ P_{\theta} \}=\{ f(\mathcal{X}|\theta) \}$ is a collection of probabilities distributions (densities) where $\theta\in\Theta$ and $\Theta$ indexes the model
**Statistic**: $T(\mathcal{X})$ is a function of the data (does not depend on unknown parameters)
- Example: $X_{1},\dots,X_{n}$ iid $N(\mu,\sigma^{2})$ with $\mu\in \mathbb{R},\sigma^{2}>0$. $\bar{X_{n}}=\frac{1}{n}\sum_{i=1}^{n}X_{i}$ is a statistic. On the other hand, $\frac{\bar{X}_{n}-\mu}{\sigma}$ is not a statistic since it depends on unknowns ($\mu$ and $\sigma$). However, when we get to hypothesis testing like $H_{0}: \mu=\mu_{0},H_{1}:\mu\neq \mu_{0}$ and test $Z=\frac{\bar{X}-\mu_{0}}{\frac{S}{\sqrt{ n }}}$ is a statistic because we choose $\mu_{0}$ and $n$ is known and $S$ is given by a formula.
**Identifiability**: The model is identifiable if $\theta_{1}\neq\theta_{2}\implies P_{\theta_{1}}\neq P_{\theta_{2}}$ (essentially with two different parameters we have two different distributions)
- Example: Suppose $\mathcal{X}\sim N(\mu,\Sigma)$ which is definitely identifiable, but $\mathcal{X}=\mu+A\mathbb{Z}$ where $\mathbb{Z}\sim N(0,I)$ then $\mathcal{X}$ is not identifiable because $\Sigma=AA^{T}$ and there are multiple matrix $A$'s which could make the same $\Sigma$ covariance matrix.

Now and next few classes will be on detour to learn tools useful later in the class.

## Transformations
### CDF Method
Suppose normal distribution $X\sim N(\mu,\sigma^{2})$.
For example, what is the distribution of $X^{2}$?
- **CDF method/Direct calculation** is often useful for one variable transformations
So in this example, $$\mathbb{P}(X^{2}<s)=\begin{cases}
0 & s<0 \\
\mathbb{P}(-\sqrt{ s }\leq X\leq \sqrt{ s })=F_{X}(\sqrt{ s })-F_{X}(-\sqrt{ s }) & s\geq0
\end{cases}$$
Then the density of $X^{2}$ can be computed directly from the CDF.
Note indicator function is expressed in this class as $$I_{A}^{(s)}=\begin{cases}
1 & s\in A \\
0 & s\notin A
\end{cases}$$
### Jacobian Method
$\mathcal{X}=(X_{1},\dots,X_{n})\sim f(x)$ (random vector following $f(x)$) where $f(x)$ is a density (with respect to $\lambda$-Lebesgue measure)
The goal is to find $G:\mathcal{X}\to Y$ that is find the distribution of $Y=G(\mathcal{X})$.
Assumptions:
- $A=\{ x:f(x)>0 \}$ is the support of $\mathcal{X}$
- $A$ is partitioned into $A_{0}\cup A_{1}\cup\dots \cup A_{k}$ where $\mathbb{P}(\mathcal{X}\in A_{0})=0$ and for $l=1,\dots,k$ the map $G$ is 1-1 between $A_{l}$ and $B_{l}$ where $B_{l}$ is the range of $G(A_{l})$. Note that it is just 1-1 for each partition, so in the $X^{2}$ example above, even though it isn't 1-1 across the whole $\mathbb{R}$ it is when you partition it into $(-\infty,0)\cup \{ 0 \}\cup(0,\infty)$ ($A_{0}=\{ 0 \}$ here).
- Let the $l$th inverse be $H_{l}:B_{l}\to A_{l}$
- Jacobian: $J_{l}(y)=\det\left( \frac{\partial \mathcal{X}}{\partial Y} \right)=\det\left[ \frac{\partial(H_{l})_{i}(y)}{\partial y_{j}} \right]_{i,j=1}^{n}$ (look at pic on phone), basically taking partial of $i$th entry of vector $H_{l}(\cdot)$ with respect to $j$th entry of variable of $Y$
Assuming $J_{l}\neq0$ on $B$ for all $l$ then $$
f_{Y}(y)=\sum_{l=1}^{k} f_{\mathcal{X}}(H_{l}(y))|J_{l}(y)|I_{B_{l}}
$$
Example: (Polar coordinates)
Suppose vector $(X,Y)\sim f(x,y)$. Now to map to $(R,\theta)$ polar coordinates.
For simplicity, assume support of $X,Y$ is $\mathbb{R}$. Thus, if $A=\mathbb{R}^{2}$ then note the edge cases are difficult such as origin because $R=0$ but any $\theta$ works and also on x-axis we have $\theta=0$ and $\theta=2\pi$ both being the same. To handle this we partition $A$ into $A_{0}=\{ (x,0):x\geq0 \}$, $A_{1}=A\backslash A_{0}$ and we have $B=(0,\infty)\times(0,2\pi)$. Now to find the joint density of $(R,\theta)^{T}$
$\mathbb{P}((X,i)\in A_{0})=0$ (assuming $i\neq0$) and the function $H(r,\theta)=(r\cos\theta,r\sin\theta)$
So we have Jacobian $J=$ $\cos\theta\;,\sin\theta\;,-r\sin\theta\;,r\cos\theta$ as a matrix reading from top left to bottom right.
If $(X,Y)\sim N(0,I)$ ($X,Y$ are iid $N(0,1)$) then we have standard joint density of multiplying two normal's together.
In the case of join density of $(R,\theta)$ we have $$
f_{R,\theta}=\frac{1}{\sqrt{ 2\pi }}e^{-((r\cos\theta)^{2}+(-r\sin\theta)^{2})/2}rI_{(0,\sigma)}(r)I_{(0,2\pi)}(\theta)=e^{-r^{2}/2}rI_{(0,\sigma)}(r) \frac{1}{2\pi}I_{(0,2\pi)}(\theta)
$$
Looking at the factorized example on the last equality we see that $\theta$ follows a uniform distribution.

8/25
### Probability Inverse Transformation
Let $X$ be a random variable: $\{ X(\Omega,\mathcal{F},\mathbb{P})\to(\mathbb{R},\mathcal{B}) \}$ (map from probability space to measurable real line)
The **Cumulative Distribution Function (CDF)** is given by $F_{X}(s)=\mathbb{P}(X\leq s)$.
Recall some properties of the CDF:
1. Uniquely characterizes the distribution of $X$
2. Is right continuous
3. Non-decreasing
4. $F(-\infty)=0,F(\infty)=1$
The "inverse" (quotations because it isn't actually an inverse, but almost is) is given by $$
F^{-}(u)=inf_{s}\{ F(s)\geq u \}
$$
Consider a $u$ such that there exists a $s$ where $F(s)=u$ then this acts like a true inverse. Consider a $u$ that lies within a gap/jump, then the $s$ that satisfies this is the $s$ that makes this jump. The most interesting is picking a $u$ that lies on a flat piece (the function doesn't change in y value), in which case $F^{-}(u)$ gives the left most point $s$ of this flat portion.

Observations from this:
1. $x<F^{-}(u)\iff F(x)<u$
2. $F^{-}(u)\leq x \iff u\leq F(x)$ (note that this is true because of (1) and the fact that CDF is right continuous).

**Lemma**: Let $F$ be a CDF, then the random variable $X=F^{-}(U)$ where $U\sim U(0,1)$ has $F$ as its CDF.
Proof: $\mathbb{P}(X\leq s)=\mathbb{P}(F^{-}(U)\leq s)=\mathbb{P}(U\leq F(s))=F(s)$. Note the second equality comes from (2) above.

**Lemma**: If $X$ has a CDF $F$ with strictly increasing continuous CDF then $F(X)\sim U(0,1)$ ($F(\cdot)$ is 1-1 since strictly increasing so its inverse is an actual inverse). 
Proof: $F(X)=F(F^{-}(U))=U$
>Note: $F$ does **not** have to be strictly increasing for this to hold, it is just convenient for a short proof. The following statement is also true: If $X$ has CDF $F$ that is continuous then $F(X)\sim U(0,1)$ i.e. $F(F^{-}(U))=U$ iff $F$ is continuous.

In a HW we will prove that $\mathbb{P}(F(X)\leq\alpha)\leq\alpha$ for $\alpha\in(0,1)$

**Lemma (from homework)**: $F(F^{-}(u))\geq u$
Think about this as dealing with jumps of $F(\cdot)$ since $F^{-}(u)$ gives us the smallest $x$ such that $F(x) \geq u$, if $u$ is in a jump then the smallest $x$ attains a higher probability than the given probability $u$, thus, $F(F^{-}(u))\geq u$.

**Lemma (from homework)**: $F^{-}(F(x))\leq x$
Think about this as dealing with flat bits of $F(\cdot)$ since we get a probability from $F(x)$ then $F^{-}(\cdot)$ spits back out the minimum $x$ that achieves this probability.

## Inequalities
### Jensen's Inequality
Function $g$ is convex if:
1. $\forall x,y\in \mathcal{D(g)}$, $\lambda\in(0,1)$ it is true that $\lambda x+(1-\lambda)y\in \mathcal{D}(g)$ where $\mathcal{D(g)}$ is the domain of $g$
2. $g(\lambda x+(1-\lambda)y)\leq\lambda g(x)+(1-\lambda)g(y)$
Recall some properties of convex are also that the first derivative is non-decreasing and the second derivative is positive. I.e. $f$ with open and convex domain $\mathcal{D}(f)$ is convex iff:
3. $f(y)\geq f(x)+\nabla f(x)^{T}(y-x),\;\forall x,y\in \mathcal{D(f)}$ (assuming $f$ differentiable)
	1. In $\mathbb{R}$ this is just $f'\text{ non-decreasing}\iff f\text{ convex}$
	2. Thus, $f'\text{ strictly increasing} \iff f\text{ strictly convex}$
4. $\nabla^{2} f(x) \succeq0,\;\forall x\in \mathcal{D}(f)$ (i.e. Hessian PSD assuming $f$ twice differentiable)
	1. In $\mathbb{R}$ this is just $f''\geq0\iff f\text{ convex}$ (Note $f$ convex on some interval $I$ if $f''\geq0$ on interval $I$ even if $f''\not\geq0$ on whole domain)

Function $f$ is concave if:
1. $\forall x,y\in \mathcal{D(f)}$, $\lambda\in(0,1)$ it is true that $\lambda x+(1-\lambda)y\in \mathcal{D}(f)$ where $\mathcal{D(f)}$ is the domain of $f$
2. $f(\lambda x+(1-\lambda)y)\geq\lambda f(x)+(1-\lambda)f(y)$
AKA $f$ is concave if $-f$ is convex

Examples: 
- $aX+b$ is convex and concave
- $g(x)=x^{2}$ is convex
- $g(x)=\sqrt{ x }$ is concave on $(0,\infty)$
- $e^{x}$ is convex
- $|x|$ is convex

**Fact (supporting hyperplane)**: If $g$ is convex on $\mathcal{D}$ then 
1. $g$ is continuous on $\mathcal{D}$
2. $\forall u\in \mathcal{D}\;\exists l(s)$ a linear function s.t. $l(s)\leq g(s)\;\forall s$ and $l(u)=g(u)$ (equal at at least one point)

#### Jensen's Inequality
Let $g$ be a convex function on domain $\mathcal{D}$ and let $X$ be such that $\mathbb{P}(X\in \mathcal{D})=1$. Then $$
g(\mathbb{E}X)\leq \mathbb{E}g(X)
$$provided $\mathbb{E}X$ exists.
Proof: Take a linear function $l(x)$ so that $l(\mathbb{E}X)=g(\mathbb{E}X)$ and $l(s)\leq g(s)\;\forall s\in \mathcal{D}$. Then $g(\mathbb{E}X)=l(\mathbb{E}X)=\mathbb{E}l(X)$ (linearity of expectation) $\leq \mathbb{E}g(X)$ (from fact that $l(s)\leq g(s)$).

>Note: If $g$ is strictly convex, then $g(\mathbb{E}X)<\mathbb{E}g(X)$ iff $\mathbb{P}(X=\mathbb{E}X)<1$ (i.e. random variable is actually random).

Immediate consequences of Jensen's Inequality:
1. $\mathbb{E}X^{2}\geq (\mathbb{E}X)^{2}$ (variance is nonnegative)
2. $\mathbb{E}|X|\geq|\mathbb{E}X|$
3. $\mathbb{E}e^{X}\geq e^{\mathbb{E}X}$
4. $\mathbb{E}\log X\leq \log\mathbb{E}X$
5. $\mathbb{E}\sqrt{ X }\leq \sqrt{ \mathbb{E}X }$

Example: Suppose we have a sequence of positive numbers $a_{1},\dots,a_{n}>0$. Then $\frac{1}{n}\sum_{i=1}^{n}a_{i}=AM$ (arithmetic mean) and $^{n}\sqrt{ \prod_{i=1}^{n} a_{i} }=GM$ (geometric mean). We will prove $AM\geq GM$ using Jensen's.
Let $X$ be a random variable such that $\mathbb{P}(X=a_{i})=\frac{1}{n}$. 
Note $\log(GM)=\log^{n}\sqrt{ \prod_{i=1}^{n} a_{i}}=\frac{1}{n}\sum_{i=1}^{n}\log(a_{i})=\mathbb{E}\log X\leq \log \mathbb{E}X=\log \frac{1}{n}\sum_{i=1}^{n}a_{i}=\log AM$

#### Likelihood ratio and (KL divergence)
Let $X$ be a random variable with density $f$ (with respect to some measure $\mu$). Take some other density $g$ (with respect to the same $\mu$). Lets look at the log likelihood ratio: $$
\log \frac{f(X)}{g(X)}
$$
We have the fact that $$
\mathbb{E}\left( \log \frac{f(X)}{g(X)} \right)\geq0\tag{KL(f||g)>=0}
$$
Proof: $\mathbb{E}\left( -\log \frac{f(X)}{g(X)} \right)=\mathbb{E}\log \frac{g(X)}{f(X)}\leq \log \mathbb{E}\frac{g(X)}{f(X)}=\log \int \frac{g(x)}{f(x)}f(x)dx=\log \int g(x)I_{f(x)>0}dx\leq \log1=0$


**Lemma**: Let $a,b>0$ and $1<p,q<\infty$ such that $\frac{1}{p}+\frac{1}{q}=1$. Then note that $\frac{1}{p}a^{p}+\frac{1}{q}b^{q}\geq ab$ with equality iff $a^{p}=b^{q}$.
Proof: $ab=\exp(\log a+\log b)=\exp\left( \frac{1}{p}\log a^{p}+\frac{1}{q}\log b^{q} \right)\leq \frac{1}{p}\exp(\log a^{p})+\frac{1}{q}\exp(\log b^{q})=\frac{1}{p}a^{p}+\frac{1}{q}b^{q}$Note that the inequality comes from Jensen's with random variable $$
X=\begin{cases}
a^{p} & w.p. \frac{1}{p} \\
b^{q} & w.p. \frac{1}{q}
\end{cases}
$$
8/25
Recall that if $g$ is convex and $\mathbb{P}(X\in \mathcal{D(g)})=1$ then $g(\mathbb{E}X)\leq \mathbb{E}g(X)$ provided that $\mathbb{E}X$ exists.
Also recall Lemma above: $a,b>0$ and $1<p,q<\infty, \frac{1}{p}+\frac{1}{q}=1$ then $\frac{1}{p}a^{p}+\frac{1}{q}b^{q}\geq ab$ with equality iff $a^{p}=b^{q}$.

**Definition**: For $X$ and $p\geq1$ we define $$
||X||_{p}=\;\sqrt[p]{\mathbb{E}|X|^{p}}
$$

**Theorem (Holder's Inequality)**: Let $1<p,q$ such that $\frac{1}{p}+\frac{1}{q}=1$ and let $X,Y$ be random variables so that $\mathbb{E}|X|^{p}<\infty,\mathbb{E}|Y|^{q}<\infty$. Then $$
|\mathbb{E}XY|\leq \mathbb{E}|XY|\leq||X||_{p}||Y||_{q}
$$
>Note: This inequality holds for $p,q\geq1$ as well, but the proof is slightly different. Just need other p/q that isn't 1 to be infinity norm.

Proof: Let $a=\frac{|X|}{||X||_{p}}$ and $b=\frac{|Y|}{||Y||_{q}}$. Our inequality from Lemma above states that $$
\frac{1}{p} \frac{|X|^{p}}{||X||_{p}^{p}}+\frac{1}{q} \frac{|Y|^{q}}{||Y||_{q}^{q}}\geq \frac{|X|}{||X||_{p}} \frac{|Y|}{||Y||_{q}}
$$
Then taking expectation gives $$
\frac{1}{p} \frac{\mathbb{E}|X|^{p}}{||X||_{p}^{p}}+\frac{1}{q} \frac{\mathbb{E}|Y|^{q}}{||Y||_{q}^{q}}\geq \frac{\mathbb{E}|XY|}{||X||_{p}|Y||_{q}} 
$$
Note that the fractions on left side cancel thus giving $$
1=\frac{1}{q}+\frac{1}{p}\geq \frac{\mathbb{E}|XY|}{||X||_{p}||Y||_{q}}\implies \mathbb{E}|XY|\leq||X||_{p}||Y||_{q}
$$
>Comment: We have equality iff $\frac{|X|^{p}}{||X||_{p}^{p}}=\frac{|Y|^{q}}{||Y||_{q}^{q}}$ as $|X|^{p}=c|Y|^{q}$ a.s. for some $c\neq0$ (namely $c=\frac{||X||_{p}^{p}}{||Y||_{q}^{q}}$)

An important case is $p=q=2$ which says $|\mathbb{E}XY|\leq \sqrt{ \mathbb{E}X^{2}\mathbb{E}Y^{2} }$ which is called Cauchy-Schwartz inequality.

>Note for next inequality that the inequality itself isn't that important, but the trick used in proving it is used all the time.

Recall that $f$ is nondecreasing if $x\leq y\implies f(x)\leq f(y)$ and nonincreasing is $x\leq y\implies f(x)\geq f(y)$.
**Theorem**: Let $X$ be a random variable and $f,g$ be the functions such that $\mathbb{E}|f(X)|,\mathbb{E}|g(X)|,\mathbb{E}|f(X)g(X)|<\infty$. Then if $f,g$ are both nondecreasing/nonincreasing then $$\mathbb{E}f(X)\mathbb{E}g(X)\leq \mathbb{E}f(X)g(X)$$
Proof: Take random variable $X$ and let $Y$ be an independent copy i.e. $X\overset{d}{=}Y$ and $X\perp\!\!\!\perp Y$. Then we have $\mathbb{E}f(X)=\mathbb{E}f(Y)$ comes from equal in distribution and $\mathbb{E}f(X)g(Y)=\mathbb{E}f(X)\mathbb{E}g(Y)$ comes from independence. **This is the important step/method to take note of.**
We have $(f(X)-f(Y))(g(X)-g(Y))\geq0$ due to $g,f$ both being nonincreasing/nondecreasing. Now we take expectation and have $0\leq \mathbb{E}[(f(X)-f(Y))(g(X)-g(Y))]=\mathbb{E}f(X)g(X)-\mathbb{E}f(X)g(Y)-\mathbb{E}f(Y)g(X)+\mathbb{E}f(Y)g(Y)$
We know that the first and fourth term are equal (similarly 2,3 terms) due to equal in distribution. Thus, we have $2\mathbb{E}f(X)g(Y)\leq2\mathbb{E}f(X)g(X)\implies \mathbb{E}f(X)\mathbb{E}g(Y)\leq \mathbb{E}f(X)g(X)\implies \mathbb{E}f(X)\mathbb{E}g(X)\leq \mathbb{E}f(X)g(X)$. The key to the inequality here is that the $\mathbb{E}f(\cdot)g(\cdot)$ cannot be separated where $\cdot=X\text{ or } Y$, but the term where we have $X$ and $Y$ we can separate due to independence.
>Note: If $f$ is nondecreasing/nonincreasing and $g$ is nonincreasing/nonincreasing respectively (flipped instead of matching) then the inequality just flips.

### Markov Inequality
For non-negative r.v. $X$ and some constant $t>0$, we have
$$
\mathbb{P}(X\geq t) \leq \frac{\mathbb{E}X}{t}
$$
Proof: $\mathbb{P}(X\geq s)=\mathbb{E}\mathbb{I}_{\{ X\geq s \}}(X)\leq \mathbb{E} \frac{X}{s} \mathbb{I}_{\{ X\geq s \}}\leq \mathbb{E} \frac{X}{s}=\frac{\mathbb{E}X}{s}$
	Note the first inequality above comes from the fact that $\frac{X}{s}\geq1$ which was the value of indicator when $X\geq s$ on left hand side.
>Note: (From doing homework) Markov Inequality holds with equality iff $X\in \{ 0,t \}\;\text{a.s.}$ The probabilities on $\{ 0,t \}$ are unconstrained i.e. $\mathbb{P}(X=t)=p$ for any $p\in[0,1]$ since $\frac{\mathbb{E}X}{t}=\frac{pt}{t}=p=\mathbb{P}(X\geq t)$.
### Chernoff's Inequality
Let $X$ be a random variable and $t>0$. Then $$
\mathbb{P}(X\geq t)\leq \inf_{s>0} \frac{\mathbb{E}e^{sX}}{e^{st}}
$$
Proof: $\mathbb{P}(X\geq t)=\mathbb{P}(sX\geq st)=\mathbb{P}(e^{sX}\geq e^{st})\leq \frac{\mathbb{E}e^{sX}}{e^{st}}$. Since this holds for every $s>0$ we can just take an infimum.

### Moment Generating Function
$$
M_{X}(s)=\mathbb{E}e^{sX},\;s\in \mathbb{R}
$$
No matter what $M_{X}(0)=1$. We say the moment generating function exists if $\exists\epsilon>0$ such that  $M_{X}(s)<\infty$ for all $|s|\leq\epsilon$. (i.e. MGF is finite for some neighborhood of 0)

Recall that $e^{sX}=\sum_{k=0}^{\infty} \frac{(sX)^{k}}{k!}$. Thus, $\mathbb{E}e^{sX}=M_{X}(s)=\mathbb{E}\sum_{k=0}^{\infty} \frac{(sX)^{k}}{k!}=\sum_{k=0}^{\infty} \frac{s^{k}\mathbb{E}X^{k}}{k!}$ Note that the last equality here comes from Fubini's Theorem and the fact that $|s|<\epsilon\implies \mathbb{E}e^{s|X|}\leq \mathbb{E}(e^{sX}+e^{-sX})<\infty$ (which powers Fubini).
**Fact from analysis**: $M_{X}(s)$ is determined by knowing $\mathbb{E}X^{k}$ for all $k$.

We also know that $M_{X}'(s)=\frac{d}{ds}\sum_{k=0}^{\infty} \frac{s^{k}\mathbb{E}X^{k}}{k!}=\sum_{k=1}^{\infty} \frac{ks^{k-1}\mathbb{E}X^{k}}{k!}=\mathbb{E}\sum_{k=1}^{\infty} \frac{s^{k-1}X^{k}}{(k-1)!}=\mathbb{E}X\sum_{k=1}^{\infty} \frac{s^{k-1}X^{k-1}}{(k-1)!}=\mathbb{E}Xe^{sX}$. 
Now if $s=0$ then all terms for $k>1$ will disappear. Thus, $M_{X}'(0)=\mathbb{E}X$. This generalizes to $$M_{X}^{(k)}(0)=\mathbb{E}X^{k}$$
**Fact**: If $X,Y$ both have the same MGF $M(s)$ (assuming it exists) then $X\overset{d}{=}Y$.

9/1
**MGFs continued**
Recall that $\mathbb{E}e^{sX}=M_{X}(s)=\mathbb{E}\sum_{k=0}^{\infty} \frac{(sX)^{k}}{k!}=\sum_{k=0}^{\infty} \frac{s^{k}\mathbb{E}X^{k}}{k!}$
Consequently $$\frac{d^{k}}{ds^{k}}M_{X}(s)=\mathbb{E}X^{k}e^{sX}$$
Notice that
1. $\mathbb{E}X^{k}=M_{X}^{(k)}(0)$
2. $M_{X}^{(2)}(s)=\mathbb{E}X^{2}e^{sX}\geq0\implies M_{X}(s)$ convex. If $X$ is not zero almost surely, then $M_{X}(s)$ is strictly convex.

Example
$X\sim Pois(\lambda)$ then $M_{X}(s)=e^{\lambda(e^{s}-1)}$ for all $s\in \mathbb{R}$
Proof: $\mathbb{E}e^{sX}=\sum_{x=0}^{\infty}e^{sx} \frac{\lambda^{x}e^{-\lambda}}{x!}=e^{-\lambda} \sum_{x=0}^{\infty} \frac{(\lambda e^{s})^{x}}{x!}=e^{-\lambda}e^{\lambda e^{s}}$

Example
$X\sim Exp(\lambda)$ then $M_{X}(s)=\frac{\lambda}{\lambda-s}$ for $s<\lambda$
Proof: $\mathbb{E}e^{sX}=\int_{0}^{\infty}e^{sx}\lambda e^{-\lambda x}dx=\lambda\int_{0}^{\infty} e^{(s-\lambda)x}dx$. So if $s<\lambda$ then $e^{(s-\lambda)x}\to0$, but if $s\geq\lambda$ then the integral $\to \infty$ and remember MGFs must be finite to "exist".

Example (**MGF Linear Transformation**)
Suppose $Y=aX+b$ then $$M_{Y}(s)=\mathbb{E}e^{(aX+b)s}=e^{bs}\mathbb{E}e^{asX}=M_{X}(as)e^{bs}$$

Example
Suppose $Z\sim N(0,1)$ then $M_{Z}(s)=e^{s^{2}/2}$. Consequently, if $X\sim N(\mu,\sigma^{2})$ then $M_{X}(s)=e^{\mu s+(\sigma^{2}s^{2}/2)}$
Proof: $X=\mu + \sigma Z$ then using linear transformation above we just need $M_{Z}(s)$.
$M_{Z}(s)=\mathbb{E}e^{sZ}=\int_{-\infty}^{\infty}e^{sz} \frac{1}{\sqrt{ 2\pi }}e^{-z^{2}/2} dz= \frac{1}{\sqrt{ 2\pi }}\int_{-\infty}^{\infty}e^{-z^{2}/2+sz}dz=\frac{1}{\sqrt{ 2\pi }}\int_{-\infty}^{\infty}e^{-(z-s)^{2}/2}e^{s^{2}/2}dz$ (complete the square) $=e^{s^{2/2}}\int_{-\infty}^{\infty} \frac{e^{-(z-s)^{2}/2}}{\sqrt{ 2\pi }}dz$ and recognize that this integral is the density of a $N(s,1)$ variable so we know it evaluates to 1, thus, $M_{Z}(s)=e^{s^{2}/2}$. 

>**Important Fact**: If $X,Y$ have the same MGF ($M_{X}(s)=M_{Y}(s)\;\forall|s|<\epsilon$) then $X\overset{d}{=}Y$.

#### Sum of i.i.d. RVs MGF
**Proposition**: Let $Y_{1},\dots,Y_{n}$ be independent with MGF $M_{Y_{i}}(s)$ then $$
S=\sum_{i=1}^{n} Y_{i}
$$ has MGF $M_{S}(s)=\prod_{i=1}^{n}M_{Y_{i}}(s)$.
Proof: $M_{S}(s)=\mathbb{E}e^{s(Y_{1}+\dots+Y_{n})}=\mathbb{E}(e^{sY_{1}}e^{sY_{2}}\dots e^{sY_{n}})=\mathbb{E}e^{sY_{1}}\mathbb{E}e^{sY_{2}}\dots \mathbb{E}e^{sY_{n}}$.

#### (Back to) Chernoff's Bound
Recall Chernoff's Bound: If $X$ has a MGF then $\mathbb{P}(X\geq t)\leq\inf\limits_{s>0}e^{-st}M_{X}(s)$ with $t>0$
Examples
If $X\sim Exp(\lambda)$. We know $\mathbb{P}(X>t)=\int_{t}^{\infty}\lambda e^{-\lambda x}dx=e^{-\lambda t}$. Lets see how close Chernoff's bound comes: $\inf\limits_{s>0} e^{-st} \frac{\lambda}{\lambda-s}$ for $s<\lambda$. Note $\frac{d}{ds} \left( e^{-st} \frac{\lambda}{\lambda-s} \right)=-te^{-st} \frac{\lambda}{\lambda-s}+e^{-st} \frac{\lambda}{(\lambda-s)^{2}}=\left( e^{-st} \frac{\lambda}{\lambda-s} \right)\left( \frac{1}{\lambda-s} -  t \right)=0\implies s=\lambda-\frac{1}{t}$ we need $t > \frac{1}{\lambda}$ (since $s>0$).
Thus, $\inf\limits_{s>0} e^{-t(\lambda-1/t)} \frac{\lambda}{\lambda-\left( \lambda-\frac{1}{t} \right)}=e^{-\lambda t}(et\lambda)$ if $t > \frac{1}{\lambda}$. So we can see that the additional "price we pay" above the actual value ($e^{-\lambda t}$ is $et\lambda$).

Example
Suppose $Z\sim N(0,1)$. Fact (Mill's Ratio Bound) (will prove in homework):$$
\mathbb{P}(Z>t)\leq\frac{1}{\sqrt{ 2\pi t^{2} }} e^{-t^{2}/2},\;t>0
$$
For Chernoff's bound: $\mathbb{P}(Z>t)\leq \inf\limits_{s>0} e^{-st}M_{Z}(s)=\inf\limits_{s>0} e^{-st+s^{2}/2}=e^{-t^{2}/2}$ for $t>0$. We can see that the minimum is attained at $s=t$.
These bounds are typically used for large $t$ i.e. in the tails (note for $0<t<1$ Chernoff's is better, but we don't really care because we care about the tails).

Some cousins of MGF that are useful:
#### Cumulant Generating Functions (CGF)
$$
K_{X}(s)=\log M_{X}(s)
$$
The derivatives of CGF are called cumulants: $\mathcal{K}_{k}=\frac{d^{k}}{ds^{k}}K_{X}(s)|_{s=0}$.
Check for yourself that the first cumulant $\mathcal{K}_{1}=\mathbb{E}X$ and $\mathcal{K}_{2}=\mathrm{Var}(X)=\sigma^{2}$ and $\mathcal{K}_{3}=\mathbb{E}(X-\mu)^{3}$ (third central moment) which gives skewness when divided by $\sigma^{3}$.

#### Characteristic Function
$$
\phi_{X}(s)=\mathbb{E}e^{isX}=M_{X}(is),\;i=\sqrt{ -1 }
$$
This is useful because if $sx$ is real then we have $e^{isx}=\cos(sx)+i\sin(sx)\implies|e^{isx}|=1$. Characteristic functions are nice because they don't explode, but MGFs can explode.

## Concentration Inequalities
Recall (one) CLT for $X_{1},X_{2},\dots$ iid with $\mathbb{E}X=\mu$ and $\mathrm{Var}(X)=\sigma^{2}<\infty$. Then we have $\frac{\bar{X}_{n}-\mu}{\frac{\sigma}{\sqrt{ n }}} \to Z\sim N(0,1)\implies \mathbb{P}(\frac{\bar{X}_{n}-\mu}{\frac{\sigma}{\sqrt{ n }}}>t)\to \mathbb{P}(Z>t)$. We see that we have a bound on how far the sample mean is from the deviation around the mean: $\mathbb{P}\left( \frac{\bar{X}_{n}-\mu}{\frac{\sigma}{\sqrt{ n }}}>t \right)=\mathbb{P}\left( \bar{X}_{n}>\mu + \frac{t\sigma}{\sqrt{ n }} \right)$

Often people are interested in large deviations. set $\mu=0,\sigma=1$ then we have $\mathbb{P}(\bar{X}_{n}>t)=\mathbb{P}\left( \frac{\bar{X}_{n}-0}{\frac{1}{\sqrt{ n }}} >t\sqrt{ n } \right) \not\to \mathbb{P}(Z>t\sqrt{ n })$. Note the **not** converges to because we can't just plug in $n$ because it goes to infinity and the CLT works by pointwise comparison and only letting $n$ go to infinity on the left side of $\mathbb{P}(\sqrt{ n }\bar{X}_{n}>x)\to \mathbb{P}(Z>x)$ (where convergence is true).

# Take Notes from homework like MGF of $X^{2}$

9/3
### Hoeffding's Inequality
Recall Chernoff's: $\mathbb{P}(X\geq t)\leq \inf\limits_{s>0} e^{-st}M_{X}(s)$
**Lemma**: $X$ random variable s.t. $\mathbb{E}X=0$ and has support $a\leq X\leq b$. Then $\mathbb{E}e^{sX}\leq e^{\frac{s^{2}(b-a)^{2}}8}$.
>Note: Hoeffding's isn't tighter than Chernoff's (since we are bounding MGF above), but it is easier to use than Chernoff's because it comes "out of the box" ready.

Proof: By convexity we know $e^{sX}\leq \frac{b}{b-a}e^{sa}-\frac{a}{b-a}e^{sb}$.
Call $-\frac{a}{b-a}=p$. Then the above becomes $e^{sX}\leq((1-p)+pe^{s(b-a)})e^{sa}=((1-p)+pe^{s(b-a)})e^{-p(b-a)s}$
Now call $u=s(b-a)$ and rename above as $e^{\phi(u)}$ where $\phi(u)=-pu+\log(1-p+pe^{u})$.
Notice $\phi(0)=0$ and $\phi'(0)=-p+\frac{pe^{u}}{(1-p)+pe^{u}}|_{u=0}=0$ and $\phi''(u)=\frac{pe^{u}}{(1-p)+pe^{u}}-\frac{(pe^{u})^{2}}{[(1-p)+pe^{u}]^{2}}=\gamma(1-\gamma)$ with $\gamma\in[0,1]$ which means $\phi''(u)\leq \frac{1}{4}$ since at worst case $\gamma=\frac{1}{2}$.
Note $\phi(u)=\phi(0)+u\phi'(0)+\frac{u^{2}\phi''(s)}{2}$ where $s\in[0,u]$ which implies $\phi(u)\leq \frac{u^{2}}{8}$.
Thus, $e^{sX}\leq \frac{e^{s^{2}(b-a)^{2}}}{8}$

Now to actually proof Hoeffding's.
Let $X_{1},X_{2},\dots$ be independent such that $a_{i}\leq X_{i}\leq b_{i}$ (w.p. 1)
Then for all positive $t$ we have $$
\mathbb{P}(S_{n}-\mathbb{E}S_{n}\geq t)\leq \exp\left( -\frac{2t^{2}}{\sum_{i=1}^{n} (b_{i}-a_{i})^{2}} \right)
$$
Where $S_{n}=\sum_{i=1}^{n}X_{i}$.

Proof: $\mathbb{P}(S_{n}-\mathbb{E}S_{n}\geq t)\leq \inf\limits_{s>0}e^{-st}\mathbb{E}e^{s\sum_{i=1}^{n}(X_{i}-\mathbb{E}X_{i})}=\inf\limits_{s>0}e^{-st}\prod_{i=1}^{n}\mathbb{E}e^{s(X_{i}-\mathbb{E}X_{i})}\leq \inf\limits_{s>0}e^{-st} \exp\left( \frac{s^{2}}{8} \sum_{i=1}^{n}(b_{i}-a_{i})^{2}\right)$. So if we take $s= \frac{4t}{\sum_{i=1}^{n}(b_{i}-a_{i})^{2}}$ we get $\mathbb{P}(S_{n}-\mathbb{E}S_{n}\geq t)\leq \exp\left( -\frac{4t^{2}}{\sum_{i=1}^{n}(b_{i}-a_{i})^{2}} \right) \exp\left( \frac{2t^{2}}{\sum_{i=1}^{n}(b_{i}-a_{i})^{2}} \right)=\exp\left( -\frac{2t^{2}}{\sum_{i=1}^{n}(b_{i}-a_{i})^{2}} \right)$.

Note we can get the same bound in the reverse direction by applying to $-X_{i}$, but since we have $(b_{i}-a_{i})^{2}=(a_{i}-b_{i})^{2}$ we get the same bound: $$
\mathbb{P}(S_{n}-\mathbb{E}S_{n}\leq -t)\leq \exp\left( -\frac{2t^{2}}{\sum_{i=1}^{n} (b_{i}-a_{i})^{2}} \right)
$$
Thus we have $$
\mathbb{P}(|S_{n}-\mathbb{E}S_{n}|\geq t)\leq 2 \exp\left( -\frac{2t^{2}}{\sum_{i=1}^{n} (b_{i}-a_{i})^{2}} \right)
$$
Example:
Let $X_{1},\dots,X_{n}$ be independent $\text{Bernoulli}(p)$ (note they don't all have to have the same p, but in this example we will use same p). Then $\mathbb{E}X_{i}=p$ and $0\leq X_{i}\leq1$. Thus, we have $\mathbb{P}\left( \sum_{i=1}^{n}X_{i}-np\geq t \right)\leq \exp\left( -\frac{2t^{2}}{n} \right)\implies \mathbb{P}\left( \frac{1}{n}\sum_{i=1}^{n}X_{i}-p \geq s \right)=\mathbb{P}\left( \sum X_{i}-np\geq ns \right)\leq e^{-2s^{2}n}$ (since this is true for all $t$ we can multiply by finite $n$).

Example:
Let $X_{1},\dots,X_{n}$ be iid $U(-\theta,\theta)$ thus $\mathbb{E}X_{i}=0$ and $-\theta\leq X_{i}\leq\theta$.
Thus, $\mathbb{P}\left( \frac{1}{n}\sum X_{i}\geq s \right)=\mathbb{P}\left( \sum X_{i}\geq ns \right)\leq \exp\left( -\frac{2(ns)^{2}}{n(2\theta)^{2}} \right)=\exp\left( -\frac{ns^{2}}{2\theta^{2}} \right)$.

>Note: Hoeffding's bound only depends on the support, not variance which seems to be wasteful. I.e. if a random variable was very concentrated in the support we would expect convergence(?) to mean much faster.

### Bennet-Bernstein Inequality
Idea is same as Hoeffding's: bound $M_{X}(s)$
Take r.v. $X$ s.t. $\mathbb{E}X=0,\mathbb{E}X^{2}=\sigma^{2},|X|\leq c$.
$\mathbb{E}e^{sX} = \mathbb{E}\left( 1+sX+\sum_{r=2}^{\infty} \frac{s^{r}X^{r}}{r!} \right)=1+0+\sum_{r=2}^{\infty} \frac{s^{r}\mathbb{E}X^{r}}{r!}$ (i)
$\mathbb{E}X^{r}\leq \mathbb{E}|X^{r}|\leq\mathbb{E}X^{2}c^{r-2}$
So continuing (i) above we now have $\leq1+\sum_{r=2}^{\infty} \frac{\sigma^{2}s^{r}c^{r-2}}{r!}=1+\frac{\sigma^{2}}{c^{2}} \sum_{r=2}^{\infty} \frac{(sc)^{r}}{r!} = 1+\frac{\sigma^{2}}{c^{2}} (e^{sc}-1-sc)\leq \exp\left( \frac{\sigma^{2}}{c^{2}}( e^{sc}-1-sc) \right)$ from fact $1+x\leq e^{x}$.

Let $X_{1},\dots,X_{n}$ be independent with $\mathbb{E}X_{i}=0,\mathbb{E}X_{i}^{2}=\sigma_{i}^{2},|X_{i}|\leq c$ for $t>0$ we have $\mathbb{P}\left( \sum_{i=1}^{n}X_{i}\geq t \right)\leq \inf\limits_{s>0}e^{-st}\prod_{i=1}^{n}\mathbb{E}e^{sX_{i}}\leq\inf\limits_{s>0}e^{-st}\exp\left( \frac{\sum_{i=1}^{n}\sigma_{i}^{2}}{c^{2}}( e^{sc}-1-sc)n \right)$
We need to find the optimal $s=\frac{1}{c} \log\left( 1+\frac{tc}{\sum \sigma_{i}^{2}} \right)$ 

**Theorem (Bennet's Inequality)**:
Given iid $X_{1},\dots,X_{n}$ with $\mathbb{E}X_{i}=0,\mathrm{Var}(X_{i})=\sigma_{i}^{2},|X_{i}|\leq c$. Then for all $t>0$ we have $$
\mathbb{P}\left( \sum_{i=1}^{n} X_{i}\geq t \right)\leq \exp \left( \frac{\left( -\sum_{i=1}^{n} \sigma_{i}^{2}\right)}{c^{2}}h\left( \frac{ct}{\sum\sigma_{i}^{2}} \right)\right)
$$
where $h(u)=(1+u)\log(1+u)-u$.

Observe that $h(u)\geq \frac{u^{2}}{2+ \frac{2u}{3}}$ for all $u\geq0$.

**Corollary (Bernstein's)**:
Under the same assumptions as Bennet's we have $$
\mathbb{P}\left( \sum_{i=1}^{n} X_{i}\geq t \right)\leq \exp\left( -\frac{t^{2}}{2\sum_{i=1}^{n} \sigma_{i}^{2}+\frac{2ct}{3}} \right)
$$
Example:
$X_{1},\dots,X_{n}$ are iid Bernoulli($p$) (using Bernstein's)
So getting $\mathbb{E}X_{i}=0$ we shift by $p$: $Y_{i}=X_{i}-p\implies c=max(p,1-p)$ (since $-p\leq X_{i}-p\leq1-p$).
Then $\mathbb{P}\left( \frac{1}{n}\sum_{i=1}^{n}X_{i}-p\geq t \right)=\mathbb{P}\left( \sum_{i=1}^{n}Y_{i}\geq nt \right)\leq \exp\left( -\frac{n^{2}t^{2}}{2np(1-p)+\frac{2}{3}max(p,1-p)nt} \right)=\exp\left( -\frac{nt^{2}}{2p(1-p)+\frac{2}{3}max(p,1-p)t} \right)$
>Notice if $p=\frac{1}{2}$ then we have $\exp\left( -\frac{nt^{2}}{\frac{1}{2}+\frac{t}{3}} \right)$ is not that great because this is definitely worse than Hoeffding's. However, if $p$ is close to 0 or 1 then the same inequality will be much nicer/better than Hoeffding's because the denominator is much smaller making entire expression much larger and since negative the exp($\cdot$) is much closer to 0.


9/8
### Sub-gaussian RVs
Let $X$ be a random variable such that $\mathbb{P}(|X|\geq t)\leq ae^{-bt^{2}}$. This tells us that the tails of $X$ decay with rate $e^{-bt^{2}}$. This has a name: **Sub-Gaussian Random Variable**. We call $b$ a variance proxy (recall Gaussian decays at $e^{-t^{2}/2\sigma^{2}}$) so $b$ takes on form of $\frac{1}{2\sigma^{2}}$ in a Normal RV.
Then for $t>0$ $$\mathbb{E}|X|\leq \sqrt{ \frac{1+\log a}{b}}$$
Proof: $\mathbb{E}|X|^{2}=\int_{0}^{\infty}\mathbb{P}(X^{2}\geq t)dt=\int_{0}^{s}\mathbb{P}(X^{2}\geq t)dt+\int_{s}^{\infty} \mathbb{P}(X^{2}\geq t)dt\leq s+ \int_{s}^{\infty} ae^{-bt}=s+\frac{-ae^{-bt}}{b}|_{t=s}^{\infty}=s+\frac{a}{b} e^{-bs}$. Now we pick the best $s$ which is $s=\frac{\log a}{b}$. Thus, we have $\mathbb{E}|X|^{2}\leq \frac{\log a}{b}+\frac{1}{b}$. And from Jensen's we know $(\mathbb{E}|X|)^{2}\leq \mathbb{E}X^{2}\implies \mathbb{E}|X|\leq \sqrt{ \frac{1+\log a}{b} }$.

Tail integral: For RV $X\geq0$ we have $\mathbb{E}X=\int_{0}^{\infty} \mathbb{P}(X\geq t)dt$.
Proof: $\mathbb{E}X=\int_{0}^{\infty}xf(x)dx=\int_{0}^{\infty}\int_{0}^{x}dsf(x)dx=\int_{0}^{\infty}\int_{0}^{\infty} \mathbb{I}_{s<x}f(x)dsdx=\int_{0}^{\infty}\int_{s}^{\infty}f(x)dx ds=\int_{0}^{\infty}\mathbb{P}(X\geq s)ds$.

### Sample Mean & Sample Variance
Recall for $X_{1},\dots,X_{n}$ the sample mean is $\bar{X}_{n}=\frac{1}{n}\sum_{i=1}^{n}X_{i}$ and sample variance is $S_{n}^{2}=\frac{1}{n-1}\sum_{i=1}^{n}(X_{i}-\bar{X}_{n})^{2}$. We will assume that $X_{1},\dots,X_{n}$ are independent, $\mathbb{E}X_{i}=\mu,\mathrm{Var}(X_{i}=\sigma^{2})$ and statements about $S^{2}$ we will assume $\mathbb{E}(X_{i}-\mu)^{3}=\mu_{3},\mathbb{E}(X_{i}-\mu)^{4}=\mu_{4}$ (third and fourth central moments respectively).
#### Properties
**Theorem**: $\mathbb{E}\bar{X}_{n}=\mu,\mathrm{Var}(\bar{X}_{n})=\frac{\sigma^{2}}{n}$.
Proof: we have properties of expectation.

**Theorem**: $\mathbb{E}S_{n}^{2}=\sigma^{2}$, $\mathrm{Var}(S_{n}^{2})=\frac{1}{n}\left( \mu_{4}- \frac{n-3}{n-1}\sigma^{4} \right)$

**Lemma**: $S_{n}^{2}=\frac{1}{2n(n-1)}\sum_{i=1}^{n}\sum_{j=1}^{n}(X_{i}-X_{j})^{2}=\frac{1}{2n(n-1)}\sum \sum_{i\neq j}(X_{i}-X_{j})^{2}$
Proof: $\sum_{i=1}^{n}\sum_{j=1}^{n}(X_{i}-X_{j})^{2}=\sum_{i=1}^{n}\sum_{j=1}^{n}((X_{i}-\bar{X})-(X_{j}-\bar{X}))^{2}$ $=\sum_{i=1}^{n}\sum_{j=1}^{n}[(X_{i}-\bar{X})^{2}-2(X_{i}-\bar{X})(X_{j}-\bar{X})+(X_{j}-\bar{X})^{2}]$
$=n\sum_{i=1}^{n}(X_{i}-\bar{X})^{2}-2\sum_{i=1}^{n}(X_{i}-\bar{X})\sum_{j=1}^{n}(X_{j}-\bar{X})+n\sum_{j=1}^{n}(X_{j}-\bar{X})^{2}$
$=2n\sum_{i=1}^{n}(X_{i}-\bar{X})^{2}$ (middle term above goes to zero and combine first and last term)
Result follows by multiplying both sides by constant $\frac{1}{2n(n-1)}$.

Proof (of sample variance expectation):
$\mathbb{E}S_{n}^{2}=\frac{1}{2n(n-1)}\sum \sum_{i\neq j}\mathbb{E}(X_{i}-X_{j})^{2}$
Note that $\mathbb{E}(X_{i}-X_{j})^{2}=\mathbb{E}[(X_{i}-\mu)^{2}-2(X_{i}-\mu)(X_{j}-\mu)+(X_{j}-\mu)^{2}]=\mathrm{Var}(X_{i})+\mathrm{Var}(X_{j})=2\sigma^{2}$
Thus we have $\mathbb{E}S_{n}^{2}=\frac{1}{2n(n-1)}\sum \sum_{i\neq j}\mathbb{E}(X_{i}-X_{j})^{2} =\frac{1}{2n(n-1)}(n(n-1)2\sigma^{2})=\sigma^{2}$. (second to last inequality comes from fact there are only $n(n-1)$ nonzero terms where $i\neq j$).

**Theorem**: $\mathrm{Cov}(\bar{X}_{n},S_{n}^{2})=\frac{\mu_{3}}{n}$
Proof: $\mathrm{Cov}(\bar{X}_{n},S_{n}^{2})=\mathrm{Cov}\left( \frac{1}{n}\sum_{i=1}^{n}X_{i}, \frac{1}{2n(n-1)}\sum \sum_{k\neq j}(X_{k}-X_{j})^{2} \right)$
$=\mathrm{Cov}\left( \frac{1}{n}\sum_{i=1}^{n}(X_{i}-\mu), \frac{1}{2n(n-1)}\sum \sum_{k\neq j}(X_{k}-\mu+\mu-X_{j})^{2} \right)$
$=\frac{1}{2n^{2}(n-1)}\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{k=1}^{n}\mathrm{Cov}(X_{i}-\mu,(X_{j}-\mu)^{2}-2(X_{j}-\mu)(X_{k}-\mu)+(X_{k}-\mu)^{2})$
$=\frac{1}{2n^{2}(n-1)}\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{k=1}^{n}\mathbb{E}(X_{i}-\mu)(X_{j}-\mu)^{2} -2\mathbb{E}(X_{i}-\mu)(X_{j}-\mu)(X_{k}-\mu)+\mathbb{E}(X_{i}-\mu)(X_{k}-\mu)^{2}$
Now note that $$\mathbb{E}(X_{i}-\mu)(X_{j}-\mu)(X_{k}-\mu)=\begin{cases}
\mu_{3} & \text{if }i=j=k \\
0 & o.w.
\end{cases}$$because if $i\neq j$ or $j\neq k$ or $i\neq k$ then one of these is independent so we can factor out but $\mathbb{E}(X_{i}-\mu)=0$.
Using this logic on the terms above we have the final equality:
$=\frac{1}{2n^{2}(n-1)}(n^{2}\mu_{3}-2n\mu_{3}+n^{2}\mu_{3})$ (note the $n^{2}$ terms come from the fact that for every $i=j$ we have another n terms from the k sum)
$=\frac{1}{2n^{2}(n-1)}2n(n-1)\mu_{3}=\frac{\mu_{3}}{n}$.
A similar argument follows for proving $\mathrm{Var}(S_{n}^{2})$, but with more terms. I.e. we would have $$
\mathbb{E}(X_{i}-\mu)(X_{j}-\mu)(X_{k}-\mu)(X_{l}-\mu)=\begin{cases}
\mu_{4} & i=j=k=l \\
\sigma^{4} & \text{exactly 2 are equal and other 2 equal }i=j\neq k=l
\end{cases}
$$
>Note: For symmetric (about its mean) random variables the sample mean and sample variance are uncorrelated (because $\mu_{3}=0$ so $\mathrm{Cov}(\bar{X}_{n},S_{n}^{2}=0)$). So if our random variable is skewed then the sample mean and variance are correlated.

**Theorem**: Suppose $X_{1},\dots,X_{n}$ are iid $N(\mu,\sigma^{2})$. Then
1. $\bar{X}_{n}\sim N\left( \mu, \frac{\sigma^{2}}{n} \right)$
2. $\bar{X}_{n}\perp\!\!\!\perp S_{n}^{2}$
3. $\frac{(n-1)S_{n}^{2}}{\sigma^{2}}\sim \chi_{n-1}^{2}$ (Chi-squared with $n-1$ d.o.f.)

9/10
## Order Statistics
$X_{1},\dots,X_{n}\in \mathbb{R}$
Then the order statistics are $X_{(1)}=min(X_{1},\dots,X_{n})$, $X_{(2)}$ is second smallest, etc. with $X_{(n)}=max(X_{1},\dots,X_{n})$.

Note some properties:
1. $X_{(1)}\leq\dots\leq X_{(n)}$
2. If $(X_{1},\dots,X_{n})$ is continuous (has a joint density with respect to a Lebesgue measure i.e. jointly continuous), then $X_{(1)}<X_{(2)}<\dots<X_{(n)}$.

Consider $X_{1},\dots,X_{n}$ iid. (Note if there is dependence then order statistics "lose" some information, but with iid nothing is really lost, just reshuffled).
$F_{X_{(r)}}(s)=\mathbb{P}(X_{(r)}\leq s)=\mathbb{P}(\text{at least r of the Xs }\leq s)=\sum_{k=r}^{n}\mathbb{P}(\text{exactly k}\leq s)$
$=\sum_{k=r}^{n} \binom{n}{k} F_{X}(s)^{k}(1-F_{X}(s))^{n-k}$ where $F_{X}(s)=\mathbb{P}(X_{1}\leq s)$ is CDF of all $X_{i}$'s as iid.

If additionally, $X_{1},\dots,X_{n}$ are iid continuous with density $f_{X}(s)$, then $$
f_{X_{(r)}}(s)=\frac{d}{ds} F_{X_{(r)}}(s)=\sum_{k=r}^{n} \binom{n}{k} [kF_{X}(s)^{k-1}f_{X}(s)(1-F_{X}(s))^{n-k}-(n-k)F_{X}(s)^{k}(1-F_{X}(s))^{n-k-1}f_{X}(s)]
$$
This looks bad, but then we notice it is telescoping.
Note that $k \binom{n}{k}=n \binom{n-1}{k-1}$ and $(n-k)\binom{n}{k}=n \binom{n-1}{k}$
Thus, simplifying above we have $$
\sum_{k=r}^{n} nf_{X}(s)\left[\binom{n-1}{k-1}F_{X}(s)^{k-1}(1-F_{X}(s))^{n-k}-\binom{n-1}{k}F_{X}(s)^{k}(1-F_{X}(s))^{n-k-1}\right]
$$
$$
=n \binom{n-1}{r-1}F_{X}(s)^{r-1}(1-F_{X}(s))^{n-r}f_{X}(s)
$$

Next consider the joint distribution of $(X_{(1)},\dots,X_{(n)})$. Getting the CDF is very messy because you have to consider the joint ways you can organize the order statistics into buckets. I.e. For some set of constants (that would be plugged into the joint CDF) $x_{1},\dots,x_{n}$ you need at least one order statistic to be less than $x_{1}$, at least 2 to be less than $x_{2}$, etc.
**Try yourself just for n=3**. From brief discussion of approach in class you have many combinations within the buckets so for 1,1,1 it would be $3!F(X_{1})(F(x_{2})-F(x_{1}))(F(x_{3})-F(x_{2}))$

Things get much easier if $X_{1},\dots,X_{n}$ are iid continuous with density $f_{X}(s)$.
Recall the joint density of the original data is $f_{X_{1},\dots,X_{n}}(x_{1},\dots,x_{n})=\prod_{i=1}^{n}f_{X}(x_{i})$.
The joint density of the order statistics is $f_{X_{(1)},\dots,X_{(n)}}(x_{1},\dots,x_{n})=n!\prod_{i=1}^{n}f_{X}(x_{i})\mathbb{I}_{\{ x_{1}<x_{2}<\dots<x_{n} \}}$.
Think about it as the original density doesn't care when we reshuffle, but all that is really happening is we condition on landing in the $i$th previous regions iteratively which is where the indicator comes from and then integrating this gives us $\frac{1}{n!}$ so we need $n!$ as an integrating constant to still get valid density.

Assume $X_{1},\dots,X_{n}$ are iid continuous with density $f$.
The joint density between $X_{(i)},X_{(j)}$ for $i<j$ is $$
f_{X_{(i)},X_{(j)}}(s,v)=\frac{n!}{(i-1)!(j-i-1)!(n-j)!}F(s)^{i-1}(F(v)-F(s))^{j-i-1}(1-F(v))^{n-j}f(s)f(v)\mathbb{I}_{\{ s<v \}}
$$
Sketch of proof for simply remembering:
One could think of a density as being $f_{X_{(i)},X_{(j)}}(s,v)dsdv \approx \mathbb{P}(X_{(i)}\in(s,s+ds),X_{(j)}\in(v,v+dv))$
Think about it as this will happen if we have $i-1$ observations before s, $j-i-1$ observations in between $s+ds$ and $v$ and then $n-j$ observations after $v+dv$. This gives us our leading constant of factorials (as all different ways to order the observations). Then for the $i-1$ observations we need them below $s$, hence $F(s)^{_{i-1}}$ and then the one observation for $i$ which is $f(s)$ and similar logic follows for $(1-F(v))^{n-j}$ for the $n-j$ observations above $v$, the one observation at $j$ as $f(v)$ and the $(F(v)-F(s))^{j-i-1}$ is for the $j-i-1$ observations in between.

Example:
Let $X_{1},\dots,X_{n}$ be iid with some density $f(x)$.
What is the joint distribution of $(M,R)$ which is the midrange and range respectively i.e. $R=X_{(n)}-X_{(1)},M= \frac{X_{(1)}+X_{(n)}}{2}$?
First calculate $f_{X_{(1)},X_{(n)}}(u,v)=\frac{n!}{(n-2)!}(F(v)-F(u))^{n-2}f(u)f(v)\mathbb{I}_{\{ u<v \}}=n(n-1)(F(v)-F(u))^{n-2}f(u)f(v)\mathbb{I}_{\{ u<v \}}$ from formula above.
Then we can just use Jacobian method for transformation to $R,M$.
The map $(u,v)\mapsto(m,r)$ is 1-1 from $\{u<v\}$ onto $\mathbb{R}\times(0,\infty)$ with inverse $X_{(1)}=M-\frac{R}{2}$ and $X_{(n)}=M+\frac{R}{2}$.
Thus our Jacobian is $$J=\det\begin{pmatrix}
\frac{\partial x_{(1)}}{\partial m} & \frac{\partial x_{(1)}}{\partial r} \\
\frac{\partial x_{(n)}}{\partial m} & \frac{\partial x_{(n)}}{\partial r}
\end{pmatrix}=\det\begin{pmatrix}
1 & -\frac{1}{2} \\
1 & \frac{1}{2}
\end{pmatrix}=\frac{1}{2}+\frac{1}{2}=1$$
Note the constraint $u<v$ becomes $m-\frac{r}{2}<m+\frac{r}{2}\iff r>0$, and $m$ is unrestricted. Thus we have $$
f_{M,R}(m,r)=f_{X_{(1)},X_{(n)}}\left( m-\frac{r}{2},m+\frac{r}{2} \right)|J|=n(n-1)\left[ F\left( m+\frac{r}{2} \right)-F\left( m-\frac{r}{2} \right) \right]^{n-2}f\left( m-\frac{r}{2} \right)f\left( m+\frac{r}{2} \right)\mathbb{I}_{(0,\infty)}(r)
$$ for $m\in\mathbb{R}$. Any further restrictions on $(m,r)$ come from the support of $f$ through the two $f(\cdot)$ factors.
The marginals follow by integrating out the other variable: $$
f_{R}(r)=n(n-1)\mathbb{I}_{(0,\infty)}(r)\int_{-\infty}^{\infty}\left[ F\left( m+\frac{r}{2} \right)-F\left( m-\frac{r}{2} \right) \right]^{n-2}f\left( m-\frac{r}{2} \right)f\left( m+\frac{r}{2} \right)dm
$$ $$
f_{M}(m)=n(n-1)\int_{0}^{\infty}\left[ F\left( m+\frac{r}{2} \right)-F\left( m-\frac{r}{2} \right) \right]^{n-2}f\left( m-\frac{r}{2} \right)f\left( m+\frac{r}{2} \right)dr
$$
Now lets make the above example concrete by making them all be $U(0,1)$. Then $f(s)=\mathbb{I}_{(0,1)}(s)$
and $F(s)=s$ for $0\leq s\leq1$. Then we have $$f_{M,R}(m,r)=n(n-1)\left[ m+\frac{r}{2}-\left( m-\frac{r}{2} \right) \right]^{n-2}\mathbb{I}_{(0,1)}\left( m+\frac{r}{2} \right)\mathbb{I}_{(0,1)}\left( m-\frac{r}{2} \right)\mathbb{I}_{\{ r>0 \}}$$
$$
=n(n-1)r^{n-2}\mathbb{I}_{(0,1)}(r)\mathbb{I}_{\left( \frac{r}{2},1-\frac{r}{2} \right)}(m)
$$
We are able to condense the above indicators by examining the inequalities they produce: $0<m+\frac{r}{2}<1,0<r,0<m-\frac{r}{2}<1$.

What is $M|R=r$? It follows $U\left( \frac{r}{2},1-\frac{r}{2} \right)$ as seen by the fact that the only term involving $m$ is an indicator.
What is the distribution of $R$? $f_{R}(r)=\int f_{M,R}(m,r)dm=n(n-1)r^{n-2}\int_{\frac{r}{2}}^{1-r/2}dm\mathbb{I}_{(0,1)}(r)=n(n-1)r^{n-2}(1-r)\mathbb{I}_{(0,1)}(r)$ which is a beta distribution namely $Beta(n-1,2)$.

Up next is typical families of distributions.

9/15
### Exponential Families
Families are useful for isolating certain structures and proving properties & theorems about these structures/families.

Suppose we have family of probability densities $\mathcal{P}=\{ f_{\theta}:\theta\in\Theta \}$, where $f_{\theta}$ is density or mass function (on $\mathbb{R}$ or $\mathbb{R}^{p}$).

**Definition (Exponential family)**: The family $\mathcal{P}$ is an exponential family if for some integer $k$ we can write $$f_{\theta}(x)=h(x)\exp\left( \sum_{i=1}^{k}w_{i}(\theta)T_{i}(x)-c(\theta) \right)$$
Where we have :
- $h:X\to[0,\infty)$
- $w_{i}:\Theta\to \mathbb{R}$
- $c:\Theta\to \mathbb{R}$
- $T_{i}:X\to \mathbb{R}$
>Note sometimes this is written differently as $f_{\theta}(x)=h(x)\exp(w^{T}(\theta)T(x)-c(\theta))$ where $w$ and $T$ are vectors.

Example 1: Binomial distribution at fixed n
$\mathcal{P}=\{ Bin(n,\theta) \}:0<\theta<1$ so naturally we have $X\in \{ 0,1,\dots,n \}$.
$f_{\theta}(x)=\binom{n}{x}\theta^{x}(1-\theta)^{n-x}=\binom{n}{x}(1-\theta)^{n}\left( \frac{\theta}{1-\theta} \right)^{x}=\binom{n}{x}\exp\left[ x\log\left( \frac{\theta}{1-\theta} \right)+n\log(1-\theta) \right]$
We can see that this is an exponential family with $k=1$, $h(x)=\binom{n}{x}$,$w_{1}(\theta)=\log\left( \frac{\theta}{1-\theta} \right)$,$T_{1}(x)=x$,$c(\theta)=-n\log(1-\theta)$
>Note for statistics, what really matters are the $T_{i}$'s as they carry the information about the actual values e.g. number of coin flips. Will go into more depth later.

Example 2: Poisson distribution
$\mathcal{P}=\{ Pois(\theta):\theta>0 \}$
$X=\{ 0,1,\dots \}$
$f_{\theta}(x)=\frac{\theta^{x}e^{-\theta}}{x!}=\frac{1}{x!}\exp(x\log\theta-\theta)$ so $k=1$ again
$h(x)=\frac{1}{x!}$
$w_{1}(\theta)=\log\theta$
$T_{1}(x)=x$
$c(\theta)=\theta$

Example 3: Normal with unknown mean and variance
$\mathcal{P}=\{ N(\mu,\sigma^{2}):\mu\in \mathbb{R},\sigma^{2}>0 \}$
$\theta=(\mu,\sigma^{2})$
$f(x;\mu,\sigma^{2})=\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)=\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{\mu^{2}}{2\sigma^{2}}\right)\exp\left( \frac{\mu x}{\sigma^{2}}-\frac{x^{2}}{2\sigma^{2}} \right)$
So we have $k=2$
$h(x)=1$
$w_{1}(\mu,\sigma^{2})=\frac{\mu}{\sigma^{2}}$
$w_{2}(\mu,\sigma^{2})=-\frac{1}{2\sigma^{2}}$
$T_{1}(x)=x$
$T_{2}(x)=x^{2}$
$c(\mu,\sigma^{2})=\frac{\mu^{2}}{2\sigma^{2}}+\frac{1}{2}\log(2\pi\sigma^{2})$

We can see that $f_{\theta}(x)\propto h(x)\exp\left( \sum_{i=1}^{k}T_{i}(x)w_{i}(\theta) \right)$ so we can always find $\exp(c(\theta))$ by the fact that $f_{\theta}(x)$ should integrate/sum to 1: $$1=\int_{\mathbb{R}}f_{\theta}(x)dx=e^{-c(\theta)}\int_{\mathbb{R}}h(x)e^{w^{T}(\theta)T(x)}dx\implies c(\theta)=\log\left[ \int_{\mathbb{R}}h(x)e^{w^{T}(\theta)T(x)}dx \right]$$
>Note that in exponential families the support never depends on parameter $\theta$, only on $x$. This can be seen by the fact that $h(x)$ may be 0 at some points. So for example, the distribution $U(0,\theta)$ can never be represented as an exponential family because the support depends on $\theta$.

**Proposition**: Let $X_{1},\dots,X_{n}$ be iid with common distribution/mass function in an exponential family. Then $(X_{1},\dots,X_{n})$ also belongs to an exponential family.
Proof: Let $g_{\theta}(x_{1},\dots,x_{n})$ be the joint density. Then we have $$g_{\theta}(x_{1},\dots,x_{n})=\prod_{j=1}^{n}f_{\theta}(x_{j})=\prod_{j=1}^{n}h(x_{j})\exp\left(w^{T}(\theta)T(x_{j})-c(\theta) \right)=\left( \prod_{j=1}^{n}h(x_{j}) \right)\exp\left( \sum_{i=1}^{n}w^{T}(\theta)T(x_{j})-nc(\theta) \right)$$
So is this an exponential family? Yes!
$h(x) = \prod_{j=1}^{n}h(x_{j})$
$w(\theta)=w(\theta)$
$T(x)=\sum_{i=1}^{n}T(x_{j})$
$c(\theta)=nc(\theta)$

### Natural Exponential Family and Natural Parameter Space
Fix $h:X\to[0,\infty)$ and $T:X\to \mathbb{R}^{k}$
Define $G(\eta)=\int_{X}h(x)e^{\eta^{T}T(x)}dx$ where $\eta\in \mathbb{R}^{k}$
So we want some density $$f_{\eta}(x)=\frac{h(x)\exp(\eta^{T}T(x))}{G(\eta)}=h(x)\exp(\eta^{T}T(x)-A(\eta))$$ where $A(\eta)=\log G(\eta)$.
Something of this form is a natural exponential family.

**Definition (Natural Parameter Space)**: The natural parameter space is defined as $\mathcal{H}=\{ \eta\in \mathbb{R}^{k}: 0<G(\eta)<\infty\}$.

**Definition**: $\mathcal{P}=\{ f_{\eta}: \eta\in \mathcal{H} \}$ is the exponential family generated by $h$ and $T$.

Example: Normal distribution (unknown $\mu$ and $\sigma^{2}$)
Recall from above that $f(x;\mu,\sigma^{2})=\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{\mu^{2}}{2\sigma^{2}}\right)\exp\left( \frac{\mu x}{\sigma^{2}}-\frac{x^{2}}{2\sigma^{2}} \right)$ with $h(x)=1,T_{1}(x)=x,T_{2}(x)=x^{2},w_{1}(\theta)=\frac{\mu}{\sigma^{2}},w_{2}(\theta)=-\frac{1}{2\sigma^{2}},c(\theta)=\frac{\mu^{2}}{2\sigma^{2}}+\frac{1}{2}\log(2\pi\sigma^{2})$
So now if we want to get this into natural form we take $\eta_{1}=\frac{\mu}{\sigma^{2}}$ and $\eta_{2}=-\frac{1}{2\sigma^{2}}$ and get $$
f_{\eta}(x)=\exp(\eta_{1}x+\eta_{2}x^{2}-A(\eta_{1},\eta_{2}))
$$
where $A(\eta_{1},\eta_{2})=\log \int_{\mathbb{R}}\exp(\eta_{1}x+\eta_{2}x^{2})dx$. Thus we have $\mathcal{H}=\mathbb{R}\times (-\infty,0)$ as the $\mathbb{R}$ represents $\eta_{1}$ and $(-\infty,0)$ for $\eta_{2}$.

**Theorem**:  Let $h,T$ generate a natural exponential family, then $\mathcal{H}\subseteq \mathbb{R}^{k}$ is convex and $A:\mathcal{H}\to \mathbb{R}$ is a convex function.
Proof: Fix $\eta_{0},\eta_{1}\in \mathcal{H}$ and some constant $\alpha\in(0,1)$. Intuition is that $\mathcal{H}$ is defined such that $G(\eta)$ is finite, so taking convex combination of finite should be finite.
Define $U(x)=\exp(\alpha \eta_{0}^{T}T(x))$ and $V(x)=\exp((1-\alpha)\eta_{1}^{T}T(x))$.
Then $G(\alpha \eta_{0}+(1-\alpha)\eta_{1})=\int_{\mathbb{R}^{p}}U(x)V(x)h(x)dx$
Now using Holder's inequality with $p=\frac{1}{\alpha},q=\frac{1}{1-\alpha}\implies \frac{1}{p}+\frac{1}{q}=1$ we have $$
G(\alpha \eta_{0}+(1-\alpha)\eta_{1})=\int_{\mathbb{R}^{p}}U(x)V(x)h(x)dx\leq\left( \int_{\mathbb{R}^{p}}U(x)^{1/\alpha}h(x)dx \right)^{\alpha}\left( \int_{\mathbb{R}^{p}}V(x)^{1/(1-\alpha)}h(x)dx \right)^{1-\alpha}
$$ Note in this equation that $U(x)^{1/\alpha}=G(\eta_{0})$ and $V(x)^{1/(1-\alpha)}=G(\eta_{1})$
Thus continuing the above quality we have $$
=G(\eta_{0})^{\alpha}G(\eta_{1})^{1-\alpha}<\infty
$$Since $\eta_{0},\eta_{1}\in \mathcal{H}\implies G(\eta_{0}),G(\eta_{1})<\infty$. Thus, $G(\alpha \eta_{0}+(1-\alpha)\eta_{1})<\infty\implies\alpha \eta_{0}+(1-\alpha)\eta_{1}\in \mathcal{H}$ proving $\mathcal{H}$ is convex.
Additionally, taking logarithms on both sides of $G(\alpha \eta_{0}+(1-\alpha)\eta_{1})\leq G(\eta_{0})^{\alpha}G(\eta_{1})^{1-\alpha}$ we get $$
A(\alpha \eta_{0}+(1-\alpha)\eta_{1})\leq\alpha A(\eta_{0})+(1-\alpha)A(\eta_{1})
$$which is the definition of convexity. Thus, $A$ is convex.

9/17
$f(X|\theta)$ is a member of exponential family if $$
f(X|\theta)=h(x)\exp\left( \sum_{i=1}^{k} w_{i}(\theta)T_{i}(x)-A(\theta) \right)
$$
The natural parameter family is $$
f(x|\eta)=h(x)\exp\left( \sum_{i=1}^{k}\eta_{i}T_{i}(x)-A(\eta)  \right)
$$
The natural parameter space is $$
\mathcal{H}=\left\{  \eta:\int h(x)\exp(<\eta,T(x)>)dx<\infty  \right\}
$$
We can write $W=\{ w(\theta):\theta\in\Theta \}$ all the $\theta$'s that you are addressing in your original parameterization. But, $\mathcal{H}$ is all allowable parameters. Thus, $W\subseteq \mathcal{H}$.

##### Curved Exponential Family
If $dim(W)<dim(\mathcal{H})$ then we call $W$ the curved exponential family.

Example 1
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\mu^{2})$ for $\mu\in \mathbb{R}\backslash\{ 0 \}$
Question: Is this a curved exponential family?
$f(x|\mu)=\left( \frac{1}{\sqrt{2\pi\mu^2}} \right)^{n} \exp\left(-\frac{\sum_{i=1}^{n}(x_{i}-\mu)^2}{2\sigma^2}\right)=\frac{1}{(2\pi)^{n/2}}\exp\left( -\frac{1}{2\mu^{2}}\sum_{i=1}^{n}x_{i}^{2}+\frac{1}{\mu}\sum_{i=1}^{n}x_{i}-\frac{n}{2}-n\log \mu \right)$
Yes this is a $k=2$ exponential family with $w_{1}(\mu)=-\frac{1}{2\mu^{2}}$, $w_{2}(\mu)=\frac{1}{\mu}$, $T_{1}(x)=\sum_{i=1}^{n}x_{i}^{2}$, $T_{2}(x)=\sum_{i=1}^{n}x_{i}$ and the remaining constant term is $A(\mu)$.
$w_{1},w_{2}$ and $T_{1},T_{2}$ are linearly independent.
$\mathcal{H}=\left\{  \eta: \int \frac{1}{(2\pi)^{n/2}}\exp\left( \eta_{1}\sum x_{i}^{2}+\eta_{2}\sum x_{i} \right)dx_{1}\dots dx_{n}<\infty  \right\}$
Notice $\mathcal{H}=(-\infty,0)\times \mathbb{R}$. As long as coefficient in front of quadratic sum is negative the second parameter (coefficient of linear term) doesn't matter.
$W=\left\{  \left( -\frac{1}{2\mu^{2}},\frac{1}{\mu} \right):\mu\in \mathbb{R}\backslash\{ 0 \}  \right\}=\left\{  \left( -\frac{y^{2}}{2}, y \right):y\in \mathbb{R}\backslash\{ 0 \}  \right\}\subset \mathcal{H}$. You can graph this and see that $W$ is just a sideways parabola while $\mathcal{H}$ is an entire half space $\{ x<0 \}$.
So yes $N(\mu,\mu^{2})$ is a curved exponential family.

Example 2
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\mu)$ with $\mu>0$
Question: is this a curved exponential family?
$f(x|\mu)=\exp\left( -\frac{1}{2\mu}\sum_{i=1}^{n}x_{i}^{2}+\sum_{i=1}^{n}x_{i}-\frac{n\mu}{2}- \frac{n}{2} \log 2\pi\mu \right)=\exp\left( \sum_{i=1}^{n}x_{i} \right)\exp\left( -\frac{1}{2\mu}\sum_{i=1}^{n}x_{i}^{2}-\frac{n}{2}(\mu+\log(2\pi \mu)) \right)$
Notice in this case we have $h(x)=\exp{(\sum_{i=1}^{n}x_{i}})$, $w_{1}(\mu)=-\frac{1}{2\mu}$, $T_{1}(x)=\sum_{i=1}^{n}x_{i}^{2}$ and $A(\mu)$ is extra term. Thus we have a $k=1$ exponential family, not $k=2$.
This gives us $\mathcal{H}=(-\infty,0)$ (since $\eta=-\frac{1}{2\mu}$ so if $\eta<0$ then the integral is finite) and $W=\left\{  -\frac{1}{2\mu}:\mu>0  \right\}=(-\infty,0)=\mathcal{H}$
So $N(\mu,\mu)$ is not curved!

##### Theorems/Properties for Natural Exponential Families
**Theorem**: Let $f(x|\eta)$ be the natural/canonical exponential family generated by $(T,h)$. Then $\mathcal{H}$ is a convex set and $A(\eta)$ is a convex function.
Proof: Let $\eta_{1},\eta_{2}\in \mathcal{H},\lambda\in(0,1)$. I need to show that $\lambda \eta_{1}+(1-\lambda)\eta_{2}\in \mathcal{H}$ and $A(\lambda \eta_{1}+(1-\lambda)\eta_{2})\leq\lambda A(\eta_{1})+(1-\lambda)A(\eta_{2})$
Define $u(x)=\exp(\lambda<\eta_{1},T(x)>)$ and $w(x)=\exp((1-\lambda)<\eta_{2},T(x)>)$
And let $\frac{1}{p}=\lambda, \frac{1}{q}=(1-\lambda)$. We are doing this so we can use Holder's inequality.
Notice $\int u(x)w(x)h(x)dx=\int h(x)\exp(<\lambda \eta_{1}+(1-\lambda)\eta_{2},T(x)>)dx$. So if we can show that this integral is finite then we have shown $\mathcal{H}$ is convex.
By Holder's inequality we have $$
\int u(x)w(x)h(x)dx\leq \left( \int u(x)^{p}h(x)dx \right)^{1/p}\left( \int w(x)^{q}h(x)dx \right)^{1/q}
$$
$$
=\left( \int \exp(\lambda<\eta_{1},T(x)>)^{1/\lambda}h(x)dx \right)^{\lambda}\left( \int \exp(<\eta_{2},T(x)>)h(x)dx \right)^{1-\lambda}
$$ (in second integral we just did the elimination of power of $1-\lambda$ and coefficient $1-\lambda$ as we could do for first integral). Note that both of these integrals are finite since $\eta_{1},\eta_{2}\in \mathcal{H}$, thus the product of these integrals raised to finite $\lambda,1-\lambda$ respectively is finite. Thus, $\lambda \eta_{1}+(1-\lambda)\eta_{2}\in \mathcal{H}$ so $\mathcal{H}$ is convex.

Notice that $A(\eta)=\log \int h(x)\exp(<\eta,T(x))>)dx$. Then by taking a log we also proved convexity of $A$. I.e. $A(\lambda \eta_{1}+(1-\lambda)\eta_{2})=\log\int u(x)w(x)h(x)dx\leq\lambda A(\eta_{1})+(1-\lambda)A(\eta_{2})$ (by taking log of above final term and bringing down exponents).

Now we will be investigating the derivatives of $A(\eta)$
**Theorem**: If the following hold
1. $f(x,\omega)$ integrable in $\omega$ for all $x$
2. $\frac{\partial}{\partial x}f(x,\omega)$ exists a.s. for all $\omega$
3. $\left| \frac{\partial}{\partial x}f(x,\omega)\right|\leq\theta(\omega),\int\theta(\omega)d\omega<\infty$
Then, $\frac{\partial}{\partial x}\int f(x,\omega)d\omega=\int \frac{\partial}{\partial x}f(x,\omega)d\omega$

**Lemma**:
Let $G(\eta)=\exp(A(\eta))=\int h(x)\exp(<\eta,T(x)>)dx$. The function $G(\eta)$ is infinitely differentiable at $\eta\in \mathcal{H^{o}}$ (interior of $\mathcal{H}$). Moreover, the differentiation can be passed inside the integral. $$
\frac{\partial^{k_{1}+\dots+k_{p}}}{\partial^{k_{1}} \eta_{1}\dots \partial^{k_{p}}\eta_{p}}G(\eta)=\int h(x)\frac{\partial^{k_{1}+\dots+k_{p}}}{\partial^{k_{1}} \eta_{1}\dots \partial^{k_{p}}\eta_{p}}\exp(<\eta,T(x)>)dx
$$
$$
=\int \prod_{i=1}^{p} (T_{i}(x))^{k_{i}}h(x)\exp(<\eta,T(x))dx
$$Here we are basically saying we can take the partial with respect to $\eta_{i}$ $k_{i}$ times and this passes inside the integral to get a nice looking product of the $T_{i}(x)$'s based on how many times the $i$th partial is taken.

Ideas for the proof:
Use the fact that
$$\frac{e^{\epsilon y-1}}{\epsilon}\geq y,\forall\epsilon>0,\forall y\in \mathbb{R}$$
Then we have $\left( \prod_{i=1}^{p}T_{i}^{k_{i}} \right)\exp(<\eta,T(x)>)\leq \exp(<\eta+k\epsilon,T(x)>)$ where $k=(k_{1},\dots,k_{p})$.
In principle since $\eta\in \mathcal{H}^{o}$ there is an open ball $B_{\delta}(\eta)\subset \mathcal{H}$, we can pick $\epsilon>0$ small enough such that $\eta+k\epsilon\in B_{\delta}(\eta)$.
Use this to build your $\theta(x)$ (to use previous theorem) to prove this Lemma.

**Theorem**: Let $\eta\in \mathcal{H^{o}}$ then $$\frac{\partial}{\partial \eta_{i}}A(\eta)=\mathbb{E}_{\eta}T_{i}(x)$$ and $$\frac{\partial^{2}}{\partial \eta_{i}\partial \eta_{k}}A(\eta)=\mathrm{Cov}_{\eta}(T_{i}(x),T_{j}(x))$$.

### Useful Facts from Homework 4
### Scaled Beta Integral
**Rule**: For $a,b>0$ and $L>0$,
$$
\int_{0}^{L} u^{a-1}(L-u)^{b-1}du = L^{a+b-1}B(a,b) = L^{a+b-1} \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}
$$
Proof: Substitute $u=Lt$ (the unique linear map sending $(0,L)\to(0,1)$), so $du=L\,dt$, $u^{a-1}=L^{a-1}t^{a-1}$, and $L-u=L(1-t)$. Then
$$
\int_{0}^{L}u^{a-1}(L-u)^{b-1}du = L^{a-1}L^{b-1}L\int_{0}^{1}t^{a-1}(1-t)^{b-1}dt = L^{a+b-1}B(a,b)
$$

>**When to reach for it**: any integral where a parameter appears *both* as the upper limit and inside the integrand in a way that scales with the variable of integration. The integrand $u^{a-1}(L-u)^{b-1}$ is homogeneous, so rescaling to the unit interval pulls all the $L$'s out front and leaves the standard Beta kernel. This is the same strategy as completing the square in the $N(0,1)$ MGF derivation (9/1): force the integral into a shape whose value is already known.

>**Typical use**: marginalizing a nuisance variable out of a joint order-statistic density. After a change of variables the surviving slice is often $(0,L)$ with $L$ a function of the variable you're keeping, and this rule collapses the integral in one step.


**1. Probability Integral Transform makes continuous order statistics distribution-free.** If $F$ is continuous, $F(X_{(r)})=U_{(r)}$, the $r$th order statistic of $n$ iid $U(0,1)$, since $F$ is nondecreasing and preserves order. Any quantity built only from $F(X_{(i)})$'s therefore does not depend on $F$. Key consequence (uniform spacings):
$$U_{(s)}-U_{(r)}\sim \text{Beta}(s-r,\ n-(s-r)+1)$$
which depends only on the gap $s-r$ and on $n$.

**2. Density of a function of dependent variables needs the joint.** Marginals never determine the distribution of $V-U$ (or $V/U$, etc.) without independence. Method: Jacobian to $(\text{nuisance},\ \text{target})$, then integrate out the nuisance. Write the new support $B=G(A)$ purely in the new coordinates (e.g. $v<1$ becomes $u+w<1$); the slice of $B$ at fixed target value gives the integration limits.

**3. See scaled beta integral above**

**4. Condition to buy independence (mixtures).** Indicators sharing a random quantity (e.g. a random interval) are NOT independent: $P(I_{j}=1,I_{l}=1)=\mathbb{E}[W^{2}]>(\mathbb{E}W)^{2}$, so they are positively correlated. Conditioning on the shared quantity freezes it, making them independent; then average back:
$$N\mid W\sim \text{Bin}(m,W),\ W\sim\text{Beta}(a,b)\implies P(N=k)=\binom{m}{k}\frac{B(k+a,\ m-k+b)}{B(a,b)}$$
(Beta-Binomial). Law of total variance shows the overdispersion: $\mathrm{Var}(N)=\mathbb{E}[mW(1-W)]+\mathrm{Var}(mW)$.

**5. Tower property mechanics.** Tower is about expectations, so convert first: $P(A\cap B)=\mathbb{E}[\mathbb{I}_{A}\mathbb{I}_{B}]$ (product of indicators = indicator of intersection). Freezing lemma: if $Y\perp Z$ then $\mathbb{E}[g(Y,Z)\mid Z=z]=\mathbb{E}[g(Y,z)]$. 

**6. Jensen on a restricted domain.** Convexity only needs to hold where the RV lives: $g(w)=w^{m}$ is strictly convex on $(0,1)$ for all $m\geq2$ (parity irrelevant). With strict convexity and a non-degenerate RV (e.g. has a density), $\mathbb{E}[W^{m}]>(\mathbb{E}W)^{m}$ strictly.

**7. Discrete order statistics / ties: count with the original $X_{i}$.** Don't condition on order statistics; describe the event directly. $\{M=x,K=k\}=\{$exactly $k$ equal $x$, other $n-k$ exceed $x\}$, a trinomial with the "below $x$" count forced to $0$:
$$P(M=x,K=k)=\binom{n}{k}P(X=x)^{k}P(X>x)^{n-k}$$
Fixed-$x$ slices sum to $P(M=x)$, not $1$. Geometric: $P(X>x)=(1-p)^{x}$, $M\sim\text{Geom}(1-(1-p)^{n})$, $K\sim\text{Bin}(n,p)$ conditioned on $K\geq1$, and $M\perp K$.

**8. Independence via factorization.** Joint $=g(x)h(k)$ implies independence only if the support is a product set. The factors are the marginals only up to constants; true marginals are $g(x)\sum_{k}h(k)$ and $h(k)\sum_{x}g(x)$.

**9. Exponential order statistics.** Min of $n$ iid $\text{Exp}(\lambda)$ is $\text{Exp}(n\lambda)$ (rate adds). Joint of the first $r$ of $n$ (integrate out the top $n-r$):
$$f(t_{1},\dots,t_{r})=\frac{n!}{(n-r)!}\prod_{i=1}^{r}f(t_{i})\,(1-F(t_{r}))^{n-r}\,\mathbb{I}\{t_{1}<\dots<t_{r}\}$$
Normalized spacings $D_{j}=(n-j+1)(T_{j}-T_{j-1})$ are iid $\text{Exp}(\lambda)$, and total time on test $S=\sum_{j}T_{j}+(n-r)T_{r}=\sum_{j}D_{j}\sim\text{Gamma}(r,\lambda)$. Memorylessness says the *spacing* $X_{(2)}-X_{(1)}$ is independent of $X_{(1)}$, NOT that $X_{(2)}$ is.

**10. Natural parameter space done correctly.** $\mathcal{H}=\{\eta:0<G(\eta)<\infty\}$, a condition on $G$, not $A$ ($A=\log G$ can be negative). A closed form for $G$ is only valid where the integral converges, so never solve inequalities on the formula over all $\mathbb{R}$. Procedure: evaluate the integral, recording where each step is valid; for the divergent side use a bound (e.g. $e^{\eta Q}\geq1$ gives $G\geq\int h=\infty$). $h$ carries the support indicator; $A$ must be written in $\eta$.

>**Bonus (Gamma-Beta)**: $U\sim\text{Gamma}(a,\lambda)\perp D\sim\text{Gamma}(b,\lambda)\implies \frac{D}{U+D}\sim\text{Beta}(b,a)$, independent of $U+D\sim\text{Gamma}(a+b,\lambda)$. Scale-invariant statistics (ratios) have distributions free of the scale parameter; preview of Basu's theorem.

9/22
Recall that if we have an exponential family in the form $f(x|\eta)=h(x)\exp(<\eta,T(x)>-A(\eta))$ which is the density with respect to some measure $\mu$.
We often call $T(x)$ the natural sufficient statistic and will see why soon.
It is clear that $h(x),T(x)$ determines the distribution
Surprisingly though, $A(\eta)$ also determines the distribution of $T(x)$.

**Theorem**:
Let $\eta\in \mathcal{H}^{o}$, then
1. $\nabla A(\eta)=\mathbb{E}_{\eta}T(x)^{T}$
2. $\frac{\partial^{2}}{\partial \eta_{i}\partial \eta_{j}}A(\eta)=\mathrm{Cov}(T_{i}(x),T_{j}(x))$ for $1\leq i,j\leq k$ (Hessian of $A(\eta)$)
3. $M_{T(x)}(s)=\mathbb{E}_{\eta}\exp(<s,T(x)>)=\exp(A(\eta+s)-A(\eta))$ with $s\in \mathbb{R}^{k}$

>Note: Moment generating function for $(T_{1},\dots,T_{k})$ is $M_{T}(s_{1},\dots,s_{k})=\mathbb{E}_{\theta}e^{\sum_{i=1}^{k}s_{i}T_{i}}$. The MGF exists if it is finite on some neighborhood of 0 (this is why we need $\eta$ in the interior of $\mathcal{H}$ above since we know a neighborhood exists that lies within $\mathcal{H}$ as an interior point).

Proof of (3) in Theorem:
$M_{T(x)}(s)=\int \exp(<s,T(x)>)h(x)\exp(<\eta,T(x)>-A(\eta))dx$ (expected value expanded to value * density) $=\exp(-A(\eta))\int \exp(<s+\eta,T(x)>)h(x)dx$. As long as $s+\eta\in \mathcal{H}$ (in natural parameter space) then the integral above is finite and equal to $\exp(A(s+\eta))$ (which can be seen by $\pm A(\eta+s)$ in the exponential making the integral evaluate to 1 by taking out the $\exp(A(\eta+s))$).

Proof of (1) and (2) in Theorem:
Recall cumulant generating function of $T(x)$ is $K_{T(x)}(s)=\log M_{T(x)}(s)=A(s+\eta)-A(\eta)$. And we already showed that $\nabla K$ is the mean of the RV and $\nabla^{2}K$ is the covariance matrix (remember taking with respect to $s$ so the $A(\eta)$ term drops). Lastly combined with calculus fact that $\nabla_{s}(A(\eta+s)-A(\eta))|_{s=0}=\nabla_{\eta}A(\eta)$.

#### Location & Scale Families
We say that $\{ f(x|\theta) \}$ is a
1. Location family if $f(x|\theta)=f(x-\theta)$ for some $f$ and $\theta\in \mathbb{R}^{n}$. I.e. we are just shifting our distribution in some direction
2. Scale family if $f(x|\sigma)=\frac{1}{\sigma}f\left( \frac{x}{\sigma} \right)$ for $\sigma>0$.
3. Location-Scale family if $f(x|\theta)=\frac{1}{\sigma}f\left( \frac{x-\theta}{\sigma} \right)$



Examples:
$X\sim U(\theta,\theta+1)$ is location family because $f(x|\theta)=\mathbb{I}_{(\theta,\theta+1)}(x)=\mathbb{I}_{(0,1)}(x-\theta)$ (location of $U(0,1)$)
$X\sim Exp(\lambda)$ is scale family because $f(x|\theta)=\lambda e^{-\lambda x}\mathbb{I}_{(0,\infty)}(x)$ for $\lambda>0$ and we choose $\sigma=\frac{1}{\lambda}$ (scale of $Exp(1)$)
$X\sim N(\mu,\sigma^{2})$ is location-scale family

>Notice that if $X\sim f(x)$ then $X+\theta$ is location family and $\sigma X$ is scale family and $\sigma X+\theta$ is location-scale.

### Sufficiency
#### Sufficient Statistics
We have our random vector data $X=(X_{1},\dots,X_{n})$ with some sort of model $\{ f(x|\theta) \}$.
$T(x)$: a function of our data is called a statistic
Main question: When does $T(x)$ carry the the same information about $\eta$ as $X$? Think that if $T(x)$ is much smaller dimension than $X$ (like mean/sum of $X_{i}$'s) we cannot recreate $X$ from our sum, but it is possible that the information about our parameter $\eta$ has been preserved.

**Definition**: $T(X)$ is a sufficient statistic (for $\{ f(x|\theta) \}$) if $X|T(X)=t$ does not depend on $\theta$ for all $t$. (i.e. the distribution of $X$ given the sufficient statistic does not depend on the parameter; aka all the information about the parameter is carried within $T(X)$)

Example: Take $X_{1},\dots,X_{n}$ iid $f(x|\theta)$ with respect to Lebesgue measure $\lambda$. Let $T(x)=(X_{(1)},\dots,X_{(n)})$ (the order statistic). Claim: $T(x)$ is sufficient.
$X|T(X)=t$ is a random permutation of $X$ each equally likely since $X$ iid. Not depend on $\theta$ since it doesn't even depend on $f(x|\theta)$.

**Theorem (Factorization Theorem)**:
Let $X\sim f(x|\theta),\theta\in\Theta$ with respect to measure $\mu$.
Then $T(X)$ is sufficient iff $$
f(x|\theta)=g(T(x),\theta)h(x)
$$

>Note: since exponential families follows $f(x|\theta)h(x)\exp(<\alpha(\theta),T(x)>-A(\theta))$, $T(x)$ is sufficient. Hence why we called it the natural sufficient statistic at beginning of lecture.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p)$ then $f(x|p)=\prod_{i=1}^{n}p^{x_{i}}(1-p)^{1-x_{i}}\mathbb{I}_{\{ 0,1 \}}(x_{i})=p^{\sum x_{i}}(1-p)^{n-\sum x_{i}}\prod_{i=1}^{n}\mathbb{I}_{\{ 0,1 \}}(x_{i})$
Thus, $T(x)=\sum x_{i}$ is sufficient.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$
$f(x|\mu,\sigma^{2})=\prod_{i=1}^{n}\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)=\frac{1}{(2\pi\sigma^{2})^{n/2}}\exp\left( -\frac{1}{2\sigma^{2}}\sum x_{i}^{2}+\frac{\mu}{\sigma^{2}}\sum x_{i}-\frac{n}{2} \frac{\mu^{2}}{\sigma^{2}} \right)$
Thus $T(x)=\left( \sum x_{i},\sum x_{i}^{2} \right)$ is sufficient.

9/24
Hardest proof of class today

### Sufficient Statistic
$X=(X_{1},\dots,X_{n})$ follows $f(X|\theta)$ where $\theta\in\Theta$ with respect to measure $\mu$ (sigma finite)

**Definition**: $T(X)$ is sufficient if the distribution of $X|T(X)=t$ does not depend on $\theta$

**Theorem**: $T(X)$ is sufficient iff $f(X|\theta)=g(T(X),\theta)h(X)$
Proof: $\mu$ is $\sigma$-finite and $X\in \mathcal{X}$ Polish space
	
Primitives for proof:
Regular conditional probability can sometimes be called a Markov Kernel: $Q(A,x)=Q(A,\cdot)$ is a measurable function for all $A\in \mathcal{B}$ and $Q(\cdot,x)$ is a probability measure
Markov Kernel $Q(A,x)$ is the $Y|X=x$ if $\mathbb{P}(Y\in A,X\in B)=\int_{B}Q(A,x)dP_{X}(x)$
Usually if you are on a Polish space you are just proving that this conditional probability exists.
Read more in section 6.2 if want to understand better or wait until STOR 634.
If I have two measures $\mu,\nu$ then $\mu\ll \nu$ (absolutely continuous with respect to $\nu$) if $\nu(A)=0\implies \mu(A)=0$. This is useful for Radon-Nikodym Derivative: if $\mu\ll \nu$ there exists $\frac{d\mu}{d\nu}=f$ so that $\int_{A}d\mu=\int_{A}fd\nu$.
Lastly, $\mu \sim \nu$ (are equivalent) if $\mu\ll \nu$ and $\nu\ll \mu$.

Let $P_{\theta}:=f(X|\theta)d\mu$. WLOG assume that $\mu \sim \{ P_{\theta} \}$ which means that $\mu(A)=0\iff P_{\theta}(A)=0\;\forall\theta$
	Consider $P_{\theta}\sim Exp(\theta)$ then $f(X|\theta)=\theta e^{-\theta x}\mathbb{I}_{(0,\infty)}$ with respect to $\lambda$ (Lebesgue measure). You can absorb the indicator into the measure to make a measure $\mu \sim \{ P_{\theta} \}$.
WLOG assume that $\mu$ is a probability measure.
Lastly notations:
$\mathbb{E}_{\theta},\mathbb{P}_{\theta}$ come from $f(x|\theta)d\mu$. For example, $\mathbb{E}_{\theta}g(X)=\int g(x)f(x|\theta)d\mu(x)$.
$\mathbb{E}^{*},\mathbb{P}^{*}$ come from $d\mu$. For example, $\mathbb{E}^{*}g(X)=\int g(x)d\mu(x)$.
$G_{\theta}(t),G^{*}(t)$ are on the distribution $T(X)$ (on range of $T(X)$).

Proof (<= direction):
$\mathbb{E}_{\theta}l(T(X))=\int l(T(x))g(T(x),\theta)h(x)dP^{*}(x)=\mathbb{E}^{*}l(T(X))g(T(X),\theta)h(X)$
$Q^{*}(A,t)\sim X|T=t$ under $X\sim P^{*}$
Which means we can rewrite the above expectation as $\mathbb{E}^{*}l(T(X))g(T(X),\theta)h(X)=\mathbb{E}^{*}[\mathbb{E}^{*}[\dots, \dots|T]]$
$=\int\int l(t)g(t,\theta)h(x)Q^{*}(dx,t)G^{*}(dt)$ where $\int l(t)g(t,\theta)h(x)Q(dx,t)$ is the expectation of $X|T=t$.
Now pull out the functions not dependent on x: $=\int l(t)g(t,\theta)\int h(x)Q^{*}(dx,t)G^{*}(dt)$ and we define $\int h(x)Q^{*}(dx,t)=:w(t)$.
So $=\int l(t)g(t,\theta)w(t)G^{*}(dt)=\mathbb{E}_{\theta}l(T)$ (from beginning), thus $g(t,\theta)w(t)$ is $\frac{dG_{\theta}}{dG^{*}}$ (the density?)
I am going to define $Q(A,t)=\int_{A} \frac{h(x)}{w(t)}Q^{*}(dx,t)$. We will show that $Q$ is $X|T=t$ under $P_{\theta}$ for all $\theta$.
$\mathbb{E}_{\theta}l(X,T(X))=\mathbb{E}^{*}l(X,T)g(T,\theta)h(X)=\int \int l(x,t)g(t,\theta)h(x)Q^{*}(dx,t)G^{*}(dt)$
$=\int \int l(x,t) \frac{h(x)}{w(t)} Q^{*}(dx,t) g(t,\theta)w(t)G^{*}(dt)=\int l(x,t)Q(dx,t)G_{\theta}(dt)$ because $g(t,\theta)w(t)G^{*}(dt)$ is density with respect to $G^{*}$ and we defined $Q(A,t)$ above so that it can replace $\frac{h(x)}{w(t)} Q^{*}(dx,t)$. This means that $Q$ is $X|T=t$.
$Q(dx,t)$ behaves as for every fixed $t$, it is a measure $dx$.

Proof ($\implies$ direction):
There exists $Q(A,t)\sim X|T(x)=t$ under $P_{\theta}$ for all $\theta$.
Let $N$ be so that $G^{*}(N)=0\iff P^{*}(T^{-1}(N))=P^{*}(T\in N)=0$. So $G_{\theta}(N)=P_{\theta}(T\in N)=\int_{T^{-1}(N)}f(x|\theta)P^{*}(dx)=0$
So we know that $G_{\theta}\ll G^{*}$ and $g(t,\theta)=\frac{dG_{\theta}}{dG^{*}}$.
$\mathbb{P}_{\theta}(X\in B)=\mathbb{E}_{\theta}\mathbb{P}_{\theta}[X\in B|T]=\mathbb{E}_{\theta}Q(B,T)=\int Q(B,t)g(t,\theta)G^{*}(dt)=\int \int \mathbb{I}_{B}(x)Q(dx,t)g(t,\theta)G^{*}(dt)$
$=\int \int \mathbb{I}_{B}(x)g(T(x),\theta)Q(dx,t)G^{*}(dt)=\int \mathbb{I}_{B}(x)g(T(x),\theta)\hat{P}(dx)$ where $\hat{P}(A)$ is the mixture measure $\hat{P}(A)=\int Q(A,t)G^{*}(dt)$. So this yields $=\int_{B}g(T(x),\theta)\hat{P}(dx)$.
Last step we will show $\hat{P}\ll P^{*}=\mu$. Which will let us show that $h(x)= \frac{d\hat{P}}{dP^{*}}$.
Thus, $P_{\theta}(X\in B)=\int_{B}g(T(x),\theta)h(x)\mu(dx)$ and thus we have $f(x|\theta)=g(T(x),\theta)h(x)$.
Take $N$ so that $\mu(N)=P^{*}(n)=0$. Thus, $P_{\theta}(N)=0$ for all $\theta$.
$P_{\theta}(N)=\int Q(N,t)G_{\theta}(dt)$. Thus $\tilde{N}=\{ t:Q(N,t)>0 \}$ has measure zero i.e. $G_{\theta}(\tilde{N})=0$ which is true for all $\theta$.
This implies that $G^{*}(\tilde{N})=0$.
Since $P^{*}(N)=0$ we know that $0=\hat{P}(N)=\int Q(N,t)G^{*}(dt)$. Thus, $\hat{P}<\mu$.
$(2-c)\theta=(c-4)\theta^{2}\implies2-c=c\theta-4\theta\implies \frac{2+4\theta}{\theta+1}$

9/29
### Sufficient Statistics
Recall that if $X\sim \{ f(x|\theta) \}_{\theta\in\Theta}$ then $T(X)$ is sufficient if $X|T(X)=t$ does not depend on $\theta$.
**Theorem**: $T(X)$ is sufficient iff $f(x|\theta)=g(T(X),\theta)h(X)$

### Minimal Sufficiency
Example: $X_{1},\dots,X_{n}$ iid $N(10, \sigma^{2})$. We know that $(X_{(1)},\dots,X_{(n)})$ are sufficient (order statistics)
Note that $T(X)=\left( \sum x_{i},\sum x_{i}^{2} \right)$ is also sufficient (but not minimal). So the natural question is, is this the best we can do or can we reduce it further?

**Definition (Minimal Sufficient)**: Assume $X\sim \{ f(x|\theta) \}_{\theta\in\Theta}$. We say that $T(X)$ is a minimal sufficient statistic if
1. $T(X)$ is sufficient
2. Given any other sufficient statistic $\tilde{T}(X)$, there exists a function $g$ such that $T(X)=g(\tilde{T}(X))$.

>Note: The minimal sufficient statistic is not necessarily unique. Consider when $g(\cdot)$ is invertible.

**Theorem (Likelihood Ratio Test)**: Let $X\sim \{ f(x|\theta) \}_{\theta\in\Theta}$ and if $T(X)$ is a statistic that satisfies $$
f(x|\theta)=h(x,y)f(y|\theta)\iff T(X)=T(Y)
$$Then, $T(X)$ is minimal sufficient.

>Think about factorization theorem as primary one for proving sufficiency and this one as primary for proving minimality.

Can have cheat sheet for midterm along with extra printed sheet of distributional facts/distributions.

Proof: Drawing where we have map from $X$ to $T(X)$ and denote $A_{t}$ as the set of $X$ that produce $T(X)=t$. Thus, if $x,y\in A_{t}\implies T(x)=T(y)=t$. We choose $x_t\in A_{t}$ as a representative. Also WLOG assume that $f(x|\theta)>0$ for all $x\in \mathcal{X},\theta\in\Theta$ (not necessary, just simplifies things).
Notice that $T(x)=T(x_{T(x)})$ that is to say that if we choose a representative $x_{T(x)}$ then take $T(\cdot)$ again we end up back at $T(x)$.
Next we will show the reverse direction in iff statement above implies sufficiency.
So, $T(x)=T(x_{T(x)})\implies f(x|\theta)=h(x,x_{T(x)})f(x_{T(x)}|\theta)$. now notice that $h(x,x_{T(x)})=\tilde{h}(x)$ (is just a function of $x$) and $f(x_{T(x)}|\theta)=g(T(x),\theta)$ (function of $T(x)$). Thus, $T(x)$ is sufficient.
Finally, we will show the forward direction in iff statement above implies minimality.
We know that $T$ is sufficient. Let $S$ be another sufficient statistic.
Then $f(x|\theta)=\tilde{g}(S(x),\theta)\tilde{h}(x)$. Consider $x,y$ so that $S(x)=S(y)$.
$\frac{f(x|\theta)}{f(y|\theta)}=\frac{\tilde{g}(S(x),\theta)}{\tilde{g}(S(y),\theta)} \frac{h(x)}{h(y)}=\frac{h(x)}{h(y)}=h(x,y)$. This implies that $T(X)=T(Y)$ by forward direction hypothesis.
Thus, whenever $S(x)=S(y)\implies T(x)=T(y)$. This implies that $T(x)=g(S(x))$.

Examples:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$
We know that $$\frac{f(x|\mu,\sigma^{2})}{f(y|\mu,\sigma^{2})}= \frac{\exp\left( -\frac{1}{2\sigma}\sum x_{i}^{2}+\frac{\mu}{\sigma}\sum x_{i}- \frac{n\mu^{2}}{2\sigma^{2}} \right)}{\exp\left( -\frac{1}{2\sigma}\sum y_{i}^{2}+\frac{\mu}{\sigma}\sum y_{i}- \frac{n\mu^{2}}{2\sigma^{2}} \right)}=\exp\left( -\frac{1}{2\sigma^{2}}\sum (x_{i}^{2}-y_{i}^{2})+\frac{\mu}{\sigma^{2}}\sum (x_{i}-y_{i}) \right)$$
Call this (i)
So consider $T=\left( \sum x_{i},\sum x_{i}^{2} \right)$. 
If $T(x)=T(y)\implies$ (i) = 1.
If $T(x)\neq T(y)\implies$ (i) is a nontrivial (nonconstant) function of $(\mu,\sigma^{2})$.
This proves that $T(x)$ is minimal sufficient.

$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(10,\sigma^{2})$ (known mean)
We now have that $\frac{f(x|\sigma^{2})}{f(y|\sigma^{2})}=\exp\left( -\frac{1}{2\sigma^{2}}\sum (x_{i}^{2}-y_{i}^{2})+\frac{10}{\sigma^{2}}\sum (x_{i}-y_{i}) \right)$
Now if $\sum(x_{i}^{2}-y_{i}^{2})=20$ and $\sum(x_{i}-y_{i})=1$ then it does not depend on $\sigma$, but $T(x)\neq T(y)$. In fact, $\sum(x_{i}-10)^{2}$ is minimal sufficient.
Constants above are definitely wrong, but hopefully get the idea. Have AI clean it up.

>Comment: If $T(x)$ is minimal sufficient and $S(x)$ is so that $T(x)=g(S(x))$ and $S(x)=\tilde{g}(T(x))$ then $S(x)$ is also minimal sufficient.

### Ancillary Statistic
We have model $X\sim \{ f(x|\theta) \}_{\theta\in\Theta}$
**Definition**: A statistic $A(X)$ is ancillary if the distribution of $A(X)$ does not depend on parameters $\theta$

Example: $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,1)$
We know that $\bar{X}_{n}\sim N\left( \mu, \frac{1}{n} \right)$. We can show that $R=(X_{1}-\bar{X}_{n},\dots,X_{n}-\bar{X}_{n})\sim N_{n}\left( 0,I_{n}-\frac{1}{n}1_{n}1^{T}_{n} \right)$ which does not depend on the parameters. Thus, $R$ are ancillary.
This comes from the fact that $\bar{X}_{n}=1_{n}\left( \frac{1}{n}1^{T}_{n}X \right)\implies(X-1_{n}\bar{X}_{n})=\left( I-\frac{1}{n}1_{n}1_{n}^{T} \right)X$.
Note that the studentized residuals are also ancillary: $(\frac{X_{i}-\bar{X}}{S_{n}})_{i=1,\dots,n}$ 

Ancillary statistics are useful for checking the quality of the model. You can see how the model behaves without any effect from the parameter.

Sometimes if $T$ is sufficient and $A$ ancillary we have $T\perp\!\!\!\perp A$. If this is the case then $A$ is only needed for model checking, but if $T\not\perp\!\!\!\perp A$ it is often useful to base inference on $T|A$ because it lowers the variance of your estimator.

10/1
Example
suppose $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(\theta,\theta+1)$ for $\theta\in \mathbb{R}$
What's the sufficient statistic?
$f(x|\theta)=\prod_{i=1}^{n}\mathbb{I}_{(\theta,\theta+1)}(X_{i})=\mathbb{I}_{(\theta,\infty)}(X_{(1)})\mathbb{I}_{(-\infty,\theta+1)}(X_{(n)})=g(X_{(1)},X_{(n)},\theta)$
So $(X_{(1)},X_{(n)})$ is sufficient
Is it minimal sufficient?
Is $f(x|\theta)=h(x,y)f(y|\theta)\iff X_{(1)}=Y_{(1)}$ and $X_{(n)}=Y_{(n)}$?
$f(x|\theta)=\mathbb{I}\{ \theta<X_{(1)}<X_{(n)}<\theta+1 \}=\mathbb{I}\{ X_{(n)}-1<\theta <X_{(1)}\}$
This proves the forward direction. If either $X_{(1)}\neq Y_{(1)}$ or $X_{(n)}\neq Y_{(n)}$ there will be an interval in which one function is 1 and the other is 0. Thus they cannot be fixed by a constant, $h(x,y)$. So we've proved the forward direction by contrapositive. **To be honest I don't get it. Ask AI.** There is picture on phone that may help. I believe it is that there is an interval between $X_{(1)}$ and $Y_{(1)}$ (if $X_{(1)}\neq Y_{(1)}$) and in this interval our $f(x|\theta)$ takes on a different value that depends on $\theta$ so we cannot have a function $h(x,y)$ constant fix it.

Thus, we have shown $(X_{(1)},X_{(n)})$ is minimal sufficient. (Since we already know it is sufficient, we just had to prove forward direction for minimality).

Next calculate $M=\frac{X_{(1)}+X_{(n)}}{2}$ and $R=X_{(n)}-X_{(1)}$ as midrange and range. Since this is 1-1, $(M,R)$ is also minimal sufficient.

Recall that $R\sim Beta(n-1,2)$ and $M|R=r \sim U\left( \theta+\frac{r}{2},\theta+1-\frac{r}{2} \right)$ (calculated before with Jacobian method). 
Note that $M$ by itself is not sufficient, but $R$ is ancillary (and also not sufficient). 
That is to say that together they are minimal sufficient, but one of the variables ($R$) contains no information about $\theta$, yet we can't drop it.

### Complete Statistic
$X\sim \{ f(x|\theta) \}_{\theta\in\Theta}$, we say that $T(X)$ is complete if $\mathbb{E}_{\theta}g(T(x))=0$ for all $\theta\in\Theta$ then $\mathbb{P}_{\theta}(g(T(x))=0)=1$ for all $\theta\in\Theta$ where $g(\cdot)$ is any function.

Example
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p)$ for $0<p<1$.
We will prove that $T(X)=\sum_{i=1}^{n}X_{i}$ is complete.
Consider $g$ so that $\mathbb{E}_{p}[g(T)]=0$ for all $p$. That is $0=\sum_{t=0}^{n}g(t)p^{t}(1-p)^{n-t} \binom{n}{t}=(1-p)^{n}\sum_{t=0}^{n}g(t)\binom{n}{t} (\frac{p}{1-p})^{t}$ which is a polynomial of degree $n$ in $\theta=\frac{p}{1-p}$ and the polynomial $=0$ for all $\theta>0$ (what we assume to prove probability). Thus $g(0)=g(1)=\dots=g(n)=0$ because $\theta^{t}>0,(1-p)^{n}>0,\binom{n}{t}>0$. Thus, $\mathbb{P}_{p}(g(T)=0)=1$. Thus, $T$ is complete. Note $T$ is also sufficient.

Example
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(0,\theta)$ for $\theta>0$
Will show that $X_{(n)}$ (maximum) is complete sufficient.
$f(x|\theta)=\prod_{i=1}^{n} \frac{1}{\theta}\mathbb{I}_{(0,\theta)}(x_{i})=\mathbb{I}_{(0,\infty)}(x_{(1)}) \frac{1}{\theta^{n}} \mathbb{I}_{(0,\theta)}(x_{(n)})$ thus $X_{(n)}$ is sufficient.
We need to investigate the expected value of $g(X_{(n)})$ i.e. see when $\mathbb{E}_{\theta}g(X_{(n)})=0$ for $\theta>0$.
$$
\mathbb{P}_{\theta}(X_{(n)}\leq s)=
\begin{cases}
0 & s\leq0 \\
1 & s\geq\theta \\
\prod_{i=1}^{n} \mathbb{P}(X_{i}\leq s)=\left( \frac{s}{\theta} \right)^{n} & 0<s<\theta
\end{cases}
$$
So $f_{X_{(n)}}(s)=\frac{\partial}{\partial s}F_{\theta}(s)= \frac{ns^{n-1}}{\theta^{n}}\mathbb{I}_{(0,\theta)}(s)$
Thus, $0=\mathbb{E}_{\theta}g(T)=\frac{n}{\theta^{n}}\int_{0}^{\theta}g(s)s^{n-1}ds$ for all $\theta>0$. If this is true then we know that $\frac{d}{d\theta}\mathbb{E}_{\theta}g(T)=0$.
Thus, $-\frac{n^{2}}{\theta^{n+1}}\int_{0}^{\theta}g(s)s^{n-1}ds+\frac{n}{\theta^{n}}g(\theta)\theta^{n-1}=0$ and we know that the integral is equal to zero from the expectation fact before taking derivative. Thus, $\frac{n}{\theta^{n}}g(\theta)\theta^{n-1}=0\implies g(\theta)=0$ for all $\theta>0$ (since $\frac{n}{\theta^{n}}>0,\theta^{n-1}>0$). So $\mathbb{P}_{\theta}(g(T)=0)=1$.

**Theorem (Bahadur)**: Any statistic that is sufficient and complete is minimal sufficient.
>Note: Minimal sufficient is weaker than sufficient and complete
>This is useful when $T$ sufficient then $T\text{ not minimal}\implies T\text{ not complete}$ by contrapositive.

Proof: Take $S$ sufficient complete and $M$ some other minimal sufficient.
$\mathbb{E}_{\theta}[S-\mathbb{E}_{\theta}[S|M]]=\mathbb{E}_{\theta}S-\mathbb{E}_{\theta}S=0$ (by tower property).
Additionally, $\mathbb{E}_{\theta}[S|M]$ does not depend on the parameter because $M$ is minimal sufficient. So denote $\mathbb{E}_{\theta}[S|M]=\psi(M)=\psi(\phi(S))$. But since $S$ is complete we know that $\mathbb{P}_{\theta}(S-\mathbb{E}_{\theta}[S|M]=0)=\mathbb{P}_{\theta}(S=\mathbb{E}_{\theta}[S|M])=1\implies S=\psi(M)\implies S$ minimal sufficient.

**Theorem (Basu)**: If $T(X)$ is sufficient complete and $A(X)$ is ancillary then $T(X)\perp\!\!\!\perp A(X)$.
Proof: $\mathbb{E}_{\theta}[\mathbb{E}(g(A)|T)]=\mathbb{E}_{\theta}g(A)=\mathbb{E}g(A)$. So call $\psi(T)=\mathbb{E}(g(A)|T)$ then $\mathbb{E}_{\theta}[\psi(T)-\mathbb{E}g(A)]=0$ because $T$ is complete and $\mathbb{E}g(A)$ is just a constant we know that $\psi(T)-\mathbb{E}g(A)$ is some function of $T$ so the expectation is 0. Thus, $\psi(T)=\mathbb{E}(g(A)|T)=\mathbb{E}g(A)\implies A\perp\!\!\!\perp T$.

## Homework 6 Notes
- Discrete Transformations have no Jacobian. Substitute directly e.g. $\mathbb{P}(X=x,T=t)=\mathbb{P}(X=x,Y=t-x)$
- Given $X\perp\!\!\!\perp Y$, $f_{X},f_{Y}$ try to identify the distribution of $X$ and $Y$ then use their MGFs for finding distributions of sufficient statistics (when sum).
- Suppose $T$ is minimal sufficient. If $S=g(T)$ where $g$ is some function, then $S$ satisfies condition 2 of minimal sufficiency. Thus, we just need to prove that $S$ is sufficient to prove $S$ is minimal sufficient.
- $T$ sufficient and $T=g(S)\implies S$ sufficient.
- The above two bullets together imply a $1-1$ **function of a minimal statistic is a minimal statistic.**
- To prove $W$ not sufficient (given a minimal $T$), suppose $W$ is sufficient for contradiction, then find two points $x,x'$ such that $W(x)=W(x')$ but $T(x)\neq T(x')$. (because then there does not exist a function $g$ such that $T=g(W)$ which contradicts $T$'s minimality)
- For exponential families (assuming minimal representation i.e. group all terms maximally):
	- $T(x)$ is always sufficient by definition
	- $T(x)$ is minimal sufficient if $w_{i}(\eta)$'s cannot be linearly combined (there does not exist  some $c\in \mathbb{R}^{k},d\in \mathbb{R}$ such that $c^{T}w(\eta)= d$)
- **Marginalizing a pmf.** Sum the joint over the other variables, respecting the support. For a vector statistic $A=(A_{1},\dots,A_{n})$, marginalize one pair ($\mathbb{P}(A_{i}=a_{i})=\sum_{b} \mathbb{P}(A_{i}=a_{i},B_{i}=b)$), then multiply across $i$ by independence. In a two-way table, a margin is ancillary iff its sums are free of $\theta$.
- An open natural parameter set for an exponential family means that $T$ is complete.
- A function of an ancillary statistic is ancillary. Thus, if we know $T=g(A,B)$ and $T$ depends on $\theta$ e.g. $T\sim Bin(n,\theta)$ then $(A,B)$ is not ancillary.
- $A$ and $B$ each ancillary does not make $(A,B)$ ancillary: $\theta$ lives in their dependence
- $T\perp\!\!\!\perp A$ and $T\perp\!\!\!\perp B$ does not imply $T\perp\!\!\!\perp(A,B)$ (pairwise $\neq$ joint independence).
- Ancillaries are not closed under combining; Basu applies to each ancillary separately.

10/8
Recall Bahadur that a statistic $T(X)$ is complete if $\mathbb{E}_{\theta}g(T(X))=0\;\forall\theta\implies \mathbb{P}_{\theta}(g(T(X))=0)=1\;\forall\theta$.
Any recall theorem that Any statistic that is sufficient and complete is also minimal sufficient.

Example
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(\theta,\theta+1)$. Recall $(X_{(1)},X_{(n)})$ is minimal sufficient. Is it complete?
Recall we showed $X_{(n)}-X_{(1)}\sim Beta(n-1,2)\implies \mathbb{E}_{\theta}(X_{(n)}-X_{(1)})=\frac{n-1}{n+1}$.
So take $g(X_{(1)},X_{(n)})=X_{(n)}-X_{(1)}-\frac{n-1}{n+1}$. Here $\mathbb{E}_{\theta }g(X_{(1)},X_{(n)})=0$ but $\mathbb{P}_{\theta}(g(X_{(n)},X_{(1)})=0)=0$.
Hence $(X_{(1)},X_{(n)})$ is not complete.

Recall Basu's Theorem Let $T(X)$ be sufficient complete and $A(X)$ be ancillary. Then $T(X)\perp\!\!\!\perp A(X)$.

# **This Theorem will be on the exam**
**Theorem**: Let $X_{1},\dots,X_{n}$ be iid from an exponential family each with density $f(x|\theta)=h(x)\exp(<w(\theta),t(x)>-A(\theta))$. Then the statistic $T(X)=\left( \sum_{i=1}^{n}t_{1}(x_{i}),\dots,\sum_{i=1}^{n}t_{k}(x_{i}) \right)=\sum_{i} t(x_{i})$ is sufficient complete if the exponential family is full rank. Full rank means that it isn't a curved exponential family i.e. $\exists G\subset \mathcal{H}$ (open) such that $G\subset \mathcal{W}=\{ (w_{1}(\theta),\dots,w_{k}(\theta)) :\theta\in\Theta\}$.

Proof: Not doing it in class, but intuitively it takes a point in $\mathcal{H}$ then expands around that point and shows that if some function is 0 on small open set then the whole set is 0 from theory of generative sums.

Example
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Exp(\lambda)$ meaning $f(x|\lambda)=\lambda e^{-\lambda x}\mathbb{I}_{(0,\infty)}(x)$ for $\lambda>0$ which is clearly an exponential family. Note our natural parameter space $\mathcal{H}$ contains the entire open halfplane $(0,\infty)$ hence is full rank and $T(X)=\sum_{i}X_{i}$ is sufficient complete.
Claim: $g(X)=\frac{X_{1}}{X_{1}+\dots+X_{n}}$ is ancillary. We can notice that $X_{i}=\frac{E_{i}}{\lambda}$ where $E_{i}\sim Exp(1)$ (scale family). Thus, $g(X)=\frac{\frac{E_{1}}{\lambda}}{\left( \frac{E_{1}}{\lambda}+\dots+\frac{E_{n}}{\lambda} \right)}=\frac{E_{1}}{E_{1}+\dots+E_{n}}$ which has no $\lambda$/does not depend on $\lambda$ and is thus ancillary.
Hence $g(X)\perp\!\!\!\perp T(X)$.
What is $\mathbb{E}g(X)=$?
$\mathbb{E}[g(X)T(X)]=\mathbb{E}X_{1}=\frac{1}{\lambda}$ where first equality comes from the fact $g(X)$ has $T(X)=\sum X_{i}$ in denominator.
Also note that $T(X)=\sum X_{i}\sim\Gamma(n,\lambda)$ $\mathbb{E}[g(X)T(X)]=\mathbb{E}g(X)\mathbb{E}T(X)=\mathbb{E}g(X)* \frac{n}{\lambda}$. Hence, $\mathbb{E}g(X)=\frac{\frac{1}{\lambda}}{\frac{n}{\lambda}}=\frac{1}{n}$.
>Useful fact: $X\sim\Gamma(\alpha,\lambda),Y\sim\Gamma(\beta,\lambda),X\perp\!\!\!\perp Y\implies X+Y\sim\Gamma(\alpha+\beta,\lambda)$.

Example
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$
Recall $\bar{X}_{n},S_{n}^{2}$. We will examine a very simple proof that these are independent.
Suppose $\sigma^{2}$ is known.
Recall that $f(x|\mu)=\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{1}{2\sigma^{2}}x^{2}+\frac{\mu}{\sigma^{2}}x-\frac{\mu^{2}}{2\sigma^{2}}\right)=\frac{e^{-1/2\sigma^{2}x^{2}}}{\sqrt{2\pi\sigma^2}} \exp\left(\frac{\mu}{\sigma^{2}}x-\frac{\mu^{2}}{2\sigma^{2}}\right)$ (i.e. we can bring the $\sigma^{2}$ term into our $h(x)$ function). Notice full rank exponential family (because $\frac{\mu}{\sigma^{2}}$ takes all real values since $\mu\in \mathbb{R}=\Theta$ so our $\mathcal{H}=\mathcal{W}$) hence $n\bar{X}=\sum X_{i}$ is sufficient complete.
$X_{i}=\mu+Y_{i}$ where $Y_{i}\sim N(0,\sigma^{2})$. Hence $S_{n}^{2}=\frac{1}{n-1} \sum_{i=1}^{n}(X_{i}-\bar{X})^{2}=\frac{1}{n-1} \sum_{i=1}^{n}(Y_{i}-\bar{Y})\implies$ $S$ is ancillary (in $\mu$ unknown and $\sigma$ known model).
So by Basu's theorem $\bar{X}_{n}\perp\!\!\!\perp S_{n}^{2}$.


# Inference
Idea is that we have a model $f(x|\theta)$ that generates our data $X$ and our goal is to determine/predict what the $\theta$ was that generated our data.
Types of estimators:
- Point estimators - Gives one point, one predicted $\theta$ value
	- Almost always wrong, but hopefully close
	- Measures of performance:
		- $MSE=\mathbb{E}_{\theta}||\hat{\theta}-\theta||^{2}$
		- $bias=\mathbb{E}_{\theta}\hat{\theta}-\theta$
- Set estimators - Gives a whole set $C(X)$ which is random set
	- Know point is always wrong, but set has a chance to catch the truth
	- Hopefully $\mathbb{P}(\theta\in C(X))$ is high which is our measure of performance
- Distribution estimator - Gives a distribution for $\theta$ 
	- Typical example is Bayesian posterior (but other choices exist)
	- We want a distribution with low variance (condensed so not a vague distribution), but also that is close to the true (so expectation close)
We will also talk about Hypothesis Testing
We will start with point estimation and be using vocabulary and ideas from decision theory as a basis for evaluating estimators.

## Decision Theory
We suppose $X\sim f(x|\theta)$ and $\theta\in\Theta$ still, but now we have one more thing: $\mathcal{A}$ action space/decision space. So in summary we have
- Parameter space $\Theta$
- Data space $\mathcal{X}$
- Action space $\mathcal{A}$

We have some way of measuring whether our action is compatible with the true $\theta$ i.e. a Loss function $L(\theta,a)$. So small values good, large values bad.
$d:\mathcal{X}\to \mathcal{A}$ is called our decision rule
In point estimation, $\Theta=\mathcal{A}$ typically i.e. our action space is just the parameter space because the action we take is guessing a specific $\hat{\theta}$. It's not always the case though. For example, consider $\Theta=\{ (\mu,\sigma^{2}):\mu\in \mathbb{R},\sigma^{2}>0 \}$ then if we are just predicting $\mu$ we have $\mathcal{A}=\{ \mu:\mu\in \mathbb{R} \}$. Basically, if we have nuisance parameters then $\Theta$ does not necessarily equal $\mathcal{A}$.
Typically, $L(\theta,a)=||\theta-a||^{2}$ (but doesn't have to be)

10/20
Decision Theory Continued
Recall our data $X$ is generated from some population with an unknown parameter $\theta\in\Theta$ and then we make a decision $\delta(x)$ (decision rule) which chooses an action from our action space $\mathcal{A}$. We then evaluate our decision rule $\delta(x)$ using our loss function $L(\theta,a)$ (smaller is better) which is assumed to know the true parameter $\theta$. 

Assess quality of decision rules $L(\theta,\delta(x))$. We want to evaluate how our decision rule performs on average, not just for random (through x) decisions. Hence we have the risk function $R(\theta,\delta)=\mathbb{E}_{\theta}L(\theta,\delta(x))$.
Decision rules with smaller risk functions are preferred.

How decision is used for statistical problems?
- Point estimation: Trying to make the best guess for the parameter that generated the data
	- $\mathcal{A}=\Theta$ (our action is choosing a parameter from the parameter space)
	- $d:X\to\Theta$
	- Examples of loss functions:
		- Squared Loss: $L(\theta,a)=(\theta-a)^{2}$ with risk function being mean squared error (MSE) $R(\theta,\delta)=\mathbb{E}_{\theta}(\delta(x)-\theta)^{2}$
		- Absolute Loss: $L(\theta,a)=|\theta-a|$ with risk function being mean absolute deviation (MAD) $R(\theta,\delta)=\mathbb{E}_{\theta}|\delta(x)-\theta|$
- Two Class Classification
	- Two subsets of parameter space: $\Theta=\Theta_{0}\cup\Theta_{1}$ (disjoint)
	- Our action space: $\mathcal{A}=\{ 0,1 \}$
	- Our loss function is a table: with matching decisions being 0 e.g. $a=0,\theta\in\Theta_{0}$ and mismatch decisions to be constants $c_{0},c_{1}$ and WLOG we can just have it be $1,c$ e.g. $a=0,\theta\in\Theta_{1}\implies1$ and $a=1,\theta\in\Theta_{0}\implies c$. All that really matters is the ratio between $c_{0}$ and $c_{1}$ hence we can normalize to 1 and $c$. Think about $c_{0},c_{1}$ as the cost of making different types of classification errors.
	- Hence our risk function: $$
R(\theta,\delta)=\mathbb{E}_{\theta}L(\theta,a)=
\begin{cases}
\mathbb{P}_{\theta}(\delta(x)=0) & \text{if }\theta\in\Theta_{1} \\
c\mathbb{P}_{\theta}(\delta(x)=1) & \text{if }\theta\in\Theta_{0}
\end{cases}$$

How to compare various decision rules?
**Definition (inadmissible)**: $f(x|\theta),\theta\in\Theta,L(\theta,a)$ are all fixed. A decision rule $\delta(x)$ is inadmissible if there is $\delta'(x)$ so that $R(\theta,\delta'(x))\leq R(\theta,\delta(x)),\forall\theta$ and $\exists\theta\;s.t.\;R(\theta,\delta'(x))<R(\theta,\delta)$ ($\delta'(x)$ strictly dominates $\delta(x)$).

**Definition (admissible)**: Decision rule is admissible if it is not inadmissible.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p)$
$\Theta=[0,1]$
For simplicity we will use square loss: $L(\theta,p)=(\theta-p)^{2}$
Consider several rules and evaluate their risk functions:
1. $\bar{X}_{n}=\delta_{1}$
2. $X_{1}=\delta_{2}$
3. $\frac{1}{2}=\delta_{3}$
4. $\frac{\sum_{i}x_{i}+\frac{\sqrt{n}}{2}}{n+\sqrt{ n }}$
Recall that $\sum X_{i}\sim Bin(n,p)$
Now calculating the risk functions:
5. $R(p,\delta_{1})=\frac{\mathbb{E}_{p}\left( \sum_{i=1}^{n}x_{i}-np \right)^{2}}{n^{2}}=\frac{np(1-p)}{n^{2}}=\frac{p(1-p)}{n}$
6. $R(p,\delta_{2})=\mathbb{E}_{p}(X_{1}-p)^{2}=p(1-p)$
7. $R\left( p, \delta_{3} \right)=\left( p-\frac{1}{2} \right)^{2}$
8. $R(p,\delta_{4})=\mathbb{E}_{p}\left( \frac{\sum_{i}x_{i}+\frac{\sqrt{n}}{2}}{n+\sqrt{ n }}-p \right)^{2}= \frac{\mathbb{E}_{p}\left( \sum X_{i}+\frac{\sqrt{ n }}{2}-np-\sqrt{ n }p \right)^{2}}{(n+\sqrt{ n })^{2}}=\frac{\mathbb{E}_{p}\left( \sum X_{i}-np \right)^{2}-2\sqrt{ n }\left( \frac{1}{2}-p \right)\mathbb{E}\left( \sum X_{i}-np \right)+n\left( p-\frac{1}{2} \right)^{2}}{(n+\sqrt{ n })^{2}}$
$=\frac{\left( np(1-p)-0+np^{2}-np+\frac{n}{4} \right)}{(n+\sqrt{ n })^{2}}=\frac{n}{4(n+\sqrt{ n })^{2}}$.
Then look at pictures on phone (10/20 10:28) comparing $R_{i}(\cdot)$'s.
We can see that $\delta_{2}$ is inadmissible strictly dominated by $\delta_{1}$.
$\delta_{1},\delta_{3},\delta_{4}$ are admissible (but we have not proved it yet)
Note that although intuitively it seems like you could have a wider quadratic that dominates $\delta_{3}=\frac{1}{2}$, the only way to reach 0 is by being a constant (since being random would give it a positive probability and force it to be $>0$) and $\frac{1}{2}$ is the only constant that attains 0 at $\frac{1}{2}$.
From this picture we also know that there cannot be a best estimator (under definition of dominates every other; we will get to definition of area under the curve for "best").

We have two options to get "the best":
- Limit the competition e.g. only unbiased estimators
- Change the rules

Going more into "Change the Rules." There are two common ones we will use:
- Minimax: The best decision rule is the one that minimizes $\sup\limits_{\theta}R(\theta,\delta)$ and is called minimax
- Average Case (Bayes Rule): $r_{\pi}(\delta)=\int_{\Theta}R(\theta,\delta)\pi(\theta)d\theta$. Think about $\pi(\cdot)$ as just a weight function, but when we get to the Bayesian world this is the prior (assuming probability density). The best case here is called the Bayes rule.

10/22
## Unbiased Estimators
Consider $f(x|\theta),\ \theta\in\Theta$ and let $\tau(\theta)$ be the parameter of interest. $T(X)$ is commonly said to be unbiased for $\tau(\theta)$ if $$
\mathbb{E}_{\theta}[T(X)]=\tau(\theta),\quad\forall\theta\in\Theta
$$
Thus, we have "limited the competition" (one of the two options from 10/20 for getting a "best" estimator).

**Definition (Unbiased decision rule)**: Fix $f(x|\theta),\ \theta\in\Theta$ and loss $L(\theta,a)$. A decision rule $\delta(X)$ is unbiased if $$
\mathbb{E}_{\theta}[L(\theta',\delta(X))]\geq \mathbb{E}_{\theta}[L(\theta,\delta(X))],\quad\forall\theta,\theta'\in\Theta
$$
I.e., if we plug in a different (wrong) $\theta'$, we incur a higher expected loss than with the true $\theta\in\Theta$.

**Observation**: Let $L(\theta,a)=(\tau(\theta)-a)^{2}$ and $\varphi(\theta)=\mathbb{E}_{\theta}\delta(X)$. Then (under the regularity condition below) $\delta(X)$ is unbiased iff $$
\varphi(\theta)=\tau(\theta),\quad\forall\theta\in\Theta
$$
So under squared error loss, the decision-theoretic definition matches the usual definition of unbiasedness.

Proof: 
$\mathbb{E}_{\theta}L(\theta',\delta(X))-\mathbb{E}_{\theta}L(\theta,\delta(X))=\mathbb{E}_{\theta}\left[(\tau(\theta')-\delta(X))^{2}-(\tau(\theta)-\delta(X))^{2}\right]$
$=\mathbb{E}_{\theta}\left[\tau(\theta')^{2}-2\tau(\theta')\delta(X)+\delta(X)^{2}-\left(\tau(\theta)^{2}-2\tau(\theta)\delta(X)+\delta(X)^{2}\right)\right]$
$=\tau(\theta')^{2}-\tau(\theta)^{2}-2\tau(\theta')\varphi(\theta)+2\tau(\theta)\varphi(\theta)+\left[\varphi(\theta)^{2}-\varphi(\theta)^{2}\right]$ (add and subtract $\varphi(\theta)^{2}$ to complete the squares)
$=(\tau(\theta')-\varphi(\theta))^{2}-(\tau(\theta)-\varphi(\theta))^{2}=:D_{\theta}$

($\Leftarrow$): If $\varphi(\theta)=\tau(\theta)\ \forall\theta\in\Theta$, then $D_{\theta}=(\tau(\theta')-\tau(\theta))^{2}\geq0$.
($\Rightarrow$): Assume $D_{\theta}\geq0$ for all $\theta,\theta'\in\Theta$. We require a regularity condition: for every $\theta\in\Theta$ there exists $\theta^{*}\in\Theta$ such that $\tau(\theta^{*})=\varphi(\theta)$ (i.e. $\varphi(\theta)$ lies in the range of $\tau$). Then take $\theta'=\theta^{*}$ in $D_{\theta}$: $$
0\leq(\tau(\theta^{*})-\varphi(\theta))^{2}-(\tau(\theta)-\varphi(\theta))^{2}=-(\tau(\theta)-\varphi(\theta))^{2}\implies\tau(\theta)=\varphi(\theta)
$$

Example (absolute loss):
Let $L(\theta,a)=|\tau(\theta)-a|$.
Q: For what value of $\eta$ is the following minimized? $$
I_{\eta}:=\mathbb{E}_{\theta}|\eta-\delta(X)|
$$
Let $f_{\delta}(s|\theta)$ be the density of $\delta(X)$. Then $$
I_{\eta}=\int_{-\infty}^{\eta}(\eta-s)f_{\delta}(s|\theta)ds+\int_{\eta}^{\infty}(s-\eta)f_{\delta}(s|\theta)ds
$$ $$
=\eta\int_{-\infty}^{\eta}f_{\delta}(s|\theta)ds-\int_{-\infty}^{\eta}sf_{\delta}(s|\theta)ds+\int_{\eta}^{\infty}sf_{\delta}(s|\theta)ds-\eta\int_{\eta}^{\infty}f_{\delta}(s|\theta)ds
$$
Taking the derivative (Leibniz rule, term by term): $$
\frac{d}{d\eta}I_{\eta}=\left[\int_{-\infty}^{\eta}f_{\delta}(s|\theta)ds+\eta f_{\delta}(\eta|\theta)\right]-\eta f_{\delta}(\eta|\theta)-\eta f_{\delta}(\eta|\theta)+\left[-\int_{\eta}^{\infty}f_{\delta}(s|\theta)ds+\eta f_{\delta}(\eta|\theta)\right]
$$ $$
=\int_{-\infty}^{\eta}f_{\delta}(s|\theta)ds-\int_{\eta}^{\infty}f_{\delta}(s|\theta)ds\overset{\text{set}}{=}0\iff\frac{1}{2}=\int_{-\infty}^{\eta}f_{\delta}(s|\theta)ds
$$
Since $\frac{d^{2}}{d\eta^{2}}I_{\eta}=2f_{\delta}(\eta|\theta)\geq0$, $I_{\eta}$ is convex in $\eta$, so this critical point is a minimum. The minimizer is the median of $\delta(X)$.
Thus, if $\tau(\theta)=\operatorname{median}_{\theta}\delta(X),\ \forall\theta\in\Theta$, then $\delta(X)$ is unbiased under absolute loss ("median-unbiased").
>Note: The density is only for convenience. In general $\mathbb{E}|\eta-Y|$ is minimized at any median of $Y$.

**Definition (Mean Squared Error)**: The risk function under squared error loss $$
R(\theta,\delta)=\mathbb{E}_{\theta}(\tau(\theta)-\delta(X))^{2}
$$ is commonly called the Mean Squared Error (MSE).

**Proposition (Bias-Variance Decomposition)**: With $\varphi(\theta)=\mathbb{E}_{\theta}\delta(X)$, $$
\mathbb{E}_{\theta}(\tau(\theta)-\delta(X))^{2}=\mathbb{E}_{\theta}\left[(\tau(\theta)-\varphi(\theta))-(\delta(X)-\varphi(\theta))\right]^{2}
$$ $$
=(\tau(\theta)-\varphi(\theta))^{2}-2(\tau(\theta)-\varphi(\theta))\mathbb{E}_{\theta}(\delta(X)-\varphi(\theta))+\mathbb{E}_{\theta}(\delta(X)-\varphi(\theta))^{2}
$$ $$
=\left[\mathbb{E}_{\theta}\delta(X)-\tau(\theta)\right]^{2}+\mathrm{Var}_{\theta}\,\delta(X)
$$
(the middle term vanishes since $\mathbb{E}_{\theta}(\delta(X)-\varphi(\theta))=0$).
Thus, if we only consider unbiased estimators, $MSE(\theta)=\mathrm{Var}_{\theta}\,\delta(X)$.

**Definition (Uniformly Minimum Variance Unbiased Estimator)**: $W$ is UMVUE for $\tau(\theta)$ if
1. $\mathbb{E}_{\theta}W=\tau(\theta),\quad\forall\theta\in\Theta$
2. $\mathrm{Var}_{\theta}W\leq\mathrm{Var}_{\theta}\tilde{W},\quad\forall\theta\in\Theta$ and all other unbiased $\tilde{W}$

Example:
Let $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Pois(\lambda)$ and consider $\bar{X}_{n}$ and $S_{n}^{2}$. Indeed $\mathbb{E}_{\lambda}\bar{X}_{n}=\mathbb{E}_{\lambda}S_{n}^{2}=\lambda$, so both are unbiased.
What are their variances? (Using $\mathrm{Var}(S_{n}^{2})$ from 9/8, with $\sigma^{2}=\lambda$ and $\mu_{4}=\lambda+3\lambda^{2}$ for Poisson.) $$
\mathrm{Var}_{\lambda}\bar{X}_{n}=\frac{\lambda}{n},\qquad\mathrm{Var}_{\lambda}S_{n}^{2}=\frac{1}{n}\left(\mu_{4}-\frac{n-3}{n-1}\sigma^{4}\right)=\frac{1}{n}\left(3\lambda^{2}+\lambda-\frac{n-3}{n-1}\lambda^{2}\right)=\frac{\lambda}{n}+\frac{2\lambda^{2}}{n-1}
$$
$\implies\mathrm{Var}_{\lambda}\bar{X}_{n}<\mathrm{Var}_{\lambda}S_{n}^{2}$ for all $\lambda>0$. Notice $S_{n}^{2}$ is thus inadmissible (as an estimator of $\lambda$ under squared error loss, since MSE = Var for both).
Q: Is $\bar{X}_{n}$ UMVUE?

**Theorem (Lehmann-Scheffé)**: Let $T(X)$ be complete sufficient. Then $$
\delta(X)=g(T)
	$$ is the (unique) UMVUE of $\mathbb{E}_{\theta}g(T)$, where $g(\cdot)$ is any function with $\mathrm{Var}_{\theta}\,g(T)<\infty$.
>Note: Combined with Rao-Blackwell, the recipe is to find any unbiased estimator that is a function of a complete sufficient statistic.

Example:
Let $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Pois(\lambda)$ (full rank exponential family). Then $$
f(x|\lambda)=\left(\prod_{i=1}^{n}\frac{1}{x_{i}!}\right)\exp\left[\left(\sum_{i=1}^{n}x_{i}\right)\log\lambda-n\lambda\right]
$$
The natural parameter is $\eta=\log\lambda$, and $\lambda\in(0,\infty)$ maps onto $\mathcal{H}=\mathbb{R}$ (open). So by the full rank exponential family theorem (10/8), $\sum_{i}X_{i}$ is complete sufficient. $$
\implies g\left(\sum_{i}X_{i}\right)=\frac{\sum_{i}X_{i}}{n}=\bar{X}_{n}\text{ is UMVUE for }\mathbb{E}_{\lambda}\,g\left(\sum_{i}X_{i}\right)=\lambda
$$
This answers the question above: yes, $\bar{X}_{n}$ is UMVUE.

Example (Normal):
Let $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$ with both $\mu\in\mathbb{R}$ and $\sigma^{2}>0$ unknown. From 9/15 and the iid proposition, the joint density is $$
f(x|\mu,\sigma^{2})=(2\pi\sigma^{2})^{-n/2}\exp\left(\frac{\mu}{\sigma^{2}}\sum_{i=1}^{n}x_{i}-\frac{1}{2\sigma^{2}}\sum_{i=1}^{n}x_{i}^{2}-\frac{n\mu^{2}}{2\sigma^{2}}\right)
$$
So $w(\mu,\sigma^{2})=\left(\frac{\mu}{\sigma^{2}},-\frac{1}{2\sigma^{2}}\right)$ and $T(X)=\left(\sum_{i}X_{i},\sum_{i}X_{i}^{2}\right)$.
As $(\mu,\sigma^{2})$ ranges over $\mathbb{R}\times(0,\infty)$, $w$ covers all of $\mathbb{R}\times(-\infty,0)=\mathcal{H}$, which is open. So the family is full rank, and by the 10/8 theorem $T(X)$ is complete sufficient.

The map $T\mapsto(\bar{X}_{n},S_{n}^{2})$ is 1-1, since $$
\sum_{i}X_{i}=n\bar{X}_{n},\qquad\sum_{i}X_{i}^{2}=(n-1)S_{n}^{2}+n\bar{X}_{n}^{2}
$$
So $(\bar{X}_{n},S_{n}^{2})$ is also complete sufficient. Any function of it is a function of $T$.
- $\mathbb{E}\bar{X}_{n}=\mu\implies\bar{X}_{n}$ is UMVUE for $\mu$ (Lehmann-Scheffé)
- $\mathbb{E}S_{n}^{2}=\sigma^{2}\implies S_{n}^{2}$ is UMVUE for $\sigma^{2}$ (Lehmann-Scheffé)
- Since $g$ can be any function of $T$, we can also correct a biased estimator. For $\mu^{2}$: $\mathbb{E}\bar{X}_{n}^{2}=\mathrm{Var}(\bar{X}_{n})+\mu^{2}=\frac{\sigma^{2}}{n}+\mu^{2}$, so $$
\mathbb{E}\left(\bar{X}_{n}^{2}-\frac{S_{n}^{2}}{n}\right)=\mu^{2}\implies\bar{X}_{n}^{2}-\frac{S_{n}^{2}}{n}\text{ is UMVUE for }\mu^{2}
$$
>Note: The general recipe is to (1) find a complete sufficient $T$, (2) find any function of $T$ whose expectation is $\tau(\theta)$, adjusting by subtracting bias terms that are themselves functions of $T$. Lehmann-Scheffé then says you are done. The $\mu^{2}$ estimator can be negative even though $\mu^{2}\geq0$, which is one known weakness of insisting on unbiasedness.

10/27
### UMVUE (Uniform Minimum-Variance Unbiased Estimator)
**Theorem (Rao-Blackwell)**: $X\sim f(x|\theta),\theta\in\Theta,L(\theta,a)$, $T(X)$ is sufficient, $\delta(X)$ is an estimator. Assume for $\theta\in\Theta$, the $L(\theta,\cdot)$ is convex and $R(\theta,\delta)<\infty$. Define $\mu(T(X))=\mathbb{E}[\delta|T]$ (we implicitly assume that the conditional expectation exists $\mathbb{E}\delta<\infty$). Then $R(\theta,\mu)\leq R(\theta,\delta)$.
Proof: $R(\theta,\mu)=\mathbb{E}_{\theta}L(\theta,\mathbb{E}[\delta|T])\leq \mathbb{E}_{\theta}(\mathbb{E}_{\theta}[L(\theta,\delta)|T])=\mathbb{E}_{\theta}L(\theta,\delta)=R(\theta,\delta)$ where inequality comes from Jensen's.
>Note if the loss function is strictly convex then this inequality is sharp as long as $\mathbb{E}_{\theta}[L(\theta,\delta)|T]$ is not constant i.e. $\mathbb{P}(\delta\neq \mu)>0$.

**Theorem (Lehmann-Scheffe)**: $X\sim f(x|\theta),\theta\in\Theta$ and $T(X)$ is sufficient complete. $\delta(X)$ has finite variance. Then $\mu=\mathbb{E}[\delta|T]$ is UMVUE of $\tau(\theta)=\mathbb{E}_{\theta}\delta(X)$.
Proof: Let $W$ be another statistic for which $\mathbb{E}_{\theta}W=\tau(\theta)\;\forall\theta$ (Unbiased estimator) and $\mathrm{Var}_{\theta}(W)<\mathrm{Var}_{\theta}(\mu)$ for some $\theta$. Define $\bar{W}=\mathbb{E}[W|T]$. Hence by Rao-Blackwell $\mathrm{Var}_{\theta}(\bar{W})=\mathbb{E}_{\theta}(\bar{W}-\tau(\theta))^{2}\leq \mathbb{E}_{\theta}(W-\tau(\theta))^{2}=\mathrm{Var}_{\theta}W$. Notice $\mathbb{E}_{\theta}g(T)=\mathbb{E}_{\theta}(\bar{W}-\mu)=\tau(\theta)-\tau\theta)=0\;\forall\theta\implies \mathbb{P}_{\theta}(\bar{W}=\mu)=1$ which is a contradiction to fact that $\mathrm{Var}_{\theta}\bar{W}\leq \mathrm{Var}_{\theta}W<\mathrm{Var}_{\theta}\mu$. Note that the implication comes from $T$ being complete since $T$ complete implies if $\mathbb{E}_{\theta}g(T)=\mathbb{E}_{\theta}(\bar{W}(T)-\mu(T))=0\implies \mathbb{P}_{\theta}(g(T)=0)=1\implies \mathbb{P}_{\theta}(\bar{W}(T)=\mu(T))=1$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(0,\theta)$ for $\theta>0$
This is not an exponential family, however, we've shown before that $T=X_{(n)}$ is complete sufficient.
Recall that $F_{X_{(n)}}(s)=\mathbb{P}(X_{(n)}\leq s)=\mathbb{P}(X_{1}\leq s, \dots,X_{n}\leq s)=\left( \frac{s}{\theta} \right)^{n}$ hence $f_{X_{(n)}}=\frac{ns^{n-1}}{\theta^{n}}\mathbb{I}_{(0,\theta)}(s)$. $\mathbb{E}X_{(n)}=\int_{0}^{\theta} \frac{sns^{n-1}}{\theta^{n}}ds=\frac{n}{\theta^{n}}\left( \frac{s^{n+1}}{n+1} \right)|_{0}^{\theta}=\frac{n}{n+1}\theta\implies \mathbb{E}\left( \frac{n+1}{n}X_{(n)} \right)=\theta\implies \frac{n+1}{n}X_{(n)}$ is UMVUE of $\theta$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Poisson(\lambda)$
This is full rank exponential family and $\sum_{i=1}^{n}X_{i}=T$ is sufficient complete.
Find UMVUE of $\lambda^{2}$.
We want to guess g so that $\mathbb{E}_{\lambda}g(T)=\lambda^{2}\;\forall\lambda$.
We will use the trick that $\sum X_{i}\sim Poisson(n\lambda)$
$\mathbb{E}_{\lambda}\left( \sum X_{i} \right)^{2}=\mathrm{Var}_{\lambda}\left( \sum X_{i} \right)+\left( \mathbb{E}\sum X_{i} \right)^{2}=n\lambda+ (n\lambda)^{2}$. This suggests that $g\left( \sum X_{i} \right)= \frac{\left( \sum X_{i} \right)^{2}-\sum X_{i}}{n^{2}}$. Notice then $\mathbb{E}_{\lambda}g\left( \sum X_{i} \right)=\lambda^{2}$. Thus $g\left( \sum X_{i} \right)$ is UMVUE of $\lambda$.
Sometimes guessing $g$ is not this easy. For example, find UMVUE of $e^{-\lambda}$.
The trick here will be find an unbiased estimator of $e^{-\lambda}$ then take conditional expectation $\mu=\mathbb{E}[\delta|T]$.
Note $\mathbb{P}(X_{1}=0)=e^{-\lambda}$ and $\delta(X)=\mathbb{I}_{\{ 0 \}}(X_{1})$. Then $\mathbb{E}[\delta|T]=?$. We know that $\mathbb{P}(X_{1}=0|T=t)=\frac{\mathbb{P}\left( X_{1}=0,\sum_{i=2}^{n} X_{i}=t \right)}{\mathbb{P}\left( \sum_{i=1}^{n} X_{i}=t \right)}= \frac{\frac{e^{-\lambda}((n-1)\lambda)^{t}e^{-(n-1)\lambda}}{t!}}{\frac{(n\lambda)^{t}e^{-n\lambda}}{t!}}=(\frac{n-1}{n})^{t}$
Hence $\mathbb{E}[\delta|T=t]=\mathbb{P}(X_{1}=0|T=t)=\left( 1-\frac{1}{n} \right)^{t}\implies \mathbb{E}[\delta|T]=\left( 1-\frac{1}{n} \right)^{T}\implies\left( 1-\frac{1}{n} \right)^{\sum X_{i}}$ is UMVUE of $e^{-\lambda}$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$. Last time we proved that $S_{n}^{2}=\frac{1}{n-1}\sum_{i=1}^{n}(X_{i}-\bar{X})^{2}$ is UMVUE of $\sigma^{2}$.
Now lets calculate the $MSE(S_{n}^{2})=\mathrm{Var}S_{n}^{2}=\frac{1}{n}\left( \mu_{4}- \frac{n-3}{n-1}\sigma^{4} \right)=\frac{2\sigma^{4}}{n-1}$ since $\mu_{4}=3\sigma^{4}$ for Normal.
Consider $\hat{\sigma}^{2}=\frac{1}{n}\sum_{i=1}^{n}(X_{i}-\bar{X})^{2}=\frac{n-1}{n}S_{n}^{2}$. This is no longer unbiased estimator but we can still calculate $MSE(\hat{\sigma}^{2})=\left(\mathbb{E} \frac{n-1}{n}S_{n}^{2}-\sigma^{2} \right)^{2}+\mathrm{Var}\left( \frac{n-1}{n}S_{n}^{2} \right)$ (biased squared + variance) $=\left( \frac{n-1}{n}-1 \right)^{2}\sigma^{4}+\left( \frac{n-1}{n} \right)^{2} \frac{2\sigma^{4}}{n-1}=\frac{\sigma^{4}}{n^{2}}+\frac{n-1}{n^{2}}2\sigma^{4}=\frac{2\sigma^{4}}{n}-\frac{\sigma^{4}}{n^{2}}<MSE(S_{n}^{2})$. Hence our UMVUE $S_{n}^{2}$ is not even admissible!

Exercise: Find $c$ so that $c\sum(X_{i}-\bar{X})^{2}$ has the smallest $MSE$. Spoiler: $c=\frac{1}{n+1}$.

### Bayesian Estimation
We want to look at other ways of finding "best" estimators. Detour into Bayesian Inference as tools from this are very useful.
So far our setup has been that we draw a $\theta$ from $\Theta$ and generate our data through $f(x|\theta)$ and we want to find this $\theta$. In the Bayesian world we assume that $\theta$ was itself generated by some random process $\pi(\theta)$ i.e. $\theta \sim \pi(\theta)$. Note that $\pi(\theta)$ is called the prior distribution.
Then we have our model (also called likelihood) $X\sim f(x|\theta)$.
Hence this allows me to think about the joint distribution $(\theta,X)\sim \pi(\theta)f(x|\theta)$.
After observing $X$ we have $\theta|X=x\sim \pi(\theta|x)= \frac{\pi(\theta)f(x|\theta)}{m(x)}$ where $m(x)=\int_{\Theta} \pi(\theta)f(x|\theta)d\theta$ (marginal of x). $\pi(\theta|x)$ is called the posterior distribution and $m(x)$ is marginal distribution of $X$.

10/29
Fixed (frequentist) vs Random (Bayesian) Parameter
Frequentist probability can be thought of as long-time averages while Bayesian is more subjective
Both have the same model $f(x|\theta),\theta\in\Theta$ but Bayesian additionally brings the prior $\pi(\theta)$ (the density on $\Theta$). The prior should somehow be selected based on belief prior to observing data.
$f(x,\theta)=\pi(\theta)f(x|\theta)$ - joint between parameter $\theta$ and data $X$
With joint we can have marginal: $m(x)=\int_{\Theta}\pi(\theta)f(x|\theta)d\theta$
Finally we also have conditional distribution $\frac{\pi(\theta)f(x|\theta)}{m(x)}=\pi(\theta|x)$ is the posterior. (Bayes Theorem)

This is a "distribution estimator": Can pick a "typical" value as a point estimator where typical can be
- posterior mean ($\mathbb{E}[\theta|X]=\int\theta \pi(\theta|x)d\theta$) also called Posterior Bayes Estimator
- Posterior mode ($\arg\max_{\theta}\pi(\theta|x)$)
- Posterior median $\int_{-\infty}^{\theta}\pi(\hat{\theta}|x)d\hat{\theta}=\frac{1}{2}$
- And many more

Example:
$X\sim Bin(n,p)$ with $n$ known and $p\in[0,1]$ unknown
$f(x|p)=\binom{n}{x}p^{x}(1-p)^{n-x}\mathbb{I}_{\{ 0,\dots,n \}}(x)$ with prior $p\sim Beta(\alpha,\beta)$.
Recall Beta distribution then $\pi(p)=\frac{1}{B(\alpha,\beta)}p^{\alpha-1}(1-p)^{\beta-1}\mathbb{I}_{(0,1)}(p)$
Fact from calculus is that $B(\alpha,\beta)=\frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$. Also recall $X\sim B(\alpha,\beta)\implies \mathbb{E}X=\frac{\alpha}{\alpha+\beta},\;\mathrm{Var}(X)=\frac{\alpha}{\alpha+\beta} \frac{\beta}{\alpha+\beta} \frac{1}{\alpha+\beta+1}$.
So posterior in this case is $$\pi(p|x)=\frac{\binom{n}{x}p^{x}(1-p)^{n-x}\mathbb{I}_{\{ 0,\dots,n \}}(x)p^{\alpha-1}(1-p)^{\beta-1}\mathbb{I}_{(0,1)}(p)}{B(\alpha,\beta)}=C(x)p^{x+\alpha-1}(1-p)^{n-x+\beta-1}\mathbb{I}_{(0,1)}(p)$$
Where $C$ is whatever makes us integrate to 1, so $C$ depends on $X$ and contains our indicator. Hence in this case $C$ is $\frac{\mathbb{I}_{\{ 0,\dots,n \}}(x)}{B(x+\alpha,n-x+\beta)}$. Hence $\pi(p|x)\sim Beta(x+\alpha,n-x+\beta)$.
>Note: The we don't need to explicitly divide by the marginal $m(x)$ here because it will just get wrapped into $C(x)$ as $m(x)$ doesn't depend on $p$. Hence we can just set up $\pi(\theta|x)=C(x)\pi(\theta)f(x|\theta)$ and find $C(x)$ that makes us integrate to 1. The key is that $\pi(p|X)\propto \pi(\theta)f(x|\theta)$.

Thus posterior mean is $\mathbb{E}(p|X)=\frac{X+\alpha}{n+\alpha+\beta}=\frac{x}{n} \frac{n}{n+\alpha+\beta}+ \frac{\alpha}{\alpha+\beta} \frac{\alpha+\beta}{n+\alpha+\beta}$ where we can think of $\frac{x}{n}$ as the data mean and $\frac{\alpha}{\alpha+\beta}$ as the prior mean.

Example:
$X\sim N\left( \mu, \frac{\sigma^{2}}{n} \right)$ with $\mu\in \mathbb{R}$ unknown and $\sigma^{2}>0$ known
$\pi(\mu)\sim N(\theta,\tau^{2})$ with $\theta,\tau^{2}$ known
Hence $\pi(\mu|x)=\frac{1}{\sqrt{2\pi\tau^2}} \exp\left(-\frac{(\mu-\theta)^2}{2\tau^2}\right) \frac{1}{\sqrt{\frac{2\pi\sigma^2}{n}}} \exp\left(-\frac{(x-\mu)^2}{\frac{2\sigma^2}{n}}\right)/m(x)$. Hence looking at the exponents we have $\frac{(\mu-\theta)^{2}}{\tau^{2}}+\frac{n}{\sigma^{2}}(x-\mu)^{2}=\frac{\mu^{2}}{\tau^{2}}-\frac{2\mu\theta}{\tau^{2}}+\frac{\theta^{2}}{\tau^{2}}+\frac{\mu^{2}n}{\sigma^{2}}-\frac{2\mu xn}{\sigma^{2}}+\frac{x^{2}n}{\sigma^{2}}=\mu^{2}\left( \frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}} \right)-2\mu\left( \frac{\theta}{\tau^{2}}+\frac{2xn}{\sigma^{2}}+C \right)=\left( \frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}} \right)\left( \mu-\frac{\left( \frac{\theta}{\tau^{2}}+\frac{xn}{\sigma^{2}} \right)}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}} \right)^{2}+D:=\alpha+D$ where $C$ and $D$ are constants.
Hence our posterior is $\pi(\mu|x)=E\exp\left( -\frac{D}{2} \right)$ where $E$ is "some ugly constant" meaning $\pi(\mu|x)\sim N\left( \frac{\frac{xn}{\sigma^{2}}}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}}+\frac{\frac{\theta}{\tau^{2}}}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}}, \frac{1}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}} \right)$. 
### Conjugate Family Priors
**Definition (Conjugate Family)**: If $f(x|\theta),\theta\in\Theta$ then $\mathcal{P}$ is a conjugate family of priors if  $\pi(\theta)\in \mathcal{P}\implies \pi(\theta|x)\in \mathcal{P}$.
So in the normal example above normal is conjugate for normal.

### Back to Decision Theory
We have model $f(x|\theta),\theta\in\Theta$ a loss function $L(\theta,a)$ and risk function $R(\theta,\delta)=\mathbb{E}_{\theta}L(\theta,\delta(X))$.
Recall we cannot be the uniformly best decision rule since we can never beat deterministic law if correct. Hence we can keep the "best" ones (deterministic) from competing through UMVUE. I.e. find the best UMVUE estimator since deterministic can't be UMVUE.
Now we want to look at approach 2, change the rules.
**Definition (Bayes Risk)**: $r_{\pi}(\delta)=\int_{\Theta}R(\theta,\delta(X))\pi(\theta)d\theta$
For Bayes risk view it as the prior acts as weights on our risk function.
**Definition (Bayes Rule)**: The decision rule $\delta$ that makes $r_{\pi}(\delta)$ the smallest possible.
>Note: Bayes Rule is not unique, there can be multiple $\delta$ that give the same Bayes risk. There is also no guarantee that a Bayes Rule even exists (if infimum achieved exists; if not achieved doesn't exist).

Now how do we find a Bayes rule?
Assume $L\geq0$.
Bayes risk $r_{\pi}(\delta)=\int_{\Theta}\int_{\mathcal{X}}L(\theta,\delta(x))f(x|\theta)dx\pi(\theta)d\theta=\int_{\mathcal{X}}\int_{\Theta}L(\theta,\delta(x)) \frac{f(x|\theta)\pi(\theta)}{m(x)}d\theta m(x)dx$ (Note that letting $L\geq0$ makes our integrals be $\geq0$ which lets us apply Fubini's Theorem). The inner integral here is often called the posterior risk: $R_{\pi}(\delta(x)|x)=\int_{\Theta}L(\theta,\delta(x))\pi(\theta|x)d\theta$
If I can find $a(x)=\arg\min_{a}R_{\pi}(a|x)$. Then $a(x)$ is the Bayes Rule since we are finding the minimum value the inner integral can take and hence minimizing the whole integral.

Bayes view ($\pi$-prior): 
$r_{\pi}(\delta)=\mathbb{E}L(\theta,\delta(x))$ (Bayes Risk; no conditioning)
$R(\theta,\delta)=\mathbb{E}[L(\theta,\delta(x))|\theta]$ (regular risk; condition on parameter)
$R_{\pi}(\delta|x)=\mathbb{E}[L(\theta,\delta(x))|X]$ (posterior risk; condition on data)

What happens if loss function is squared loss?
I.e. consider $L(\theta,a)=(\tau(\theta)-a)^{2}$.
Bayes rule/Bayes estimator is the minimizer of the posterior risk $\arg\min_{a}\mathbb{E}[(\tau(\theta)-a)^{2}|X]=\arg\min_{\alpha}\mathbb{E}[\tau(\theta)^{2}|X]-2a\mathbb{E}[\tau(\theta)|X]+a^{2}\implies a=\mathbb{E}[\tau(\theta)|X]$. The posterior mean is the bayes rule of square loss.

11/3
### Point Estimation Via Decision Theory
$f(x|\theta),\theta\in\Theta,L(\theta,a)$ with decision rule $\delta(X)$
Recall Risk is $R(\theta,\delta)=\mathbb{E}_{\theta}(L(\theta,\delta(X)))=\mathbb{E}[R(\theta,\delta(X))|\theta]$
Bayes Risk is $r_{\pi}(\delta(X))=\int_{\Theta}R(\theta,\delta(X))\pi(\theta)d\mu(\theta=\mathbb{E}[L(\theta,\delta)])$ Hence $\pi(\theta)$ is a prior (or weight function)
$(\theta,X)\sim f(x|\theta)\pi(\theta)$ is the Bayesian joint distribution
We now have Posterior risk: $R_{\pi}(X,\delta)=\int L(\theta,\delta(x))\pi(\theta|x)d\mu(\theta)=\mathbb{E}[L(\theta,\delta)|X]$
Notice that $r_{\pi}(\delta)=\int R_{\pi}(x,\delta)m(x)d\nu(x)$ (tower property).

**Theorem**: If $\delta(x)=\arg\min_{a}R_{\pi}(x,a)$ $\forall x\in \mathcal{X}$ then $\delta(X)$ is a Bayes rule.
Recall Bayes rule is $\delta$ that minimizes $r_{\pi}(\delta)$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p)$ and prior $\pi(p)\sim Beta(\alpha,\beta)$ which gives us posterior $\pi(p|x)\sim Beta\left( \sum x_{i}+\alpha,n-\sum x_{i}+\beta \right)$. If we have $L(p,a)=(p-a)^{2}$ (squared loss) then the Bayes rule is the mean: $\mathbb{E}[p|X]=\frac{\left( \sum x_{i}+\alpha \right)}{n+\alpha+\beta}$ (mean of beta dist).
Now consider a different loss function: $L(p,a)=\frac{(p-a)^{2}}{p(1-p)}=\left(\frac{p-a}{\sqrt{ p(1-p) }}\right)^{2}$ where we are still using squared loss but under standard deviations? since we are dividing by variance of individual Bernoulli trials ($p(1-p)$). 
What is the Bayes rule in this case?
$\mathbb{E}[L(p,a)|X]=\mathbb{E}\left[ \frac{p}{1-p}|X \right]-2a\mathbb{E}\left[ \frac{1}{1-p}|X \right]+a^{2}\mathbb{E}\left[ \frac{1}{p(1-p)}|X \right]$. Our theorem tells us we need to minimize this w.r.t. $a$. Hence $a^{*}=\frac{\mathbb{E}\left[ \frac{1}{1-p}|X \right]}{\mathbb{E}\left[ \frac{1}{p(1-p)}|X \right]}$. Now just calculate these expectations.
Note if $S\sim Beta(a,b)$ then $\mathbb{E}\left[ \frac{1}{S} \right]=\int \frac{\frac{1}{s}s^{a-1}(1-s)^{b-1}}{B(a,b)}ds = \frac{1}{B(a,b)}\int s^{a-2}(1-s)^{b-1}ds=\frac{B(a-1,b)}{B(a,b)}$ as long as $a>1$. Similarly $\mathbb{E}\left[ \frac{1}{S(1-S)} \right]=\int \frac{\frac{1}{s(1-s)}s^{a-1}(1-s)^{b-1}}{B(a,b)}ds=\frac{B(a-1,b-1)}{B(a,b)}$ for $a,b>1$.
Thus, $a^{*}=\frac{\left( \frac{B(a,b-1)}{B(a,b)} \right)}{\frac{B(a-1,b-1)}{B(a,b)}}=\frac{\frac{\Gamma(a)\Gamma(b-1)}{\Gamma(a+b-1)}}{\frac{\Gamma(a-1)\Gamma(b-1)}{\Gamma(a+b-2)}}=\frac{\Gamma(a)}{\Gamma(a-1)} \frac{\Gamma(a+b-2)}{\Gamma(a+b-1)}=\frac{a-1}{a+b-2}$ (due to recursive relationship of $\Gamma(\cdot)$) $= \frac{\sum x_{i}+\alpha-1}{n+\alpha+\beta-2}$ by plugging in we were using $a=\sum x_{i}+\alpha,\beta=n-\sum x_{i}+\beta$.

Example:
$\Theta=\{ \theta_{1},\dots,\theta_{q} \}$ and $\mathcal{A}=\{ a_{1},\dots,a_{m} \}$ i.e. parameter space and decision space are discrete (don't need to be finite). Then our loss function is a matrix $L(\theta_{i},a_{j})=w_{ij}$.
$X\sim f(x|\theta)$ and prior $\pi(\theta_{i})=\pi_{i}$.
Here the posterior is $\pi(\theta_{j}|x)=\frac{f(x|\theta_{j})\pi_{j}}{\sum_{i=1}^{q}f(x|\theta_{i})\pi_{i}}$.
Thus our posterior loss is $r_{\pi}(a_{k})=\frac{\sum_{i=1}^{q}w_{ik}f(x|\theta_{i})\pi_{i}}{\sum_{i=1}^{q}f(x|\theta_{i})\pi_{i}}$ because this is expectation of loss function $L(\theta_{i},a_{j})$ hence we sum over all $w_{ik}$'s times the posterior (probability of seeing $\theta_{j}$).
The Bayes rule $\delta_{B}=min_{k}r_{\pi}(a_{k})$.

Consider case $\Theta=\{ \theta_{0},\theta_{1} \}$ and $\mathcal{A}=\{ a_{0},a_{1} \}$ with $L(\theta,a)=1$ if $a=1,\theta=\theta_{0}$ and $L(\theta,a)=c$ if $a=0,\theta=\theta_{1}$ and $L(\theta,a)=0$ otherwise. $\pi_{0}+\pi_{1}=1$.
So $$
r_{\pi}(a_{k})=
\begin{cases}
\frac{cf(x|\theta_{1})\pi_{1}}{f(x|\theta_{1})\pi_{1}+f(x|\theta_{0})\pi_{0}} & k=0 \\
\frac{f(x|\theta_{0})\pi_{0}}{f(x|\theta_{1})\pi_{1}+f(x|\theta_{0})\pi_{0}} & k=1
\end{cases}
$$
So comparing these two we can cancel denominators and rearrange to have our Bayes rule:
$$
\delta_{B}=\begin{cases}
1 & \frac{f(x|\theta_{1})}{f(x|\theta_{0})}> \frac{\pi_{0}}{\pi_{1}} \frac{1}{c} \\
0 & \frac{f(x|\theta_{1})}{f(x|\theta_{0})}< \frac{\pi_{0}}{\pi_{1}} \frac{1}{c}
\end{cases}
$$


### Minimax
We are looking for a decision rule $\delta$ that minimizes not the average, but the maximum $\sup\limits_{\theta\in\Theta}R(\theta,\delta)$.
**Theorem**: Let $\delta^{*}$ be a decision rule such that $r=\sup\limits_{\Theta}R(\theta,\delta^{*})<\infty$ (finite supremum for decision rule). Also assume that if there is a prior $\pi^{*}$ so that $\delta^{*}$ is a Bayes rule with respect to $\pi^{*}$ and $\pi^{*}(R(\theta,\delta^{*})=r)=1$ i.e. the risk function is a constant with prior probability almost surely. Then $\delta^{*}$ is minimax.
>Note the way to think about this is that we have a decision rule $\delta^{*}$ that is a Bayes rule w.r.t. prior $\pi^{*}$ and $\delta^{*}$ has constant risk.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p)$ and $L(p,a)=(a-p)^{2}$ Recall at beginning we had weird example that $R\left(p, \frac{\left( \sum x_{i}+\frac{\sqrt{ n }}{2} \right)}{n+\sqrt{ n }} \right)=\frac{n}{4(n+\sqrt{ n })^{2}}$. This is a constant risk that doesn't depend on $p$ so the question is "is this a bayes rule with respect to any prior?" The answer is yes since $\delta_{3}=\frac{\left( \sum x_{i}+\sqrt{ \frac{n}{2} } \right)}{n+\sqrt{ n }}$ is a Bayes rule with respect to prior $B\left( \frac{\sqrt{ n }}{2}, \frac{\sqrt{ n }}{2} \right)$. Hence $\delta_{3}$ is minimax. 

Can we find a minimax for a different loss function $L(p,a)=\frac{(p-a)^{2}}{p(1-p)}$?
Approach: Can we find Bayes rule that has a flat risk? If we can't it doesn't mean minimax doesn't exist, but if we can find one we have proven one exists.
Hope Beta prior will work!
Recall $Beta(a,b)\implies\delta_{a,b}=\frac{\left( \sum x_{i}+a-1 \right)}{n+a+b-2}$. Is there $a,b$ so that the risk $R(p,\delta _{a,b})$ is constant?
Algebra is painful so skipping some steps:
$\mathbb{E}_{p} \frac{\left(\frac{\left( \sum x_{i}+a-1 \right)}{n+a+b-2}-p\right)^{2}}{p(1-p)}$ then add and subtract the mean $\frac{np+a-1}{n+a+b-2}$ to make algebra easier and at end of the day you are left with $=\frac{(a-1)^{2}-(2(a-1)(a+b-2)-n)p+((a+b-2)^{2}-n)p^{2}}{p(1-p)(a+b-2+n)^{2}}$. If we set $a=b=1$ then it simplifies to $\frac{1}{n}$ which is constant. The conclusion is that $\delta_{1,1}=\frac{\sum x_{i}}{n}$ is minimax for $L(p,a)=\frac{(p-a)^{2}}{p(1-p)}$.

>Note all Bayes Rules are admissible.

11/5
### Minimax Continued
$X\sim f(X|\theta),\theta\in\Theta,L(\theta,a)$ and $R(\theta,\delta)=\mathbb{E}_{\theta}L(\theta,\delta(X))$
$\delta$ is minimax if $\delta=\arg\min_{\delta}\sup\limits_{{\theta\in\Theta}}R(\theta,\delta)$
 **Theorem**: Let $\delta^{*}$ be decision rule and $r=\sup\limits_{\theta\in\Theta}R(\theta,\delta^{*})<\infty$. If there are priors $\pi_{k}$ so that $r_{k}=\inf\limits_{\delta}r_{\pi_{k}}(\delta)\to r$ as $k\to \infty$. Then $\delta^{*}$ is minimax.
 Proof: Let $\bar{\delta}$ be so that $\sup\limits_{\theta}R(\theta,\bar{\delta})=\bar{r}<r$. Compute $\bar{r}\geq r_{\pi_{k}}(\bar{\delta})\geq r_{k}\to r$ which is contradiction since $\bar{r}<r$.
>Comment: Take $\pi_{k}=\pi^{*}$ from last time. This new theorem implies the previous theorem.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$ with $\sigma^{2}$ known. Use squared loss $L(\mu,a)=(\mu-a)^{2}$. Find minimax.
Observation: Take $\bar{X}_{n}$ as decision rule then $R(\mu,\bar{X}_{n})=\mathbb{E}_{\mu}(\bar{X}_{n}-\mu)^{2}=\mathrm{Var}(\bar{X}_{n})=\frac{\sigma^{2}}{n}$ which doesn't depend on $\mu$ hence constant/flat. So hope to use previous theorem (from last class).
The problem is that we cannot find some prior that gives us $\bar{X}_{n}$. But our $r=R(\mu,\bar{X}_{n})$ so we want to converge to $r$.
Recall $\mu \sim N(\theta,\tau^{2})$ (normal prior) then the posterior is $\mu|X\sim N\left( \frac{\tau^{2}}{\tau^{2}+\frac{\sigma^{2}}{n}}\bar{X}_{n}+\frac{\frac{\sigma^{2}}{n}}{\tau^{2}+\frac{\sigma^{2}}{n}}\theta, \frac{1}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}} \right)$.
So Bayes Rule is posterior mean: $\mathbb{E}[\mu|X]=\frac{\tau^{2}}{\tau^{2}+\frac{\sigma^{2}}{n}}\bar{X}_{n}+\frac{\frac{\sigma^{2}}{n}}{\tau^{2}+\frac{\sigma^{2}}{n}}\theta$. So to get $\bar{X}_{n}$ we would need $\theta=0,\tau^{2}=\infty$. We cannot have $\tau^{2}=\infty$, but we can have a sequence that goes to $\infty$ (hence use the second theorem covered today). For example let $\pi_{k}\sim N(0,k)\implies\delta_{k}=\frac{k}{k+\frac{\sigma^{2}}{n}}\bar{X}_{n}$. Now how do we calculate $r_{k}$?
Recall $r_{k}=\mathbb{E}[L(\theta,\delta_{k})]=\mathbb{E}[\mathbb{E}(L(\theta,\delta_{k})|X)]=\int R_{\pi_{k}}(x,\delta _{k})m_{k}(x)dx$. Note that $r_{k}=r_{\pi_{k}}$ here because it is the Bayes Rule hence the minimum. **Look into this.** Alternatively $r_{k}=\mathbb{E}L(\theta,\delta_{k})=\mathbb{E}[\mathbb{E}(L(\theta,\delta_{k})|\mu)]=\int R(\theta,\delta_{k})\pi_{k}(\theta)d\theta$. We will call these two differing equalities routes 1 and 2.
So route 1 we have $R_{\pi_{k}}(x,\delta_{k})=\int(\mu-\delta_{k})^{2}\pi(\mu|x)d\mu=$ posterior variance because $\delta_{k}$ is the posterior mean hence $R_{\pi_{k}}(x,\delta_{k})=\mathbb{E}[\mu-\delta_{k}]^{2}=\mathrm{Var}(\mu|X)=\frac{1}{\frac{1}{\tau^{2}}+\frac{n}{\sigma^{2}}}$. This gives us route 1 continued to $=\int \frac{1}{\frac{1}{k}+\frac{n}{\sigma^{2}}}m_{k}(x)dx= \frac{1}{\frac{1}{k}+\frac{n}{\sigma^{2}}}\to \frac{\sigma^{2}}{n}$ as $k\to \infty$. Thus, $\bar{X}_{n}$ is minimax.

Continuing route 2 we have $R(\mu,\delta_{k})=\mathbb{E}_{\mu}\left( \frac{k}{k+\frac{\sigma^{2}}{n}}\bar{X}_{n}+\frac{\frac{\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}}\theta-\mu \right)^{2}=\mathbb{E}_{\mu}\left( \frac{k}{k+\frac{\sigma^{2}}{n}}(\bar{X}_{n}-\mu)+\frac{\frac{\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}}(\theta-\mu) \right)^{2}= \left(\frac{k}{k+\frac{\sigma^{2}}{n}}\right)^{2}\mathbb{E}[\bar{X}_{n}-\mu]^{2}+0+\left( \frac{\frac{\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}} \right)^{2}(\theta-\mu)^{2}$ (where cross term is 0 because $\mathbb{E}[\bar{X}_{n}-\mu]=0$) $=\frac{\sigma^{2}}{n}\left( \frac{k}{k+\frac{\sigma^{2}}{n}} \right)^{2}+(\mu-\theta)^{2}\left( \frac{\frac{\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}} \right)^{2}$. Note that all $\theta=0$.
So $r_{k}=\int R(\mu,\delta_{k})\pi_{k}(\mu)d\mu=\frac{\sigma^{2}}{n}\left( \frac{k}{k+\frac{\sigma^{2}}{n}} \right)^{2}+k\left( \frac{\frac{\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}} \right)^{2}=\frac{\frac{k\sigma^{2}}{n}}{k+\frac{\sigma^{2}}{n}}\to \frac{\sigma^{2}}{n}$ (where the second term comes from the fact that it is the prior variance)

### Common ways leading to decent estimators
Next we will look at common ways to get decent estimators. Whether or not they are the best estimators is to be determined.
1. Method of Moments (MoM) - easiest to use, doesn't always lead to great estimators
2. Maximum Likelihood Estimator (MLE) - typically better than MoM, but harder to find
3. Estimating equation (EE) - generalization of both of these
#### Method of Moments
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}f(x|\theta),\theta\in\Theta$. The $j$th moment is $M_{j}(\theta)=\mathbb{E}_{\theta}X^{j}$. There are also other types of moments like central moment $\mathbb{E}_{\theta}(X-\mathbb{E}X)^{j}$ which is central $j$th moment. Cumulants are also form of moments. In this class we will focus on $M_{j}(\theta)$, but anything we do for these moments we could do for other types of moments as well.
There are sample moments $\frac{1}{n}\sum x_{i}, \frac{1}{n}\sum x_{i}^{2},\dots$ i.e. the $j$th sample moment is $\frac{1}{n}\sum x^{j}_{i}$. SLLN tells us that our sample moments will converge a.s. to our moments $M_{j}(\theta)$: $\frac{1}{n}\sum x_{i}^{j}\to \mathbb{E}X^{j}$ a.s. by SLLN.
So the idea is estimator who equals theoretical moment with sample moment and solve for $\theta$.

Examples:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Exp(\lambda)$. Find MoM estimator of $\lambda$ ($\hat{\lambda}$).
$\mathbb{E}X=\frac{1}{\lambda}$. Method of moments rule says set $\bar{X}_{n}=\frac{1}{\hat{\lambda}}\implies\hat{\lambda}=\frac{1}{\bar{X}_{n}}=\frac{n}{\sum x_{i}}$.

$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}\Gamma(\alpha,\lambda)$
$\mathbb{E}X=\frac{\alpha}{\lambda}, \mathrm{Var}(X)=\frac{\alpha}{\lambda^{2}}\implies \mathbb{E}X^{2}=\frac{\alpha}{\lambda^{2}}+\frac{\alpha^{2}}{\lambda^{2}}=\frac{\alpha(\alpha+1)}{\lambda^{2}}$.
So $\bar{X}_{n}=\frac{\hat{\alpha}}{\hat{\lambda}},\bar{X}^{2}=\frac{\hat{\alpha}(\hat{\alpha}+1)}{\hat{\lambda}^{2}}$. Thus, $\hat{\alpha}=\bar{X}_{n}\hat{\lambda}\implies \frac{\bar{X}_{n}\hat{\lambda}(\bar{X}_{n}\hat{\lambda}+1)}{\hat{\lambda}^{2}}=\bar{X}^{2}\implies \hat{\lambda}^{2}(\bar{X}_{n})^{2}+\hat{\lambda}\bar{X}_{n}-\hat{\lambda}^{2}\bar{X}^{2}=0$. One solution is $\hat{\lambda}=0$, but we don't like that so we divide by $\hat{\lambda}$ and get $\hat{\lambda}=\frac{\bar{X}_{n}}{\bar{X}^{2}-(\bar{X}_{n})^{2}}\implies\hat{\alpha}=\frac{(\bar{X}_{n})^{2}}{\bar{X}^{2}-(\bar{X}_{n})^{2}}$.

11/10
Example (of when MoM fails):
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(0,\theta)$
MoM estimator of $\theta$: $\mathbb{E}X=\frac{\theta}{2}\implies \bar{X}_{n}=\frac{\theta}{2}\implies\hat{\theta}_{MoM}=2\bar{X}_{n}$.
$\mathrm{Var}(\hat{\theta}_{MoM})=4\mathrm{Var}(\bar{X}_{n})=\frac{4\mathrm{Var}(X)}{n}=\frac{\theta^{2}}{3n}$.
It turns out this estimator isn't very good because we know that we can improve our estimator by conditioning on minimal sufficient statistic (Rao-Blackwell). Recall $X_{(n)}$ is minimal sufficient (complete). Hence $\mathbb{E}[\hat{\theta}_{MoM}|X_{(n)}=m]=\mathbb{E}[2\bar{X}_{n}|X_{(n)}=m]=\frac{2}{n}\sum_{i=1}^{n}\mathbb{E}[X_{i}|X_{(n)}=m]=\frac{2}{n}\left[ m+\frac{(n-1)m}{2} \right]=\frac{n+1}{n}m$ since only one can be the maximum ($m$) and the other $(n-1)$ are not equal to maximum, hence are $U(0,m)$. Thus, $\mathbb{E}[\hat{\theta}_{MoM}|X_{(n)}]=\frac{n+1}{n}X_{(n)}$. So $\mathbb{E}[\hat{\theta}_{MoM}|X_{(n)}]$ is UMVUE of $\theta$. $\mathrm{Var}\left( \frac{n+1}{n}X_{(n)} \right)=\left( \frac{n+1}{n} \right)^{2}\mathrm{Var}(X_{(n)})=\left( \frac{n+1}{n} \right)^{2}\left( \frac{n}{n+2}\theta^{2}-\left( \frac{n}{n+1}\theta \right)^{2} \right)=\frac{(n+1)^{2}}{n^{2}} \frac{\theta^{2}n}{(n+2)(n+1)^{2}}=\frac{\theta^{2}}{(n+2)n}$.
$\mathbb{E}X_{(n)}^{2}=\int_{0}^{\theta}\frac{s^{2}ns^{n-1}}{\theta^{n}}=\frac{n}{n+2} \frac{s^{n+2}}{\theta^{n}}=\frac{n}{n+2}\theta^{2}$ which gives our result for variance above.
In conclusion, our Method of Moments estimator is not very good from a variance perspective because its denominator is only linear in $n$, but UMVUE is quadratic in $n$.

### Maximum Likelihood Estimator
$X\sim f(x|\theta),\theta\in\Theta$ density with respect to some measure $\mu$
**Definition (Likelihood)**: $L(\theta)=f(x|\theta)$ where $x$ is fixed and $\theta$ is variable i.e. we view our density as a function of $\theta$.
Log-likelihood is commonly used: $\ell(\theta)=\log L(\theta)$.
Likelihood as a measure of evidence: $L_{x}(\theta_{1})>L_{x}(\theta_{2})$ for some $x$ then we think that $\theta_{1}$ is favored over $\theta_{2}$ i.e. there is more evidence that $\theta_{1}$ generated our data $x$ than $\theta_{2}$.
If $X$ is discrete then $L_{x}(\theta)=P_{\theta}(X=x)$.
**Definition (MLE)**: Define my estimator as $\hat{\theta}_{MLE}=\arg\max_{\theta}\ell_{x}(\theta)=\arg\max_{\theta}L_{x}(\theta)$.
How to find MLE:
1. $\nabla_{\theta}\ell(\theta)=0$
2. Show this is a maximum

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Bernoulli(p),p\in(0,1)$
What is MLE of $p$?
$L_{x}(x|p)=\prod_{i=1}^{n}p^{x_{i}}(1-p)^{1-x_{i}}=p^{\sum x_{i}}(1-p)^{n-\sum x_{i}}\implies\ell(p)=\sum x_{i}\log p+\left( n-\sum x_{i} \right)\log (1-p)\implies \frac{\partial}{\partial p}\ell(p)=\frac{\left( \sum x_{i} \right)}{p}- \frac{n-\sum x_{i}}{1-p}=0\implies \hat{p}=\frac{1}{n}\sum x_{i}$. Notice there is only one $p$ where $\frac{\partial}{\partial p}\ell(p)=0$ hence $\ell(p)\to -\infty$ if $p\to0$ or 1.
What if $p\in\left[ \frac{1}{2},1 \right)$? Now $$\hat{p}=\begin{cases}
\bar{X}_{n} & \text{if }\bar{X}>\frac{1}{2} \\
\frac{1}{2} & \text{if } \bar{X}\leq\frac{1}{2}
\end{cases}$$
Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}U(0,\theta)$
$f(x|\theta)=\prod_{i=1}^{n} \frac{1}{\theta}\mathbb{I}_{(0,\theta)}(x_{i})=\frac{1}{\theta^{n}}\mathbb{I}_{(0,\theta)}(x_{(n)})\mathbb{I}_{(0,\infty)}(x_{(1)})$.
$\hat{\theta}_{MLE}=x_{(n)}$. Note sure why, there is graph on pic on phone 11/10 10:28.
Basically if $\theta<x_{(n)}$ then $f(x|\theta)=L(\theta)=0$ but if $\theta>x_{(n)}$ then $L(\theta)$ is decreasing in $\theta$ hence the maximum is at $x_{(n)}=\theta$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\eta)$ what is MLE for $(\mu,\eta)$?
$f(x|\theta)=\frac{1}{\sqrt{2\pi \eta}} \exp\left(-\frac{(x-\mu)^2}{2\eta}\right)$ so our $\frac{\partial}{\partial \mu}\ell(\mu,\eta)=\frac{\sum_{i=1}^{n}(x_{i}-\mu)}{\eta}$ and $\frac{\partial}{\partial \eta}\ell(\mu,\eta)=-\frac{n}{2} \frac{1}{\eta}+ \frac{\sum(x_{i}-\mu)^{2}}{2\eta^{2}}$. We immediately see from first equation that $\hat{\mu}=\frac{1}{n}\sum x_{i}$ and plug this into second equation to get $\hat{\eta}= \frac{\sum(x_{i}-\bar{x}_{n})^{2}}{n}$.

Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}\theta+Beta(a,1)$ for $\theta\in \mathbb{R},a>0$ (location shifted beta).
$f(x|\theta,a)=a(x-\theta)^{a-1}\mathbb{I}_{(\theta,\theta+1)}(x)$ hence our log likelihood is $\ell(\theta,a)=n\log a+(a-1)\sum_{i=1}^{n}\log(x_{i}-\theta)+\log \mathbb{I}_{(\theta,\theta+1)}(x_{(1)})+\log \mathbb{I}_{(\theta,\theta+1)}(x_{(n)})$.
Maximize:
1. For each $\theta$ such that $\theta\leq x_{(1)}<x_{(n)}\leq\theta+1$ we maximize for $a$.
	$\frac{\partial}{\partial a}\ell(\theta,a)=\frac{n}{a}+\sum_{i=1}^{n}\log(x_{i}-\theta)=0\implies \hat{a}=-\frac{n}{\sum_{i=1}^{n}\log(x_{i}-\theta)}$.
2. Now we need to maximize $L(\theta,\hat{a})=\hat{a}^{n}\prod_{i=1}^{n}(x_{i}-\theta)^{\hat{a}-1}\mathbb{I}_{(\theta,\theta+1)}(x_{(n)})\mathbb{I}_{(\theta,\theta+1)}(x_{(1)})$. This beast is actually monotone (increasing) in $\theta$ which you can see by plugging in $\hat{a}$ and analytically looking at what happens as $\theta$ increases. Hence our maximum is $\hat{\theta}=x_{(1)}$. However, this would imply that one of the $\log(x_{i}-\theta)=\log0=-\infty$. I.e. $\hat{\theta}=x_{(1)}\implies \hat{a}=\infty\implies$ there is no MLE.

11/12
Example:
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}\theta+Beta(a,1)$ with $\theta\in \mathbb{R},\;a>0$.
$f(x|\theta,a)=a(x-\theta)^{a-1}\mathbb{I}_{(\theta,\theta+1)}(x)$
$\ell(\theta,a)=n\log a+(a-1)\sum_{i=1}^{n}\log(x_{i}-\theta)+\sum_{i=1}^{n}\log\mathbb{I}_{(\theta,\theta+1)}(x_{i})$ where the last term is $\log 1=0$ when $x_{(n)}-1<\theta<x_{(1)}$ (and $-\infty$ otherwise).

11/12
#### Neyman-Scott Problem
$X_{ij}\sim N(\mu_{i},\sigma^{2})$ for $i=1,\dots,n$ and $j=1,2$, all independent. Let $\eta=\sigma^{2}$.
Find the MLE:
$L(\mu_{1},\dots,\mu_{n},\eta)=\prod_{i=1}^{n}\frac{1}{2\pi\eta}\exp\left( -\frac{(x_{i1}-\mu_{i})^{2}}{2\eta}-\frac{(x_{i2}-\mu_{i})^{2}}{2\eta} \right)$
$\ell(\mu_{1},\dots,\mu_{n},\eta)=-n\log(2\pi)-n\log\eta-\sum_{i=1}^{n}\frac{(x_{i1}-\mu_{i})^{2}}{2\eta}-\sum_{i=1}^{n}\frac{(x_{i2}-\mu_{i})^{2}}{2\eta}$
$\frac{\partial}{\partial\mu_{j}}\ell(\mu_{1},\dots,\mu_{n},\eta)=\frac{x_{j1}-\mu_{j}}{\eta}+\frac{x_{j2}-\mu_{j}}{\eta}=0\implies\hat{\mu}_{j}=\frac{x_{j1}+x_{j2}}{2}$
$\frac{\partial}{\partial\eta}\ell(\mu_{1},\dots,\mu_{n},\eta)=-\frac{n}{\eta}+\sum_{i=1}^{n}\left[ \frac{(x_{i1}-\mu_{i})^{2}}{2\eta^{2}}+\frac{(x_{i2}-\mu_{i})^{2}}{2\eta^{2}} \right]=0\implies\hat{\eta}=\frac{1}{n}\sum_{i=1}^{n}\frac{\left( x_{i1}-\frac{x_{i1}+x_{i2}}{2} \right)^{2}+\left( x_{i2}-\frac{x_{i1}+x_{i2}}{2} \right)^{2}}{2}$
Since $x_{i1}-\frac{x_{i1}+x_{i2}}{2}=\frac{x_{i1}-x_{i2}}{2}=-\left( x_{i2}-\frac{x_{i1}+x_{i2}}{2} \right)$, this simplifies to
$\hat{\eta}=\frac{1}{4n}\sum_{i=1}^{n}(x_{i1}-x_{i2})^{2}$ ← this estimator is **bad**
$\mathbb{E}\hat{\eta}=\frac{1}{4n}\sum_{i=1}^{n}\mathbb{E}(X_{i1}-X_{i2})^{2}=\frac{1}{4n}\cdot n\cdot 2\sigma^{2}=\frac{\sigma^{2}}{2}$ since $X_{i1}-X_{i2}\sim N(0,2\sigma^{2})$.
$\mathrm{Var}\,\hat{\eta}=\frac{1}{16n^{2}}\cdot n\cdot 2(2\sigma^{2})^{2}=\frac{\sigma^{4}}{2n}$ since $(X_{i1}-X_{i2})^{2}=2\sigma^{2}Z^{2}$ with $Z^{2}\sim\chi^{2}_{1}$ and $\mathrm{Var}(\chi^{2}_{1})=2$.

>So $\hat{\eta}$ concentrates around $\frac{\sigma^{2}}{2}$, not $\sigma^{2}$. Since $\mathrm{Var}\,\hat{\eta}\to 0$, we get $\hat{\eta}\to\frac{\sigma^{2}}{2}$ in probability, i.e. the MLE is inconsistent. The number of nuisance parameters $\mu_{i}$ grows with $n$, so we never have more than 2 observations per $\mu_{i}$.

#### Estimating Equations
Consider $\Psi:\mathcal{X}\times\Theta\to\mathbb{R}^{d}$ where $\Theta\subseteq\mathbb{R}^{d}$.
Define $V(\theta_{0},\theta)=\mathbb{E}_{\theta_{0}}\Psi(X,\theta)$.
Assume $V(\theta_{0},\theta)=0$ iff $\theta_{0}=\theta$.
Define the estimator $\hat{\theta}$ by solving $\Psi(x,\hat{\theta})=0$.
Notice this generalizes MoM by setting
$$
\Psi(x,\theta)=\begin{pmatrix}
\frac{1}{n}\sum x_{i} \\ \vdots \\ \frac{1}{n}\sum x_{i}^{d}
\end{pmatrix}-\begin{pmatrix}
\mathbb{E}_{\theta}X_{1} \\ \vdots \\ \mathbb{E}_{\theta}X_{1}^{d}
\end{pmatrix}
$$
$\boxed{\Psi(x,\theta)=\varphi(x)-\mathbb{E}_{\theta}\varphi(X)}$ ← a more general MoM

Example (MLE as an estimating equation):
$\Psi(x,\theta)=\nabla_{\theta}\log f(x|\theta)$ (the score)
Recall KL divergence: $KL(P\|Q)=\int\log\frac{p}{q}\,dP\geq 0$, and we've shown that $KL(P\|Q)=0$ iff $P=Q$.
Consider $\log\frac{f(x|\theta)}{f(x|\theta_{0})}$. Then
$-KL(P_{\theta_{0}}\|P_{\theta})=\int\log\frac{f(x|\theta)}{f(x|\theta_{0})}f(x|\theta_{0})\,dx\leq 0$, which is maximized (equal to 0) iff $\theta=\theta_{0}$ (assuming identifiability).
Hence
$0=\nabla_{\theta}\left[ -KL(P_{\theta_{0}}\|P_{\theta}) \right]\Big|_{\theta=\theta_{0}}=\nabla_{\theta}\int\log\frac{f(x|\theta)}{f(x|\theta_{0})}f(x|\theta_{0})\,dx\,\Big|_{\theta=\theta_{0}}=\int\Psi(x,\theta_{0})f(x|\theta_{0})\,dx=\mathbb{E}_{\theta_{0}}\Psi(X,\theta_{0})$
where swapping $\nabla_{\theta}$ and $\int$ uses regularity assumptions. So $V(\theta_{0},\theta_{0})=0$, i.e. the score has mean zero at the true parameter.

**Recipe**:
In practice $\Psi$ is usually built as an average of a per-observation function $\psi$:
$$
\Psi(x,\theta)=\frac{1}{n}\sum_{i=1}^{n}\psi(x_{i},\theta)
$$
>Note $x=(x_{1},\dots,x_{n})$ is the *whole sample*, so $\Psi(x,\hat{\theta})=0$ is $d$ equations in $d$ unknowns (one per entry of $\Psi$), **not** one equation per observation. We do not need $\psi(x_{i},\hat{\theta})=0$ for each $i$ (e.g. $x_{i}-\frac{1}{\hat{\lambda}}=0\;\forall i$ would force all $x_{i}$ to be equal). Positive and negative terms cancel in the average.

1. Choose $\psi$.
2. Check: $V(\theta_{0},\theta)=\mathbb{E}_{\theta_{0}}\psi(X,\theta)=0$ iff $\theta=\theta_{0}$.
3. Solve: $\frac{1}{n}\sum_{i=1}^{n}\psi(x_{i},\hat{\theta})=0$.

There are two different "$=0$" statements and they play different roles:
- $V(\theta_{0},\theta)=0$ iff $\theta=\theta_{0}$: an *assumption/property* we check when designing $\Psi$ (population level; involves the unknown $\theta_{0}$ so we can't compute it). It guarantees $\Psi$ targets the right parameter.
- $\Psi(x,\hat{\theta})=0$: the *estimator*. This is the equation we actually solve using the observed data.

Why it works: by SLLN, $\frac{1}{n}\sum_{i=1}^{n}\psi(X_{i},\theta)\to \mathbb{E}_{\theta_{0}}\psi(X,\theta)=V(\theta_{0},\theta)$ a.s. for each $\theta$. So the data equation is a noisy version of $V(\theta_{0},\cdot)=0$, whose only root is $\theta_{0}$. Hence the root $\hat{\theta}$ of the data equation should land near $\theta_{0}$.

Example (MoM as EE):
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Exp(\lambda)$.
1. $\psi(x,\lambda)=x-\frac{1}{\lambda}$ (boxed form with $\varphi(x)=x$)
2. $V(\lambda_{0},\lambda)=\mathbb{E}_{\lambda_{0}}X-\frac{1}{\lambda}=\frac{1}{\lambda_{0}}-\frac{1}{\lambda}=0$ iff $\lambda=\lambda_{0}$ ✓
3. $\frac{1}{n}\sum_{i=1}^{n}\left( x_{i}-\frac{1}{\hat{\lambda}} \right)=0\implies \hat{\lambda}=\frac{1}{\bar{X}_{n}}$
This is exactly the MoM estimator. In general MoM is this recipe with $\psi(x,\theta)=x^{j}-\mathbb{E}_{\theta}X^{j}$.

Example (same model, two choices of $\psi$: MoM vs MLE):
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Beta(\theta,1)$, i.e. $f(x|\theta)=\theta x^{\theta-1}\mathbb{I}_{(0,1)}(x)$.
Choice A ($\varphi(x)=x$, MoM):
1. $\mathbb{E}_{\theta}X=\frac{\theta}{\theta+1}$ so $\psi(x,\theta)=x-\frac{\theta}{\theta+1}$
2. $V(\theta_{0},\theta)=\frac{\theta_{0}}{\theta_{0}+1}-\frac{\theta}{\theta+1}=0$ iff $\theta=\theta_{0}$ since $\frac{\theta}{\theta+1}$ is strictly increasing ✓
3. $\bar{X}_{n}=\frac{\hat{\theta}}{\hat{\theta}+1}\implies \hat{\theta}_{MM}=\frac{\bar{X}_{n}}{1-\bar{X}_{n}}$

Choice B (score, MLE):
1. $\log f(x|\theta)=\log\theta+(\theta-1)\log x$ so $\psi(x,\theta)=\nabla_{\theta}\log f(x|\theta)=\frac{1}{\theta}+\log x$
2. $-\log X\sim Exp(\theta)$ since $\mathbb{P}(-\log X>t)=\mathbb{P}(X<e^{-t})=e^{-\theta t}$, so $\mathbb{E}_{\theta_{0}}\log X=-\frac{1}{\theta_{0}}$ and $V(\theta_{0},\theta)=\frac{1}{\theta}-\frac{1}{\theta_{0}}=0$ iff $\theta=\theta_{0}$ ✓
3. $\frac{1}{\hat{\theta}}+\frac{1}{n}\sum_{i=1}^{n}\log x_{i}=0\implies \hat{\theta}_{MLE}=\frac{-n}{\sum_{i=1}^{n}\log x_{i}}$
>Both are valid EEs for the same $\theta$ but give different estimators. Choice B is the boxed form with $\varphi(x)=\log x$, i.e. here the MLE *is* a method of moments on $\log X$. This is because $Beta(\theta,1)$ is an exponential family with $T(x)=\log x$. For full rank exponential families the score equation is always $\frac{1}{n}\sum T(x_{i})=\mathbb{E}_{\theta}T(X)$.

Example (vector valued $\psi$):
$X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$ with $\theta=(\mu,\sigma^{2})$, so $d=2$.
1. 
$$
\psi(x,\theta)=\begin{pmatrix}
x-\mu \\
(x-\mu)^{2}-\sigma^{2}
\end{pmatrix}
$$
2. Writing $(X-\mu)^{2}=((X-\mu_{0})+(\mu_{0}-\mu))^{2}$,
$$
V(\theta_{0},\theta)=\begin{pmatrix}
\mu_{0}-\mu \\
\sigma_{0}^{2}+(\mu_{0}-\mu)^{2}-\sigma^{2}
\end{pmatrix}
$$
The first entry is $0$ iff $\mu=\mu_{0}$, and then the second is $0$ iff $\sigma^{2}=\sigma_{0}^{2}$ ✓
3. The first equation gives $\hat{\mu}=\bar{X}_{n}$. Plugging into the second gives $\hat{\sigma}^{2}=\frac{1}{n}\sum_{i=1}^{n}(x_{i}-\bar{X}_{n})^{2}$.
>Need $d$ equations for $d$ unknowns, which is why $\Psi:\mathcal{X}\times\Theta\to \mathbb{R}^{d}$.

Example (neither MoM nor MLE: the median):
Let $\theta$ be the median of a continuous distribution with strictly increasing CDF $F_{\theta_{0}}$.
1. $\psi(x,\theta)=\mathbb{I}(x\leq\theta)-\frac{1}{2}$
2. $V(\theta_{0},\theta)=\mathbb{P}_{\theta_{0}}(X\leq\theta)-\frac{1}{2}=0$ iff $\theta$ is the true median ✓
3. $\frac{1}{n}\sum_{i=1}^{n}\mathbb{I}(x_{i}\leq\hat{\theta})=\frac{1}{2}\implies\hat{\theta}=$ sample median (since $\psi$ jumps, we may not hit $0$ exactly, so we take where it crosses $0$)
>For $N(\theta,1)$, both $\psi=x-\theta$ (giving $\bar{X}_{n}$) and $\psi=\mathbb{I}(x\leq\theta)-\frac{1}{2}$ (giving the median) are valid EEs for $\theta$. There are many valid $\psi$'s and we choose based on efficiency, robustness, convenience, etc.

Example (Neyman-Scott revisited: why the condition matters):
Plugging $\hat{\mu}_{i}=\frac{x_{i1}+x_{i2}}{2}$ into the $\eta$ score gives $\Psi(\eta)=-\frac{n}{\eta}+\sum_{i=1}^{n}\frac{(x_{i1}-x_{i2})^{2}}{4\eta^{2}}$.
Check at the true value $\eta=\sigma^{2}$ using $\mathbb{E}(X_{i1}-X_{i2})^{2}=2\sigma^{2}$:
$\mathbb{E}\Psi(\sigma^{2})=-\frac{n}{\sigma^{2}}+\frac{n\cdot 2\sigma^{2}}{4\sigma^{4}}=-\frac{n}{2\sigma^{2}}\neq 0$ ✗
The condition fails! Solving $\mathbb{E}\Psi(\eta)=-\frac{n}{\eta}+\frac{n\sigma^{2}}{2\eta^{2}}=0$ gives $\eta=\frac{\sigma^{2}}{2}$, exactly where $\hat{\eta}$ concentrates. The MLE converges to the root of the wrong expected equation.
Fix: choose a $\psi$ that satisfies the condition.
1. $\psi_{i}(\eta)=\frac{(x_{i1}-x_{i2})^{2}}{2}-\eta$
2. $\mathbb{E}\psi_{i}(\eta)=\sigma^{2}-\eta=0$ iff $\eta=\sigma^{2}$ ✓
3. $\hat{\eta}=\frac{1}{2n}\sum_{i=1}^{n}(x_{i1}-x_{i2})^{2}$, which is unbiased and consistent (twice the MLE)
>An EE is only as good as its "mean zero only at the truth" property. When it holds we get a sensible (consistent) estimator; when it breaks, the estimator converges to the wrong thing.

Exercise: $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Poisson(\lambda)$. Use $\varphi(x)=\mathbb{I}(x=0)$ in $\psi(x,\lambda)=\varphi(x)-\mathbb{E}_{\lambda}\varphi(X)$ to find an estimator of $\lambda$. When does it break?

### James-Stein Estimator
$X=(X_{1},\dots,X_{d})^{T}\sim N(\mu,I_{d})$, i.e. $X_{i}\sim N(\mu_{i},1)$, all independent.
MLE: $\hat{\mu}=X$ (exercise: check this)

Tangent (ignore for this problem): if the parameter of interest is $\theta=\|\mu\|^{2}=\sum_{i=1}^{d}\mu_{i}^{2}$, the MLE has the plug-in property $\hat{\theta}_{MLE}=\|X\|^{2}$.
>Note: $\|X\|^{2}$ is *not* admissible for $\|\mu\|^{2}$. Since $\mathbb{E}_{\mu}\|X\|^{2}=\|\mu\|^{2}+d$, the estimator $\|X\|^{2}-d$ has the same variance with no bias, so it has strictly smaller risk.

Is $X$ good? Admissible?
Charles Stein proved: if $d\leq 2$, then $X$ is admissible for $\mu$ under the loss below.

Consider $L(\mu,a)=\|\mu-a\|^{2}=\sum_{i=1}^{d}(\mu_{i}-a_{i})^{2}$.
Q: What happens for $d\geq 3$?
$R(\mu,X)=\mathbb{E}_{\mu}\|X-\mu\|^{2}=\sum_{i=1}^{d}\mathbb{E}_{\mu}(X_{i}-\mu_{i})^{2}=d$
Q: Can we do better? Consider
$\delta_{a}(x)=\left( 1-\frac{a}{\|x\|^{2}} \right)x$ and its risk $R(\mu,\delta_{a})$ $(\star)$

**Stein's Identity**: $\mathbb{E}\left[ (Z-\theta)g(Z)-g'(Z) \right]=0$ (for all absolutely continuous $g$ with $\mathbb{E}|g'(Z)|<\infty$) iff $Z\sim N(\theta,1)$.
Proof:
($\Leftarrow$): Notice $\frac{d}{dz}\frac{1}{\sqrt{2\pi}}e^{-\frac{(z-\theta)^{2}}{2}}=-(z-\theta)\frac{1}{\sqrt{2\pi}}e^{-\frac{(z-\theta)^{2}}{2}}$. So integrating by parts,
$\int_{-\infty}^{\infty}g(z)(z-\theta)\frac{1}{\sqrt{2\pi}}e^{-\frac{(z-\theta)^{2}}{2}}dz=\int_{-\infty}^{\infty}g'(z)\frac{1}{\sqrt{2\pi}}e^{-\frac{(z-\theta)^{2}}{2}}dz-\underbrace{\left[ g(z)\frac{1}{\sqrt{2\pi}}e^{-\frac{(z-\theta)^{2}}{2}} \right]_{-\infty}^{\infty}}_{=0}$
i.e. $\mathbb{E}[(Z-\theta)g(Z)]=\mathbb{E}[g'(Z)]$.
($\Rightarrow$): not going to prove.

Back to $(\star)$:
$$
R(\mu,\delta_{a})=\mathbb{E}_{\mu}\left\| \left( 1-\frac{a}{\|X\|^{2}} \right)X-\mu \right\|^{2}=\mathbb{E}_{\mu}\|X-\mu\|^{2}+\underbrace{\mathbb{E}_{\mu}\left\| \frac{a}{\|X\|^{2}}X \right\|^{2}}_{=a^{2}\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}}-2a\sum_{i=1}^{d}\mathbb{E}_{\mu}(X_{i}-\mu_{i})\frac{X_{i}}{\|X\|^{2}}
$$
Using Stein's identity on each coordinate ($g(x_{i})=\frac{x_{i}}{\|x\|^{2}}$ with the other coordinates held fixed, i.e. condition on $X_{-i}$):
$R(\mu,\delta_{a})=d+a^{2}\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}-2a\sum_{i=1}^{d}\mathbb{E}_{\mu}\left[ \frac{\partial}{\partial x_{i}}\frac{x_{i}}{\|x\|^{2}}\Big|_{x=X} \right]$
where $\frac{\partial}{\partial x_{i}}\frac{x_{i}}{\|x\|^{2}}=\frac{\partial}{\partial x_{i}}\frac{x_{i}}{\sum_{j}x_{j}^{2}}=\frac{1}{\|x\|^{2}}-\frac{2x_{i}^{2}}{\|x\|^{4}}$. Plugging back in, $\sum_{i=1}^{d}\left( \frac{1}{\|x\|^{2}}-\frac{2x_{i}^{2}}{\|x\|^{4}} \right)=\frac{d}{\|x\|^{2}}-\frac{2\|x\|^{2}}{\|x\|^{4}}=\frac{d-2}{\|x\|^{2}}$, so
$R(\mu,\delta_{a})=d+a^{2}\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}-2a(d-2)\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}=d+\left( a^{2}-2(d-2)a \right)\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}$

Notice: as long as $\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}<\infty$, this is minimized at $a=d-2$.
Also, $\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}\leq\mathbb{E}_{0}\frac{1}{\|X\|^{2}}$ (since $\|X\|^{2}$ is stochastically smallest at $\mu=0$ and $\frac{1}{s}$ is decreasing). Under $\mu=0$, $\|X\|^{2}\sim\chi^{2}_{d}=\Gamma\left( \frac{d}{2},\frac{1}{2} \right)$ (shape, rate), so
$\mathbb{E}_{0}\frac{1}{\|X\|^{2}}=\int_{0}^{\infty}\frac{1}{s}\frac{s^{d/2-1}e^{-s/2}}{2^{d/2}\Gamma(d/2)}ds=\frac{2^{d/2-1}\Gamma\left( \frac{d}{2}-1 \right)}{2^{d/2}\Gamma\left( \frac{d}{2} \right)}=\frac{1}{2\left( \frac{d}{2}-1 \right)}=\frac{1}{d-2}$
↳ finite when $d\geq 3$.

$R(0,\delta_{d-2})=d-\frac{(d-2)^{2}}{d-2}=2$

>The risk depends on $\mu$ only through $\|\mu\|$, and $R(\mu,\delta_{d-2})=d-(d-2)^{2}\mathbb{E}_{\mu}\frac{1}{\|X\|^{2}}<d$ for every $\mu$. So $\delta_{d-2}$ dominates $X$, which means $X$ is inadmissible for $d\geq 3$. The risk goes to $d$ as $\|\mu\|\to\infty$, but at $\mu=0$ the risk is only $2$.

11/17
### James-Stein Estimator
$X\sim N(\mu,I_{a})$, $X_{i}\sim N(\mu, 1)$ independent
Estimate of $\mu$ under loss function $L(\mu,a)=||\mu-a||^{2}=\sum(\mu_{i}-a_{i})^{2}$ and $\delta_{a}=X\left( 1-\frac{a}{||X||^{2}} \right)$. If $d\geq3$ then $R(\mu,\delta_{a})$ is minimized for $a=d-2$.
$d=R(\mu,X)>R\left( \mu,\left( 1-\frac{d-2}{||X||^{2}} \right)X \right)$.
The MLE $X$ is not admissible.
Comment: $\left( 1-\frac{d-2}{||X||^{2}} \right)_{+}X$ is better but Berger (1978) showed this is also not admissible.

#### Bayesian Point of View
Set $\mu_{1},\dots,\mu_{d}\overset{\text{iid}}{\sim}N(0,\tau^{2})$ (prior)
Posterior distribution: $\mu_{i}|X\sim N\left( \frac{\tau^{2}}{\tau^{2}+1}X_{i}, \frac{\tau^{2}}{\tau^{2}+1} \right)$ hence $\mu|X\sim N\left( \frac{\tau^{2}}{\tau^{2}+1}X, \frac{\tau^{2}}{\tau^{2}+1}I \right)$
Since we are under squared loss our Bayes rule is posterior mean: $\frac{\tau^{2}}{\tau^{2}+1}X=\left( 1- \frac{1}{\tau^{2}+1} \right)X$
Natural question is how to pick $\tau^{2}$? Before looking at this, lets look at risk function if Bayes rule.
$R\left( \mu, \frac{\tau^{2}}{\tau^{2}+1}X \right)=\mathbb{E}_{\mu}||\mu- \frac{\tau^{2}}{\tau^{2}+1}X ||^{2}=\mathbb{E}_{\mu}|| \frac{\tau^{2}}{\tau^{2}+1}(X-\mu)+\frac{1}{\tau^{2}+1}\mu||^{2}=\left( \frac{\tau^{2}}{\tau^{2}+1} \right)^{2}d+||\mu||^{2}\left( \frac{1}{\tau^{2}+1} \right)^{2}$
From here Bayes risk $r_{N(0,\tau^{2})}\left( \frac{\tau^{2}}{\tau^{2}+1}X \right)=\left( \frac{\tau^{2}}{\tau^{2}+1} \right)^{2}d+\frac{1}{(\tau^{2}+1)^{2}}\mathbb{E}_{N(0,\tau^{2})}||\mu||^{2}=d \frac{\tau^{4}+\tau^{2}}{(\tau^{2}+1)^{2}}=\frac{d\tau^{2}}{\tau^{2}+1}$. Note this goes to $d$ as $\tau\to \infty$. Recall $R(\mu,X)=d$ hence $X$ is minimax (since we have sequence of priors that converge; sequence of priors theorem).
>Note: the fact something is minimax does not imply it is admissible

Back to how to pick $\tau^{2}$. Concept very useful for applied, not necessarily for stat theory: empirical bayes. Pick some $\tau^{2}$ estimated from the data. Complete no no from Bayesian point of view, but at the same time you get good answers from it. 

#### Empirical Bayes
$X\sim f(x|\theta)$ and $\theta \sim \pi(\theta|\eta)$ where $\eta$ are some hyperparameters
>Note: Suppose $\theta=(\mu,\zeta)$ and the target of interest is $\mu$, but $\zeta$ is still part of what governs the data hence $\zeta$ is a **nuisance parameter**. A hyperparameter is a fixed external parameter that governs the parameter. Hence nuisance and hyperparameters are different.

Two ways to approach hyperparameter: have a prior on it, "hyperprior" or empirical bayes which is pick $\eta$ based on the data.
We can integrate out theta to get a marginal of $x|\eta$: $\int f(x|\theta)\pi(\theta|\eta)d\theta=m(x|\eta)$ and then take some estimator of $\hat{\eta}$ (MLE, MoM, etc.).

Recalling our example with $X_{i}\sim N(\mu_{i},1)$ independent and $\mu_{i}\overset{\text{iid}}{\sim}N(0,\tau^{2})$. Then $f(x|\mu)\pi(\mu|\tau^{2})=\prod_{i=1}^{d} \frac{1}{\sqrt{ 2\pi }}\exp\left( -\frac{(x_{i}-\mu_{i})^{2}}{2} \right) \frac{1}{\sqrt{ 2\pi \tau^{2} }}\exp\left( -\frac{\mu^{2}}{2\tau^{2}} \right)$. 
Note that $X_{i}=\mu_{i}+Z_{i}$ where $Z_{i}\overset{\text{iid}}{\sim} N(0,1)$. Similarly $\mu_{i}\sim \tau U_{i}$ where $U_{i}\overset{\text{iid}}{\sim}N(0,1)$. Hence $X_{i}=\tau U_{i}+Z_{i}\sim N(0,\tau^{2}+1)$ from adding two normals (we integrated $\mu$ out; conditional on $\tau^{2}$ now). So call $\sigma^{2}:=\tau^{2}+1$ then we know the MLE $\hat{\sigma}^{2}=\frac{1}{d}\sum x_{i}^{2}$. There are other estimators: $\widehat{\tau^{2}+1}=\frac{1}{d-2}||X||^{2}$.
Recall $\frac{\tau^{2}}{\tau^{2}+1}X=\left( 1-\frac{1}{\tau^{2}+1} \right)X$. My empirical bayes estimator: $\left( 1-\frac{d-2}{||X||^{2}} \right)X$.

## Hypothesis Testing
The idea is we have some subset $\Theta_{0}\subset\Theta$ of our parameter space and we have $H_{0}:\theta\in\Theta_{0}$ and $H_{1}:\theta\in\Theta_{1}$. Very often $\Theta_{1}=\Theta_{0}^{c}$,but not always.
We look at it differently than pure decision theory (i.e. $\mathcal{A=\{ 0,1 \}}$ as this results in a classification type test). We have if $H_{0}$ is true and $\delta=0$ or $H_{1}$ true and $\delta=1$ then correct decision and if $H_{0}$ true, $\delta=1$ then type 1 error and if  $H_{1}$ true, $\delta=0$ then type 2. For decision theory these errors would all be treated equally.
For classical hypothesis testing, there is an asymmetry: the goal is guaranteed control over Type 1 error.
Remember $\delta(X)$ is my decision rule:
$$
\delta(X)=\begin{cases}
1 & \text{reject }H_{0} \\
0 & \text{do not reject }H_{0}
\end{cases}
$$
$\beta(\theta)=\mathbb{E}_{\theta}\delta(X)=\mathbb{P}_{\theta}(\delta(X)=1)$ is called the power function (i.e. probability that we reject the null if $\theta$ is the true parameter). We desire $\beta(\theta)$ small if $\theta\in\Theta_{0}$ and we want $\beta(\theta)$ large if $\theta\in\Theta_{1}$.

**Definition (Level)**: $\delta(X)$ is level $\alpha$ test for $H_{0}:\theta\in\Theta_{0}$ if $\beta(\theta)\leq\alpha,\forall\theta\in\Theta_{0}$
**Definition (Size)**: $\delta(X)$ is a size $\alpha$ test for $H_{0}:\theta\in\Theta_{0}$ if $\alpha=\sup\limits_{\Theta_{0}}\beta(\theta)$.
>[!tip] Hence any size $\alpha$ test is level $\alpha$, but not every level $\alpha$ test is size $\alpha$.

### Unbiased Test
**Definition**: A test is unbiased if $\sup\limits_{\Theta_{0}}\beta(\theta)\leq \inf\limits_{\Theta_{1}}\beta(\theta)$
Nothing changes if $\delta(X)\in[0,1]$, just the interpretation changes. If $\delta(X)\in(0,1)$ then we reject with that probability, sometimes called a randomized test. Very useless for practical reasons, useful for theoretical reasons.

# STOR 654 — HW10 Takeaways

## 1. Averaging out auxiliary randomness (Rao–Blackwell)
- If $T$ uses extra randomness $U$ independent of the data and $\delta(\mathbf{X}) = E(T \mid \mathbf{X})$, then for any constant target $\mu$:
$$E\big[(T-\mu)^2\big] = E\big[\operatorname{Var}(T \mid \mathbf{X})\big] + E\big[(\delta(\mathbf{X})-\mu)^2\big]$$
- Proof: $W = T - \mu$, then $E[W^2] = E[\operatorname{Var}(W\mid\mathbf{X})] + E[(E[W\mid\mathbf{X}])^2]$. Or: write $T-\mu = (T-\delta)+(\delta-\mu)$; the cross term vanishes because $E[T-\delta \mid \mathbf{X}] = 0$.
- Works even when $T$ is **biased**, since bias never enters.
- **Equal means $\not\Rightarrow$ equal risk.** MSE $= \operatorname{Var} + \text{bias}^2$ is not linear in the estimator. $E[T] = E[\delta]$ only says the biases match; the risk gap is $\operatorname{Var}(T) - \operatorname{Var}(\delta) = E[\operatorname{Var}(T\mid\mathbf{X})] \ge 0$.
- Adding a constant never changes variance: $\operatorname{Var}(aZ+b) = a^2\operatorname{Var}(Z)$.
- HW10 1(b): $\delta(\mathbf{X}) = \dfrac{\sum X_i + \sqrt{n}/2}{n+\sqrt{n}}$ and
$$R(P,\delta) = \frac{(\mu-\tfrac12)^2 + \sigma^2}{(\sqrt{n}+1)^2}, \qquad \text{risk gap} = \frac{\mu(1-\mu) - \sigma^2}{(\sqrt{n}+1)^2}.$$

## 2. Minimax: what it means and how to prove it
- Rank estimators by their **worst case** $\sup_\theta R(\theta,d)$ only. The minimax value is $M = \inf_d \sup_\theta R(\theta,d)$.
- Minimax does **not** mean the risk is $\ge M$ at every $\theta$ for other rules. Other rules (even silly ones like $d \equiv \tfrac12$) can beat it at individual $\theta$s.
- **Two-step recipe:**
  1. **Lower bound (everyone):** $\sup_\theta R(\theta,d) \ge M$ for all $d$. On its own this only shows $M$ is a lower bound.
  2. **Achievability (your rule):** $R(\theta,d^*) \le M$ for all $\theta$.
  - Together:
$$M \le \inf_d \sup_\theta R(\theta,d) \le \sup_\theta R(\theta,d^*) \le M$$
- **Lower-bound tricks:** (i) Bayes risk: $\sup \ge$ average $\ge r(\pi)$; (ii) a sequence of priors; (iii) **restrict to a submodel**: $\sup_{\mathcal{P}} \ge \sup_{\mathcal{P}_0} \ge M$, using a known minimax result on $\mathcal{P}_0$.
- HW10 1(c): $\mathcal{P}_0$ = Bernoulli distributions $\subset \mathcal{P}$. Under Bernoulli $P$, any $d(\mathbf{X})$ is an estimator from a Bernoulli sample, so the class result gives $\sup \ge r_n$.
- The minimax rule's sup must **equal** $M$, but it need not be attained at any point; it can be approached only in a limit.
- **Minimax $\ne$ equalizer.** $\delta$ is minimax with non-constant risk: $r_n$ at Bernoulli $P$, $0$ at a point mass at $\tfrac12$.

## 6. MLE vs method of moments
- **The MLE always respects the parameter space** (it maximizes over it). **MoM can produce impossible values** when the moment equations have no solution in the space.
- HW10 2(a): $\hat a_{MM} = \frac{M_2}{2M_1}$ and $\hat p_{MM} = \frac{2M_1^2}{M_2}$, valid iff $M_2 \ge 2M_1^2$ (sample variance $\ge \bar X^2$).
- HW10 2(c), sample $0,1,1,1$: $\hat p_{MM} = 3/2 > 1$. Truncating to $p=1$ does **not** solve the moment equations, since the MoM solution is unique, so no point in the space solves them. MLE $= (3/4,\ 1)$.

## 7. Estimating functions
- An estimating function $U(\mathbf{X},t)$ is **unbiased** if $E_\theta U(\mathbf{X},\theta) = 0$. The estimator is the root $T$ of $U(\mathbf{X},t)=0$.
- The score equation and MoM equations are both unbiased estimating functions. A root equals the MLE iff $U$ is the score up to a positive factor (HW10: $\ell'(\theta) = U_1/\theta^2$, so $T_1 = \bar X$ is the MLE).
- **An unbiased estimating function need not have an unbiased root.** Unbiasedness of $U$ at the true $\theta$ doesn't carry over to its root, which is typically a nonlinear function of the data.
- HW10 3: $T_2 = \frac{\sum X_i^2}{2S}$, $E(T_2\mid S) = \frac{S}{n+1}$, $E_\theta T_2 = \frac{n\theta}{n+1}$, so $b_n = \frac{n+1}{n}$ makes $b_nT_2$ unbiased.

11/19
## Hypothesis Testing
$H_{0}:\theta\in\Theta_{0}$ and $H_{1}:\theta\in\Theta_{1}$
$\delta(X)\in[0,1]$, $\beta(\theta)=\mathbb{E}_{\theta}\delta(X)$
Level $\alpha$ test: $\beta(\theta)\leq\alpha,\;\forall\theta\in\Theta_{0}$
Size $\alpha$ test: $\sup\limits_{\theta\in\Theta_{0}}\beta(\theta)=\alpha$
Usual approach: select $\alpha$, consider level $\alpha$ tests
$\delta(X)=\alpha$ size $\alpha$ test but not a good one
### Likelihood Ratio Test
$X\sim f(x|\theta)$, $\theta\in\Theta$, $H_{0}:\theta\in\Theta_{0}$,$H_{1}:\theta\not\in\Theta_{0}$ and $\alpha$ selected
Compute $$
\lambda(X)=\frac{\sup\limits_{\theta\in\Theta_{0}} f(x|\theta)}{\sup\limits_{\theta\in\Theta} f(x|\theta)}
$$
Thus, $0\leq\lambda(x)\leq1$ and if $\lambda(x)$ closer to 1 supports $H_{0}$ and closer to 0 supports $H_{1}$
Define $\delta(X)=1$ if $\lambda(x)\leq c$ and $\delta(X)=0$ if $\lambda(x)>c$
The threshold $c$ is selected so that the test has level $\alpha$

Example: $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$ with $\sigma^{2}$ known
$H_{0}:\mu=\mu_{0},H_{1}:\mu\neq \mu_{0}$ and $\alpha=0.05$
Thus, $$\lambda(x)=\frac{\exp\left( -\frac{\sum(x_{i}-\mu_{0})^{2}}{2\sigma^{2}} \right)}{\exp\left( -\frac{\sum(x_{i}-\bar{x})^{2}}{2\sigma^{2}} \right)}=\frac{\exp\left( -\frac{\sum(x_{i}-\bar{x}+\bar{x}-\mu_{0})^{2}}{2\sigma^{2}} \right)}{\exp\left( -\frac{\sum(x_{i}-\bar{x})^{2}}{2\sigma^{2}} \right)}=\exp\left( -\frac{n(\bar{x}-\mu_{0})^{2}}{2\sigma^{2}} \right)\leq c$$
Thus, $(\bar{x}-\mu_{0})^{2}\geq-\frac{2\sigma^{2}}{n}\log c\iff|\bar{x}-\mu_{0}|\geq d$
So to get size $\alpha$ test we need $\alpha=\mathbb{P}_{\mu_{0}}(|\bar{X}-\mu_{0}|>d)=\mathbb{P}_{\mu_{0}}\left(\left| \frac{(\bar{x}-\mu_{0})}{\frac{\sigma}{\sqrt{ n }}}\right|> \frac{d\sigma}{\sqrt{ n }} \right)=\mathbb{P}(|Z|>q)=0.05\implies q=1.96$

So LRT is the usual result that we reject $H_{0}$ if $\left| \frac{(\bar{x}-\mu_{0})}{\frac{\sigma}{\sqrt{ n }}}\right|\geq1.96$
$\beta(\mu)=\mathbb{P}_{\mu}\left(\left| \frac{(\bar{x}-\mu_{0})}{\frac{\sigma}{\sqrt{ n }}}\right|>1.96\right)=1-\mathbb{P}\left( -1.96+\frac{\mu-\mu_{0}}{\frac{\sigma}{\sqrt{ n }}}<Z<1.96-\frac{\mu-\mu_{0}}{\frac{\sigma}{\sqrt{ n }}} \right)$
This test is unbiased.

Now if $\sigma^{2}$ was unknown then our likelihood ratio changes to $$\lambda(x)=\frac{\sup\limits_{\sigma^{2}}f(x|\mu_{0},\sigma^{2})}{\sup\limits_{\mu,\sigma^{2}}f(x|\mu,\sigma^{2})}$$The key to notice is that in the numerator we are just suping over $\sigma^{2}$ since we are testing $\mu=\mu_{0}$, but in denominator we sup over both parameters.

Example: $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}Exp(\lambda_{x})$ and $Y_{1},\dots,Y_{m}\overset{\text{iid}}{\sim}Exp(\lambda_{y})$ and $H_{0}:\lambda_{x}=\lambda_{y}$
$f(x,y)=\lambda_{x}^{n}e^{-\lambda_{x}\sum x_{i}}\lambda_{y}^{m}e^{-\lambda_{y}\sum y_{i}}$ thus our LRT is
$$
\lambda(x,y)= \frac{\sup\limits_{\lambda}f(x,y|\lambda,\lambda)}{\sup\limits_{\lambda_{x},\lambda_{y}}f(x,y)|\lambda_{x},\lambda_{y} }
$$
Under the full model our MLE is $\hat{\lambda}_{x}=\frac{n}{\sum x_{i}},\hat{\lambda}_{y}=\frac{m}{\sum y_{i}}$
Consider the null $\lambda_{x}=\lambda_{y}=\lambda$ then $\hat{\lambda}=\frac{n+m}{\sum x_{i}+\sum y_{i}}$
Thus, $$
\lambda(x,y)=\frac{\left( \frac{n+m}{\sum x_{i}+\sum y_{i}} \right)^{n+m}}{\left( \frac{n}{\sum x_{i}} \right)^{n}\left( \frac{m}{\sum y_{i}} \right)^{m}}=\left( \frac{\sum x_{i}}{\sum x_{i}+\sum y_{i}} \right)^{n}\left( \frac{\sum y_{i}}{\sum x_{i}+\sum y_{i}} \right)^{m}\left( \frac{(n+m)^{n+m}}{n^{n}m^{m}} \right)
$$
### Evaluating Tests
Let $\mathcal{C}$ be a class of tests e.g. $\mathcal{C}=$all level 0.005 tests
**Definition (UMP)**: A test $\delta\in\mathcal{C}$ is uniformly most powerful class $\mathcal{C}$ test if for any other $\bar{\delta}\in \mathcal{C}$ we have $\beta_{\delta}(\theta)\geq\beta_{\bar{\delta}}(\theta),\;\forall\theta\in\Theta_{1}$
#### Simple vs Simple Test
$\Theta_{i}$ is called simple if it is a singleton
$\Theta_{i}$ is called composite otherwise
We will consider $H_{0}:\theta=\theta_{0}$ and $H_{1}:\theta=\theta_{1}$ (simple vs simple)
#### Neyman-Pearson Lemma
**Definition (SLRT)**: The simple likelihood ratio test (SLRT) says $\delta(x)$ is SLRT if $$
\delta(X)=\begin{cases}
1 & \text{if }f(x|\theta_{1})>kf(x|\theta_{0}) \\
0 & \text{if }f(x|\theta_{1})<kf(x|\theta_{0})
\end{cases}
$$
Leaving equal case unresolved.
Size $\alpha=\mathbb{E}_{0}\delta(x)=\int\delta(x)f(x|\theta_{0})dx$

**Neyman-Pearson Lemma**: For $X\sim f(x|\theta),H_{0}:\theta=\theta_{0},H_{1}:\theta=\theta_{1}$
a. Any size $\alpha$ SLRT is a level $\alpha$ UMP
b. For any $\alpha\in(0,1)$ there exists SLRT size $\alpha$
c. Any level $\alpha$ UMP is size $\alpha$ SLRT

>Basically just saying that SLRT is always the best (a,c) and it always exists (b) and the best is always SLRT so you don't need to consider anything other than SLRT (c)


11/24
## Neyman-Pearson Lemma
$H_{0}:\theta=\theta_{0}$ and $H_{1}:\theta=\theta_{1}$ (simple vs simple)
**Theorem (N-P)**:
a. SLRT of size $\alpha\in(0,1)$ is UMP of level $\alpha$ (So if I look among all the tests with level $\alpha$, then SLRT has the most power)
b. For any $\alpha$ there exists a SLRT of size $\alpha$
c. Any UMP level $\alpha$ test is SLRT size $\alpha$ (Makes this an if and only if statement essentially because of a)
Proof: Let $\delta$ be SLRT size $\alpha$.
a. We need to prove that for any other level $\alpha$ test $\delta^{*}$ we have $\mathbb{E}_{\theta_{1}}\delta^{*}\leq \mathbb{E}_{\theta_{1}}\delta$:
$0\leq \int(\delta(x)-\delta^{*}(x))(f(x|\theta_{1})-kf(x|\theta_{0}))dx=\int_{\{ f(x|\theta_{1})-kf(x|\theta_{0})>0 \}}(1-\delta^{*}(x))(f(x|\theta_{1})-kf(x|\theta_{0}))dx+\int_{\{ f(x|\theta_{1})-kf(x|\theta_{0})<0 \}}(0-\delta^{*}(x))(f(x|\theta_{1})-kf(x|\theta_{0}))dx+\int_{\{ f(x|\theta_{1})-kf(x|\theta_{0})=0 \}}(\delta(x)-\delta^{*}(x))0dx$ 
Hence $0\leq(*)=\mathbb{E}_{\theta_{1}}\delta(X)-\mathbb{E}_{\theta_{1}}\delta^{*}(X)-k(\mathbb{E}_{\theta_{0}}\delta(X)-\mathbb{E}_{\theta_{0}}\delta^{*}(X))\implies\mathbb{E}_{\theta_{1}}\delta^{*}\leq \mathbb{E}_{\theta_{1}}\delta$

b. Used graph and considered cases of continuity vs jumps. Pic on phone 11/24 9:56.
c. Let $\delta^{*}$ be a UMP of level $\alpha$. Because of (b) there exists SLRT $\delta$ of size $\alpha$ $\implies(*)$ (from part a) $=0$ hence $\delta^{*}$ is SLRT. We are not claiming they are the same though because they can be different at equality.

Example 1: $X_{1},\dots,X_{n}\overset{\text{iid}}{\sim}N(\mu,\sigma^{2})$ with known variance
We test $H_{0}:\mu=\mu_{0}$ and $H_{1}:\mu=\mu_{1}$ with $(\mu_{1}>\mu_{0})$
From SLRT we get $f(x|\mu_{1})>kf(x|\mu_{0})\implies \sum(x_{i}-\mu_{0})^{2}-\sum(x_{i}-\mu_{1})^{2}>c\iff2\sum x_{i}(\mu_{1}-\mu_{0})+\mu_{0}^{2}-\mu_{1}^{2}>c\iff \sum x_{i}>d\iff \frac{\sum(x_{i}-\mu_{0})}{\sqrt{ n }\sigma}>z$
So we pick $z$ so that $\alpha=\mathbb{P}_{\mu_{0}}\left( \frac{\sum(x_{i}-\mu_{0})}{\sqrt{ n }\sigma}>z \right)$.
Notice that this means we have UMP level $\alpha$ test for testing $H_{0}:\mu=\mu_{0}$ vs $H_{1}:\mu>\mu_{0}$. We proved it for simple vs simple case, but our answer is the same for any $\mu=\mu_{1}>\mu_{0}$ so we have a UMP test for the more complex one sided test.
Moreover, $\mathbb{P}_{\mu}\left( \sum \frac{x_{i}-\mu_{0}}{\sigma \sqrt{ n }} > z\right)$ is monotone increasing in $\mu$ so $\sup\limits_{\mu\leq \mu_{0}}\mathbb{P}_{\mu}\left( \frac{\sum x_{i}-\mu_{0}}{\sqrt{ n }\sigma} \right)=\mathbb{P}_{\mu_{0}}\left( \frac{\sum x_{i}-\mu_{0}}{\sqrt{ n }\sigma} \right)$ that is the boundary is attained. Thus we have UMP level $\alpha$ test for $H_{0}:\mu\leq \mu_{0}$ vs $H_{1}:\mu>\mu_{0}$.
>Thus we were able to extend from simple vs simple to composite vs composite tests

Example: $X_{1},\dots,X_{10}\overset{\text{iid}}{\sim}Poisson(\lambda)$ with $H_{0}:\lambda=5$ and $H_{1}:\lambda=\lambda_{1}<5$ and $\alpha=0.05$
SLRT gives $\delta=1$ if $\frac{\lambda_{1}^{\sum x_{i}}e^{-10\lambda_{1}}}{\prod x_{i}!}> \frac{k5^{\sum x_{i}}e^{-50}}{\prod x_{i}!}\implies \sum x_{i}\log\left( \frac{\lambda_{i}}{5} \right)>c\iff \sum x_{i}<d$. The inequality flips because $\log\left( \frac{\lambda_{1}}{5} \right)<0$. Now to find $d$ we have $\alpha=0.05=\mathbb{P}_{5}\left( \sum x_{i}<d \right)$ and note that if $\lambda=5$ then $\sum x_{i}\sim Pois(50)$. So if $d=38$ then $\mathbb{P}_{5}\left( \sum x_{i}<38 \right)=0.047$, but if we use $d=39$ then $\mathbb{P}_{5}\left( \sum x_{i}<39 \right)=0.065$. So $$
\delta(X)=\begin{cases}
1 & \sum x_{i}<38 \\
\frac{0.05-0.047}{0.065-0.047} & \sum x_{i}=38 \\
0 & \sum x_{i}>38
\end{cases}
$$
So this is saying that we reject with probability $0.124$ if $\sum x_{i}=38$ and we always safe to reject if $\sum x_{i}<38$ and fail to reject if $\sum x_{i}>38$.

## P-values
Heuristically we think of a p-value as the largest $\alpha$ at which I would still reject. From that point of view it kind of tells you strength of evidence for rejection. This is not how it was actually defined though.
**Definition (p-value)**: For $X\sim f(x|\theta)$ and $\theta\in\Theta$ with null $H_{0}:\theta\in\Theta_{0}$, $p(X)$ is a valid p-value if $\sup\limits_{\theta\in\Theta_{0}}\mathbb{P}_{\theta}(p(X)\leq\alpha)\leq\alpha$.
Question: How to find valid useful p-values?
Let $W(X)$  be a statistic that tends to have small values under null and large values under alternative. 
**Theorem**: Let $W(X)$ be any statistic then, $p(X)=\sup\limits_{\theta\in\Theta_{0}}\mathbb{P}_{\theta}(W(X^{*})\geq W(X))$ is a valid p-value where $X$ is observed data (same $X$ passed into $p(X)$ and $X^{*}$ is independent random variable).
Proof: Fix $\theta_{0}\in\Theta_{0}$ and let $F$ be a CDF of $-W(X^{*})$ where $X^{*}\sim f(x|\theta_{0})$. $\mathbb{P}_{\theta_{0}}(W(X^{*})\geq W(X))=\mathbb{P}_{\theta_{0}}(-W(X^{*})\leq-W(X))=F(-W(X))$. If $X\sim f(x|\theta_{0})$ then $\mathbb{P}_{\theta_{0}}(\mathbb{P}_{\theta_{0}}(X)\leq\alpha)=\mathbb{P}_{\theta_{0}}(F_{\theta_{0}}(-W(X))\leq\alpha)\leq\alpha$ (proved in a homework). Since $p(X)=\sup\limits_{\theta_{0}}p_{\theta_{0}}(X)$, we have $\mathbb{P}_{\theta_{0}}(p(X)\leq\alpha)\leq \mathbb{P}_{\theta_{0}}(p_{\theta_{0}}(X)\leq\alpha)\leq\alpha\implies \sup\limits_{\Theta_{0}}P_{\theta}(p(X)\leq\alpha)\leq\alpha$.
