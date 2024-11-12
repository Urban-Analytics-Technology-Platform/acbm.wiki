One approach for adding activity schedules to synthetic populations is to match activity diaries from a survey onto the synthetic population. In the approach below we use a combination of categorical (exact) matching and statistical matching to match activity diaries from the NTS onto our synthetic population

We choose a two-step matching approach. The first step is categorical matching at the household level to ensure that households from the SPC are matched onto corresponding household with the same number of adults and children. The approach is detailed below, as well as future improvements

# 1. Matching - Household level (Categorical / Exact)

This is exact matching using a join. We choose specific columns that exist in both datasets, and perform an exact match. 

## Columns to match on 

In general, the fixed_columns` and `optional_columns` can be specified by the user. However the columns that define a household structure should be in `fixed_columns`

What columns should be matched on? We want to do matching in a way that minimises the number of households in the SPC that are not matched. I am using the following columns 


| Variable           | Name (NTS)           | Name (SPC)      | Transformation (NTS) | Transformation (SPC) | 
| ------------------ | -------------------- | --------------- | -------------------- | -------------------- |
| Household income   | `HHIncome2002_BO2ID` | `salary_yearly` | NA                   | Group by household ID and sum |
| Number of adults   | `HHoldNumAdults`        | `age_years`  | NA                   | Group by household ID and count |
| Number of children | `HHoldNumChildren`      | `age_years`  | NA                   | Group by household ID and count |
| Employment status  | `HHoldEmploy_B01ID`  | `pwkstat`       | NA                   | a) match to NTS categories. b) group by household ID |
| Car ownership      | `NumCar`             | `num_cars`      | SPC is capped at 2. We change all entries > 2 to 2 | NA  |
| Type of tenancy    | `Ten1_B02ID`         | `tenure`        |  |  |
|  Urban-Rural classification of residence | `Settlement2011EW_B04ID`  | NA       | Convert to census 2011 categories | Spatial join between [layer](https://www.gov.uk/government/collections/rural-urban-classification) and SPC  |

## Logic 

To increase the proportion of households in the SPC with matches, we do an iterative join and relax constraints at each iteration. We speciy `fixed_columns` (columns that are kept in the join at every iteration), and `optional_columns` (columns that can be removed from the join). The optional columns are listed in the order of importance (least important at the end). At each iteration, we remove the least important remaining variable in `optional_columns`, and try to match again. We keep count of the number of matches for each SPC household, and stop trying to match it once we've reached a threshold of n matches. 

The pseudocode is descibed below:


1. **Initialize** two lists of matching columns: `fixed_columns` and `optional_columns` AND `n` (satisfactory number of matches)

2. **While** there are columns left in the `optional_columns or unmatched households:
    1. **Perform matching** between SPC and NTS using the current list of columns.
    2. **For each matched SPC household**:
        - Record unique matches for that household.
        - Update the match count for that household.
    3. Identify SPC households with matches >= `n` and exclude them from the next iteration.
    5. **If** unmatched households remain:
        - Remove least important column in `optional_columns` from the list to relax constraints.

3. **Return** dictionary of matched households.


Once we have a list of matches for each household in the SPC, we sample a matched household for each SPC household and continue to the individual level matching

# 2. Matching at Individual Level (Propensity Score Matching)

Once each household in the SPC is matched to a household in the NTS, we need to match the individuals inside the household. If number of adults and number of children were used as `fixed_columns`, then there should be the same number  of individuals in the SPC household and its corresponding NTS match.

At the individual level, we do propensity score matching (PSM). PSM can match an individual in dataset A to the closest matching individual in dataset B (The match does not have to be exact). We match on `age` and `sex` 

# 3. Validation



# 4. Notes / TODOs for future

## 4.1 Using PSM directly at the household level 
**Pros**
- PSM can be carried out to match households to ensure that each household in the SPC is matched to a household in the NTS
- PSM can return the closest n matches, not just 1
- It could allow us to use more variables for matching (e.g. household income), but it's unclear how to handle NA values

**Cons**
- A household with 5 people in the SPC could be matched to a household with 3, 4, 7 etc people in the NTS. If that is the case, how do we then do matching at the individual level?
- One option, NearestNeighbor with replacement



### Validation

In categorical matching, a household in the SPC can be matched to multiple households in the NTS. By extension, an individual in the SPC can be matched to multiple activity chains from the NTS. **How do we decide which activity chain is the most accurate for an individual?**

#### Sequence Alignment 

One approach is to see how close the breakdown in the matched population is to that in the travel survey (i.e. are the proportion of people doing x trips the same? Are the proportion of people doing similar activity chains the same?)

- SAMs are able to extract patterns of behaviour from large spatiotemporal datasets. These patterns can then be used to group data by similarity
- Two types of analysis are common using SAMs (Shoval and Isaacson 2007)
    - Construct groups based on their overall activity patterns. Clustering algorithms produce trees (heirarchical clustering)
    - Detect patterns of behaviour in the sequences

1.  Run [Sequence Alignment](https://www.jstor.org/stable/4620260) on activity chains **in NTS** → get clusters of activity participation / time use
    1.  Each activity chain is assigned to a cluster
    2.  Get relative size of clusters: How big is each cluster (as % of total)? This assumes that we have a representative population
2.  Individuals in SPC are assigned to a cluster based on the activity chain matched to them
    1.  With categorical matching, an SPC individual can be matched to multiple activity chains, so they are in a different cluster depending on the activity chain we choose for them.
3.  For each SPC individual, we randomly assign an activity chain from the pool of activity chains matched to it
    1.  Get relative size of clusters. Do they match with the results in the NTS (1b)?
    2.  _Should we do a brute force analysis where we run (all) different combinations and then find the one where the cluster composition most closely matches with the NTS? Is there a clever way to do this?_

Other notes:
- cluster on activity chains AND household properties
- You need evaluation metrics
- Output should match other datasets (e.g. number of GP visits should be similar to reported numbers - similar to constraints on commuting)

## 1.3 Other

Multilevel regression with poststratification (MRP). Explanation of method [here](https://bookdown.org/jl5522/MRP-case-studies/introduction-to-mister-p.html), [here](https://tellingstorieswithdata.com/15-mrp.html), [here](https://www.dataforprogress.org/blog/2018/6/19/data-demystified-an-introduction-to-mrp-and-demographic-sorting)

# 2. Matching - Individual level

After matching each household in the synthetic population (SPC) to a household in the travel survey (NTS), the next step is to match at the individual level. _If our household level matching matches on number of individuals, then for each matched household we have n people in the SPC and n people in the NTS_. I am currently matching on `age_group` and `sex`

We can use different approaches for matching 

## 2.1 Nearest neighbour (propensity score matching)

## 2.2 Nearest neighbour without replacement

- R approach: [matchit library](https://kosukeimai.github.io/MatchIt/articles/matching-methods.html#matching-with-replacement-replace)   
- is there a python library? I am using the functions in [acbm/matching.py](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/8-task-1-add-activity-patterns-to-synthetic-population/src/acbm/matching.py) for now 

## 2.3 Bipartate matching (TODO)

used to solved the [assignment problem](https://en.wikipedia.org/wiki/Assignment_problem#:~:text=The%20assignment%20problem%20consists%20of,it%20is%20called%20unbalanced%20assignment.)

## 2.4 Improvements

- propensity score matching can match a child to an adult or vise versa. It can also match a 40 year old to a 70 year old
- Treat adults and children differently. I don't care if a child is matched to M or F as their diary will probably be the same. This may not the case for adults
- Pensioners: these should be a seperate category to adults as most do not commute
- matching with replacement if household from the population df has less rows than household from survey df
- **Current matching does not ensure that commuting numbers match census data. Some employed people may not be matched to an NTS individual who is employed, and vise versa. How do we fix this?**
- PSM: It would be good to match only if the row in dataset 2 is within a threshold distance of dataset 1. Distance should not be an issue for most case, but for corner cases that have no close match, it may be better to discard them than match them to a distant household. In traditional psm, we have a parameter called a caliper [link1](https://pypi.org/project/psmpy/#matching-algorithm), [link2](https://github.com/konosp/propensity-score-matching/blob/main/propensity_score_matching_v2.ipynb) that restricts matching to those within a certain distance. The distance is based on the overall propensity score. Can I use this? How do I define a threshold distance? If we are restricting to a fraction of the std, what is the std in this case?

# 3. Notes

The approach in [this paper](https://www.sciencedirect.com/science/article/abs/pii/S0198971516303660) uses psm to:
- Step 1: match each household from the population to households in the sample (multiple households from the sample can be matched to a population household. 
- Step 2: match individuals from the population household to the closest individual from all matched households. They do not match all individuals from the population household to individuals from one sample household. This means that they do not maintain household integrity. Different individuals in the same population household could be matched to individuals from different sample households

Our approach maintains household integrity

# 4. References

## Sequence Alignment

## Propensity Score Matching

This [youtube video](https://youtu.be/gaUgW7NWai8?si=GDxpvxcOZbVsj3NL&t=822) gives a nice overview of psm. Check from 13:42 for:

- greedy vs optimal algorithms
- caliper vs nearest neighbor
- One to one vs one to many

### Packages

#### R
- The matchit r package is very comprehensive. It has different matching algorithms, **and also allows you to specify different calipers for each covariate**. This is very handy because we might want to be stricter on some covariates than others (e.g. for households, we may want the household size to match exactly, but be more forgiving on household income)

#### Python 
I didn't find a python library that has the same functionality as MatchIt. 
- In [psmpy](https://pypi.org/project/psmpy/), you can only provide one caliper based on the overall distance
- Dame-Flame - [Useful blogpost](https://www.unifyingdatascience.org/html/exercises/exercise_matching.html)

### Other resources

- Different psm algorithms:  https://pubmed.ncbi.nlm.nih.gov/24123228/
- https://matheusfacure.github.io/python-causality-handbook/11-Propensity-Score.html
- https://dimewiki.worldbank.org/Propensity_Score_Matching#:~:text=Propensity%20score%20matching%20(PSM)%20is,the%20impact%20of%20an%20intervention.
- https://stats.stackexchange.com/questions/206832/matched-pairs-in-python-propensity-score-matching
- From Sam "Regarding matching and Propensity Score Matching that we discussed today, a resource I found helpful when looking at this previously was Chapter 20 of this [book](https://users.aalto.fi/~ave/ROS.pdf) ([code with examples](https://avehtari.github.io/ROS-Examples/)). It's from a causal inference perspective (i.e. matching control and treatment groups to measure some treatment effect of a study) but the same approach can be applied to matching between datasets (NTS and SPC). In the chapter there is some discussion on imbalance and overlap, as well as diagnostics/plots (e.g. Figure 20.9) that can be used to evaluate.
