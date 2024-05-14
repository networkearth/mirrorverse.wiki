## What is Odds Modeling?

Suppose you are studying choice making. For each decision $d$ there are a series of $n_d$ options where we designate option $i$ by $\theta_{d,i}$. Assume that the probability of selecting $\theta_{d,i}$ is $P(\theta_{d,i})$. We could then imagine there being some (as of yet) unknown set of quantities $\psi_{d,i}$ defined by the following equation:

$$P(\theta_{d,i})=\frac{\psi_{d,i}}{\sum_k \psi_{d,k}}$$

That is the $\psi_{d,i}$ are the "odds for" $\theta_{d,i}$.

With this nomenclature established, Odds Modeling is simply the attempt to find the function that relates the individual decisions to their "odds for". In other words given the following equation

$$\psi_{d,i} = F(\theta_{d,i})$$

our goal is to approximate the function $F$ as well as we can.

## Why do Odds Modeling?

### Reasons to Predict Probabilities Instead of Outcomes

#### Relaxing Detail

> **Principle of Covariate Relaxation:** Models that predict probability allow us to dig into covariates of behavior on an as needs basis. Models that predict outcomes force us to uncover most (if not all) covariates.

Suppose you grid out the world and then study the movement of a creature. What you discover is that ~60% of the time the creature stays in place and ~40% of the time it decides to move to an adjacent grid cell. If you were to build a standard model of this creature's behavior without knowing anything else what behavior would that model predict? It would _always_ predict that the creature would stay in place. This is because standard, deterministic models _have_ to make a decision and the most likely decision is stay-in-place. 

Obviously in order to fix this you'll need to figure out what discriminates between the stay-in-place vs the move-about behavior. Suppose you discover it's based on the creature's mood. Then all of the sudden you also need to build a mood model. Perhaps you go out and collect data on moods and discover that your creature has three moods - scared, determined, and satisfied. What distinguishes between these? Perhaps it turns out to be some combination of how long ago the creature ate, its own metabolism, and whether there are predators around. 

Well now you've got a whole new set of models to build! And you can see how this keeps on going and going and going until you have a totally unwieldy set of models, states, and simulations in front of you.

Imagine instead of predicting the choice itself, you predicted its probability. Then your original model would predict 60% for stay-in-place and 40% for move-about. So right out of the gate instead of having a model that predicts entirely stationary creatures you'd have creatures that move about at roughly the right pace. You might still want to look into what discriminates between the two behaviors so you can be more precise about when movement actually happens but its not as if your simulation is totally useless until you uncover every hidden state out there. 

#### Avoiding Inherent Bias

> **Principle of Inherent Bias Avoidance**: Because deterministic models _have_ to make a choice and are never 100% accurate they _will_ lead to a bias away from the most common kinds of behavior. Probabilistic models can avoid this.

Suppose I have two classes. For example fish-at-depth or fish-near-surface. And suppose in general fish-near-surface is more common at 70% of the observed time. The suppose I go ahead and train a model on a nice, class balanced, dataset with some useful covariates that allow me to predict each class correctly 90% of the time. When I scale my model up to the real data that'll mean that 10% of my fish-near-surface ($(1-0.9) \bullet 0.7 = 0.07$) get misclassified as fish-at-depth while 10% of my fish-near-depth ($(1-0.9) \bullet 0.3 = 0.03$) get misclassified as fish-near-surface. This will mean that in my predictions 59% ($0.9\bullet 0.7 - 0.07 + 0.03=0.59$) of my observations are classified as fish-at-surface and 41% are classified as fish-at-depth. That's a drop of more than 10% even though my accuracy was 90% for both classes!

Just by having the model _have_ to choose a class prediction and the fact that those classes are not balanced in reality means we've pushed a bias into whatever analyses or simulations we may be doing. 

However if we predict probabilities instead of outcomes this problem simply goes away. 

### Reasons to Predict Odds Instead of Probabilities

Predicting $P(\theta_{d,i})$ directly only makes sense if I can guarantee that for all choices $i$ in decision $d$: 

$$\sum_i \hat{P}(\theta_{d,i}) = 1$$

Otherwise I will have no choice but to regularize my probability with:

$$\hat{P}(\theta_{d,i}) = \frac{\hat{P}(\theta_{d,i})}{\sum_k \hat{P}(\theta_{d,k})}$$

At this point we're predicting a pseudo-probability that has little to no meaning as any for any set of non-zero constants $\alpha_d$,  $\alpha_d \hat{P}(\theta_{d,i})$ is a perfectly valid solution. $\psi_{d,i}$ requires the same regularization but enables direct interpretation of our predictions. Any two odds for can be brought together to understand the odds that one choice would be made as compared to another. 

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



