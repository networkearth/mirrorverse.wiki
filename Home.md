# What is the purpose of `mirrorverse`?

>`mirrorverse` is an attempt to push fisheries modeling further down the data volume pathway by finding techniques that allow us to build fine-grain spatio temporal models using as many kinds of data at once as possible. 

At the moment? `mirrorverse` is nothing more than a dream. But I'd like to think that it's a rather neat one. It started with a deep dive into how we manage fisheries (that salmon on your plate comes from somewhere and there are awesome folks trying to make sure it'll still be on your plate for years to come).

Fisheries management is a field that has no lack of interesting and impactful puzzles that need solving. How many fish are out there today? Where are they? What component of the population did we catch? Where do they spawn? When do they spawn? How many fish can we expect to have in the future? How will climate change affect them? How do new fishing techniques affect them? How do the techniques we have now affect them? How do different species interact with each other? How don't they? The list, as you can tell, goes on and on. 

Underlying each and everyone of these questions is a problem that's simple to state and devilishly hard to answer - how does one count fish? From the beginning of fisheries management some form of this question has always existed. At first it was more or less - how many *total* are out there (of any specific species)? Later came the question of how many at each age? Then there was the question of how many young can be expected? And more recently where are they specifically?

Clearly all of this leads to a sort of "ultimate" counting question - could I know where and when all the fish are in real time? Where, when, how old, which species, and so on at the finest grain possible. If you had this kind of data you could answer just about any question you like. 

Problem is, counting fish even at one point in time is devilishly hard. In pretty much all cases one can only take a sampling of fish - a sample which is then extrapolated using all kinds of fancy, mathematical models. But even one sample gets really expensive. Take one of the most thorough samples out there - the Eastern Bering Sea Bottom Trawl. This requires two ships to go fishing for effectively months just to get "one" sample of the Eastern Bering Sea. Imagine what would be required to get live updates! 

Point is, creating a live view of fish from actual instrumentation is just way too costly (although maybe some future technology will make it feasible). So instead, if we want that fine grain spatio-temporal model, we're going to need to get clever. 

Cleverness depends on one simple thing - structure. We know what phase the moon will be in tonight because we have discerned the structure of orbital mechanics. We know when to plant your favorite flower by having observed many such flowers, experimented with them, and thereby found a component of their structure. You can take a moment to look away from the road and change the music playing while driving because your brain has intuited some aspect of the structure of driving behavior. Structure allows us to take seemingly complicated phenomena and describe them with far less information. The number of points in space the earth could occupy boggles the mind and yet we can describe where it *actually* ends up with only a handful of parameters (to a reasonable degree of precision). 

The point is simple - if you don't want to have to measure it all you *have* to find the structure. And the more structure you're able to find, the less data you need to actually go out and measure. 

So how do we find structure? By fitting math to data. Whether you're creating the kinds of equations you find in physics, using statistics in wildlife biology, or creating immense models of human language it's the same thing every time - data used to fit math. Basically the math allows you to abstract the kinds of structure you think are possible and the data lets you pick out the structure that's real. So if you're fitting a line you've got two parameters - a slope $m$ and an intercept $b$. There are infinitely many of these combos possible and you use your data to find the most like two. If you're not sure whether your structure is quadratic or linear you get a new term to build the equation - $nx^2 +mx+b$. And so, you need more data to fit all three. You get the idea, the more data you have, the less you need to blindly guess about the structure and the more you can let the data do the guiding. 

So... given we're don't want to have to blindly guess the structure in all the interesting species distributions out there we're definitely going to want to stay on the side of more data - indeed the more the better. 

Now there's trawl data out there, tagging data of various kinds, fisheries dependent and fisheries independent data, and so on. And there are loads of studies that use each one these to attempt to answer one kind of question or another. But what if you didn't have to be picky... what if you could use them all? 

That, right there, is the dream that `mirrorverse` is. It is an attempt to push fisheries modeling further down the data volume pathway by finding techniques that allow us to build fine-grain spatio temporal models using as many kinds of data at once as possible. 

# How Did We Get Here?

1. I'd like to build toolkit to that empowers quantitative modeling in wildlife management.
2. I realized that one piece of toolkit that seems to be rare/missing is the connection between behavioral data/science and management.
3. However there are _a lot_ of questions that can be approached with such data and I know that good toolkit comes from both relevance but also synthesis (being able to reuse the same tools for many different questions). 
4. Upon inspection I realized that the answers to these kinds of questions is also the information required to build a simulation. Reverse it and one quickly realizes a simulation would provide the answers to the questions. 

**A focus on simulation provides a common goal and synthesis point.**

**Keeping the related management questions at hand ensures the tooling is actually relevant to real world problems.**

The goal then becomes to build toolkit around a spatio-temporal simulation.

# What is `mirrorverse`?

>`mirrorverse` is a toolkit for building multi-modal models that comes with a set of detailed directions for how to use those tools. 

Alright, so we know what `mirrorverse` is trying to acheive but it is in the how that *what* `mirrorverse` becomes clearer. 

There's absolutely no way that `mirrorverse` could ever *be* all the models out there for every kind of fish. So that's not what `mirrorverse` is about. Instead `mirrorverse` is about providing the means to build what I'll term "multi-modal" models easily. It's not a finished product (although there will be examples) but instead the **tools** needed to build a product of your own and **directions** on how to use them (because if a caveman found a laptop he'd probably just throw it away).

Think of it like a `scikit-learn`. It won't give you a traind model, but it makes training models, testing models, exploring data, and organizing and cleaning data very easy. 

# Where to Learn More

- [The Stakeholders](The-Stakeholders)
- [The Thing Itself](The-Thing-Itself)
- [The Theory](The-Theory)
- [The Development Process](The-Development-Process)

