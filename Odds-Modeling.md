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

## Avoiding Noise During Convergence

Every model is prone to overfitting and this has some particular consquences when it comes to our convergence process. Specifically, imagine that during the first iteration our model overfits to a specific kind of noise that only it can pick up on given its input data. On the second iteration it will, once again pick up on that noise + the adjustment made. And so it will continue - in other words our odds for function will converge to the noisiness in the training data. 

What this looks like in practice is very simple. Suppose you break your data into a test set and a validation set and then iterate as normal but only train on the training set as you do. Now as you iterate record the goodness of fit at each stage between the new odds for and the last suggested odds for. What you'll find is that with each iteration the training set gets better and better, and so does the validation set until suddenly the validation set measure starts sinking. This is because the model is now fitting to noise specific in the training data set. 

How to get around this? Well remember that our model is effectively average out all of these adjuments according to the patterns in the features that it can find. So if there is noisiness in one dataset it is because it is picking up on something another dataset wouldn't. I.e. a model trained over the other dataset would wash out some of the noise from the former. So if we simple take a series of datasets and rotate through them as the training set as we look for convergence we'll avoid this converge-to-a-specific-dataset problem. 

However at the end of the day even if our convergence is saved our odds model is not quite out of the woods. This is because at the end, once we've more or less established the utility function we want it will still have been trained on a specific dataset. And so in that last iteration it will have picked up some noise that makes it appear to have overfit. Not this overfitting is no longer getting accumulated upon through our iterations but it still represents noisiness we may not like. 

But this is dealt with like in any other machine learning model - balance structure in your model with variance in your model to generate the results you want without seriously overfitting.

## Checking for Convergence

This is easy! One can either:

1. Watch metrics of the pointwise differences between the utility functions created with each iteration. Or...
2. Watch a performance metric like likelihood and stop when that metric has not been meaningfully changing. 

## Why Typical Measures Don't Work - Likelihood

Alright we've got a function $\psi = F(\theta)$. Now what? How do we tell models apart in terms of their performance? Well typically we'd use measures like accuracy or explained variance or mean absolute error or something like that. But these don't work particularly well for this kind of problem (indeed they can be absolutely misleading). To see why consider a simple example. 

Suppose you have a situation where there are 5 options one of which happens 60% of the time while the other four happen 10% of the time each. And suppose for now that there are simply no features you could use (or have found) to discriminate beyond this. Therefore we know that our utility function will produce exactly these probabilities for each of the given options. 

So for example, we can look at the mean error between the prediction (as a probability) and the actual results. For option 1 we have $0.6 \bullet 0.4 + 0.4 \bullet 0.6 = 0.48$. This is just the probability that we have a 1 in our actuals multipled by the error in that case (1 - 0.6) plus the probability that we have a 0 multiplied by the error in that case (0.4 - 0). The mean absolute error for our other four cases would be $0.1 \bullet 0.9 + 0.9 \bullet 0.1 = 0.18$. 

Now suppose we have a model that simply predicts 1 everytime option 1 occurs and predicts 0 for everything else. In this case we'd have $0.6 \bullet 0 + 0.4 \bullet 1 = 0.4$ and $0.1 \bullet 1 + 0.9 \bullet 0 = 0.1$. So our overall mean absolute error has decreased! And this makes sense because if I'm going to _have_ to predict something I'm just going to predict the most likely case. 

Most machine learning models think in this way (as we've discussed elsewhere). They try to think, what would be the best decision if I had to make a decision and the metrics used reflect this. Such metrics thus fail our unbiased predictions as being not optimal. We therefore have to choose something else.

Thankfully the option for us is quite straightforward and well known. We simply want to know, given the odds model we have, how likely is the data we're evaluating over? If our odds model is giving more discriminatory and accurate probabilities it'll score higher. 

So now our metric is:

$$\prod_d P(\theta_{d,s})$$

However this is going to work a lot better in log form:

$$\sum_d \ln{P(\theta_{d,s})}$$

And to make it more comparable across different datasets (as this is obviously cumulative at the moment):

$$exp \left( \frac{1}{|d|}\sum_d \ln{P(\theta_{d,s})} \right)$$

which is sort of akin to the "middle tendancy" of the probabilities predicted per outcome. 

## Guassian v Odds Modeling

So we are predicting eventually probabilities of outcomes instead the outcomes themselves. How does this differ from typical statistical modeling or Guassian processes? 

For the first the difference is that at no point are we assuming anything about the underlying distribution. So while both models end up with a distribution, ours has its form learned rather than assumed and parametrized. 

In terms of the contrast with Guassian processes, Guassian processes predict, given a set of features, a probability distribution of outcomes. We on the other hand take several different feature vectors, each representing a different potential outcome, and predict the probabilities of those. Two advantages are thus gained.

1. We control the outcomes and therefore can model any combination of decisions we would like. For Gaussian processes to work we have to create a new feature that represents the continuum of our choices (which has a lot of implications on what those choices can look like).
2. We can specify information per outcome. The only way to do this with our Guassian process is to create a single feature vector that has _all_ of our information smashed into across all of our options, _and_ that clearly has some kind of meaningful ordering to it. Enter the curse of dimensionality.

## The Steps

In building an odds model we must:

1. Choose the folds of our training data that will be rotated through to ensure we don't converge noise into our odds for dataset that we're building.
2. Run our convergence iterations until convergence is reached. 
3. Record the in sample and out of sample value against a validation set.
4. Repeat for several sets of hyper parameters until we get a good balance of overfitting/predictive power.

## The Three Stooges 

Overfitting can be solved with (roughly) three things:

1. Adding more, independent, data.
2. Increasing the bias in the model (hyper parameter tuning)
3. Reducing the dimensionality of the data.
4. Giving data that has clearer patterns in it. 


All of these work to reduce the noise the model either has to work with or the flexibility the model has to remove that noise. 

The last one is of particular importance. If you hand a model of sleep/wake patterns the hour of the day and the timezone, the model has to learn how hour and timezone turn into day and night. This, is generally more work and you might have additional noisiness in the data and you've got more dimensionality. So you're making life difficult for the model for no reason. If instead you do the preprocessing to give a good clear feature like daytime (True, False) at the start then you'll have fewer issues with this like overfitting. Understanding the "physics" of your problem, so to speak, can go a long way toward creating real predictive power. 

From these we can think of three steps to use when fitting models:

1. Gather as much data as possible.
2. Create the best features you can.
3. Reduce the dimensionality of the data.
4. Hyper parameter tune aggressively.



