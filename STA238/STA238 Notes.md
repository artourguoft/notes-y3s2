## <u>Week 1: Exploratory Data Analysis; Numerical Summaries</u>
A **sample** is a **set of observed values** from a **population**. Sample **statistics** are **functions of the sample**.

To describe important features of a numerical sample $x_{1},x_{2},\dots,x_{3}$, we might provide numerical summaries such as those below.

Measures of **centre**:
- The sample **mean** is roughly analogous to the expectation of a probability distribution, except the weighing is not determined by the given probabilities of a distribution; we simply divide the sum of the data by the number of observations
	- $\bar{X}=\frac{x_{1}+x_{2}+\dots+x_{n}}{n}$
- The sample **median** is the mid point of the data set when it is sorted in ascending order
	- $\text{Med}(x_{1},x_{2},\dots,x_{n})=x_{\frac{n+1}{2}}$ for **odd** $n$, and $\frac{1}{2}( x_{\frac{n}{2}}+x_{\frac{n}{2}+1})$ for **even** $n$, given that we have **ordered** data (more on this shortly) 
	- The mean is **sensitive to outliers**, whereas the median is more **robust** in that regard
- If a dataset is **symmetric**, the mean and median are equal
- ==The sample **mode**==
	- ==Use R to compute mode==

Measures of **variability**:
- The **sample variance** is analogous to the variance of a probability distribution
	- $S^2=\frac{1}{n-1}\sum^n_{i=1}(x_{i}-\bar{X})^2$; the choice of $n-1$ for the numerator will be explained shortly
	- Recall, variance has different units from the observations of a distribution (and in this case from our dataset), so we also define standard deviation as $S=\sqrt{ S^2 }$
	- Like the mean, the variance and standard deviation are sensitive to outliers (these metrics are fundamentally based on the mean)
- A more robust measure of variability is the **median of absolute deviations**:
	- Consider the absolute deviation of any $i^{th}$ observation $|x_{i}-\text{Median}(x_{1},x_{2},\dots ,x_{n})|=|x_{i}-\text{Median}_{n}|$
	- Then the median of those absolute deviations is $\text{MAD}=\text{Median}(|x_{1}-\text{Med}_{n}|,|x_{2}-\text{Med}_{n}|,\dots,|x_{n}-\text{Med}_{n}|)$
	- We can also define mean of absolute deviations, or we could use the mean as the measure of central tendency in each deviation instead of median, etc.

Recall the median is the $0.5^{th}$ quantile or $50^{th}$ percentile. To introduce sample quantiles we first need the notion of order statistics:
- The **order statistics** of a dataset consist of the elements of the dataset sorted in ascending order
- For ordered statistics, the $p^{th}$ **quantile** is then defined as $q(p)=x_{\lfloor p(n+1)\rfloor}+(p(n+1)-\lfloor p(n+1)\rfloor)(x_{\lfloor p(n+1)\rfloor +1}-x_{\lfloor p(n+1)\rfloor})$
	- Here $p(n+1)$ identifies which element in the ordered data is the $p^{th}$ quantile; note we use $n+1$ rather than $n$ because we want to divide the data into $n+1$ portions; this ensures calculations of quantiles are symmetric from both the minimum and maximum of our dataset
		- Note, this is **one of nine** possible ways to calculate quantiles, depending on our own definitions and goals
	- This formula is merely doing **linear interpolation** in the case where we don't get an integer value for $p(n+1)$; $x_{\lfloor p(n+1)\rfloor}$ is the lower neighbour to which we add the linear difference between that and the higher neighbour scaled by the difference $(p(n+1)-\lfloor p(n+1)\rfloor)$
		- If $p(n+1)$ is an integer then $x_{\lfloor p(n+1)\rfloor}$ simply returns the needed element in the data and the entire second term of the addition is zeroed out
		- Note the different methodology here compared to percentiles for discrete distributions, where we wanted $\text{min}(x:P(X\leq x)\geq p)$; also consider this is just one of several methods for defining quantiles of samples
- The lower and upper **quartiles** are the $25^{th}$ and $75^{th}$ percentile values respectively
	- The **interquartile range** is defined as $\text{IQR}=q(0.75)-q(0.50)$, and serves as another robust measure of variability (at least certainly more robust to outliers than the full range of the data)
	- Significantly varying distances from the median to the lower quartile and higher quartile indicate **skewness**, while these distances being equal indicates a **symmetric** dataset

A **box-and-whisker plot** or **boxplot** for short displays a five-number summary of a dataset, including the minimum, maximum, median, and the quartiles.
- Lower observations that are lesser than $q(0.25)-1.5\cdot \text{IQR}$, and higher observations that are greater than $q(0.75)+1.5\cdot \text{IQR}$ are considered **outliers**, and are labelled by hollow points rather than being considered as the minimum or maximum of the boxplot
- Boxplots indicate skewness clearly by the placement of the median within the IQR, however they do have limitations like not clearly indicating data with multiple peaks

==QQ-plot questions from tutorial 1; how to tell right-skewed vs left-skewed.==
==Intuitively, you maybe tempted to use 1/n which leads to p = 1. The corresponding theoretical quantile of an unbounded distribution such as N (0, 1) is positive infinity, which isn’t useful for plotting. Using (n + 1) in the denominator instead is one way to avoid infinities.==
## <u>Week 2: Exploratory Data Anaylsis; Graphical Summaries</u>
A **histogram** is a common way to graphically summarize datasets. 
- For a **density histogram** the **area** under the histogram must be $1$; then if we assume that the dataset is generated from some unknown PDF $f$, the histogram can be used as a very crude estimate of $f$
- For a dataset of $n$ observations, we divide the range of the data into $m$ intervals called **bins** $B_{1},B_{2},\dots,B_{m}$ with **bin width** $b$
	- Bin width is generally (but not necessarily) equal for all bins
	- Since the total area of $1$ under the histogram corresponds to the size of the dataset $n$, the **area** of each bin is $\frac{\text{num of observations in }B_{i}}{n}$
		- It follows that the **height** of each bin is $\frac{\text{num of observations in }B_{i}}{nb}$
- **Choice of bin width** assuming bins of equal width and reference point $r$ that **must be smaller than the minimum** of the dataset:
	- Each bin is then the interval $B_{i}=(r+(i-1)b,r+ib]$ for $i=1,2,\dots,m$; note we could also flip the inclusive and exclusive bounds
	- We must choose the initial point $r$ and bin width $b$, which will in turn define the number of bins $m$; there is ongoing research on this topic but in practice this is currently done through trial and error with certain trade-offs:
		- Bin width too small is called **undersmoothing** and will result in **high variance**; a chaotic graph with many isolated peaks among troughs which may just be noise that would disappear with a larger sample
		- Bin width too large is called **oversmoothing** and will result in **high bias**; a graph without much detail and risk of losing information about general characteristics of the data, ex. outliers getting lumped into the first and last bins, peaks being smoothed out, etc.
	- Note, if the underlying data is discrete then we simply set $b=1$ and get a **relative frequency histogram**; each bar height is then proportion of that observation relative to the entire sample, the sum of all the bar heights is $1$, and thus the histogram is a very crude estimate of the underlying PMF

Histograms are simple but are discrete by definition and have certain parameters which must be defined in an ad-hoc way (ex. bin width $b$ and initial point $r$, both of which can drastically change the histogram), making them somewhat non mathematically rigorous.


A better (and more involved) way of graphically summarizing datasets is the **kernel density estimate**. A **kernel** is a function $K:\mathbb{R}\to \mathbb{R}$ which satisfies:
- $K$ is a PDF;$\int_{-\infty}^{\infty}K(x)\;dx=1$ and $K(x)\geq 0$
- $K$ is symmetric around $0$; $K(x)=K(-x)$
- $K(x)=0$ for $|x|>1$ (this is requirement is relaxed to all $\mathbb{R}$ for some kernels, namely the Gaussian / normal kernel)

The process of generating a KDE begins with selecting an appropriate kernel (more on this later) and **bandwidth** $h$. The bandwidth is somewhat analogous to bin width in histograms, and indeed KDEs are in a sense a continuous / limiting process evolution of histograms. For a given $h$ and sample size $n$ we denote the KDE as $f_{n,h}$.

The kernel is then **scaled** by the bandwidth:
$$
x\mapsto \frac{1}{h}K(\frac{x}{h})
$$
This scales the range of the kernel from $[-1,1]$ to $[-h,h]$ and still satisfies $\int_{-\infty}^{\infty}\frac{1}{h}K(\frac{x}{h})\;dx=1$ (can be easily proven with integration by substitution). Then, we center this kernel around each point $x_{i}$ in our dataset:
$$
x\mapsto \frac{1}{h}K(\frac{x-x_{i}}{h})
$$
These scaled and shifted kernels now have ranges $[x_{i}-h,x_{i}+h]$ and still areas under the curve of $1$. The KDE is generated by summing these kernels together into one function, which leaves us with an area under the curve of $n$, which we handle by dividing the whole function by $n$:
$$
f_{n,h}(x)=\frac{1}{n}\sum_{i=1}^{n}(\frac{1}{h}K(\frac{x-x_{i}}{h}))
$$
Now we can consider some properties of this KDE function:
- The KDE function itself satisfies all the needed properties to be a valid PDF, and indeed as $n\to \infty$ the KDE **approaches the PDF of the underlying** distribution of the dataset; in practice our sample sizes are finite and thus we only approximate the underlying distribution
	- Otherwise, we would have to be astronomically lucky to have our choice of bandwidth and dataset perfectly reflect the underlying PDF 
- The KDE becomes computationally intensive as $n$ grows large; for this reason KDE methods were unpopular until advances in computer hardware made it viable to execute such computations
- Bandwidth selection is analogous to bin width selection; it determines the width over which each data point contributes influence on the graph, and the choice of kernel determines how that influence is spread over that width
	- Bandwidth too large will again cause oversmoothing / bias, ie. each point's contribution spreads too wide, overlaps with other points, and thus smooths troughs, etc.
	- Bandwidth too small will again cause undersmoothing / error, ie. the curve becomes jagged as each data point makes a higher contribution to a narrower width of the range, and possible trends get lost in individual noise
- **Kernel selection has less of an impact than bandwidth selection**, and is also largely done through trial and error
- By definition, the KDE will be positive for values that may never actually appear in the dataset; a common example is values less than some possible minimum for which any positive probability makes no sense


==eCDFs==


**Bivariate** datasets consist of pairs of observations $(x_{n},y_{n})$, in contrast to the datasets that we have looked at so far which have been univariate datasets consisting of observations of one quantity.

Generally with a bivariate dataset we are interested in whether the variables are **dependent** on each other, and if they are then what the relation between them is. The simplest way to begin this analysis is to plot the observations on a **scatterplot**:
- The scatterplot provides a graphical view of the possible relation between the two variables; this can be used as an early suggestion of the possible function from one variable to another
	- From the **shape** of the scatterplot, we can discern roughly linear, polynomial, exponential, u-shaped, etc. relations
	- From the **direction** of a seemingly **linear** (and only linear) scatterplot, we can discern positive, negative, or no correlation
	- From the **spread** of a scatterplot we can determine the strength of correlation, or lack thereof entirely

To determine an actual statistic of a bivariate dataset, we move from graphical data analysis back to numerical:
- The sample **correlation coefficient** is analogous to the correlation coefficient of a joint bivariate distribution
	- $r_{xy}=\frac{1}{n-1}\sum_{i=0}^{n}(\frac{x_{i}-\bar{x}}{s_{x}})(\frac{y_{i}-\bar{y}}{s_{y}})$
	- The numerator is **sample covariance**, which essentially measures the movement of both variables (positive and negative result in negative, otherwise positive) but does not control for units and does not have any meaningful scale
	- The denominator in the sample correlation coefficient fixes this by removing units and scaling by sample standard deviations which results in a figure bound by $[-1,1]$
## <u>Week 3: Statistical Models</u>
A **statistical model** is an idealization of an unobserved **data-generating process**.
- The underlying data-generating distribution is **unknown** or partially hidden to us, we only have observations / realizations which are the measurements that make up our dataset
- A **parameter** is a quantity (also often unknown, and not measured / measurable) relating to the data-generating distribution
- Our goal is to use the dataset to make inferences about the data-generating distribution and its parameters
- In practice no model will capture the exact underlying reality, but a good model will capture the main structure of the data-generating process; the goal is not exact truth but rather useful approximation
The most common starting point for a statistical model is the random sample.

**Random Sample:** a collection of random variables $X_{1},X_{2},\dots,X_{n}$ that have the same probability distribution and are mutually independent; for distribution defined by CDF $F$ or PDF $f$, we denote a random sample from the distribution as $X_{1},X_{2},\dots,X_{n}\overset{iid}{\sim}F,f$

The **model distribution** refers to the collection of distributions that may contain the distribution of the random sample (this may be even more general than a family; ex. all continuous distributions), and the **model parameters** then specify the distribution from the family. For example:
- We have a dataset on the speed of light, we believe this speed is a constant $c$ and the observed randomness is due to measurement error $R$ which is normally distributed around $0$ with finite variance $\sigma^2$
	- Then, each measurement is $M=c+R$, from which $\mathbb{E}(M)=\mathbb{E}(c+R)=\mathbb{E}(c)+\mathbb{E}(R)=c$ and $\mathbb{V}(M)=\mathbb{V}(c+R)=\mathbb{V}(R)$ by the properties of expectation and variance and the normal distribution, and thus $M\sim N(c,\sigma^2)$
	- This is an example of a partially specified model (as $c,\sigma$ are still unknown **parameters**) called a **parametric model**.
- Recall though, even a fully specified model with all parameters is an approximation of the underlying reality, ex:
	- We could use an exponential distribution to model battery life until failure, but then we have an unrealistic assumption of the exponential distribution that the frequency of failures is constant across the interval which obviously does not apply to batteries
	- We could use the binomial distribution to model the number of wins of a sports team in a season, but then we have the unrealistic assumptions of the binomial distribution of independent trials and a constant success probability

Our goal is to use the dataset to make inferences about the model distribution and its features, such as the full curve of the CDF or PDF, the expectation, etc. Our first step is to look at the graphical and numerical summaries from preceding chapters:
- Recall, a **sample statistic** is some function $g$ of the random sample, ie. $g(X_{1},X_{2},\dots,X_{n})$, and empirical features (sample statistics and graphical summaries) should resemble the implied features of the model distribution if the chosen model adequately represents the data
- In fact with an appropriate model and large enough sample size, many (but not all) of the sample statistics and summaries we have discussed will converge to the corresponding features of the model distribution, ie:
	- eCDF to CDF
	- Histogram or KDE to PDF (or PMF for discrete)
	- Sample median and empirical quantiles to median and quantiles
	- $\bar{X}\to \mu$
	- $S^2\to\sigma^2$
	- $S\to\sigma$
	- $\text{MAD}(X_{1},X_{2},\dots,X_{n})\to F^{-1}(0.75)-F^{-1}(0.50)$
- These convergences of course have mathematically rigorous explanations, the simplest of which is the WLLN for the sample mean:
	- **The Weak Law of Large Numbers:** for a random sample of size $n$ and **finite expectation and variance**, we have $\lim_{ n \to \infty }P(|\bar{X}-\mu|\geq\epsilon)=0$, or more simply put $\bar{X}\overset{P}\to \mu$ as $n\to \infty$
		- This result can be proven with Chebyshev's Theorem, and directly states that the sample mean $\bar{X}$ probabilistically converges to the expectation of the model distribution $\mu$ if the model adequately represents the data
		- Ex. back to speed of light example above; we know the sample mean **from a large enough random sample** will approximate the expectation of the model distribution $M\sim N(c,\sigma^2)$, which would give us the speed of light!
		- Note, WLLN also applies to the **sample proportion** $\bar{p}$ of a random sample iid with a Bernoulli distribution, because this effectively represents the sample mean of such a sample, and thus $\bar{p}\overset{P}\to p$ as $n\to \infty$
	- The conclusion of the WLLN is then used to prove most of the other convergences listed as above well; then generally we aim to recover the parameters of the model by looking at more and more iid data wherein the WLLN will give us more confidence 
## <u>Week 4: Estimators</u>
We have elucidated above the context of a dataset being a realization of a random sample from a probability distribution that is completely determined by one or more model parameters. 

Now we focus on estimating a quantity of interest which corresponds to a model feature that can be described by model parameters or some function of model parameters. This model feature is called the **parameter of interest**, conventionally denoted as $\theta$. The parameter of interest is **not random**, it is a feature of the underlying population distribution that we want to estimate using a dataset.


An **estimator** is a **random variable** which is a **function of a random sample**, used to estimate a model parameter of interest, ie. $\hat{\theta}=g(X_{1},X_{2},\dots,X_{n})$
- Estimators are special cases of sample statistics; ex. by WLLN the sample mean is a reasonable estimator for the model expectation, but the sample range is not an estimator (despite being a sample statistic) as it does not correspond to the any feature of the model
- Since estimators are random variables, they have an underlying distribution called the **sampling distribution** which tells us how the estimator is distributed over any number of random samples
	- It follows that this sampling distribution is determined both by the underlying population distribution that the random sample is iid with, and the function on that random sample that defines the estimator
	- Recall that functions of RVs almost always take on a different distribution, and often a non-named one (there are uncountably infinite functions that satisfy the definition of a kernel!); it follows that there are **only a few cases where we can determine the exact sampling distribution analytically**:
		1. When $X_{1},X_{2},\dots,X_{n}\overset{iid}{\sim}N(\mu,\sigma^2)$ and the estimator is sample mean, then the sampling distribution is:
			- $\bar{X}\sim N(\mu,\frac{\sigma^{2}}{n})$ by unique property of linear combinations of iid normal RVs, ie. $Z=aX+bY+c\sim N(a\mu_{X}+b\mu_{Y}+c,a^2\sigma^2_{X}+b^2\sigma^2_{Y})$
		2. When $X_{1},X_{2},\dots,X_{n}\overset{iid}{\sim}Ber(p)$ and the estimator is sample mean, then the sampling distribution is:
			- $\bar{X}\sim Bin(n,p)$ and thus $P(\bar{X}=\frac{k}{n})=\binom{n}{k}\cdot p^{k}\cdot (1-p)^{n-k}$, since sums of Bernoulli RVs are binomial RVs; notice this is **scaled** by $\frac{1}{n}$
		3. When $X_{1},X_{2},\dots,X_{n}\overset{iid}{\sim}Pois(\lambda)$ and the estimator is sample mean, then the sampling distribution is:
			- $\bar{X}\sim Pois(n\lambda)$ by unique property of linear combinations of iid Poisson RVs, ie. $Z=nX\sim Pois(n\lambda)$; this is also **scaled** by $\frac{1}{n}$
	- Note the estimator in the examples above is always the sample mean; its definition as a linear combination lends it to sampling distributions which follow directly from properties of RVs under linear functions
		- In cases where there is no analytic way to determine the exact sampling distribution, we now have the computational power to do **simulations** and determine an approximation that way, or use the Central Limit Theorem (more at end of this section)

From the sampling distribution we can derive the following three properties of the estimator as it pertains to the parameter of interest:
- **Biasedness:** an estimator $\hat{\theta}$ is **unbiased** for a parameter $\theta$ if $\mathbb{E}(\hat{\theta})=\theta$; that is, the estimator has **no systemic tendency** to produce estimates that are smaller or larger than $\theta$
	- The difference $\mathbb{E}(\hat{\theta})-\theta$ is called the **bias** of $\hat{\theta}$; if this bias is nonzero then the estimator is biased
	- Note, unbiasedness is an expectation calculation and thus only tells us the **centre of the sampling distribution**
		- Recall this tells us nothing about the typical realization (ex. could have fat tails, or be bimodal); it does not mean that $\hat{\theta}$ is close to $\theta$ with high probability; this information would be very useful when choosing the better of multiple unbiased estimators for a given parameter!
- **Efficiency:** for information on the typical realization of an estimator, we need to look at **measures of spread around the parameter of interest**
	- For **unbiased estimators** spread can be determined directly by calculating **variance** of the estimator, since the expectation of the estimator (center of the sampling distribution) is equal to the parameter; this is referred to as efficiency of the estimator
		- In general, if we have two unbiased estimators $\hat{\theta}_{1},\hat{\theta}_{2}$ for the same parameter $\theta$, then $\hat{\theta}_{1}$ is more efficient if $\mathbb{V}(\hat{\theta}_{1})<\mathbb{V}(\hat{\theta}_{2})$, with **relative efficiency** defined as $\frac{\mathbb{V}(\hat{\theta}_{2})}{\mathbb{V}(\hat{\theta}_{1})}$
		- In these cases, the more efficient estimator is simply the better one since both are otherwise unbiased
	- For **biased estimators** spread can be determined by the **mean squared error**, where $\text{MSE}(\hat{\theta})=\mathbb{E}((\hat{\theta}-\theta)^2)=\mathbb{V}(\hat{\theta})+(\mathbb{E}(\hat{\theta})-\theta)^2=\mathbb{V}(\hat{\theta})+\text{Bias}(\hat{\theta})^2$, with $\hat{\theta}_{1}$ being a more efficient estimator if $\text{MSE}(\hat{\theta}_{1})<\text{MSE}(\hat{\theta}_{2})$
		- Note the equivalence to the **variance plus bias squared**; this why $\text{MSE}$ is useful for comparing specifically biased estimators (in fact, $\mathbb{V}$ and $\text{MSE}$ are equal for an unbiased estimator)
		- Recall that **unbiasedness does not necessarily mean an estimator is better**; if we have a biased estimator that is more efficient as indicated by significantly lower $\text{MSE}$ than an unbiased estimator's $\mathbb{V}$, then the biased estimator is better; ie. $\mathbb{V}(\hat{\theta_{b}})+\text{Bias}(\hat{\theta_{b}})^2<\mathbb{V}(\hat{\theta}_{u})$
- **Consistency:** an estimator $\hat{\theta}$ is **consistent** for a parameter $\theta$, if $\hat{\theta}\overset{P}\to\theta$ as $n\to \infty$, meaning as sample size grows the estimator **converges probabilistically to the parameter**, meaning variance decreases and large deviations from the parameter become increasingly unlikely
	- While biasedness and efficiency were notions related to fixed size samples, consistency is about asymptotic behaviour as $n\to \infty$
	- Note, **unbiasedness does not guarantee consistency**; you can construct an estimator which is unbiased for all sizes $n$ of the sample but whose variance does not shrink as $n\to \infty$ and thus it does not probabilistically converge to the parameter
	- When $\hat{\theta}=\bar{X}$ consistency is proven by the WLLN; for other more complicated estimators there are other more involved proofs
Lastly, consider again that the **parameter of interest is not known**; these are **algebraic properties of estimators** that inform us of an estimator's behaviour across repeated samples, guards against systematic distortion, etc.; these are not numerical values calculated from the dataset!

Often the parameter of interest is simply the expectation or variance of the model distribution. Suppose we have a random sample $(X_{1},X_{2},\dots,X_{n})$ from a distribution with **finite expectation and variance**, then:
- $\mathbb{E}(\bar{X})=\mathbb{E}\left( \frac{X_{1}+X_{2}+\dots+X_{n}}{n} \right)=\frac{1}{n}\mathbb{E}(X_{1}+X_{2}+\dots+X_{n})=\frac{1}{n}(\mathbb{E}(X_{1})+\mathbb{E}(X_{2})+\dots \mathbb{E}(X_{n}))=\frac{1}{n}(n \mu)=\mu$
- $\mathbb{E}(S^2)=\sigma^2$ (more involved proof, also shows why we divide by $n-1$; if dividing by just $n$ we get a biased estimator where $\mathbb{E}(S^2)=\frac{n-1}{n}\sigma^2$)
	- Note, $\mathbb{E}(S)\leq\sigma$, proof by Jensen's inequality (with square root being a concave function)
	- **Jensen's Inequality:** let $g$ be a **convex** function and $X$ be a random variable, then $g(\mathbb{E}(X))\leq \mathbb{E}(g(X))$
		- Then, if we have an unbiased estimator $\hat{\theta}$ for $\theta$,  and a new estimator $g(\hat{\theta})$ for $g(\theta)$, then we can tell by Jensen's inequality that $\mathbb{E}(g(\hat{\theta}))\geq g(\mathbb{E}(\hat{\theta}))=g(\theta)$, so the new estimator becomes biased even though the parameter had the same function applied
Which is to say; the **sample mean and sample variance are unbiased estimators for expectation and variance** respectively.

**Central Limit Theorem:** let $X_{1},X_{2},\dots,X_{n}$ be a random sample with **finite expectation and variance**, then for $n\geq 1$ define the random variable $Z_{n}=\sqrt{n}\frac{\bar{X}-\mu}{\sigma}$, then for any number $a\in \mathbb{R}$ we have:
$$
\lim_{ n \to \infty }F_{Z}(a)=P(Z_{n}\leq a)=\Phi(a) 
$$
Note, $\Phi$ is the CDF of the standard normal distribution $N(0,1)$. In other words, the CDF of the RV $Z_{n}$ converges to $\Phi$; which means that for large enough $n$:
$$
\begin{align}
\bar{X}_{n}&\dot{\sim} N(\mu,\frac{\sigma^2}{n}) \\
\hat{p}_{n}&\dot{\sim}N(p,\frac{p(1-p)}{n})
\end{align}
$$
Recall; there is only a few cases where we can determine the exact sampling distribution analytically; the CLT gives us another option:
- **Regardless of the underlying distribution**, we can assume that for a large enough $n$ the sampling distribution of the **sample mean or sample proportion** is approximately normal with the **parameters** stated above


Finally, an **estimate** is a realization of an estimator and thus is a function of the dataset (which is a realization of the random sample), ie. $t=g(x_{1},x_{2},\dots,x_{3})$
- We have seen in the previous chapter that an estimate can be a single number, a vector of numbers, or even a curve (histogram, KDE)
- Since the $\theta$ is an unknown value and estimates are merely single realizations of estimators, we cannot compute or make any claims about how accurate any given estimate is!
- Even if we were trying to estimate $\mu$ of the model distribution, we cannot claim that $\bar{x}$ is any closer to $\mu$ than $s^2$ even though the latter does not even correspond to $\mu$ directly while the former does
- WLLN only describes the **probabilistic** behaviour of $\bar{X}$ around $\mu$; however, it is an RV (a function of the random sample of RVs), so any single realization $\bar{x}$ can be a tail case that differs from $\mu$ by a lot, while a single $s^2$ can by chance be close to $\mu$!