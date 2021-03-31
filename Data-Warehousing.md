## Dimensional Fact Model: A Conceptual Model For Data Warehouse [[1]](#1)

A _dimensional scheme_ consists of a set of _fact schemes_ that are represented by directed, acyclic and weakly connected graphs.

The components of a fact scheme are:
* **facts** - represent the focus of interest for the decision-making process (e.g, sales and shipments)
* **measures** - valued attributes which describe the fact from different points of view (e.g, each sale is measured by it's revenue)
* **dimensions** - represent discrete attributes which determine the minimum granularity adopted to represent facts (e.g, sale dimensions: product; store; date)
* **hierarchies** - are made up of discrete _dimension attributes_ linked by -to-one relationships, and determine how facts may be aggregated and selected significantly for the decision-making process. The root of a hierarchy is a dimension. A hierarchy rooted in the **product** dimension will probably include dimension attributes such as: **type**, **category**, **department** and **department manager**. Hierarchies may also include _non-dimension attributes_ that contain additional information about a dimension attribute. A non_dimension attribute about dimension attribute **department** can be: **department address**.

<img align="center" src="https://www.researchgate.net/profile/Matteo-Golfarelli/publication/220095043/figure/fig1/AS:341424542371842@1458413362784/The-SALE-fact-scheme-Arrows-are-placed-by-convention-only-on-the-attributes-where-two-or.png" alt="Sales Fact Scheme"/>

## References
<a id="1">[1]</a> 
Golfarelli, Matteo, Dario Maio, and Stefano Rizzi. 1998.
“The Dimensional Fact Model: A Conceptual Model for Data Warehouses.”
International Journal of Cooperative Information Systems.
https://doi.org/10.1142/s0218843098000118.