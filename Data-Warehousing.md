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

DW queries are aimed at extracting summary data to fill structured reports to be analysed for decisional or statistical purposes. On the DFM, a DW query can be represented by the set of fact instances, at any aggregation level, whose measure value are to be retrieved.

To denote sect of fact instances we use _fact instance expressions_. A fact instance expression has the general form:

1. <_fact instace expression_> ::= <_fact name_>(<_pattern clause_>;<_selection clause_>)
2. <_pattern clause_> ::= comma-list of <_pattern elements_> (describes a pattern)
3. <_pattern elements_> ::= <_dimension name_>|<_dimension name_>.<_attribute name_> (set of Boolean predicates which may either select a subset of the aggregated fact instances or affect the way fact instances are aggregated)
4. <_selection clause_> ::= comma-list of <_predicate_>

If an attribute involved either in a patter caluse or in a selection clause is not a dimension, it should be referenced by prefixing its dimension name.

5. <_measure values_> ::= <_fact instace expression_>.<_measure_>

Examples (using internal and external predicates):

* SALE(data, product, store, promotion; date.year>'1995', product='P5').qtySold - returns the quantities of product P5 sold in each store, with each promotion, during each day since 1995.
* SALE(data.month, product.type; data.month='JAN98', product.category='food') - denotes the total sales of each type of products of category 'food' for January 1998. Predicate on month and category are external since it restricts the sert of secondary fact instances to be returned.
* SALE(data.month, product.type; data.month='JAN98', product.brand='General') - denotes the total sales of each type of products of brand 'General' for January 1998. Predicate on brand is internal since it selects which primary fact instances will form each secondary fact instance.

### Additivity

### Empty Facts

## References
<a id="1">[1]</a> 
Golfarelli, Matteo, Dario Maio, and Stefano Rizzi. 1998.
“The Dimensional Fact Model: A Conceptual Model for Data Warehouses.”
International Journal of Cooperative Information Systems.
https://doi.org/10.1142/s0218843098000118.