---
layout: project
title: Truss Bridge Design
description: Design and analysis of a lightweight pedestrian bridge truss.
image: /assets/images/fig09_final_drawing.jpg
imagealt: Dimensioned drawing of the final modified Warren truss
---

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  },
  startup: {
    ready: function () {
      document.querySelectorAll('script[type^="math/tex"]').forEach(function (s) {
        var display = s.type.indexOf('mode=display') !== -1;
        var tex = s.textContent.split('\n').filter(function (l) { return !/^\s*%/.test(l); }).join('\n');
        s.replaceWith(document.createTextNode(display ? '\\[' + tex + '\n\\]' : '\\(' + tex + '\n\\)'));
      });
      MathJax.startup.defaultReady();
    }
  }
};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>


## OVERVIEW

In this project, I designed a truss for a lightweight pedestrian bridge spanning a narrow gorge. Needing to support a 30kN distributed load across a 12 meter gap with a factor of safety of 2, we were asked to design with the goal of weight savings. After iterations, I settled on a modified Warren truss with the mass per truss being 38.6kg, the lowest FOS being 2.14, and max deflection being 8.23mm.


## DESIGN REQUIREMENTS

![Handwritten summary of the design requirements with a sketch of the 12 m span and 2 to 3 m truss height](assets/images/fig01_requirements_sketch.jpg)

![Table of design requirements from the assignment: 12 m span, 2.0 to 3.0 m height, 2.0 m width, 30 kN load, factor of safety 2.0, 25 mm maximum deflection, pin and roller supports](assets/images/fig02_requirements_table.png)

In addition to these, the design needed to be rigid, constructed from straight members connected by idealized joints, and include the weight of the truss in the final design verification.

## MODIFIED WARREN VS HOWE

Before starting major calculations, I had to choose what type of truss to use. I decided to try a modified Warren truss (not equilateral triangles) and a Howe truss. For each, I used the Method of Joints to calculate the forces on each bar. I applied the force nearest the center for all calculations to simulate the worst case scenario for this bridge, incase all pedestrians decide to crowd around the center.

Method of Joints starts by finding reaction forces at each support. There are no horizontal forces, and since the truss is symmetrical about its center and the force was applied at the center, the vertical reaction force at each end was simply the applied force divided by 2. You can then calculate the force of the member.

At A for the modified Warren truss, we know there is a vertical reaction force of 7.5kN. Member AB is strictly horizontal, and therefore cannot counter this reaction force. Only AE can, and due to this we can calculate its internal force. Because it must push against the reaction force, it is in compression. The angle at A comes from the geometry (3 m up over 2 m across):

$$\theta=\tan^{-1}\left(\frac{3\ \text{m}}{2\ \text{m}}\right)=56.3^\circ$$

We can then calculate its magnitude from the vertical forces at A:

$$\sum F_y=0:\qquad F_{AE}\sin(56.3^\circ)-7.5\ \text{kN}=0$$

$$F_{AE}=\frac{7.5\ \text{kN}}{\sin(56.3^\circ)}=9.01\ \text{kN}\ \text{(compression)}$$

This is then repeated for each joint.

![Handwritten method of joints for the modified Warren truss: free-body diagrams at each joint and member forces, with a largest force of 10 kN and a total bar length of 41.6 m](assets/images/fig03_modified_warren_method_of_joints.jpg)

![Handwritten method of joints for the Howe truss: free-body diagrams at each joint and member forces, with a largest force of 15 kN and a total bar length of 43.97 m](assets/images/fig04_howe_method_of_joints.jpg)

To compare trusses, I averaged magnitudes of the member forces. 

$$\bar{F}_{Warren}=\frac{\sum |F_i|}{n}=\frac{4(9.01)+2(10)+2(0)+2(5)+10}{11}$$

$$\bar{F}_{Warren}=\frac{76.04}{11}=6.91\ \text{kN}$$

$$\bar{F}_{Howe}=\frac{\sum |F_i|}{n}=\frac{4(10.61)+6(7.5)+3(15)}{13}$$

$$\bar{F}_{Howe}=\frac{132.44}{13}=10.19\ \text{kN}$$

The modified Warren truss came out to have an average member force of 6.91kN with the total bar length being 41.6m, while the Howe truss had an average member force of 10.18kN with a total length of 43.97m. With the Warren truss having a lower average stress requiring less material and requiring a shorter length of bars, I chose Warren.


## SIMULATION SOFTWARE

For the remainder of the truss calculations, I used a truss calculation software. It automates the process of Method of Joints, saving time.

[https://ei.jhu.edu/truss-simulator/](https://ei.jhu.edu/truss-simulator/)


## WARREN TRUSS COMPETITION

After deciding on a Warren type truss, I compared it against two other designs, one being shorter to reduce diagonal bar length, and the other being a true Warren truss, with equilateral triangles.

![Sketch of the modified Warren truss V2, 2 m tall with 45 degree diagonals and a total length of 36.97 m](assets/images/fig05_warren_v2_sketch.jpg)

![Truss simulator output for Warren V2 with a 7.5 kN load at each center joint: diagonals 10.61 kN, top bars 15 kN, bottom bars 7.5 and 15 kN](assets/images/fig06_warren_v2_forces.png)


$$\bar{F}_{V2}=\frac{\sum |F_i|}{n}=\frac{4(10.61)+2(0)+2(15)+2(7.5)+15}{11}$$

$$\bar{F}_{V2}=\frac{102.44}{11}=9.31\ \text{kN}$$

This modified Warren truss is the same as the first, except it is 2m tall as opposed to 3m. It uses 5 less meters of material with an average stress of 9.31kN.

![Sketch of the true Warren truss V3 with equilateral triangles, 3 m members, 60 degree angles and a total length of 45 m](assets/images/fig07_warren_v3_sketch.jpg)

![Truss simulator output for Warren V3 with a 15 kN load at the bottom center joint: top bars up to 17.37 kN, bottom bars up to 13.03 kN, diagonals 8.67 kN](assets/images/fig08_warren_v3_forces.png)


$$\bar{F}_{V3}=\frac{\sum |F_i|}{n}=\frac{8(8.67)+2(8.69)+17.37+2(4.34)+2(13.03)}{15}$$

$$\bar{F}_{V3}=\frac{138.85}{15}=9.26\ \text{kN}$$

This is a true warren truss, with all members being 3m long. It has a total length of 45 meters, with an average stress of 9.26kN.

After these calculations, the original design was most optimal, as it has the lowest average stress while having a decent total material length

This is the final drawing:

![Dimensioned drawing of the final modified Warren truss: side view, 12 m span, 3 m height, joints every 2 m, and a top view with a 2 m width](assets/images/fig09_final_drawing.jpg)


## WARREN TRUSS DECIDING MATERIALS + TOTAL WEIGHT

The material chosen for this truss is tubular aluminum as the goal is to minimize weight, not cost. The reason for tubular is due to the compressive bars, as long bars fail due to buckling far before they reach yield strength. Resistance to buckling depends on moment of inertia $I$, more so than area. The tube sets the material far from center, maximizing $I$ for a given area.

In tension only area matters, however tubes are still light, and they work.

To size a bar, I picked a tube and checked it against any way it can fail. I ensured it would be able to withstand double the force expected, yielding an FOS of 2. 

For a tension bar, it only has to withstand yield. A compression bar is more complex, as it must pass buckling(Euler) and yield. The aluminum properties are from the given data sheet, being a density of 2710 kg/m³, a yield strength of $\sigma_y=95$ MPa and modulus $E=70$ GPa. The bar pairs are represented with letters. 

**Compression example: bar A (end diagonal), F = 9.01 kN, L = 3605 mm.** First I calculate the minimum size:

$$P_{req}=FOS\cdot F=2\,(9010\ \text{N})=18020\ \text{N}$$

$$I_{req}=\frac{P_{req}L^{2}}{\pi^{2}E}=\frac{(18020)(3605)^{2}}{\pi^{2}(70000)}=3.39\times10^{5}\ \text{mm}^{4}$$

$$A_{req}=\frac{P_{req}}{\sigma_y}=\frac{18020}{95}=190\ \text{mm}^{2}$$

Given these minimums, I try a bar, say an 80mmx2mm aluminum tube:

$$I=\frac{\pi}{64}\left(80^{4}-76^{4}\right)=3.73\times10^{5}\ \text{mm}^{4}\ \geq\ I_{req}$$

$$A=\frac{\pi}{4}\left(80^{2}-76^{2}\right)=490\ \text{mm}^{2}\ \geq\ A_{req}$$

Check actual FOS:

$$P_{cr}=\frac{\pi^{2}EI}{L^{2}}=\frac{\pi^{2}(70000)(3.73\times10^{5})}{(3605)^{2}}=19830\ \text{N}$$

$$FOS_{buckling}=\frac{P_{cr}}{F}=\frac{19830}{9010}=2.2$$

$$\sigma=\frac{F}{A}=\frac{9010}{490}=18.4\ \text{MPa}$$

$$FOS_{yield}=\frac{\sigma_y}{\sigma}=\frac{95}{18.4}=5.2$$

Since Euler's equation works only for slender bars, I check slenderness ratio against limit:

$$r_g=\sqrt{\frac{I}{A}}=\sqrt{\frac{3.73\times10^{5}}{490}}=27.6\ \text{mm}$$

$$\frac{L}{r_g}=\frac{3605}{27.6}=131$$

$$\sqrt{\frac{2\pi^{2}E}{\sigma_y}}=\sqrt{\frac{2\pi^{2}(70000)}{95}}=121$$

Both FOS are above 2, and 131>121, so Euler applies and the 80mmx2mm tube works. As expected, buckling is the limiting factor.

**Tension example: bar F (middle bottom bar), F = 10 kN, L = 4000 mm.** Only yield matters:

$$A_{req}=\frac{FOS\cdot F}{\sigma_y}=\frac{2\,(10000)}{95}=210.5\ \text{mm}^{2}$$

$$A=\frac{\pi}{4}\left(40^{2}-36^{2}\right)=239\ \text{mm}^{2}\ \geq\ A_{req}$$

$$\sigma=\frac{F}{A}=\frac{10000}{239}=41.8\ \text{MPa}$$

$$FOS_{yield}=\frac{\sigma_y}{\sigma}=\frac{95}{41.8}=2.27$$

The same process is repeated for each bar.

![Handwritten sizing calculations, part 1: aluminum properties, bar A (80 × 2 mm tube) and bar D (90 × 2 mm tube) in compression](assets/images/fig10_member_sizing_part1.jpg)


![Handwritten sizing calculations, part 2: bars B, C, E and F (40 × 2 mm tubes) in tension, total weight of 38.6 kg and total force per truss of 15378 N](assets/images/fig11_member_sizing_part2.jpg)

The total weight with all members above an FOS of 2 is 38.6kg, or 378N. Adding that to the force condition totals 15378N. Adjusting the force parameters in the simulation gives us the results below.


![Truss simulator output with the self-weight added: 7.69 kN at each center joint, top bars 10.25 kN, diagonals 9.24 kN, bottom bars 5.13 and 10.25 kN](assets/images/fig12_forces_with_self_weight.png)


## RECHECKING WITH WEIGHT + UNIT LOAD ANALYSIS

With the added weight, I rechecked calculations to ensure the FOS never fell below 2. This was significantly easier than the first time, as I had already calculated the areas and moments of inertia.

![Handwritten recheck of every bar with the new forces, and the unit load deflection sum giving 8.23 mm](assets/images/fig13_recheck_and_unit_load.jpg)

In addition to rechecking the FOS, I checked total deflection via the Unit Load Method, which finds out how far a single joint moves. To do this, it first requires solving the truss for real loads(done already). I then simulate the truss with a unit load, pointing in the direction of deflection, solving for the new force $n$ in each bar. Each bar changes by $NL/AE$, and $n$ tells how much that bar will affect the joint. Summing all up gives the deflection:

$$\delta=\sum\frac{N\,n\,L}{A\,E}$$

$L$ is the bar length, $A$ the area and $E$ the modulus.

The unit load was placed at node 3 which differs from where the forces are placed. This is okay as the unit load does not need to be where the real loads are. It only marks which joint and direction being measured, and the center of a symmetric truss is where the truss sags the most.

![Truss simulator output for the unit load of 1 at the top center joint: top bars 0.67, diagonals 0.6, end bottom bars 0.33, middle bottom bar 1](assets/images/fig14_unit_load_forces.png)

The deflection was 8.23mm, less than 25.

## CLOSING

The final design is the original modified Warren truss, being 12 meters long and 3 meters tall, made of aluminum tubing. It uses 90mmx2mm for the top bars, 80mmx2mm for the end diagonals and 40mmx2mm for everything else. Each truss weighs 38.2kg, with both weighing roughly 77kg, excluding any cross beams or walkway. Including its own weight, the lowest factor of safety is 2.14. With the max load applied, it will sag 8.23mm, well under the 25mm limit.
