**Readings:**

* (required) [Polaris](https://columbiaviz.github.io/files/papers/polaris.pdf)
* (required) [imMens](https://columbiaviz.github.io/files/papers/immens.pdf)
* (optional) [Profiler](https://columbiaviz.github.io/files/papers/profiler.pdf)


**Questions:** Each of the three systems employ constraints over their interaction expressiveness in order to achieve performance.

* In what specific ways does each system constrain the space of explorations that the user can perform, and how does the constraint enable better performance? (what does performance mean in each case?)

Polaris and imMens are related to SQL.

* What is SQL's relationship with data visualization?  What types of visualizations/interactions can it express?  When is it not enough?


Create a new section with a subheading `## YOURUNI YOURNAME` and write the question answers in your section.


## ew2493 Eugene Wu

Example answers here

## bgw2119

###Polaris

_In what specific ways does each system constrain the space of explorations that the user can perform, and how does the constraint enable better performance? (what does performance mean in each case?)_

1. The explicitly identified constraint I found was that when creating "mappings of ordinal fields to orientation" is that the orientation for each mapping needs to differ by at least 30 degrees. This creates a limit of no more than six categories for the mappings (automatically created). Presumably this would decrease computational demands and thus increase the speed of the process.

2. Depending on what is meant by performance another item would be of note as well. The paper mentions when creating marks for visualizations a minimum (the constraint) size is chose such that the other properties of the mark besides size can still be identified. This is more of a natural constraint in that the system doesn't explicitly identify it (based on my reading). It enables better performance if performance is the accurate examination of the data visualizations. 


###imMens

_In what specific ways does each system constrain the space of explorations that the user can perform, and how does the constraint enable better performance? (what does performance mean in each case?)_

1. Limiting the number of dimensions to 4 is one such constraint. It improves performance as without it the visualization may run out of memory resulting in extremely poor speeds and a large reduction in the number of items able to be visualized.

2. Rectangular tessellations are used for binning instead of alternatives like hexagons because of the faster processing times of the rectangular approach (speed in creating data visualizations being the performance metric).

3. Again as a stretch of the word performance to include accurate analysis of the plots another constraint is only using color to indicate density.


