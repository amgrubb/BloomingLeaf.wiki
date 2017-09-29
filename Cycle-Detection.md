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

**Figure 3.a Resulted from no cycle**

[[images/14a.png | height = 400px | width = 500px]]

**Figure 3.b Resulted from cycle**

[[images/14b.png | height = 400px | width = 500px]]



**3. Understanding and Clearing Cycles**
If the goal graph contains cycles, the goals will now be highlighted in red. The user should remove at least one link from the goal graph to break the cycle. When the user removes a link breaking the cycle, red highlighted in nodes in the cycle will return to their original colour. 

If the user wishes to clear the red highlighting without deleting a link, the user can click on Clear button in the top menu panel and the Cycle Highlighting as show in Figure 4.a with the results in Figure 4.b


**Figure 4.a**

[[images/image15a.png | height = 400px | width = 500px]]



**Figure 4.b**

[[images/image15b.png | height = 400px | width = 500px]]
