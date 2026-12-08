---
layout: project
title: Automobile Air Conditioning Refrigerant Analysis
description: Calculating effects and requirements when changing automobile air conditioning refrigerant from R134a to R1234yf
technologies: Thermodynamic Calculations
image: 
---
This table shows the results of the analysis.


| Quantity | R-134a | R-1234yf | Change |
|:---|---:|---:|---:|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.9 % |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3 % |
| Pressure ratio, P₂/P₁ | 3.64 | 3.49 | −4.1 % |
| Valve-exit quality, x₄ | 0.329 | 0.396 | +0.067 |
| Refrigeration effect, q<sub>e</sub> (kJ/kg) | 129.20 | 96.67 | −25.2 % |
| Mass flow rate, ṁ (kg/s) | 0.05031 | 0.06724 | **+33.7 %** |
| Specific compressor work, h₂ − h₁ (kJ/kg) | 35.56 | 29.42 | −17.3 % |
| Compressor power, Ẇ<sub>c</sub> (kW) | 1.79 | 1.98 | **+10.5 %** |
| Cooling COP | 3.63 | 3.29 | **−9.5 %** |
| Condenser heat rejection, Q̇<sub>c</sub> (kW) | 8.29 | 8.48 | +2.3 % |
| Compressor inlet volume flow, V̇₁ (m³/h) | 10.19 | 11.68 | **+14.6 %** |
| Required displacement ratio, V<sub>d,yf</sub>/V<sub>d,134a</sub> | 1.000 | 1.146 | +14.6 % |

Discussion of Results and Required Changes to System:
The compressor needs to have around 15% larger displacement to make up for the reduced cooling capacity of R1234yf compared to R134a in order to maintain the specified 6.50kW of cooling power. The compressor also needs to use about 10% more input shaft power to maintain the cooling with the larger flow rate. The expansion valve also must be able to handle about 34% higher mass flow rate to maintain the same performance. 

These images show the supporting calculations: 

![page 1]({{"/assets/images/1.jpg" | relative_url }}){: .inline-image-l}
![page 1]({{"/assets/images/2.jpg" | relative_url }}){: .inline-image-l}
