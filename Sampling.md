**Readings:**

* (required) [PFunk-H](https://columbiaviz.github.io/files/papers/pfunk.pdf)
* (required) [Sample+Seek](https://columbiaviz.github.io/files/papers/sigmod16sampleseek.pdf)
* (optional) [WanderJoin (SIGMOD16 best paper award)](https://columbiaviz.github.io/files/papers/wanderjoin.pdf)


**Questions:** These three papers are examples are example of different approaches to sampling.  

* A simple approach would be to take a uniform random sample of the database, store that, and use the sample exclusively to answer database queries.  What is the fundamental problem of this approach?
* If we want to approximate the result of a join query (e.g., `SELECT ... FROM T1 JOIN T2 ON T1.a = T2.b`), we might draw independent samples S1 from T1 and S2 from T2 and perform a join on S1 and S2.  What's the fundamental problem of this approach?

Bonus question

* Sampling is a useful operation in data visualization.  Can the two (three) papers above be used for the same types of data visualizations/interactions, or is each applicable for specific scenarios?

Create a new section with a subheading `## YOURUNI YOURNAME` and write the question answers in your section.


## ew2493 Eugene Wu

Example answers here

