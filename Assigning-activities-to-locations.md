After matching each individual in the synthetic population to an activity chain, we need to assign each of their activities to a geographic location. The resulting travel patterns must be consistent with the person's assigned activity chain:
- trip purpose should be the same
- travel time should be as close as possible to the reported time 

In general, activities could be classified as primary (work, school) and secondary (shopping, leisure etc). Primary activity locations tend to be more fixed, while secondary activity locations are more flexible and are chosen based on constraints imposed by primary location choice. 

![image](https://github.com/Urban-Analytics-Technology-Platform/acbm/assets/45176416/3e8f30d0-cd4d-4f94-af94-7d701a11bca3)


# Input Data

Before assigning activities to locations, we prepare the datasets that  are necessary for our methods. These include a dataset of facility locations, and approximation of zone to zone travel time by mode. 

## Travel time matrices

Each individual trip has a travel time from the NTS. For our purposes, we need to define, given a trip origin zone, which destination zones can be reached within the reported time. 

We use a multimodal routing engine to calculate travel times for all zone combinations. These travel times are calculated for {cars, public transport, cycling, and walking}. 

**Nest Steps**
* Better workflow for creating travel time matrices: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/20
* Improve car travel times: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/31

_Intrazonal travel times_

Multimodal routing engines report intrazonal travel times as 0. We calculate intrazonal times based on the area of each zone (see [here](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/9b1fcc78c316c183f9a07e132eb72f2c0cffe3bd/src/acbm/assigning/assigning.py#L1015))

## Travel distance matrices

Travel time matrices are computationally expensive, and require a lot of preprocessing (of road network, gtfs etc - see [this comment](https://github.com/alan-turing-institute/uatk-admin/issues/61#issuecomment-1806160376) if you have access. An alternative is to use distance as a proxy for time. This is done in the [fill_missing_zones](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/9b1fcc78c316c183f9a07e132eb72f2c0cffe3bd/src/acbm/assigning/assigning.py#L842) function which can either fill gaps in a travel time matrix. It needs to be tweaked so that the user can input it an empty matrix and output travel time estimates

## Activity locations

In any study area, there will be facilities that match different activity types. Some facilities can be mixed-use (e.g. a mall classifies as a `work` and `shopping` location). We use the [osmox](https://github.com/arup-group/osmox/tree/main) library for scraping zones from OSM and giving them custom labels based on their osm labels

**Next steps**
* Integrate osmox better into project workflow: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/19


# Assigning locations of primary activities

We assume (for now), that all primary activities are home-based (i.e. they originate from home). This assumption is valid for the majority of work and school trips, however a small number of trips are not home-based. The heatmap below shows that the % of home-based trips is 84% for work and 95% for education. For more heatmaps of how trip origin and destinations are broken down see the heatmaps in [this notebook](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/12-task-2b-primary-locations-work/notebooks/3.1_sandbox-locations_primary.ipynb)

![image](https://github.com/Urban-Analytics-Technology-Platform/acbm/assets/45176416/30803f58-0d53-46b4-96a6-e466dee3af96)


## Education

the entire pipeline can be found in [this notebook]()

### _Step 0: Assuming education type_

The NTS does not give us what type of education facility a person is going to. It only give us an aggregated trip purpose = education. We also have the person's age, so we match people to education type based on their age. 

```r 
age_group_mapping = {`
    `1: "education_kg",   # "0-4"`
    `2: "education_school", # "5-10"`
    `3: "education_school", # "11-16"`
    `4: "education_university", # "17-20"`
    `5: "education_university", # "21-29"`
    `6: "education_university", # "30-39"`
    `7: "education_university", # "40-49"`
    `8: "education_university", # "50-59"`
    `9: "education_university" # "60+"`
`}
```
**Next steps**

- Add other options for people 17 and over (e.g. add college option and distribute people between college and university)

### _Step 1: Getting feasible zones_

The first step is to get the feasible destinations for each activity. For each person, they will have an estimate trip time. We use this trip time to get all reachable destinations from the home location. The logic can be found in the [code](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L144)

### _Step 2: Choosing a zone_

After identifying a set of feasible locations, we choose one zone probabilisitcally. This is done based on the total floor area of relevant education facilities in the feasible zones. The logic can be found in the [code](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L543)

### _Step 3: Selecting a location_

- We sample from education facilities in the chosen zone probabilistically. This can be probabilisitc sampling based on floor area. See [here](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L686)
- Our candidate facilities are the education facilities that match our criteria ([logic](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L730))

### **Next steps**
- We would like to use PAM instead of writing our custom samplers. Pam is a python library with extensive functionality for activity-based models
- See this [issue](https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/18) for more context

## Work

The logic for assigning work locations is similar to that for education. There are however, some main differences. 
- The census gives us commuting matrices that describe the number of people who commute between each zone pair (at MSOA and OA level). 
- Destination choice is a function of the categories of the spatial distribution of employment industries. Someone is unlikely to commute to the City of London if they work in agricuture, even if the City is one of their feasible zones

### _Constraining to commuting matrices_

A few papers mention this problem. A couple of them are:
- [A dynamic microsimulation model for epidemics](https://pubmed.ncbi.nlm.nih.gov/34717286/). See section 2.4.2
- [Table inference for combinatorial origin-destination choices in agent-based population synthesis
](https://onlinelibrary.wiley.com/doi/10.1002/sta4.656)

We try two different approaches for constraining our work location choices to commuting matrices
- iterative probabilistic: [code](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/9b1fcc78c316c183f9a07e132eb72f2c0cffe3bd/src/acbm/assigning/work.py#L27)
- maximum flow with constraints (optimization)

### _Integrating employment categories_

We have explored using Standard Industry Classification codes. People in our synthetic population are assigned SIC codes based on matching with the Time Use Survey. We are revising this matching process 
- Relevant [issue](https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/27) 

**Next steps**
* Integrate SIC codes into assignment logic: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/27

# Assigning locations of secondary activities

Secondary activities are normally assigned after getting "anchor" primary activity locations.
References
- Relaxation-discretization: [paper](https://www.tandfonline.com/doi/full/10.1080/23249935.2021.1982068), [code](https://github.com/eqasim-org/ile-de-france/blob/e892be8e4d4d81857d1b68c0427d05cecff78ac9/synthesis/population/spatial/secondary/locations.py)

**Next steps**
- Use PAM: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/18
- Use Ile De France

# Validation

_Self-consistency checks_
_Validating against external datasets_
- The Connected Places Catapult mobile-phone dataset

# Other improvements

