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

3. As another a stretch of the word performance to include accurate analysis of the plots another constraint is only using color to indicate density.

_What is SQL's relationship with data visualization? What types of visualizations/interactions can it express? When is it not enough?_

First, SQL is the way to access the database which holds the actual data. It also is a way to express relational algebra in order to get the data back in an arrangement that aids in visualization. The rate at which data can be attained through SQL queries is a latency cost that should be considered and thus is an important technical consideration. It can help aid in many visualizations/interactions (I'm examining the case of using the results of an SQL query immediately for the visualization and ignoring post-processing as that opens up virtually endless possibilities as long as the latency cost is paid due the computational overhead) where the data that is stored is what is directly needed for the visualization and it is especially good when using multiple tables that have a specific relationship that can be modeled as a join. Furthermore, SQL does well with filtering and grouping data based on a shared value. SQL is not as good at tasks that require the data to be aggregated in complex ways, processed (programming languages are used to make up for this deficiency), or as stated in the Polaris paper, partitioned. 

## fp2358 Fei Peng

* In what specific ways does each system constrain the space of explorations that the user can perform, and how does the constraint enable better performance? (what does performance mean in each case?)

### Polaris 

In the introduction, authors say that "all intermediate specifications that can be created in the visual language are valid and can be interpreted to create visualizations". So the constraint of data exploration in Polaris stems from the design or grammar of its visual language used to create visual specification. Performance in Polaris means expressiveness.

1. Table Algebra. Polaris supports two types of data - ordinal and quantitative - and provides three operators - cross, nest and concatenation. Datatypes and operators limit the possible visual specification that users can created. For example, data selection that involves condition cannot be expressed: select the profit in January when the number of year is even and the profit in February when the number of year is odd. This constraint makes the system usable and robust because developers do not need to worry about validating visual specifications from users and users can always get response given whatever specification.

2. Graph Type. Although users can specify axes in graph, they must choose any graph type from what Polaris supports like rectangle, circle, glyph, etc. This is a trade-off between flexibility and succinctness. Suppose Polaris provides more flexible graph configuration for users, then the system will be really complicated and hard to use.

###imMens

imMens is designed for scenario with large dataset. So its performance refers to low latency during real-time display and small information lose after data reduction.

1. Size of dimensions are limited to at most four in order to support real-time brushing & linking. The bin count is also adjusted according to the size of sub-cubes. This constraint limits the dataset that user can used in imMens but reduces time and space required for computation.

2. Type of visualization. imMens supports 1D and 2D visualization of binned plots for four types of data: numeric, ordinal, temporal and geographic. Most of them involve color encoding without actual measure value display because values after data reduction are not representative. This is the inevitable result of data reduction that is required to transform the original big dataset to smaller data tile suitable for real-time data interaction. 

* What is SQL's relationship with data visualization?  What types of visualizations/interactions can it express?  When is it not enough?

Both Polaris and imMens are high-level tools for visual interaction based on actual databases. The first step of data visualization, selecting a subset of data that users need for visualization, is conducted by SQL queries. However, the motivation of these visualization tools is that SQL is hard to use if the analysts do not know SQL grammar or the computation is too complicated to be expressed in simple SQL script.

SQL cannot provide any visualization except for displaying simple spreadsheets. But SQL supports many interactions that involves complex computation such as aggregation, filter with conditions, comparison, etc. I think SQL can do any possible computation but the problem is that some task may lead to long, complicated and nested SQL script. So SQL is not suitable for graph display or users without database background. Besides, some data analysis may involve regression, machine learning or other advanced techniques. In that case, SQL is not enough. 