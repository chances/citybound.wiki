> A city breathes, ... a city evolves, a city grows.

(From the [Citybound homepage](http://cityboundsim.com/).)

Why shouldn't the same philosophy apply to foliage _in_ Citybound? My aspiration is to model all in-game foliage procedurally. When a new game starts a city environment has been pre-planted with foliage. The player will build on, over, and around this extant foliage. New foliage may be planted and/or uprooted when the player's zones undergo construction and modification. In effect the foliage of a city quite literally **_breathes_**, **_evolves_**, and **_grows_**.

Foliage necessitates the existence of an _Environment Simulation_, à la climate, biomes, seasons, weather etc.

See by [fork of Citybound](https://github.com/chances/citybound/tree/foliage) for soon-to-come implementation.

#### Climate Questions
- Should a city exist in a single climate?
- Should a city exist in a single or multiple biomes?

## Foliage as an Emergent System in a City

From a city's _Climate_ emerges its _Biome_. (See Wikipedia's list of [biome classifications](https://en.wikipedia.org/wiki/Biome#Classifications).) From the current **_Season_** and **_Weather_** emerges **_Plant Health_** and the visual representation of foliage. (i.e. Deciduous vs. Evergreen plants, dying plants in a drought, super-green and lush plants in a rainforest, etc.)

Plants **_Grow_**, become dormant (**_Dormancy_**), reproduce (**_Reproduction_**), and die (**_Death_**).

### Plant Types

- Evergreen
- Annual
- Deciduous

### Plant Health

A plant in good health is distinct from an unhealthy or dying plant both visually and systematically. Only healthy plants reproduce successfully.

Factors contributing to a plant's health:
- Food/Soil Health
  - Soil health, i.e. Nutrients and Fertilizers
  - Pollution levels (Water, Ground, & Air)
  - Water availability and quality
    - Climate's propensity to keep the soil wet (e.g. wetter in rainforests)
    - Ground water
    - _Water Pollution_
  - _Air Pollution_
    - Air pollution may not be a detriment to a plant's health if that pollution contains a lot of carbon dioxide
- Available sunlight
  - Neighboring plants, "Crowdedness" in three dimensions
  - Groundcover likes shade
  - Trees like lone canopies and to be farther part from each other (See Tree Spacing in [Research section](https://github.com/chances/citybound/wiki/Foliage#research))
- Heat

#### Growth

##### Stages of Growth

1. Seed
2. Germination
3. Seedling
4. Primary growth
4. Adult Lifecycle

##### Adult Lifecycle

1. _**Reproduction**_
2. Growth (Primary and [secondary](https://en.wikipedia.org/wiki/Secondary_growth))
3. Dormancy (Only in deciduous plants)

Each stage of growth is distinct, especially visually; growing plants have different heights, shapes, and colors.

**A plant may die during any of these stages.**

> First-year seedlings typically have high mortality rates, drought being the principal cause, with roots having been unable to develop enough to maintain contact with soil sufficiently moist to prevent the development of lethal seedling water stress.
> 
> ...
>
> Seedlings are particularly vulnerable to attack by pests and diseases and can consequently experience high mortality rates. Pests and diseases which are especially damaging to seedlings include [damping off](https://en.wikipedia.org/wiki/Damping_off), [cutworms](https://en.wikipedia.org/wiki/Cutworm), [slugs](https://en.wikipedia.org/wiki/Slugs) and [snails](https://en.wikipedia.org/wiki/Snails).

([Seedling](https://en.wikipedia.org/wiki/Seedling) article on Wikipedia)

#### Dormancy

Deciduous plants start becoming dormant during the Fall season and remain dormant through the Winter season.

See the [Dormancy](https://en.wikipedia.org/wiki/Dormancy) article on Wikipedia.

#### Reproduction

Plants evolve and reproduce.

Cycle of reproduction for flowering plants:
1. Seed
2. Germination
3. Growth
4. Flowering
5. Pollination
6. Seed Spreading (via Environment and Fauna, including human intervention)

See the [Plant reproduction](https://en.wikipedia.org/wiki/Plant_reproduction) article on Wikipedia.

#### Death

##### Very Unhealthy Plants

Plants that have been unhealthy for a long time start dying. This process is visually distinct. For example, a dying tree will begin to lose its leaves and may change color.

##### Dead Plants

A dead plant is still extant but may cause problems for the city; dry wood may start fires if struck by lightning, dead trees may fall on structures, and other disasters.

**Questions**
- What kinds fo air pollution is bad for plants?
- Does humidity affect plants? Doesn't high humidity promote the growth of fungi?
- How do Cacti fit in?
- How long before an unhealthy plant dies?
- Should plants be subject to disease? (e.g. fungus or parasites)

### _Agriculture_/_Crops_ are Foliage

A crop's health shall be a function of its plant's health. So, for example, if a particular Summer season is so hot as to cause a drought and the city's water supply is taxed then a crop's health may degrade due to a lack of water. This could cause a crop to fail which lowers the agricultural supply of crops to the city's industry. A lowered supply of enough crops could cause certain food shortages.

## Planting Foliage

Roads sketching with specified green medians or green strips next to sidewalks shall plant foliage.
- Let the player decide on mixtures of trees, shrubs and bushes, flowers, etc.

These zone types plant foliage for the player:
- Agricultural (plants are seasonal)
- Residential
- Offices
- Parks and Plazas
  - Parks can make use of existing foliage

## Uprooting Foliage

Construction in the city will uproot (bulldoze) foliage. By default uprooted foliage is discarded into the "void".

Uprooted trees may be sent to a city's _Logging_ industry for use in Wood products.

### Transplanting Uprooted Foliage

Uprooted foliage may be transplanted to a city's Parks or to other empty green spaces. A plant may only be moved to a new location if a new location satisfied the following requirements:
- Available space is large enough to hold the plant
  - Land is clear
  - Area above land is clear of obstructions
    - Plant won't intersect with other built structures (buildings)
    - If area intersects with other plants this could negatively impact the health of it and its neighboring plants

**Questions**
- Should uprooted plants instead be transported to landfills or sent for processing?
- Maybe there's an industry for _Biomass Recycling_?

## Visuals

- Trunks and branches are solid brown (duh 😝)
- Leaves and stems are green (also duh 😝)
- Flowers vary in color, but are usually the same color in one plant

Use varying shades of brown and green in the same and for different trees to give the city some visual panache.

### Trees
- Trunks
- Branches
- Leaves

### Bushes
- Branches
- Leaves
- "Bushiness" factor?
- Shapes
  - Circular/Spherical
  - Ovular (Ovular-prism?)
  - Manicured
    - **These cost money from the owner! (public or private)**

### Flowers
- Stems
- Leaves
- Flowers
- Flowering bushes
  - Flowering from stems growing on branches

## Questions
- What other types of plants?
- Should we model most of the [Kingdom of Plantae](https://en.wikipedia.org/wiki/Plant)? 💥
- Can a natural bush become a manicured bush?

## Ideas
- Transplanting significant plants at the Mayor's discretion, i.e. _Zone Restrictions_
  - Policies in place city-wide and zone-specific that govern when and how plants are destroyed or transplanted

## Research
- [Plantae kingdom](https://en.wikipedia.org/wiki/Plant) (Wikipedia)
- [Stoma](https://en.wikipedia.org/wiki/Stoma) (Wikipedia) - Plants "breathe" gases (CO2 and Oxygen) through stomata
- [Seedling](https://en.wikipedia.org/wiki/Seedling) (Wikipedia)
- [Plant reproduction](https://en.wikipedia.org/wiki/Plant_reproduction) (Wikipedia)
- [Secondary growth](https://en.wikipedia.org/wiki/Secondary_growth) (Wikipedia)
- [Dormancy](https://en.wikipedia.org/wiki/Dormancy) (Wikipedia)
- [Tree Spacing](http://hort.ifas.ufl.edu/woody/spacing.shtml) (University of Florida: Institute of Food and Agricultural Sciences, Environmental Horticulture - Urban planning)
- [Simulated growth of plants](https://en.wikipedia.org/wiki/Simulated_growth_of_plants) (Wikipedia)
  - Includes references to many extant software solutions to model plant growth
- [L-system branching](http://www.mizuno.org/applet/branching/)