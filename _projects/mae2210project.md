---
layout: project
title: Thermo Portfolio Project
description: R-134a to R-1234yf refrigeration system analysis
technologies:
  - Thermodynamics
featured: true
image: /assets/images/thermo-project.png
imagealt: Refrigeration system project diagram
---

<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

12/4/26

In this project we analyzed a theoretical R-134a refrigeration system that has 6.5KW of cooling power and calculated the necessary changes in order to convert it to R-1234yf, a less environmentally damaging refridgerant.

## A.

**1. Evaporator Pressure @5C**

$$
T_e = 5^\circ\text{C}
$$

$$
P_{sat} = 3.73075\ \text{bar} = P_1 = P_4
$$

**2. Condenser Pressure @50C**

$$
T_c = 50^\circ\text{C}
$$

$$
P_{sat} = 13.023\ \text{bar} = P_2 = P_3
$$

**3. R-1234yf Pressure Ratio vs R-134a Pressure Ratio**

$$
r_p = \frac{P_2}{P_1} = \frac{13.023}{3.73075} = \boxed{3.491}
$$

$$
\text{R134a } p_r = 3.64
$$

$$
\frac{\lvert 3.491 - 3.64 \rvert}{3.64} = \boxed{0.041} \qquad \text{4.10\\% lower}
$$

## B.

**1. State 1: h1, s1, v1 for Saturated R-1234yf @5C** 

$$
h_1 = h_g = 366.52\ \text{kJ/kg}
$$

$$
s_1 = s_g = 1.5987\ \text{kJ/(kg} \cdot \text{K)}
$$

$$
v_1 = v_g = 0.048235\ \text{m}^3/\text{kg}
$$

**2. State 3: h3 for Saturated R-1234yf @50C** 

$$
\boxed{h_3 = h_f = 269.85\ \text{kJ/kg}}
$$

$$
s_3 = s_f = 1.2312\ \text{kJ/(kg} \cdot \text{K)}
$$

$$
v_3 = v_f = 0.00100969\ \text{m}^3/\text{kg}
$$

**3. State 4: Quality x4 at Evaporator Pressure**

$$
h_4 = h_3 = 269.85\ \text{kJ/kg}
$$

$$
x_4 = \frac{h_4 - h_f}{h_f - h_g} = \frac{269.85 - \overset{h_f\ @\ 5^\circ\text{C}}{206.51}}{160.01} = 0.3959
$$

**4. State 2s: Compressor Discharge Enthalpy h2**

$$
s_{2s} = s_1 = 1.5987\ \text{kJ/(kg} \cdot \text{K)} \qquad \text{(} < s_g \text{ so not superheated)}
$$

$$
P_{2s} = 13.023\ \text{bar}
$$

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.9722
$$

$$
h_{2s} = h_f + x_{2s} h_{fg} = 269.85 + 0.9722(122.13) = \boxed{388.59\ \text{kJ/kg}}
$$

**5. State 2: Actual Discharge Enthalpy h2**

$$
\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1} = 0.75 \rightarrow h_2 = h_1 + \frac{h_{2s} - h_1}{0.75} = 366.52 + \frac{388.5876 - 366.52}{0.75} = \boxed{395.94\ \frac{\text{kJ}}{\text{kg}}}
$$

## C.

$$
\dot{Q}_e = 6.50\ \text{kW}
$$

**1. Refridgeration Effect: qe**

$$
q_e = h_1 - h_4 = 366.52 - 269.85 = \boxed{96.67\ \text{kJ/kg}}
$$

**2. Required Mass Flow Rate**

$$
\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\ \text{kW}}{96.67\ \text{kJ/kg}} = \boxed{0.06724\ \text{kg/sec}}
$$

**3. Compressor Power Input**

$$
\dot{W}_c = \dot{m}(h_2 - h_1) = 0.06724(395.94 - 366.52) = \boxed{1.978\ \text{kW}}
$$

**4. Cooling COP**

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50}{1.978} = \boxed{3.285}
$$

**5. Condenser Heat Rejection Rate**

$$
\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50 + 1.978 = \boxed{8.478\ \text{kW}}
$$

**6. Compressor Inlet Volumetric Flow Rate**

$$
v_1 = 0.048235\ \text{m}^3/\text{kg}
$$

$$
\dot{V}_1 = \dot{m} \cdot v_1 = 0.06724 \cdot 0.048235 = \boxed{0.003243\ \text{m}^3/\text{sec}}
$$

$$
0.003243\ \frac{\text{m}^3}{\text{sec}} \cdot \frac{3600\ \text{sec}}{\text{hr}} = \boxed{11.676\ \text{m}^3/\text{hr}}
$$

## D.

**1. Change in Mass Flow Rate**

$$
\text{R-1234yf: } 0.06724\ \text{kg/sec}
$$

$$
\text{R-134a: } 0.05031\ \text{kg/sec}
$$

$$
\frac{0.06724 - 0.05031}{0.05031} = 0.3365 \qquad \boxed{33.65\%\ \text{increase}}
$$

**2. Change in Compressor Inlet Volumetric Flow Rate**

$$
\text{R-1234yf: } 11.676\ \text{m}^3/\text{hr}
$$

$$
\text{R-134a: } 10.19\ \text{m}^3/\text{hr}
$$

$$
\frac{11.676 - 10.19}{10.19} = 0.1459 \qquad \boxed{14.59\%\ \text{increase}}
$$

**3. Change in Compressor Displacement**

$$
\dot{V}_1 = \overset{\text{Same}}{\eta_v} V_d \overset{\text{Same}}{N}
$$

$$
\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.676}{10.19} = \boxed{1.146}
$$

Compressor needs to be 14.6% larger



**4. Change in Compressor Power**

$$
\text{R-1234yf: } 1.978\ \text{kW}
$$

$$
\text{R-134a: } 1.79\ \text{kW}
$$

$$
\frac{1.978 - 1.79}{1.79} = 0.1052 \qquad \boxed{10.52\%\ \text{increase}}
$$

**5. Change in COP**

$$
\text{R-1234yf: } 3.285
$$

$$
\text{R-134a: } 3.63
$$

$$
\frac{3.285 - 3.63}{3.63} = -0.0950 \qquad \boxed{-9.50\%\text{, decrease}}
$$

**6. Change in Condenser Heat Rejection Rate**

$$
\text{R-1234yf: } 8.478\ \text{kW}
$$

$$
\text{R-134a: } 8.29\ \text{kW}
$$

$$
\frac{8.478 - 8.29}{8.29} = \boxed{0.0227} \qquad \boxed{2.27\%\ \text{increase}}
$$

**7. Change in Operating Pressures**

Evap Pressure

$$
\text{R-1234yf: } 3.731\ \text{bar}
$$

$$
\text{R-134a: } 3.626\ \text{bar}
$$

$$
\frac{3.731 - 3.626}{3.626} = 0.0289 \qquad \boxed{2.89\%\ \text{increase}}
$$

Condenser Pressure

$$
\text{R-1234yf: } 13.023\ \text{bar}
$$

$$
\text{R-134a: } 13.189\ \text{bar}
$$

$$
\frac{13.023 - 13.189}{13.189} = 0.0126 \qquad \boxed{1.26\%\ \text{decrease}}
$$

Pressure Ratio

$$
\text{R-1234yf: } 3.491
$$

$$
\text{R-134a: } 3.64
$$

$$
\frac{3.491 - 3.64}{3.64} = 0.0410 \qquad \boxed{4.10\%\ \text{decrease}}
$$

**8. Why do we have to change these things when we change the refrigerant?**

Different refrigerants have different properties, and will require different systems for equal end results. For example, R-1234yf has a lower refrigeration effect per kg compared to R-134a, and therefore requires a 33.65% increase in mass flow rate of refrigerant to match cooling power. Due to this change it has a higher compressor inlet volumetric flow rate, which means the compressor displacement must increase by 14.6% to not change the speed nor volumetric efficiency of the compressor. Finally, since the COP of R-1234yf is smaller than R-134a, it must have a higher input power(10.52% higher) than a comparable R-134a system with the same Q&#775;<sub>e</sub>.




**R-134a vs R-1234yf**

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator Pressure (bar) | 3.626 | 3.731 | +2.89% |
| Condenser Pressure (bar) | 13.189 | 13.023 | −1.26% |
| Pressure Ratio | 3.64 | 3.491 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor Power (kW) | 1.79 | 1.978 | +10.52% |
| Cooling COP | 3.63 | 3.285 | −9.50% |
| Heat Rejection (kW) | 8.29 | 8.478 | +2.27% |
| Volume flow (m³/h) | 10.19 | 11.676 | +14.59% |
| Compressor displacement (relative) | 1.000 | 1.146 | +14.6% |




**R-1234yf State Table**

| State | Pressure (bar) | Temperature (°C) | Phase | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) | Quality |
|---|---:|---:|---|---:|---:|---:|
| 1 | 3.73075 | 5 | Saturated vapor | 366.52 | 1.5987 | 1.000 |
| 2s | 13.023 | 50 | Two-phase mixture | 388.59 | 1.5987 | 0.9722 |
| 2 | 13.023 | — | Superheated vapor | 395.94 | — | — |
| 3 | 13.023 | 50 | Saturated liquid | 269.85 | 1.2312 | 0.000 |
| 4 | 3.73075 | — | Two-phase mixture | 269.85 | — | 0.3959 |



<iframe
  src="{{ '/assets/12426.pdf' | relative_url }}"
  width="100%"
  height="800"
  style="border: 1px solid #ddd;"
  title="Thermo Portfolio Project PDF">
</iframe>

<a href="{{ '/assets/12426.pdf' | relative_url }}" target="_blank" rel="noopener">
  Download the full project PDF
</a>
