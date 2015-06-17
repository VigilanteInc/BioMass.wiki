On its surface, the idea of making a mod for KSP that introduces biological processes to simulate plant growth, and biofuel production seems simple enough, but to do it correctly in a somewhat realistic fashion is quite complicated. Suffice it to say that there are a number of obstacles, and to get around them BioMass makes a few assumptions, and simplifications. If you are interested in the nitty-gritty details, see [Essential starting assumptions: the long version](2 Essential starting assumptions: the long version).

First, we need to know what the stock KSP fuels are. If we don't know what they are, we can't accurately make them from simpler components like oxygen gas, hydrogen gas, and carbon dioxide.

I've posted a few blog posts on the KSP forum about what I strongly believe the KSP fuels to be, and why. For those interested, the posts are at:
* http://forum.kerbalspaceprogram.com/entries/1644-Thoughts-on-Kerbal-resources
* http://forum.kerbalspaceprogram.com/entries/3555-Thoughts-on-Kerbal-resources-the-vindication-post

The summary version is as follows:
<table>
<tr><td><b>KSP fuel name</b></td><td><b>Real-world equivalent</b></td><td><b>Chemical formula</b></td></tr>
<tr><td>LiquidFuel</td><td>Cooled Kerosene, RP-1</td><td>C<sub>12</sub>H<sub>26</sub></td></tr>
<tr><td>Oxidizer</td><td>Liquid Oxygen</td><td>O<sub>2</sub></td></tr>
<tr><td>Monopropellant</td><td>Ethylene Oxide*</td><td>C<sub>2</sub>H<sub>4</sub>O</td></tr>
</table>
<fontsize=-2>*BioMass cheats and says Monopropellant is hydrogen gas for now. Hopefully we will fix this in a future release.</font>

When doing chemical reactions, the masses and numbers of atoms on each side need to equal one another. For example, you can't get LiquidFuel as an output unless you have carbons and hydrogens in the output. If all you have are oxygens, you are out of luck.

Since we needed to know what the inputs could be, we made some assumptions about BioMass specific inputs, and resources made by other mods we wanted to be able to work with:
<table width=500>
<tr><td><b>BioMass-related resource</b></td><td><b>Real-world equivalent</b></td><td><b>Chemical formula</b></td><td><b>Notes</b></td></tr>
<tr><td>BioMass</td><td>Treated like glucose</td><td>C<sub>6</sub>H<sub>12</sub>O<sub>6</sub></td></tr>
<tr><td>BioCake</td><td>Treated like glucose</td><td>C<sub>6</sub>H<sub>12</sub>O<sub>6</sub></td></tr>
<tr><td>Waste</td><td>Methanediol</td><td>CH<sub>2</sub>(OH)<sub>2</sub></td><td><fontsize=-1>The "waste" resource is introduced by TAC Life Support. The developer has told me it is supposed to include food wrappers as well as solid biological waste, but we chose to treat it just as biological waste and, inspired by the Kethane mod's part that turns Kerbals into Kethane, found a compound that Kerbals might excrete.</font></tr>
<tr><td>Kethane</td><td>Compressed methane</td><td>CH<sub>4</sub></td><td>From the Kethane mod</td></tr>
</table>

With this information, we can then figure out how we can make LiquidFuel from BioCake, for example. One of the reactions carried out by the BioReactor part is:

BioCake + Oxygen + Kethane gas ---> LiquidFuel + Hydrogen gas + Oxygen + CO2

4(C<sub>6</sub>H<sub>12</sub>O<sub>6</sub>) + 3(O<sub>2</sub>) + 6(CH<sub>4</sub>) ---> 2(C<sub>12</sub>H<sub>26</sub>) + 10(H<sub>2</sub>) + 9(O<sub>2</sub>) + 6(CO<sub>2</sub>)

The beauty of making sure things balance (besides the fact that it makes sure your crafts are not magically gaining or losing mass) is that the outputs of different parts become inputs to others. The BioCake and oxygen harvested from greenhouses is combined with Kethane gas from breakdown of biological waste in the MicroBiome. These yield LiquidFuel for use in engines, oxygen for keeping Kerbals alive or compressing to make Oxidizer, and carbon dioxide to keep photosynthesis going in the greenhouses.
