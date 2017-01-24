**Readings:**

* (required) [D3](https://scholar.google.com/scholar?q=D%C2%B3+Data-Driven+Documents)
* (required) [Vega-lite](https://idl.cs.washington.edu/files/2017-VegaLite-InfoVis.pdf)
* (optional) [DVMS](http://sirrice.github.io/files/papers/ermac-vldb14.pdf)


**Questions:** All languages have trade-offs in terms of what they can express and how easy it is to do so. In each of the papers

* How do they model (interactive) visualizations?
* Describe their trade-offs.

Create a new section with a subheading `## YOURUNI YOURNAME` and write the question answers in your section.


## ew2493 Eugene Wu

Example answers here

## bgw2119 Brennan Wallace
### D3

**How do they model (interactive) visualizations?**

D3 uses the document-object-model elements of a browser to display/represent data that has been bound to the elements. How the elements are styled and how the data is bound gives the programmer the control of how things are displayed, especially how the DOM element style depends on the value of the data element it represents. 

On a tool level D3 seems to be called similarly to jQuery (especially for selections) with some extra features and modules for mapping data to elements, speeding up the development of visualizations (help with layouts for example), and handling user input.

**Describe their trade-offs:**

**Pros:**

Web-based so creations are easily accessible.

Does not require a new lexicon, rather attaches data to elements in the DOM.

Can use web-standards and typical technologies such as CSS.
This also means that there is more support and knowledge re-use.

Non-capsulated control flow and representation allows easier debugging.
This in part because there is no hidden internal state that may or may not match the users expectations. 

**Cons:**

Web-based so slower than a compiled programming language. 

Not a “toolkitspecific scenegraph abstraction” so it is not cross-platform.
This also means it may have a more verbose syntax.