## **Cycle Detection Feature**

Version 1.0 of the BloomingLeaf introduced a feature to allow users detect cycle in the graphs. The analysis feature in BloomingLeaf allow users to create future evolutions of goal graph. However, the formal framework that BloomingLeaf uses, assumes that goal model is a directed acyclic graph, mean the goal graph does not contain any cycles. For example, the following shows a cycle of three graphs.

[[images/image10.png | height = 400px | width = 400px]]
The behaviour of BloomingLeaf's analysis has not been validated for graphs with cycles.


Here is a second more example, suppose there are three goals: buy a house, buy a car, and buy an iPhone. So based on our description the graph would look like figure 1. : 


[[images/image1.png | height = 400px | width = 400px]]

However, if for some odd reason, someone thought that buying a insurance depended on finding a realtor, finding a realtor depended on buying a mortgage, and lastly buying a mortgage depended on getting an insurance, then this would inevitably create a cycle.

[[images/image2.png | height = 400px | width = 400px]]

With the new feature, as a graph becomes more complicated and more entities are added, user could possibly have created a graph that has a cycle without knowing it. Using this feature, user can simply click on the Detect Cycles button to check if there's any cycle in the graph.



***

### Graph with no cycle

**1. User click on Detect Cycles button**

[[images/image4.png | height = 400px | width = 400px]]

**2. No cycle detected.**


[[images/image5.png | height = 400px | width = 400px]]

***


### Graph containing cycle

**1. User click on Detect Cycles button**

[[images/image7.png | height = 400px | width = 400px]]


User can either clear the highlight by breaking the cycle in the graph or navigating to Clear button to clear highlight.


i.e.
**User click on Clear tab and click on Cycle Highlighting**

[[images/image8.png | height = 400px | width = 400px]]
[[images/image9.png | height = 400px | width = 400px]]










