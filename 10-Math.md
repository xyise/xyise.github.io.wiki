# bar vs semicolon

Let $\theta$ be a model parameter to estimate, and consider a function in $x$ that depends on a specific value of $\theta$. In particular, the context is where $f$ is a function related to a certain probability (e.g. probability itself, probability density, cumulative probability, etc), "$\vert$" should mean "conditional". 

What would be an appropriate notation for this function? 
$$ f(x; \theta) \text{ or } f(x|\theta) $$

It depends:
* In the *classical* statistics, $\theta$ is assumed to have a true value although it may not be know. In this case, we write 
$$ f(x; \theta)$$
* In *Baysian* statistics, $\theta$ can be regarded as a random variable. In this case, we write with $\vert$ to indicate that it is "conditional"
$$ f(x| \theta)$$

Then, one can mix things. For example, for a normal distribution with mean $\mu$ and variance $\sigma^2$, one may treat $\mu$ as a random variable and $\sigma$ as a fixed parameter. Then, its pdf would be written as
$$ f(x|\mu; \sigma^2) $$