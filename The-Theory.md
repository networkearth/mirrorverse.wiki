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


# Open Questions

- How are we going to add in multi-modalities?
  - CWT Data
    - CWT data for juvenile distributions
      - First experiment - [Fishy Friday 2024 04 12](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_04_12.md)
    - CWT data for adult distributions
  - Acoustic surveys?
  - Trawl data?
  - Fishery dependent data?