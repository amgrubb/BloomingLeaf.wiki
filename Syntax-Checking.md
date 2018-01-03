## **Syntax Checking Overview**
Version 1.0 of BloomingLeaf introduces a feature to check syntax of link constraints of Goal Model. In BloomingLeaf Goal Modelling, there's a constraint that more than one links coming for source nodes must have same constraint links to the sink nodes. This feature becomes handy when the Goal Model becomes complex and user may possibly assign incorrect constraint link, user can use the feature to verify if their link constraints are valid.

For example, as seen in Figure 1, we have a valid Goal modelling as such : 


|[[images/SyntaxCheck1.png]]|
|:--:|
|Figure 1 : Three goals with all same constraint links destined to a single node|

However, suppose one of a link from source Goal to sink Goal changed to **or** link as such in Figure 2.


|[[images/SyntaxCheck2.png]]|
|:--:|
|Figure 2 : Link from "Pass entrance exam" to "Become a doctor" changed from **and** to **or** link|

Once use clicks on Analysis button, it alerts the user that there's invalid link combinations and highlight links that are part of conflict. In the popup, user has an option to go back to Modelling view or close the current pop-up window.


| [[images/SyntaxCheck3.png]] | [[images/SyntaxCheck4.png]] |
|:--:| :--:| 
| *Figure 3: Informing users which links are part of conflict.* | _Figure 4: Result after user clicking on Go Back to Model View button_ |


