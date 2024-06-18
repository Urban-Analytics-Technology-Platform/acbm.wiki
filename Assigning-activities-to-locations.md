After matching each individual in the synthetic population to an activity chain, we need to assign each of their activities to a geographic location. The resulting travel patterns must be consistent with the person's assigned activity chain:
- trip purpose should be the same, 
- travel time should be as close as possible to the reported time 

## Input Data

### Travel time matrices

Each individual trip has a travel time from the NTS. For our purposes, we need to define, given a trip origin zone, which destination zones can be reached within the reported time. 

We use a multimodal routing engine to calculate travel times for all zone combinations. These travel times are calculated for {cars, public transport, cycling, and walking}. 

**TODO**
* Better workflow for creating travel time matrices: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/20
* Improve car travel times: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/31

Intrazonal travel times

Multimodal routing engines report intrazonal travel times as 0. We calculate intrazonal times based on the area of each zone (see [here](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/9b1fcc78c316c183f9a07e132eb72f2c0cffe3bd/src/acbm/assigning/assigning.py#L1015)

### Travel distance matrices

Travel time matrices are computationally expensive, and require a lot of preprocessing (of road network, gtfs etc - see [this comment](https://github.com/alan-turing-institute/uatk-admin/issues/61#issuecomment-1806160376) if you have access. An alternative is to use distance as a proxy for time. This is done in the [fill_missing_zones](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/9b1fcc78c316c183f9a07e132eb72f2c0cffe3bd/src/acbm/assigning/assigning.py#L842) function which can either fill gaps in a travel time matrix. It needs to be tweaked so that the user can input it an empty matrix and output travel time estimates

### Activity locations

In any study area, there will be facilities that match different activity types. Some facilities can be mixed-use (e.g. a mall classifies as a `work` and `shopping` location). We use the [osmox](https://github.com/arup-group/osmox/tree/main) library for scraping zones from OSM and giving them custom labels based on their osm labels

**TODO**
* Integrate osmox better into project workflow: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/19


## Assigning locations of primary activities

### Education

_Getting feasible zones_
- [code](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L144)

_Choosing a zone_
- [code](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L543)

_Selecting a location_

- We sample from education facilities in the chosen zone probabilistically. This can be probabilisitc sampling based on floor area. See [here](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L686)
- Our candidate facilities are the education facilities that match our criteria ([logic](https://github.com/Urban-Analytics-Technology-Platform/acbm/blob/d45fc0d3c778934659010c32ca0fae35b1c05c14/src/acbm/assigning.py#L730))

**TODO**
- Replace using PAM sampler?

### Work

Constrain to commuting matrices

Mention spooner paper (and other paper arxiv paper?)

SIC or no SIC

Algorithms 
- iterative probabilistic
- maximum flow with constraints (optimization)

**TODO**
* Integrate SIC codes into assignment logic: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/27

## Assigning locations of secondary activities

**TODO**
- Use PAM: https://github.com/Urban-Analytics-Technology-Platform/acbm/issues/18
- Relaxation-discretization: [paper](https://www.tandfonline.com/doi/full/10.1080/23249935.2021.1982068), [code](https://github.com/eqasim-org/ile-de-france/blob/e892be8e4d4d81857d1b68c0427d05cecff78ac9/synthesis/population/spatial/secondary/locations.py)

## Validation

## TODO 

