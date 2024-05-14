## What is Odds Modeling?

Suppose you are studying choice making. For each decision $d$ there are a series of $n_d$ options where we designate option $i$ by $\theta_{d,i}$. Assume that the probability of selecting $\theta_{d,i}$ is $P(\theta_{d,i})$. We could then imagine there being some (as of yet) unknown set of quantities $\psi_{d,i}$ defined by the following equation:

$$P(\theta_{d,i})=\frac{\psi_{d,i}}{\sum_k \psi_{d,k}}$$

That is the $\psi_{d,i}$ are the "odds for" $\theta_{d,i}$.

With this nomenclature established, Odds Modeling is simply the attempt to find the function that relates the individual decisions to their "odds for". In other words given the following equation

$$\psi_{d,i} = F(\theta_{d,i})$$

our goal is to approximate the function $F$ as well as we can.

## Why do Odds Modeling?

### The Problem with Determinism 

#### Relaxing Detail

#### Inherited Bias

### Variable Choices

## How Does One do Odds Modeling?

### Approximating $F$

In general when studying behavior we typically know the $\theta_{d,i}$ as well as which $\theta_{d,s}$ was selected ($s$ here being the index selected). Critically we have no direct observations of the $\psi_{d,i}$ so how are we to approximate $F$? Through iteration.

We start by simply choosing an initial set of guesses for $\psi_{d,i}$ which will designate by $\tilde{\psi}\_{d,i}$. We then some standard machine learning algorithm to search for an $\hat{F}$. Now because $\hat{F}$ is an approximation of $\tilde{F}$ we go ahead and predict the $\hat{\psi}\_{d,i}$ which are not necessarily the same as the $\tilde{\psi}\_{d,i}$.

Next we compute the probabilities $\hat{P}(\theta\_{d,i})$ given our $\hat{\psi}\_{d,i}$. With these $\hat{P}(\theta\_{d,i})$ in hand we define an update of our $\tilde{\psi}\_{d,i}$:

$$\tilde{\psi}\_{d,i} \mathrel{+}= \begin{cases} 
      -\hat{P}(\theta_{d,i}) & i \neq s \\
      1 - \hat{P}(\theta_{d,i}) & i = s 
   \end{cases}
$$

And then repeat the entire process above.

At this point you may be wondering how this works. What's the intuition here? First a point of clarification. We are using the $\theta_{d,i}$ notation to keep which choices go with which decisions clear. But in general there can be cases where $\theta_{d,i} = \theta_{\delta,k}$. That is the same choices can show up in multiple decisions. So suppose for now that we have a choice $\theta$ that may show up as multiple $\theta_{d,i}$. This means that there is a corresponding $\psi$ that we are trying to estimate. 

If our estimator is attempting to predict the mean of $\tilde{\psi}$, then updates to $\tilde{\psi}$ will stop when the sum of updates from non-selections equals the sum of updates from selections:

$$\sum_{d\in !S}\hat{P}(\theta_{d,i})=\sum_{d\in S}\left(1 - \hat{P}(\theta_{d,i})\right)$$

There's a couple things to note about this balance:

1. It is a real balance. Changing $\tilde{\psi}$ will increase one side while decreasing the other. 
2. The right side indicates how far we are from "predicting" all of the selected cases (i.e. getting $P(\theta_{d,i})=1$)
3. The left side indicates how far we are from "predicting" all of the non-selected cases (i.e. getting $P(\theta_{d,i})=0$)

Given we don't want to over or under predict $\theta$ in any of our choices this seems like a good balance. 

Next note that if $\tilde{\psi}$ is low then the left side dominates and $\tilde{\psi}$ will be lifted. If $\tilde{\psi}$ is too high the opposite is true. Finally as we get closer to the "right" $\tilde{\psi}$ the balance will get closer and closer to zero allowing us to zone in on our answer. 



