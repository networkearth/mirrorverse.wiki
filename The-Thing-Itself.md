# The Current Design

## Broad "Mission"

> To use behavioral data to inform generating distributions used for management decisions/modeling

## Use Cases

- **Environmental Modeling** - Because we are using models that can be trained on environmental covariates and are specifically predicting emergent behavior we can use these kinds of models to predict what would happen under various environmental situations (think warming, changes to prey or predator abundance, or changes to habitat).
- **Assessment of Management Changes** - Because we have an explicit simulation of a species (or species complex) we can simply try out new management paradigms in simulation. Want to setup a marine preserve? You could do it in sim. Want to change timing of fishing? Do it in sim. This should allow for a lot of experimentation to take place before trying anything in the real world. 
- **Assessment of Abundance** - Unless you're actually going out and measuring the whole space, all assessments (I know about) effectively take some kind of simulation and fit the parameters of that simulation using whatever data is available. This would be another simulation that could go in the toolkit but what would be special about this one is it's relatively fine scale representation of both space and time as well as a built in prior hypothesis on species distribution. I can only imagine this would be helpful. 
  - **Generating Strata** - [Local Behavior + Environment in Stratification](https://github.com/networkearth/mirrorverse/wiki/The-Theory#stratification-with-preference-modeling)
- **Knowledge Consolidation** - Because of how these things will get trained they should be able to take in many different kinds of data. As such these simulations will allow individual studies to (hopefully) become available to the process above in a direct, quantitative way. 

## POC Example - Chinook Salmon Distribution Modeling

### Hierarchy of Emergence

- **Broad Scale Migration Patterns**: CWT Data + Effort Data used to build a DBM using behavior optimization as opposed to direct odds fitting.
- **[Active] Fine Scale Habitat Use**: PSAT or Acoustic Data used to directly build an odds model. https://github.com/networkearth/mirrorverse/wiki/The-Theory#stratification-with-preference-modeling
- **Fine Scale Depth Occupancy**: PSAT data used to build an odds model.

## Toolkit

### Purposes

- **Building DBMs** - This is where we take available data and build the diffusers that we will later simulate with.
- **Fitting DBM Based Simulations** - This is where we take data we have to fit the parameters of our DBMs in simulation in order to have a simulation that represents reality (or a specific imagined reality). (As an example this part of the toolkit would be used during an assessment of abundance)
- **Experimentation in Simulation** - This is where we'd try different management strategies, look at different environmental conditions, or understand what would happen if the parameters of our simulation changed in some other way. 

### Known Components

#### Building DBMs
- **Odds Based Modeling** - This is toolkit for training DBM's once behavior data is present to be trained upon.
- **Behavior Optimization** - This is toolkit for using higher level behavior outcomes to fit DBM's through behavioral optimization - [Fishy Friday 2024 04 12](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_04_12.md#fitting-to-higher-level-data)
- **Data Warehousing** - When there's a lot of data flying around, having a consistent way to warehouse it (and explore that warehouse) is of the utmost importance.
- **Diagnostics for Training** - When building DBM's we need ways to easily diagnose what's going on and explore the data. 
- **Auto Documentation** - IBM's (and by extension a DBM) can get really confusing. Let's auto document to help with that.

#### Fitting DBM Based Simulations

TBD

#### Experimentation in Simulation

TBD


## Guidebook

TBD

# Development Iterations

## Epoch 1. Building DBMs

### Key Milestones/Experiments

- [x] Be able to build a DBM using direct behavior data [Fishy Friday 2024 04 05](https://github.com/networkearth/mirrorverse/blob/main/docs/fishy_friday/2024_04_05.md)
  - [ ] (**active**) I believe there's a quick(ish) win in using the DBM we have for fine scale movement to generate strata for abundance modeling.
- [ ] Be able to optimize a DBM using higher level behavior aggregates 
- [ ] Use at least three datasets to demonstrate multimodality
- [ ] Finish the toolkit and guidebook required to accomplish the above

## Epoch 2. Fitting DBM Based Simulations

TBD

## Epoch 3. Experimentation in Simulation

TBD

