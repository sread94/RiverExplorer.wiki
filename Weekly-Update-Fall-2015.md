Week 1: 9/17/2015 to 9/23/2015

Read (2 hours)
* "Rounded Dynamic Programming for Tree-Structured Stochastic Network Design"
* "Stochastic Network Design in Bidirected Trees"

Began learning JavaScript by working through Codecademy's Introduction to JavaScript course. (9 hours)

Week 2: 9/24/2015 to 9/30/2015

Read (1 hour)
* Problem Formulation section of "Rounded Dynamic Programming for Tree-Structured Stochastic Network Design"
* Evaluating a Fixed Policy Using Divide and Conquer section of "Stochastic Network Design in Bidirected Trees"

Looked into AngularJS by completing Codecademy's Learn AngularJS course (4 hours).

Looked into JavaScript on w3schools (2 hours)
* HTML DOM 
* Parts of the tutorial

Watched a JavaScript OO Guide: https://www.youtube.com/watch?v=PMfcsYzj-9M (30 minutes)

Watched a JavaScript Events Tutorial: https://www.youtube.com/watch?v=6wEqQvvcwyc (30 minutes)

Began looking into the source code of Kim's River Explorer to see how it was structured (1 hour).

Week 3: 10/1/2015 to 10/7/2015

Working on writing an application that displays a bidirectional tree from JSON input:
* Began the application and can see all nodes with their value displayed. Also have edges connecting every node, but the edges do not show the direction yet. The edge probability values also do not look great at this point (they are not lined up). The validity of the tree is checked. With very basic testing this seems to be catching any issues, but I will continue to come up with more invalid tree examples. (5 hours, 10/3/2015)

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_10_3_2015.PNG)

* Updated the application to more thoroughly check the tree. Created 8 invalid trees to make sure the various checks work. Also created 4 valid trees. (2 hours, 10/7/2015)
* Began working on the value calculations. Wrote functions to calculate the alpha and beta values, given the nodes i and j. We should take a look at these during our next meeting. I'm not sure how to go about doing the last calculation. (2 hours, 10/7/2015)
* Tried to fix the edge probabilities by making them clickable. Currently it is not that accurate. (1.5 hours, 10/7/2015)

Week 4: 10/8/2015 to 10/14/2015 (Fall Break)

Working to calculating the alpha, beta, and gamma values for the network
* Changed the alpha and beta algorithms to be dynamic (2 hours)
* Made a first attempt at writing the gamma calculation (1 hour)
* Added labels to the nodes (can be strings or numbers). Refactored the code to add node ids (0 through numNodes -1) to allow for indexing during the dynamic algorithms. (2 hours)

Week 5: 10/15/2015 to 10/21/2015

Working on calculating the alpha, beta and gamma values to and from the root for a given network
* Figured out an algorithm to calculate the alpha value to the parent and from the parent (2 hours, 10/15/2015)
* Implemented the algorithms to calculate alphaToParent and alphaFromParent for each node (2 horus, 10/16/2015)
* Adapted the alpha algorithms to calculate betaToParent and betaFromParent for each node. Also came up with an algorithm to find gammaToParent and gammaFromParent (4 hours, 10/17/2015)
* Created an example tree and calculated the values by hand. Checked with the algorithm. Also continued debugging. (2 hours, 10/19/2015)

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_10_19_2015.PNG)

* As I was working out the gamma values I found 2 parts that I have questions on. We can discuss them during our Thursday meeting.

Week 6: 10/22/2015 to 10/28/2015

Removed the alpha, beta and gamma "From Root" values and moved to the "From Parent" arrays
* Refactored the code to remove the from root values so all from parent values are kept in 1 array (2.5 hours, 10/24/2015)

Updated the alpha, beta and gamma "From Parent" calculations:
* Updated alpha from parent to include all other children of the parent (3 hours, 10/25/2015)
* Updated beta from parent to include all other children of the parent (1 hour, 10/26/2015)
* Debugged gamma and checked with doing the calculations by hand (3.5 hours, 10/26/2015 to 10/27/2015)

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_10_27_2015.PNG)

Week 7:  10/29/2015 to 11/4/2015
* Midterms happened

Week 8: 11/5/2015 to 11/11/2015

Refactor to parent and from parent functions so they are not called inside a loop for alpha, beta, and gamma. (2 hours, 11/8/2015)
* ____ToParent(tree, node, parent) can be given tree, root, and -1 and then all of the values will be calculated without looping.
* ____FromParent(tree) takes the tree and then calls other functions that calculate the desired value from parent because we have to calculate the from parent values differently if the node is a direct child of the root or if the node is not a direct child.

Test calculations with more complex examples (2 hours 11/9/2015):

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_3ChildrenOfNode.PNG)

This tree tests the case when the descendant of the root has 3 or more children.

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_3ChildrenOfRoot.PNG)

This tree tests the case when the root has 3 or more children.

Add the total river value calculation (1 hour, 11/10/2015)
* Added a final calculation to determine the total value of the river network
* Tested that the same value is found for every pair of nodes

![](https://github.com/sread94/RiverExplorer/blob/master/TreeVisualization/TreeVisualization_11_10_2015.PNG)

Document algorithms using LaTex (5 hours)
* Wrote up the introduction with an overview of the calculations and message passing (11/9/2015)

Week 9: 11/12/2015 to 11/18/2015

Investigate the data (5.5 hours)
* Look into the data sets
   * Edge and Barrier sets
   * There is a mention of nodes, but no data tables associated with them
   * There is a lot of data in the data sets that we are not currently keeping track of. How should we modify our objects to keep track of these properties? Do we need all of them? 
* Compare to current data and think of ways to translate between the 2
   * Transform data into our JSON format
      * Pseudocoded transformation
   * Translate the data to edge, barrier, and node objects then translate those to our node and tree objects.

Document algorithms and Data (4.5 hours)
* Documented the data and began documenting the implementation of the algorithms. This was helpful to think through the current data setup.
