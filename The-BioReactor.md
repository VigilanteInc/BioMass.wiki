The BioReactor is where fuels are made from products produced in the greenhouse, and is one of the parts in which assumptions about the chemical formulae of reactants and products, as well as their densities, matters in the calculations to maintain a mass balance.

<table><tr><td>
<ul>
<li><a href="#hard-and-medium">Hard and medium</a>
<ul>
<li> <a href="#harddescription">Description</a>
<li> <a href="#hardassumption">Assumptions</a>
<li> <a href="#hardpathone">Pathway #1: BioCake + KH<sub>4</sub></a>
<li> <a href="#hardpathtwo">Pathway #2: BioCake + H<sub>2</sub></a>
<li> <a href="#hardinteraction">The interaction of Pathway #1 and #2</a>
<li> <a href="#hardyields">Yields</a>
<ul>
<li> <a href="#mediumyield">Medium</a>
<li> <a href="#hardyield">Hard</a>
</ul>
</ul>
<li><a href="#graphic">Flow of materials (image)</a>
</ul>

<ul>
<li><a href="#">Easy</a>
<ul>
<li> <a href="#easydescription">Description</a>
<li> <a href="#easyassumption">Assumptions</a>
<li> <a href="#easyreaction">The reaction</a>
<li> <a href="#easyyield">Yield</a>
</ul>
</ul>
</td><td>
<img src="https://lh3.googleusercontent.com/-G50EflUkNzY/VYsWDRhvUYI/AAAAAAAAKDg/34haGdyPwAQ/s375/BioReactor.png" alt="The BioReactor">
</td></tr></table>

## <a name="#hardmedium">Hard and medium</a>
<a name="harddescription">Description</a> 
> Based on biofuel designs in use at the end of the war, the bioreactor is a space-ready, state-of-the-art hydrothermal liquefaction and catalytic hydrothermal gasification reactor and refinery. A combination of high temperature and pressure, coupled with extremophile microorganisms growing on the specially constructed interior surfaces generate a series of intermediate compounds that even scientists find boring to keep track of. Let's just say that biocake goes in and liquid fuel comes out...along with gasses and sometimes water.

There are two general pathways that can be use in the BioReactor, both of which are controllable by the player:
* BioCake+KH<sub>4</sub> Rxn
* BioCake+H<sub>2</sub> Rxn

Both yield LiquidFuel and other gasses in a mass balanced fashion.

### <a name="hardassumption">Assumptions and simplifications</a>
* BioCake (produced in greenhouses) is simplified as just being sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>
* Kethane gas (KH<sub>4</sub>) is same a real-word methane (CH<sub>4</sub>)
* LiquidFuel is kerosene(RP-1): C<sub>12</sub>H<sub>26</sub>

###### <a name="hardpathone">Pathway #1: BioCake+KH<sub>4</sub> Rxn</a>
* 4(C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>) + 3(O<sub>2</sub>) + 6(CH<sub>4</sub>) ---> 2(C<sub>12</sub>H<sub>26</sub>) + 10(H<sub>2</sub>) + 9(O<sub>2</sub>) + 6(CO<sub>2</sub>)<p>
but this is simplified for the mod as<p>
* 4(C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>) + 6(CH<sub>4</sub>) ---> 2(C<sub>12</sub>H<sub>26</sub>) + 10(H<sub>2</sub>) + 6(O<sub>2</sub>) + 6(CO<sub>2</sub>)

###### <a name="hardpathtwo">Pathway #2: BioCake+H<sub>2</sub> Rxn</a>
* 4(C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>) + 2(H<sub>2</sub>) ---> 2(C<sub>12</sub>H<sub>26</sub>) + 12(O<sub>2</sub>)

###### <a name="hardinteraction">The interaction of the two pathways</a>
One of the products of Pathway #1 is H<sub>2</sub> gas. This is also a reactant for Pathway #2. The two are out of balance in however, with Pathway #1 producing an excess of H<sub>2</sub> relative to what Pathway #2 requires. By activating both reactions, the some of the H<sub>2</sub> from Pathway #1 is used by Pathway #2.

The excess H2 in Pathway #1 not used by Pathway #2 "poisons" Pathway #1, dropping it's yield to only 20% of maximum.

If you want to ignore Pathway #2, you can run a compressor to remove all of the excess H<sub>2</sub>, allowing Pathway #1 to continue to yield products at 100% efficiency.

######<a name="hardyields">Yields</a>
<a name="mediumyield">Medium: 
* Under ideal conditions, Pathway #1 will yield 0.402814L of **LiquidFuel** in one Kerbin day.
* Under ideal conditions, Pathway #2 will yield 0.402814L of **LiquidFuel** in one Kerbin day.
* When running the two reactions together so Pathway #1 provides the H<sub>2</sub> needed for Pathway #2, the yield will be 0.402814L + (0.2*0.402814L) = 0.4833768L **LiquidFuel** in one Kerbin day.

<a name="hardyield">Hard:</a>
* Under ideal conditions, Pathway #1 will yield 0.2376549L of **LiquidFuel** in one Kerbin day.
* Under ideal conditions, Pathway #2 will yield 0.2376549L of **LiquidFuel** in one Kerbin day.
* When running the two reactions together so Pathway #1 provides the H<sub>2</sub> needed for Pathway #2, the yield will be 0.2376549L + (0.2*0.2376549L) = 0.28518588L LiquidFuel in one Kerbin day.

<a name="graphic">
![](https://lh3.googleusercontent.com/-FQFbtNq46FA/VYsQS05H2xI/AAAAAAAAKC4/vo1nwgdrrqg/s640/ComplexBioreactor.jpg)</a>

## <a name="">Easy</a>
<a name="easydescription">Description: 
> Consumes BioMass and produce Liquid/Oxidizer biofuel. The reaction outputs excess Oxidizer that can be used in the compressor module to fill MonoPropellant.

The BioReactor yields LiquidFuel and other gasses in a mass balanced, though chemically questional fashion.

### <a name="easyassumption">Assumptions and simplifications</a>
* BioCake (produced in greenhouses) is simplified as just being sugar: C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>
* LiquidFuel is kerosene(RP-1): C<sub>12</sub>H<sub>26</sub>
* Oxidizer is compressed oxygen gas (O<sub>2</sub>)

###### <a name="easyreaction">Reactor reaction</a>
* 4(C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>) + H<sub>2</sub>O ---> C<sub>12</sub>H<sub>26</sub> + O<sub>2</sub>(oxidizer)

######<a name="easyyield">Yields</a>
Easy: 
* Under ideal conditions, the BioReactor will yield 0.7156247L of LiquidFuel and 0.5373134L of Oxidizer in one Kerbin day.