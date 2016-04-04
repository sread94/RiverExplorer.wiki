Week 1 (1/26/16 - 2/1/16):
* Corrected the parsing code and included the barrier id in the probability matrix (10 hours)

Week 2 (2/2/16 - 2/8/16):
* Some barrier passage values are -1. I'm not sure why this is. The data states "Aquatic passage score (0=blocked, 1=open) of upstream barrier if upstream node is a barrier, otherwise -1". We should discuss what value to give these barriers because it is unclear what case "otherwise" covers (0.5 hours).
* Sanity checks: All sanity checks passed. I tested 3 different networks, each with 2 test cases. (Case 1) if all edge values are 1 the total network value is (the sum of all network habitats)^2. (Case 2) if all edge values are 0 the total network value is (habitat 1)^2 + (habitat 2)^2 + ... + (habitat n)^2. (1 hour)
* Wrote functions to handle updating barrier passage values. Users can update the values of any edges on the GUI using 3 text boxes and a submit button. (1.5 hours)
* Updated the UI to display values (1.5 hours)
* Calculated the flow into node values and flow out of node values. Also created the JSON representation of the network values. (2.5 hours)
* Debugged LaTeX compiler and updated write-up (2 hours)

Week 3 (2/9/16 - 2/15/16)
 * Short document detailing the files used for data transformation and calculations
 * All files cleaned up and commented
 * All files uploaded to github
 * Sent documentation to Ben and Jason

Weeks 4 and 5 (2/16/16 - 2/29/16)
 * Wrote up flow in and flow out values
 * Signed up for senior symposium
 * Began senior symposium/CS lunch presentation
 * Wrote up a short abstract for the CS lunch. Will expand this for senior symposium.
 * Began profiling code
 * Thought about optimizing the recalculation of the network value

Week 6 (3/1/16 - 3/7/16)
 * Nothing because of midterms and my show was this week

Week 7 and Spring Break (3/8/16 - 3/21/16)
 * Updated the utility functions in the Tree class to be more efficient. Transformed the edge probability matrix to be indexed by the ids of the starting and ending node so the function getDirectedProbabilityByIds runs with constant time (1 hour). Updated the getter functions to be constant time by updating the data structures used (1 hour).
 * Updated Wiki and uploaded updated code
 * Abstract and presentation for senior symposium (4 hours).
 * Optimize recalculating total network value (3 hours).

Week 8 (3/22/16 - 3/28/16)
 * Submitted senior symposium abstract
 * Continued senior symposium presentation work (2.5 hours)
 * Pseudocode/work through implementation details for optimizing calculations after updating barriers. (1 hour)
 * Implemented calculating the total network value using the root and one child (4 hours)
 * Began implementing code to find alpha, beta, and gamma values to update (1 hours)

Week 9 (3/29/16 - 4/4/16)
 * Senior symposium presentation (1.5 hours)
 * Create simplified UI for senior symposium presentation (only show total network value, remove habitat value labels, update how barrier passage values are displayed, and create new example network) (4 hours)
 * Optimization improved runtime by about 70ms