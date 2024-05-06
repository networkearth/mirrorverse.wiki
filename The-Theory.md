# The Theory

The groundwork for this whole thing is a specific [Strategy for an IBM](Strategy-for-an-IBM). This odds-based utility model is the groundwork for multi-modality. 

A basic odds based behavior model was documented here - [Fishy Friday 2024 04 05](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_04_05.md)

The theory around how to train one of these odds models is given actual decisions (simulated or otherwise) is given here - [Fishy Friday 2024 03 29](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_03_29.md). Also described is the first debugging tool for looking for autocorrelations that may not be clear from the indvidiual training metrics. 

## Blake, The Fish Aren't Real

One obvious criticism of an individual based model (IBM) for a species is that... well... there are a lot of individuals. The number of pollock, as an example, number in the billions. So at first glance wouldn't that mean a simulation would require billions of individuals?! And it gets much worse when you think about the fact that pollock are preying on other species and so a simulation of them might also require the simulation of all their prey items as well (which ostensibly are even more numerous). How can such an endeavor ever be feasible?

The answer, quite simply, is it probably isn't. But it also isn't necessary. Building a *true* IBM would be like trying to model yourself as a simulation of electrons, protons, and neutrons. The fact of the matter is that as you jump from one level of scale to the next the details of the smaller scales begin to wash themselves out. This is why we talk of gasses and fluids instead of agglomerations of molecules, speak of tissues instead of masses of individual cells, and why people can study societies without needing to know a whole lot about each individual person in that society. Newer, higher level structures emerge that can be studied on their own - assuming we don't need to know the very specific details of their constitution. Yes, technically there are loads of momentums, charges, and other interactions in the molecular chaos that is a gas, but I don't really need to know any of these details and can instead describe things in terms of temperature, volume, and pressure. A gas becomes its own structure above and beyond the individual atoms that it's built from. 

These "emergent structures" are what we have to depend upon in order to make an IBM work. But this also means that the "individual" in an IBM is not equivalent to a fish you could really catch. Instead it represents some kind of emergent component of behavior at a level we care about. As an example, we don't really care where each individual salmon is at each moment. However we very much care about where salmon tend to go over week or month scales and what kind of overall distribution this gives us. So rather than simulating an individual salmon we can instead model the "tendencies" of salmon at an aggregate level (say some specific H3 resolution at some specific month or week level time step). At this level we know longer care about modeling the many millions of salmon that are out there, but instead simulating enough individuals that we capture the variability in salmon behavior. Furthermore at this scale we no longer need to worry about, say, the specifics of how a salmon hunts as such behavior is likely washed out at this level and this reduces the complexities in keeping multiple states across many different species at once. 

The key here is to recognize that our individual is not really an individual but instead a reflect of many individuals at a broader scale. As such I will refer to these as "Diffusers" in the sense that they are a kind of diffuse reflection of behavior (incorporating both general direction but variability as well). 

We could therefore term this kind of modeling "Diffuser Based Modeling". 

One can also flip this reasoning on its head to gain a rather practical insight. If I'm only interested in simulating at a specific level where a kind of emergence occurs, then simulating at any lower level is actually quite useless because all of the detail I'll be working with will actually just wash itself out at the level of the emergent structure. Therefore being very careful about what level I care about is important in just ensuring I don't waste a bunch of effort and compute. 

#### What's the Point if They Aren't Real?

At this point you may be wondering why we'd even bother with the notion of an "individual" if all we're doing is working with emergent structures. For example if I'm modeling movement isn't it enough to just model literal diffusion - i.e. how fish move into and out of cells in my spatial grid? The value of explicit simulation of an identifiable entity over time is that you can understand how changes to that entity at one moment in time effect things far later. Only if I know *this* particular individual diffuser is going to end up in this other *specific* space at some later point in time can I signal that, say, taking these fish might influence recruitment somewhere else on the planet. The tie through both space and time is very useful for simulating the effects of things like management changes. 

So, with diffusers we get the advantages of an IBM in terms of simulation without the crazy costs in scale. 

#### Hierarchy is Key

So what, you may ask, happens if we want to know things at a lower level than our current diffuser? For example suppose my diffuser has the ability to model migratory patterns of salmon but I'm also interested in lower level patterns of abundance like habitat usage? As we've just pointed out modeling such things will get washed out at the migration level (we're assuming these things are at two different levels of emergence) so we don't want to include it in that model. Yet we still want to model it. 

The key here is to recognize that we have two levels of a hierarchy and therefore will end up with two models. One DBM to manage higher level migratory patterns and one to deal with low level patterns such as habitat usage. So now, instead of building one IBM to rule them all we've got a hierarchy of DBMs managing each level of emergence. 

What's really nice about this is that when we then want to go ahead and run simulations we'll actually have a reasonable degree of parallelism that just comes implicitly from our hierarchy itself - the higher level models feed into lower level models that can be run in parallel with one another and so on. 

<img width="666" alt="Screenshot 2024-05-02 at 7 52 10 AM" src="https://github.com/networkearth/mirrorverse/assets/16074833/00aa0a31-f075-4640-8b86-6919fffc5d44">

The other useful feature is that it gives us parallelism in terms of building these models in the first place. In theory each group can more or less focus on their own level of emergence allowing for these models to be built in parallel by several people all at the same time. 

## Broad Scale Migratory Patterns

### Effort is Required when Dealing with CWT

One can use CWT data alone to determine the relative density of specific age+region cohorts of salmon as a function of space. This is because in any region you can sum up the catches of each cohort and compare them to one another. We'll call these relative densities $d_{r,c}$ where $r$ is a retrieval region and $c$ is a specific cohort. Obviously we have:

$$\sum_c d_{r,c}=1 \enspace \forall \enspace r$$

Now suppose we are interested in understanding not just the relative densities among cohorts per region but instead the proportions by which a specific cohort $c$ divvies itself up amongst regions. I.e. if $N_c$ represents the surviving population at the time of retrieval and $n_{r,c}$ is the number from cohort $c$ in region $r$ then we want the $\rho_{r,c}$ from the following:

$$n_{r,c}=\rho_{r,c}N_c$$

We can connect these back to our densities with:

$$d_{r,c}=\frac{\rho_{r,c}N_c}{\sum_u \rho_{r,u}N_u} \rightarrow d_{r,c} \sum_u \rho_{r,u}N_u - \rho_{r,c}N_c=0$$

However we can observe that $n_{r,c}$ will do us just as well because the ratios of these amongst regions will bring us back to the ratios of our $\rho_{r,c}$ which is really all we're after. So we have:

$$d_{r,c} \sum_u n_{r,u} - n_{r,c}=0$$

which is linear in $n_{r,c}$! At this point we might try to solve this system of equations to get our $n_{r,c}$ but we'd be in a spot of bother because there are actually fewer constraints than variables. If $R$ is the number of regions and $C$ the number of cohorts we obviously have $R \times C$ $n_{r,c}$'s but while we have $R \times C$ densities as well, for each region $r$ one of those densities is totally dependent on the others. So we actually have only $R \times (C-1)$ equations defining constraints. 

So where is our flexibility showing up (given we'll have a group of solutions rather than a single solution). Well note that for any region $r$ given our system of equations will look like:

$$d_{r,c} \sum_u n_{r,u} - n_{r,c}=0$$

that if we take any solution $n_{r, u}$ for this region, we can multiply the $n_{r,u}$ by anything we like and still satisfy that constraint because the right hand side is zero. This means we have the freedom to choose a set of arbitrary constants $\alpha_r$ to multiply any solution by to get another, just as valid, solution. 

And this means that when we go to take our ratios we'll end up with:

$$\frac{\alpha_r n_{r,c}}{\alpha_s n_{s,c}}\approx \enspace ?$$

I.e. we can make the ratios whatever we like! Short of it is that there's no way to know what the relative densities across regions *in cohort* are from just the densities per region *across cohorts*. We need some additional information to provide a series of $R$ additional constraints that will set the $\alpha_r$ to values that give us a solution that's meaningful. In otherwords we need at least $R$ estimates of abundance across all of these cohorts to get our answer. 

To get large scale migration patterns from CWT we need effort data as well. 

## Fine Scale Habitat Use

### Preference Modeling

Our DBMs are based on odds modeling which, more or less, gives us a model of preference. However it gives us a model of preference *given* some set of decisions. This distinction is important because it means we're not assigning global value to anything, we're instead just asserting that if some set of options are available to you, here are the odds at which you'd pick them. 

Now normally when thinking of modeling preferences, in my experience, we think about things more from the global perspective. For example with regards to habitat we might ask - what makes for good habitat and try to model that. The hope is that in so doing we can discover the places where a specific species is likely to more abundant (or identify areas they depend on for their abundance). However there's a catch here because there's a lot more going on when animals choose habitat than just the habitat itself. 

To illustrate this suppose you have a some people living on one side of a mountain range. In all likelihood they will explore around on their side of the mountain and find a suitable area to build a village. However it's entirely possible that on the other side of the mountain is way better land. Yet because the mountain range is so daunting they'll never find that better area. Does that mean we should conclude the other side of the mountain is inhospitable? Not at all! It is indeed great land even though the "abundance" there is zero. Instead we should conclude that each side of the mountain represents a different "strata" even though the actual nature of the land may be quite similar. 

The point here is that in understanding habitat use (or any situational covariate) one must remember that it's behavior driving choice not necessarily some global model of goodness - and that means modeling local decision making is going to be required to understand how "mountains" arise and separate otherwise similar looking strata. 

To test this out I went and ahead and built a very simple single feature odds model for salmon distribution. The single feature was just elevation (or equivalently, depth). Then I was able to determine for each h3 cell what the likelihood of choosing each neighboring h3 cell was. This gave me a "movement probability" matrix. I then dropped a uniform distribution of "salmon" down across the h3 cells and repeatedly applied the movement probability matrix to arrive at a "stable" distribution. The following plot is the logarithm of abundance in each h3 cell that resulted for the cells I was looking at. 

<img width="864" alt="Screenshot 2024-05-02 at 8 33 43 AM" src="https://github.com/networkearth/mirrorverse/assets/16074833/83922e99-4920-4811-a8cd-66b5db6b1b44">

What's neat about this is that you can easily see this islands forming around interesting bathymetry. The gulfs between these islands are formed from very deep areas (which from the PSAT data I have salmon don't tend to prefer). Now do I expect loads of salmon far out west? Not necessarily, but what I do know is that if I were sampling this whole area I'd want to treat those islands as different strata even though there "habitat" has similar preference. There are "mountains" between and we have to recognize this if we want a reasonable abundance estimate. 

### Stratification with Preference Modeling

- https://github.com/networkearth/mirrorverse/blob/main/docs/studies/Stratification.html (you'll need to download and view in browser)

# Open Questions

- How are we going to add in multi-modalities?
  - CWT Data
    - CWT data for juvenile distributions
      - First experiment - [Fishy Friday 2024 04 12](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_04_12.md)
    - CWT data for adult distributions
  - Acoustic surveys?
  - Trawl data?
  - Fishery dependent data?