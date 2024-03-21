# Matching - Household level

## Categorical matching

This is basic matching using a join

- What columns should be matched on?
    - We want to do matching in a way that minimises the number of households in the SPC that are not matched
    - I have tried a number of different combinations of columns in the [statistical matching notebook)[https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/8-task-1-add-activity-patterns-to-synthetic-population/notebooks/statistical_matching.ipynb].
       - It seems like household income cannot be used, as there are many NA values in the SPC for `salary_yearly`
    - I can experiment with using all combinations of columns and seeing which provides best results (brute force approach)
- Options for reducing number of unmatched household
    - Match based on a smaller number of variables
    - Propensity Score Matching: each household in the SPC will be assigned to at least one household in the NTS. 
         - PSM can keep the n closest matches (for each household). It can also limit matches to those within a certain distance

### Validation

In categorical matching, a household in the SPC can be matched to multiple households in the NTS. By extension, an individual in the SPC can be matched to multiple activity chains from the NTS. **How do we decide which activity chain is the most accurate for an individual?**

1.  Run [Sequence Alignment](https://www.jstor.org/stable/4620260) on activity chains in NTS → get clusters of activity participation / time use
    1.  Each activity chain is assigned to a cluster
    2.  Get relative size of clusters: How big is each cluster (as % of total)? This assumes that we have a representative population
2.  Individuals in SPC are assigned to a cluster based on the activity chain matched to them
    1.  With categorical matching, an SPC individual can be matched to multiple activity chains, so they are in a different cluster depending on the activity chain we choose for them. How do we
3.  For each SPC individual, we randomly assign an activity chain from the pool of activity chains matched to it
    1.  Get relative size of clusters. Do they match with the results in the NTS (1b)?
    2.  Should we do a brute force analysis where we run (all) different combinations and then find the one where the cluster composition most closely matches with the NTS? Is there a clever way to do this?

## Propensity Score Matching (TODO)

# Matching - Individual level

After matching each household in the synthetic population (SPC) to a household in the travel survey (NTS), the next step is to match at the individual level. If our household level matching matches on number of individuals, then for each matched household we have n people in the SPC and n people in the NTS. We can use different approaches for matching 

## Nearest neighbour (propensity score matching)

## Nearest neighbour without replacement

- R approach: [matchit library](https://kosukeimai.github.io/MatchIt/articles/matching-methods.html#matching-with-replacement-replace)   
- is there a python library? I am using the functions in [acbm/matching.py](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/8-task-1-add-activity-patterns-to-synthetic-population/src/acbm/matching.py) for now 

## Bipartate matching (TODO)

used to solved the [assignment problem](https://en.wikipedia.org/wiki/Assignment_problem#:~:text=The%20assignment%20problem%20consists%20of,it%20is%20called%20unbalanced%20assignment.)

## Improvements

- propensity score matching can match a child to an adult or vise versa. It can also match a 40 year old to a 70 year old
- Treat adults and children differently. I don't care if a child is matched to M or F as their diary will probably be the same. This may not the case for adults
- Pensioners
- matching with replacement if household from the population df has less rows than household from survey df
- Different psm algorithms:  https://pubmed.ncbi.nlm.nih.gov/24123228/

# References

## Sequence Alignment

## Propensity Score Matching