## Introduction

### Definition

### Utility

## Dimensional Fact Model: A Conceptual Model For Data Warehouse [[1]](#1)

### The Dimensional Fact Model

A _dimensional scheme_ consists of a set of _fact schemes_ that are represented by directed, acyclic and weakly connected graphs.

The components of a fact scheme are:
* **facts** - represent the focus of interest for the decision-making process (e.g, sales and shipments)
* **measures** - valued attributes which describe the fact from different points of view (e.g, each sale is measured by it's revenue)
* **dimensions** - represent discrete attributes which determine the minimum granularity adopted to represent facts (e.g, sale dimensions: product; store; date)
* **hierarchies** - are made up of discrete _dimension attributes_ linked by -to-one relationships, and determine how facts may be aggregated and selected significantly for the decision-making process. The root of a hierarchy is a dimension. A hierarchy rooted in the **product** dimension will probably include dimension attributes such as: **type**, **category**, **department** and **department manager**. Hierarchies may also include _non-dimension attributes_ that contain additional information about a dimension attribute. A non_dimension attribute about dimension attribute **department** can be: **department address**.

![alt text](https://www.researchgate.net/profile/Matteo-Golfarelli/publication/2292793/figure/fig1/AS:669437120241693@1536617655739/The-SALE-fact-scheme.png)

As we can see in the figure above, a fact scheme is strucutered as a quasi-tree whose root is a fact. A fact is represented by a box which reports the fact name (SALE) and, usually, one or more measures ({qty sold, revenue, nº of customers}). Dimension attributes are represented by circles and are attached directly to the fact ({product, store, date}). Non-dimension attributes are always terminal within the quasi-tree, and are represented by lines (e.g, phone).

Subtrees rooted in dimensions are hierarchies. The arc connecting two attributes represent a -to-one relationship between them (e.g, there is a many-to-one relationship between city and county).

Optional relationships between pair of attributes are represented by marking with a dash the corresponding arc. For instance attribute diet take a value only for food products; for the other products, it will take a conventional null value.

A measure is additive on a dimension if its values can be aggregated along the corresponding hierarchy by the sum operator. If this appens mj (measure j) and dj (dimension j) are connected by a dashed line labelled with all aggregation operators (if any) such as AVG, MIN or MAX.

### Fact Instances

_Primary fact instances_ represent the units of information present within the Data Warehouse, each characterized by exactly one value for each measure. In the sale scheme, each primary fact instance describes the sales of one product during one day in one store adopting one promotion (can include 'no promotion').

Not every possible combination of values necessarily originates a primary fact instance. For instance, in the sale scheme, a missing primary fact instance denotes that a product was not on sale on a given day in a given store; this is different from having qty=0 which means that the product was on sale but it remained unsold. To solve this, it might be reasonable to assume that all products are always on sale, hence, that a missing primary fact instace denotes that the product remained unsold.

Since analysing data at the maximum level of detail is often overwhelming, it may be useful to aggregate primary fact instances at different levels of abstraction, each corresponding to an aggregation pattern (_secondary fact instances_); if a given dimension is not interesting for the current analysis, aggregation is carried out over all the possible values that a dimension can assume. This operation is called _**roll-up**_ in OLAP terminology. Aggregating patterns has to be done carefully since not all of them are legal aggregations, such as {brand, month} in the sale scheme being that 'nº of customers' cannot be aggregated along the product hierarchy.

### Representing queries on the dimensional scheme

### Additivity

### Empty Facts

## References
<a id="1">[1]</a> 
Golfarelli, Matteo, Dario Maio, and Stefano Rizzi. 1998.
“The Dimensional Fact Model: A Conceptual Model for Data Warehouses.”
International Journal of Cooperative Information Systems.
https://doi.org/10.1142/s0218843098000118.