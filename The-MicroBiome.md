The MicroBiome part is where microbes (and maybe mystery goo?) work to break organic compounds, including LiquidFuel, into more basic components. Think of it as a flying compost bin. Because of the biochemical reaactions modeled to take place in the BioReactor, it is one of the parts in which assumptions about the chemical formulae of reactants and products, as well as their densities, matters in the calculations to maintain a mass balance.

<table><tr><td>
<ul>
<li><a href="#hard-and-medium">Hard and Medium</a>
<ul>
<li><a href="#description">Description</a>
<li><a href="#assumptions-and-simplifications">Assumptions</a>
<li><a href="the-equations">The Equations</a>
<ul>
<li><a href="#biomass-biocake-seed-and-food-breakdown">BioMass, BioCake, Seed, and Food Breakdown</a>
<li><a href="#liquidfuel-breakdown">LiquidFuel Breakdown</a>
<li><a href="#waste-breakdown">Waste Breakdown</a>
<li><a href="#kethane-production-and-breakdown">Kethane Production and Breakdown</a>
</ul>
<li><a href="#the-water-valve">The Water Valve</a>
</ul>
<li><a href="#flow-of-materials-image">Flow of materials (image)</a>
</ul>
</td><td>
<img src="https://lh3.googleusercontent.com/-3lFWVYZYkPE/VYsd2K40ssI/AAAAAAAAKD8/xtuo0lo4fgk/s395/MicroBiome.png" alt="The MicroBiome">
</td></tr></table>

## Hard and Medium
######Description:
> Regardless of how tidy you are, there's always a little something that you need to store, but you'd rather not. This is doubly true in space when you are dealing with biological waste. Once filled with water, the microbiome provides a suitable environment to cultivate Mystery Goo™, which happily decomposes biowaste, generating hydrogen and carbon dioxide in the presence of oxygen, or generates kethane under anaerobic conditions. One can also add water to the device to generate waste water...if you're into that sort of thing.

There are eight different biochemical processes simulated in this part, none of which are directly player-controllable. There is an additional process allowing one to make waste water, which is able to be controlled by the player.

###Assumptions and simplifications
* **BioMass** is simplified to be sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>, but uses the Kerbal density of green bamboo
* **BioCake** is simplified to be sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>, but uses the Kerbal density of dry bamboo
* **Seeds** are simplified to be sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>, but uses an average Kerbal density for seeds
* **Food** is simplified to be sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>, but uses the density provided by TAC-Life Support
* **LiquidFuel** is kerosene(RP-1): C<sub>12</sub>H<sub>26</sub>, and uses the Kerbal density
* **Waste** is methanedoil (CH<sub>2</sub>(OH)<sub>2</sub>), but uses the TAC-Life Support density
* **Kethane gas** (KH<sub>4</sub>) is same a real-word methane (CH<sub>4</sub>) and uses the Kerbal density

#####The equations
######BioMass, BioCake, Seed, and Food Breakdown
C<sub>6</sub>H<sub>12</sub>O<sub>6</sub> ---> 3(CO<sub>2</sub>) + 3(CH<sub>4</sub>)

Note that, even though the same reaction is used for all inputs and the outputs have the same masses, the differences in density result in differences in resulting liters.

######LiquidFuel Breakdown
C<sub>12</sub>H<sub>26</sub> + 6(O<sub>2</sub>) ---> 6(CO<sub>2</sub>) + 6(CH<sub>4</sub>) + H<sub>2</sub>

######Waste Breakdown
CH<sub>2</sub>(OH)<sub>2</sub> ---> O<sub>2</sub> + CH<sub>4</sub>

######Kethane Production and Breakdown
BioMass has included a mechanism where **Kethane gas** will be broken down into **CO<sub>2</sub>** and **H<sub>2</sub>** in the presence of **O<sub>2</sub>**. This means that if the player wants to produce **Kethane gas**, they need to run a **kethane** compressor to remove it as soon as it is produced, or use an **oxygen** compressor to maintain a anaerobic(oxygen free) environment. The latter method means **LiquidFuel** breakdown will be impossible.

CO<sub>2</sub> + 2(H<sub>2</sub>) <---> CH<sub>4</sub> + O<sub>2</sub>

######The Water Valve
Turning on the water valve will allow **water** and **Waste** to mix, producing **WasteWater** for use in the Greenhouses.

###Flow of materials (image)
![](https://lh3.googleusercontent.com/-XVrMDRhOKQ4/VA6ek40c1xI/AAAAAAAAGlU/ikVTDeArGGQ/s640/ComplexMicrobiome.jpg)