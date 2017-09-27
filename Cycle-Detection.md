## **Cycle Detection Feature**

Current version of the BloomingLeaf does not have a feature to detect cycle in the graphs. Cycle in the graph violates the definition of BloomingLeaf's formalism and analysis. For example, if the Actor Kevin has a goal of buying a house, then some of his tasks could be : find a realtor, get a mortgage, and buy an insurance for their house. So based on our description, our graph would look like this : 

[[images/image1.png | height = 400px | width = 400px]]

However, if for some odd reason, someone thought that buying a insurance depended on finding a realtor, finding a realtor depended on buying a mortgage, and lastly buying a mortgage depended on getting an insurance, then this would inevitably create a cycle.

[[images/image2.png | height = 400px | width = 400px]]

With the new feature, as a graph becomes more complicated and more entities are added, user could possibly have created a graph that has a cycle without knowing it. Using this feature, user can simply click on the Detect Cycles button to check if there's any cycle in the graph.

e.x.

### Graph with no cycle

**1. User click on Detect Cycles button**

[[images/image4.png | height = 400px | width = 400px]]

**2. No cycle detected. **

[[images/image5.png | height = 400px | width = 400px]]

### Graph containing cycle

**1. User click on Detect Cycles button**

[[images/image6.png | height = 400px | width = 400px]]
[[images/image7.png | height = 400px | width = 400px]]


User can either clear the highlight by breaking the cycle in the graph or navigating to Clear button to clear highlight.


i.e.
**User click on Clear tab and click on Cycle Highlighting**
[[images/image8.png | height = 400px | width = 400px]]
[[images/image9.png | height = 400px | width = 400px]]









