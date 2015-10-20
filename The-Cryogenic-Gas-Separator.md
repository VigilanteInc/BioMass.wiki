The Cryogenic Gas Separator is meant to be used in the atmospheres of planets to extract atmospheric gasses for compression to fill various storage tanks.

<table><tr><td>
<ul>
<li><a href="#hard-and-medium">Hard and medium</a>
<ul>
<li> <a href="#description">Description</a>
<li> <a href="#assumptions-and-simplifications">Assumptions</a>
</ul>
</ul>
</td><td>
<img src="https://lh3.googleusercontent.com/-Cl4sHoFhHvI/VYxflYNbMVI/AAAAAAAAKFk/jUfGIsYTHRw/s373/Screenshot%2525202015-06-25%25252013.02.26.png">
</td></tr></table>

## Hard and medium
######Description
> In the process of working on ways to keep snacks refreshingly cool even on the hottest days, Stodola discovered that they could cool things to such a degree that they could fractionate and separate gasses, which could then be compressed and stored.

Because of the way the stock resource harvesting system is set up, it is unwieldy to have a single part that can extract all gasses. For that reason, there are two Cryogenic Gas Separator: a L and a R version. The L version will recover the six most common gasses in Kerbin's atmosphere (Nitrogen, Oxygen, CarbonDioxide, ArgonGas, KethaneGas, and water vapour). The R version will recover the next six most common gasses: XenonGas, KrypronGas, CarbonMonoxide, NeonGas, Hydrogen, Helium

### Assumptions and simplifications
* The atmosphere of Kerbin has the same composition as Earth
* The atmosphere of Duna has the same composition as Mars
* XenonGas in the same real-world Helium
* KethaneGas is the same as real-world methane

###Atmospheric Definitions.
Resources which the BioMass mod can compress/store are marked in _italic_
**test**
<table>

<tr><td valign=top>
Kerbin:
     <table>
     <tr>
     <td><b>Resource</b></td><td><b>Percent</b></td><td><b>Moles at planetary pressure(1)</b></tr>
     <tr><td>Nitrogen:</td><td>78.08</td><td>3.4857</td></tr>
     <tr><td><i>Oxygen</i>:</td><td>20.95</td><td>0.9352</td></tr>
     <tr><td><i>Water</i>:</td><td>1.0 to 5.0</td><td>0.0446 to 0.2232</td></tr>
     <tr><td>ArgonGas:</td><td>2.0</td><td>0.0893</td></tr>
     <tr><td><i>CarbonDioxide</i>:</td><td>0.0397</td><td>0.0018</td></tr> 
     <tr><td>NeonGas:</td><td>0.001818</td><td>0.00008</td></tr>
     <tr><td>HeliumGas:</td><td>0.000524</td><td>0.00002</td></tr>
     <tr><td>KryptonGas:</td><td>0.000114</td><td>0.000005</td></tr>
     <tr><td>CarbonMonoxide:</td><td>0.00002</td><td>0.0000009</td></tr>
     <tr><td><i>KethaneGas</i>:</td><td>0.0000179</td><td>0.0000008</td></tr>
     <tr><td>XenonGas:</td><td>0.000009</td><td>0.0000004</td></tr>
     <tr><td><i>Hydrogen</i>:</td><td>0.0000055</td><td>0.00000025</td></tr>
     <tr><td colspan=3>(1)pv=nrt; p=1atm,r=0.0821 L*atm*mol-1*K-1;t=273 kelvin. (r*t)/p=v/n =22.4L/mol</td></tr>
     </table>
</td><td valign=top>
Duna:
     <table>
     <tr><td>**Resource**</td><td>**Percent**</td><td>**Moles at planetary pressure(2,3)**</tr>
     <tr><td>_CarbonDioxide_:</td><td>95.97</td><td></td></tr> 
     <tr><td>Nitrogen:</td><td>1.89</td><td></td></tr>
     <tr><td>_Oxygen_:</td><td>0.146</td><td></td></tr>
     <tr><td>CarbonMonoxide:</td><td>0.06</td><td></td></tr>
     <tr><td>ArgonGas:</td><td>0.02</td><td></td></tr>
     <tr><td>_Water_:</td><td>0.0001 to 0.0005</td><td></td></tr>
     <tr><td>_KethaneGas_:</td><td>0.0000179</td><td></td></tr>
     <tr><td>XenonGas:</td><td>0.000008</td><td></td></tr>
     <tr><td>_Hydrogen_:</td><td>0.0000055</td><td></td></tr>
     <tr>(2)pv=nrt; p=0.2atm,r=0.0821 L*atm*mol-1*K-1;t=273 kelvin. (r*t)/p=v/n =112.0665L/mol</tr>
     </table>
    (3)NOTE: There is a bug in the stock KSP resource harvesting system for gasses. The game does not take lower atmospheric pressure into account and only looks at the percent of gas. For this reason, recovering CO2 on Duna happens _far_ faster than on Kerbin, even though there is actually more CO2 (in terms of number of molecules) on Kerbin than on Duna.
</td></tr></table>

####Laythe: TBA

####Eve: TBA

####Jool: TBA

### Users of the Community Resource Pack (CRP) should be aware that BioMass provides files that define the composition of gasses on planets by a planetary basis versus by a resource basis. If you would rather use the CRP, you can delete the BioMass files at /BioMass/Resources/AtmosphereDefinitions/, though doing so will remove the ability to recover some gasses.