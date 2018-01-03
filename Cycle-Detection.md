## **Cycle Detection Overview**

Version 1.0 of BloomingLeaf introduced a feature to allow users to detect cycles in goal graphs. The analysis feature in BloomingLeaf allows users to create future evolutions of goal graphs. However, the formal framework that BloomingLeaf uses, assumes that goal models are a directed acyclic graph, meaning the goal graph does not contain any cycles. For example, the screenshot in Figure 1 is a cycle of three goals.
The behaviour of BloomingLeaf's analysis has not been validated for graphs with cycles.



| [[images/image10.png | height = 250px]] | 
|:---:| 
| *Figure 1: Cycle of three goals.* |

### Example

Figure 2 shows a simple goal graph with three goals: `Buy an iPhone`, `Buy a car`, and `Buy a house`.
Suppose that someone thought that they needed to `Buy a house` before `Buying an iPhone`, then their goal graph (see Figure 3) would contain a cycle.

| [[images/image11.png | height = 250px]] | [[images/image12.png | height = 250px]] |
|:--:| :--:| 
| *Figure 2: Buy a car goal graph without a cycle.* | *Figure 3: Buy a car goal graph with a cycle.* |

As a goal graph becomes larger and more complicated users may accidentally create cycles in their goal graph. Using this feature, users can detect and correct these cycles prior to analysis.

## **Cycle Detection Usage**

**1. Detecting Cycles**
Whenever the user wants to use the cycle detection feature, they click the Detect Cycles button from the top menu bar (see Figure 4).

| [[images/image13.png | height = 400px]] | 
|:--:| 
| *Figure 4: Screenshot of BloomingLeaf, showing the Detect Cycles button.* |

**2. Cycle Detection Results.**

Once clicked, a popup dialog will appear.
Figure 5 shows the result when no cycles are detected. Figure 6 shows the result when a cycle is detected.

| [[images/14a.png | height = 300px]] | [[images/14b.png | height = 300px]] | 
|:--:|:--:|
| *Figure 5: Result when no cycles are detected.* | *Figure 6: Result when cycles are detected* |

**3. Understanding and Clearing Cycles**
If the goal graph contains cycles, the goals will now be highlighted in red. The user should remove at least one link from the goal graph to break the cycle. When the user removes a link breaking the cycle, red highlighted nodes in the cycle will return to their original colour. 

If the user wishes to clear the red highlighting without deleting a link, the user can click on Clear button in the top menu panel and the Cycle Highlighting as shown in Figure 7.

| [[images/image15a.png | height = 400px]] | 
|:--:| 
| *Figure 7: Screenshot of BloomingLeaf, showing the Clear -> Cycle Highlighting button.* |