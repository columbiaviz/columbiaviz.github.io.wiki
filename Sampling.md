**Readings:**

* (required) [PFunk-H](https://columbiaviz.github.io/files/papers/pfunk.pdf)
* (required) [Sample+Seek](https://columbiaviz.github.io/files/papers/sigmod16sampleseek.pdf)
* (optional) [WanderJoin (SIGMOD16 best paper award)](https://columbiaviz.github.io/files/papers/wanderjoin.pdf)


**Questions:** These three papers are examples are example of different approaches to sampling.  

* A simple approach would be to take a uniform random sample of the database, store that, and use the sample exclusively to answer database queries.  What is the fundamental problem of this approach?
* If we want to approximate the result of a join query (e.g., `SELECT ... FROM T1 JOIN T2 ON T1.a = T2.b`), we might draw independent samples S1 from T1 and S2 from T2 and perform a join on S1 and S2.  What's the fundamental problem of this approach?

Bonus question

* Sampling is a useful operation in data visualization, but it's not clear when and how it can be best employed.  What do you imagine are the ideal or worst scenarios (e.g., the visualization, resource availability, type of data) for the sampling approaches in the above papers?

Create a new section with a subheading `## YOURUNI YOURNAME` and write the question answers in your section.


## ew2493 Eugene Wu

Example answers here

## bgw2119 Brennan Wallace

_A simple approach would be to take a uniform random sample of the database, store that, and use the sample exclusively to answer database queries.  What is the fundamental problem of this approach?_

From the perspective of PFunk-H there is an issue that the sampling could result in the perception of the data being different because the sample (randomly) does not represent the characteristics of the source data to the extent where a investigator's perception of the nature of the data would be affected. 

Similarly, from the perspective of the Sample + Seek paper the issue might be thought of as having a sample distribution that is so different from the actual distribution of the data that the analysis is compromised.

These two views are essentially the same the first being the perceptual effect of the second.


_If we want to approximate the result of a join query (e.g., `SELECT ... FROM T1 JOIN T2 ON T1.a = T2.b`), we might draw independent samples S1 from T1 and S2 from T2 and perform a join on S1 and S2.  What's the fundamental problem of this approach?_

The two problems identified before are still true. The two samples may not be representative enough of the total data to produce a join with a similar distribution as a corresponding join of the entire data set. 

_Sampling is a useful operation in data visualization, but it's not clear when and how it can be best employed.  What do you imagine are the ideal or worst scenarios (e.g., the visualization, resource availability, type of data) for the sampling approaches in the above papers?_

Ideal would be simple easy to calculate distributions of the entire dataset with few outliers (or when outliers are not important). Also having many data points would be good but, if there are few then the entire data set could be used anyways. 

Worst case would be when there are outliers and outliers are important as they could be missed even when  checking the distribution. Also if the distribution is hard to determine (possibly due to the size of the data or because of an unusual distribution, perhaps non-continuos) that would be difficult for these tools/approaches to deal with.   