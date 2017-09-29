## **Cycle Detection Feature**

Version 1.0 of the BloomingLeaf introduced a feature to allow users detect cycle in the graphs. The analysis feature in BloomingLeaf allow users to create future evolutions of goal graph. However, the formal framework that BloomingLeaf uses, assumes that goal model is a directed acyclic graph, mean the goal graph does not contain any cycles. For example, the following shows a cycle of three graphs.

[[images/image10.png | height = 400px | width = 400px]]

The behaviour of BloomingLeaf's analysis has not been validated for graphs with cycles.
Here is a second more example, suppose there are three goals: buy an iPhone, then buy a car, and then buy a house. So based on our description the graph would look like 

**Figure 1.** 

[[images/image11.png | height = 400px | width = 400px]]

Now suppose for someone thought that you he needs to buy a house before buying an iPhone, then this would create a cycle looking like this:

**Figure 2.**

[[images/image12.png | height = 400px | width = 400px]]


As a goal graph becomes larger and more complicated users may accidentally create cycles in their goal graph. Using this feature, users can detect and correct these cycles prior to analysis.



## **Cycle Detection Usage**

**1. Detecting Cycles**


Whenever the user wants to use the cycle detection feature, they click the Detect Cycles button from the top menu bar(see **Figure 3.**)


[[images/image13.png | height = 400px | width = 800px]]

**Figure 3**


**2. Cycle Detection Results.**
Once clicked, a popup dialog will appear.
Figure 3.a shows the result when no cycles are detected. Figure 3.b shows the result when a cycle is detected.


[[images/image14a.png | height = 400px | width = 800px]]
**Figure 3.a**

[[images/image14b.png | height = 400px | width = 800px]]
**Figure 3.b**




[[images/image5.png | height = 400px | width = 400px]]

***


### Graph containing cycle



[[images/image7.png | height = 400px | width = 400px]]


User can either clear the highlight by breaking the cycle in the graph or navigating to Clear button to clear highlight.


i.e.
**User click on Clear tab and click on Cycle Highlighting**

[[images/image8.png | height = 400px | width = 400px]]
[[images/image9.png | height = 400px | width = 400px]]










