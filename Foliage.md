> A city breathes, ... a city evolves, a city grows.

([Citybound homepage](http://cityboundsim.com/).)

Why shouldn't the same philosophy apply to foliage in Citybound?

Deciduous and evergreen plants exhibit different lifecycles. Some plants die in a drought. Agriculture is built off the backs of plants. Plants in a rainforest are super-green and lush. There's a myriad of diversity, both natural and artificial, in the plant kingdom. Citybound should reflect that fact.

My aspiration is to model all in-game foliage procedurally. When a new game starts the city will have been pre-planted with foliage. The player will build on, over, and around this extant foliage. Foliage may be planted or uprooted as the player zones their city. In effect the foliage of a city literally **_breathes_**, **_evolves_**, and **_grows_**.

Foliage necessitates the existence of an _Environment Simulation_, à la climate, biomes, seasons, weather etc.

See my [fork of Citybound](https://github.com/chances/citybound/tree/foliage) for a forthcoming implementation.

#### Climate Questions
- Should a city exist in a single climate?
- Should a city exist in a single or multiple biomes?

## Foliage as an Emergent System

From a city's _Climate_ emerges its _Biome_. From the current **_Season_** and **_Weather_** emerges **_Plant Health_** and the visual representation of foliage.

Plants [grow](https://github.com/chances/citybound/wiki/Foliage#growth), [become dormant](https://github.com/chances/citybound/wiki/Foliage#dormancy), [reproduce](https://github.com/chances/citybound/wiki/Foliage#reproduction), and [die](https://github.com/chances/citybound/wiki/Foliage#death).

See Wikipedia's lists of [biome classifications](https://en.wikipedia.org/wiki/Biome#Classifications).

### **_Agriculture_**/**_Crops_** are Foliage

A crop's health is a function of its plants' health. So, for example, if a particular Summer season is so hot as to cause a drought and the city's water supply is taxed then a crop's health may degrade due to a lack of water. This could cause a crop to fail which lowers the agricultural supply of crops to the city's industry. A lowered supply of enough crops could cause certain food shortages.

### Plant Types

- Evergreen
- Deciduous
- Annual (e.g. Tulips and Crops)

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
3. [Dormancy](https://github.com/chances/citybound/wiki/Foliage#dormancy) (Only in deciduous plants)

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
- What kinds of air pollution is bad for plants?
- Does humidity affect plants? Doesn't high humidity promote the growth of fungi?
- How do Cacti fit in?
- How long before an unhealthy plant dies?
- Should plants be subject to disease? (e.g. fungus or parasites)

## Planting Foliage

Roads sketching with specified green medians or green strips next to sidewalks shall automatically plant foliage.
- Let the player decide on mixtures of trees, shrubs and bushes, flowers, etc.

These zone types plant foliage automatically for the player:
- Agricultural (plants are annual/seasonal)
- Residential
- Offices
- Parks and Plazas
  - Parks can make use of existing foliage

Zones have user-configurable properties for green space allotments and plant types.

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

Use varying shades of brown and green in the same and for different plants to give the city some visual panache.

### Trees
- Woody Trunks
- Woody Branches
- Stems
- Leaves

#### Evergreens

Evergreen trees do not have a [Dormancy](https://github.com/chances/citybound/wiki/Foliage#dormancy) cycle.

##### Conifers

Cone-bearing trees usually with pine needles.

##### Broadleaf

See [12 Broadleaf Evergreen Street Trees](https://www.portlandoregon.gov/parks/article/514100) for a list of broadleaf evergreen trees.

#### Growth Stages L-System

1. Seed
  - Begins as a lone seed, usually dried
2. Germination
  - `Seed -> Sprout`
  - Germinates after planting with adequate water, food, and maximum distance to surface
3. Sprout
  - `1. Sprout -> Root [ Seedling-Whip ] 2. Sprout -> Root [ Seedling-Dicot ]`
  - Becomes a rooted seedling when sprout breaks through soil's surface
  - If the plant is a dicot then the seedling will have two leaves, otherwise it's a whip
4. Seedling
  - `Root [ Seedling-Whip ] -> [Root Root] Branch-Root [ Trunk [ Branch-Green [ Stem [ Leaf ] Shoot Stem [ Leaf ] ] Branch-Green [ Stem [ Leaf ] Shoot Stem [ Leaf ] ] ] ]`
  - Becomes a Sapling
5. Sapling
  - **TODO:** L-System Productions
  - Branching root structure
  - Smooth bark on a woody trunk
  - "Symmetric" green branches
  - "Symmetric" stems with leaves surrounding green shoots
6. Primary growth
  - **TODO:** L-System Productions
  - More root branches
  - Rough bark trunk
  - Less rough bark branches
  - Green branches, stems, shoots, and leaves
7. Adult Lifecycle
  - **TODO:** L-System Productions
  - Reproductive leaf nodes

See [Lifecycle of a Tree](https://www.woodlandtrust.org.uk/blog/2017/06/life-cycle-of-a-tree/).

### Bushes
- Stems
- Leaves
- "Bushy-ness" factor (i.e. How voluptuous is this bush?)
- Shapes
  - Circular/Spherical
  - Ovular (Ovular-prism?)
  - Organic irregularities
  - Manicured
    - **These cost money from the owner! (public or private)**

#### Shrubs

Shrubs are bushes with Woody Branches and are usually smaller than a tree. Shrubs also have thicker foliage than that of a Bush.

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
- [Biome Classifications](https://en.wikipedia.org/wiki/Biome#Classifications) (Wikipedia)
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
- [/r/proceduralgeneration](https://www.reddit.com/r/proceduralgeneration/search?q=trees&restrict_sr=on) - Search for "trees"
- [IXORA](http://www.ixora.org/) (Private company) - Tensor-based graph computations
- [TensorFlow Rust language bindings](https://github.com/tensorflow/rust)
- [Algorithmic Botany](http://algorithmicbotany.org/papers/) papers (University of Calgary)