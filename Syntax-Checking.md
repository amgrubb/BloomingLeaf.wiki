## **Syntax Checking Overview**
Version 1.0 of BloomingLeaf introduces a feature to check syntax of link constraints of Goal Model. In BloomingLeaf Goal Modelling, there's a constraint that more than one links coming for source nodes must have same constraint links to the sink nodes. This feature becomes handy when the Goal Model becomes complex and user may possibly assign incorrect constraint link, user can use the feature to verify if their link constraints are valid.

For example, as seen in Figure 1, we have a valid Goal modelling as such : 

|[[images/SyntaxCheck1.png]]|
|:--:|
|Figure 1 : Three goals with all same constraint links destined to a single node|

However, suppose one of a link from source Goal to sink Goal changed to **or** link as such in Figure 2.

|[[images/SyntaxCheck1.png]]|
|:--:|
|Figure 1 : Three goals with all same constraint links destined to a single node|

