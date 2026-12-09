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

**[NOTE: I took the "Outline:" label off the top of your docx. I don't know your template's front matter, so add a title and whatever front matter it needs. The script above is the MathJax script that makes the LaTeX display. If your template already loads MathJax, delete it. Preview one page to make sure the equations render. Search this file for "[NOTE" to find all of my comments.]**

## OVERVIEW

In this project, we designed a truss for a lightweight pedestrian bridge spanning a narrow gorge. Needing to support a 30kN distributed load across a 12 meter gap with a factor of safety of 2, we were asked to design with the goal of weight savings.

**[NOTE: The handout asks for an executive summary. Consider adding the final results here: mass per truss (38.6 kg), lowest factor of safety (2.14) and deflection (8.23 mm). This section also says "we" while the rest says "I", so pick one.]**

## DESIGN REQUIREMENTS

![Handwritten summary of the design requirements with a sketch of the 12 m span and 2 to 3 m truss height](images/fig01_requirements_sketch.jpg)

![Table of design requirements from the assignment: 12 m span, 2.0 to 3.0 m height, 2.0 m width, 30 kN load, factor of safety 2.0, 25 mm maximum deflection, pin and roller supports](images/fig02_requirements_table.png)

In addition to these, the design needed to be rigid, constructed from straight members connected by idealized joints, and include the weight of the truss in the final design verification.

## MODIFIED WARREN VS HOWE

Before starting major calculations, I had to choose what type of truss to use. I decided to try a modified Warren truss(not equilateral triangles) and a Howe truss. For each, I used the Method of Joints to calculate the forces on each bar. I applied the force nearest the center for all calculations to simulate the worst case scenario for this bridge, incase all pedestrians decide to crowd around the center.

**[NOTE: The handout says the 30 kN is a uniformly distributed load shared by the two trusses. Say that each truss carries 15 kN, which is where the 7.5 kN at each of the two center joints comes from. Also say why you used a center load instead of a spread-out one. It is the more conservative case (the top chord sees 10 kN here, versus about 6.7 kN with the load spread over the joints), but it also makes the bridge heavier. Typos: "incase" should be "in case", and "truss(not" needs a space.]**

Method of Joints starts by finding reaction forces at each support. There are no horizontal forces, and since the truss is symmetrical about its center and the force was applied at the center, the vertical reaction force at each end was simply the applied force divided by 2. You can then calculate the force of the member.

At A for the modified Warren truss, we know there is a vertical reaction force of 7.5kN. Member AB is strictly horizontal, and therefore cannot counter this reaction force. Only AE can, and due to this we can calculate its internal stress. Because it must push against the reaction force, it is in compression. The angle at A comes from the geometry (3 m up over 2 m across):

$$\theta=\tan^{-1}\left(\frac{3\ \text{m}}{2\ \text{m}}\right)=56.3^\circ$$

We can then calculate its magnitude from the vertical forces at A:

$$\sum F_y=0:\qquad F_{AE}\sin(56.3^\circ)-7.5\ \text{kN}=0$$

$$F_{AE}=\frac{7.5\ \text{kN}}{\sin(56.3^\circ)}=9.01\ \text{kN}\ \text{(compression)}$$

This is then repeated for each joint.

**[NOTE: "internal stress" should be "internal force". Stress is force divided by area.]**

![Handwritten method of joints for the modified Warren truss: free-body diagrams at each joint and member forces, with a largest force of 10 kN and a total bar length of 41.6 m](images/fig03_modified_warren_method_of_joints.jpg)

![Handwritten method of joints for the Howe truss: free-body diagrams at each joint and member forces, with a largest force of 15 kN and a total bar length of 43.97 m](images/fig04_howe_method_of_joints.jpg)

**[NOTE: On the handwritten Warren page, the lines for F_EF = F_FG and F_BC say sin(56.3), but the numbers only work with cos(56.3). 9.01 cos(56.3) = 5.0 kN, so 5 + 5 = 10 kN. With sin it would come out to 15 kN. Fix the handwriting.]**

To compare the two, I averaged the magnitudes of the member forces. The modified Warren truss has 11 members: four diagonals at 9.01 kN, two top bars at 10 kN, two zero-force diagonals, two end bottom bars at 5 kN and the middle bottom bar at 10 kN.

$$\bar{F}_{Warren}=\frac{\sum |F_i|}{n}=\frac{4(9.01)+2(10)+2(0)+2(5)+10}{11}$$

$$\bar{F}_{Warren}=\frac{76.04}{11}=6.91\ \text{kN}$$

The Howe truss has 13 members: four diagonals at 10.61 kN, six bars at 7.5 kN (AB, DE, FB, HD, FG, GH) and three bars at 15 kN (GC, BC, CD).

$$\bar{F}_{Howe}=\frac{\sum |F_i|}{n}=\frac{4(10.61)+6(7.5)+3(15)}{13}$$

$$\bar{F}_{Howe}=\frac{132.44}{13}=10.19\ \text{kN}$$

The modified Warren truss came out to have an average stress of 6.91kN with the total bar length being 41.6m, while the Howe truss had an average stress of 10.18kN with a total length of 43.97m. With the Warren truss having a lower average stress requiring less material and requiring a shorter length of bars, I chose Warren.

**[NOTE: 6.91 kN and 10.18 kN are average member forces, not stresses (stress is in MPa). Either change the wording to "average member force" or calculate a stress for each bar. I used "member force" in the math above. Also, 132.44 / 13 = 10.19, not 10.18 (rounding).]**

## SIMULATION SOFTWARE

For the remainder of the truss calculations, I used a truss calculation software. It automates the process of Method of Joints, saving time.

[https://ei.jhu.edu/truss-simulator/](https://ei.jhu.edu/truss-simulator/)

**[NOTE: Add a sentence saying the software matched your hand calculations (9.01, 5 and 10 kN) before you relied on it. The handout also asks for a complete member-force analysis, so consider adding a table of the final member forces (A to F, tension or compression) here or after the recheck.]**

## WARREN TRUSS COMPETITION

After deciding on a Warren type truss, I compared it against two other designs, one shorter to reduce diagonal bar length, and the other being a true Warren truss, with equilateral triangles.

![Sketch of the modified Warren truss V2, 2 m tall with 45 degree diagonals and a total length of 36.97 m](images/fig05_warren_v2_sketch.jpg)

![Truss simulator output for Warren V2 with a 7.5 kN load at each center joint: diagonals 10.61 kN, top bars 15 kN, bottom bars 7.5 and 15 kN](images/fig06_warren_v2_forces.png)

Warren V2 has 11 members: four diagonals at 10.61 kN, two zero-force diagonals, two top bars at 15 kN, two end bottom bars at 7.5 kN and the middle bottom bar at 15 kN.

$$\bar{F}_{V2}=\frac{\sum |F_i|}{n}=\frac{4(10.61)+2(0)+2(15)+2(7.5)+15}{11}$$

$$\bar{F}_{V2}=\frac{102.44}{11}=9.31\ \text{kN}$$

This modified Warren truss is the same as the first, except it is 2m tall as opposed to three. It uses 5 less meters of material with an average stress of 9.31kN.

![Sketch of the true Warren truss V3 with equilateral triangles, 3 m members, 60 degree angles and a total length of 45 m](images/fig07_warren_v3_sketch.jpg)

![Truss simulator output for Warren V3 with a 15 kN load at the bottom center joint: top bars up to 17.37 kN, bottom bars up to 13.03 kN, diagonals 8.67 kN](images/fig08_warren_v3_forces.png)

Warren V3 has 15 members: eight diagonals at 8.67 kN, three top bars (8.69, 17.37 and 8.69 kN) and four bottom bars (4.34, 13.03, 13.03 and 4.34 kN).

$$\bar{F}_{V3}=\frac{\sum |F_i|}{n}=\frac{8(8.67)+2(8.69)+17.37+2(4.34)+2(13.03)}{15}$$

$$\bar{F}_{V3}=\frac{138.85}{15}=9.26\ \text{kN}$$

This is a true warren truss, with all members being 3m long. It has a total length of 45 meters, with an average stress of 9.26kN.

After these calculations, the original design was most optimal, as it has the lowest average stress while having a decent total material length.

**[NOTE: Average force ignores how long each bar is. A stronger comparison is the sum of force times length over all bars, Σ(|F|·L), which tracks how much material you need. I get about 290 kN·m for your modified Warren, 360 for the 2 m version, 417 for the equilateral one and 450 for the Howe, so yours is lowest on that too. Check my numbers before using them. Yours is also lowest on average force (6.91 vs 9.31 and 9.26), so I removed the bracket about that.]**

This is the final drawing:

![Dimensioned drawing of the final modified Warren truss: side view, 12 m span, 3 m height, joints every 2 m, and a top view with a 2 m width](images/fig09_final_drawing.jpg)

**[NOTE: The top view looks like it has cross beams at 0, 4, 8 and 12 m. If so, their weight isn't in the 38.6 kg or in the 15378 N below. Either add it or say it is left out. The handout also asks for a final drawing of the chosen design, so consider labeling this drawing with the tube sizes (90 × 2, 80 × 2 and 40 × 2 mm) or adding a table of member, length, tube and mass.]**

## WARREN TRUSS DECIDING MATERIALS + TOTAL WEIGHT

The material this truss would be made of is tubular aluminum, as the goal is to minimize weight, not cost. The compression bars drive the design, because long bars in compression fail by buckling well before they reach yield. Buckling resistance depends on the moment of inertia $I$, not just the area, and a tube puts its material far from the center, so it gets a lot of $I$ for very little material. For example, a solid rod with the same $I$ as the 80 mm × 2 mm tube would need a diameter of 52.5 mm and about 4.4 times the area, which means about 4.4 times the weight:

$$d_{solid}=\left(\frac{64\,I}{\pi}\right)^{1/4}=\left(\frac{64\,(3.73\times10^{5})}{\pi}\right)^{1/4}=52.5\ \text{mm}$$

$$A_{solid}=\frac{\pi}{4}(52.5)^{2}=2165\ \text{mm}^{2}\qquad A_{tube}=490\ \text{mm}^{2}\qquad \frac{A_{solid}}{A_{tube}}=4.4$$

In tension only the area matters, but tubes are still light and the same stock works for every bar.

**[NOTE: The handout asks for a comparison of design iterations, including mass. Right now you compare geometries by average force only. Consider also comparing member sizing. For example, one 90 × 2 mm tube for every bar would weigh about 62 kg per truss, versus your 38.6 kg.]**

To size a bar, I pick a tube and check it against every way the bar can fail, using a factor of safety (FOS) of 2 and units of N, mm and MPa. A compression bar has to pass buckling (Euler) and yield, and a tension bar only has to pass yield. The aluminum properties are from the course table: density 2710 kg/m³, yield strength $\sigma_y=95$ MPa and modulus $E=70$ GPa. The bar letters are the ones in the sketch below: A are the end diagonals, B the end bottom bars, C the inner diagonals, D the top bars, E the middle diagonals (no force) and F the middle bottom bar.

**Compression example: bar A (end diagonal), F = 9.01 kN, L = 3605 mm.** First the loads and sizes I need to beat:

$$P_{req}=FOS\cdot F=2\,(9010\ \text{N})=18020\ \text{N}$$

$$I_{req}=\frac{P_{req}L^{2}}{\pi^{2}E}=\frac{(18020)(3605)^{2}}{\pi^{2}(70000)}=3.39\times10^{5}\ \text{mm}^{4}$$

$$A_{req}=\frac{P_{req}}{\sigma_y}=\frac{18020}{95}=190\ \text{mm}^{2}$$

Then I try a tube with an outer diameter of 80 mm and an inner diameter of 76 mm (2 mm wall):

$$I=\frac{\pi}{64}\left(80^{4}-76^{4}\right)=3.73\times10^{5}\ \text{mm}^{4}\ \geq\ I_{req}$$

$$A=\frac{\pi}{4}\left(80^{2}-76^{2}\right)=490\ \text{mm}^{2}\ \geq\ A_{req}$$

Then I check the actual factors of safety:

$$P_{cr}=\frac{\pi^{2}EI}{L^{2}}=\frac{\pi^{2}(70000)(3.73\times10^{5})}{(3605)^{2}}=19830\ \text{N}$$

$$FOS_{buckling}=\frac{P_{cr}}{F}=\frac{19830}{9010}=2.2$$

$$\sigma=\frac{F}{A}=\frac{9010}{490}=18.4\ \text{MPa}$$

$$FOS_{yield}=\frac{\sigma_y}{\sigma}=\frac{95}{18.4}=5.2$$

Euler's equation only works for slender bars, so I also check the slenderness ratio against its limit:

$$r_g=\sqrt{\frac{I}{A}}=\sqrt{\frac{3.73\times10^{5}}{490}}=27.6\ \text{mm}$$

$$\frac{L}{r_g}=\frac{3605}{27.6}=131$$

$$\sqrt{\frac{2\pi^{2}E}{\sigma_y}}=\sqrt{\frac{2\pi^{2}(70000)}{95}}=121$$

Both factors of safety are above 2 and 131 > 121, so Euler applies and the 80 × 2 mm tube works. Buckling controls (2.2 compared to 5.2).

**Tension example: bar F (middle bottom bar), F = 10 kN, L = 4000 mm.** Only yield matters:

$$A_{req}=\frac{FOS\cdot F}{\sigma_y}=\frac{2\,(10000)}{95}=210.5\ \text{mm}^{2}$$

$$A=\frac{\pi}{4}\left(40^{2}-36^{2}\right)=239\ \text{mm}^{2}\ \geq\ A_{req}$$

$$\sigma=\frac{F}{A}=\frac{10000}{239}=41.8\ \text{MPa}$$

$$FOS_{yield}=\frac{\sigma_y}{\sigma}=\frac{95}{41.8}=2.27$$

The same steps are repeated for every bar, and the full set is below.

![Handwritten sizing calculations, part 1: aluminum properties, bar A (80 × 2 mm tube) and bar D (90 × 2 mm tube) in compression](images/fig10_member_sizing_part1.jpg)

**[NOTE: In bar D's Euler check, r_g used I = 3.73 × 10^5, which is the 80 × 2 tube. For the 90 × 2 tube, I = 5.36 × 10^5, so r_g = 31.1 mm and L/r_g = 128, not 25.9 and 153.8. It is still above 121, so Euler still applies and nothing else changes, but fix the handwriting.]**

![Handwritten sizing calculations, part 2: bars B, C, E and F (40 × 2 mm tubes) in tension, total weight of 38.6 kg and total force per truss of 15378 N](images/fig11_member_sizing_part2.jpg)

The total weight with all members above an FOS of 2 is 38.6kg, or 378N. Adding that to the force condition totals 15378N. Adjusting the force parameters in the simulation gives us the results below.

**[NOTE: Small rounding things: A for the 90 × 2 tube is 552.9 mm² (you used 552), and with unrounded masses I get 38.66 kg, which is 379 N at g = 9.81. State the g you used. None of this changes a conclusion.]**

![Truss simulator output with the self-weight added: 7.69 kN at each center joint, top bars 10.25 kN, diagonals 9.24 kN, bottom bars 5.13 and 10.25 kN](images/fig12_forces_with_self_weight.png)

**[NOTE: Say how you applied the extra weight: 7.689 kN at each of the two center joints, which puts all of the self-weight at the center (conservative).]**

## RECHECKING WITH WEIGHT + UNIT LOAD ANALYSIS

With the added weight, I rechecked calculations to ensure the FOS never fell below 2. This was significantly easier than the first time, as I had already calculated the areas and Inertial moments.

![Handwritten recheck of every bar with the new forces, and the unit load deflection sum giving 8.23 mm](images/fig13_recheck_and_unit_load.jpg)

**[NOTE: Say the lowest factor of safety in a sentence: 2.14, for bar A in buckling. Also, "Inertial moments" should be "moments of inertia". Bars E carry zero force only because both loads sit at the middle joints. They are slender (L/r about 268) and their buckling load is only about 2.3 kN, so they would be at risk if the load moved off-center. Mention this as a limit of the design, or check a half-span load.]**

In addition to that, I checked the deflection of the truss via the Unit Load Method. It finds how far one joint moves. First I solve the truss with the real loads to get the force $N$ in each bar. Then I remove the real loads, put a single load of 1 at the joint I care about (pointing the way I want the deflection), and solve again to get a new force $n$ in each bar. Each bar really stretches or shortens by $NL/AE$, and $n$ tells me how much that bar affects the joint, so adding them up gives the deflection:

$$\delta=\sum\frac{N\,n\,L}{A\,E}$$

Here $L$ is the bar length, $A$ the area and $E$ the modulus, and I treated tension as positive and compression as negative for both $N$ and $n$.

I put the unit load at node 3, the top joint at the center of the span (the numbering is different from the first run). That is okay because the unit load does not have to be where the real loads are. It only marks which joint and which direction I am measuring, and the center of a symmetric truss is where it sags the most.

![Truss simulator output for the unit load of 1 at the top center joint: top bars 0.67, diagonals 0.6, end bottom bars 0.33, middle bottom bar 1](images/fig14_unit_load_forces.png)

The deflection was 8.23mm, less than 25.

**[NOTE: With unrounded n values I get 8.24 mm, so that is just rounding. Say which joint this is (top center) and, if you want, that the bottom joints move less (about 7.4 mm by my check).]**

## CLOSING

The final design is the modified Warren truss, 12 m long and 3 m tall, made of aluminum tubes in three sizes: 90 × 2 mm for the top bars, 80 × 2 mm for the end diagonals and 40 × 2 mm for everything else. Each truss weighs 38.6 kg, so the two trusses together are about 77 kg, not counting the cross beams. With its own weight added, the lowest factor of safety is 2.14 (buckling in the end diagonals), so every bar is above the required 2. The center of the truss sags 8.23 mm, well under the 25 mm limit.

A few things I would keep in mind:

- The center-load assumption is conservative. Spread over the joints, the load would put about 6.7 kN in the top bars instead of 10 kN, so a lighter top bar might work.
- The bars are connected with ideal pin joints. A real bridge would need the connections designed and checked.
- Bars E carry no load here, but they keep the truss rigid and would carry force if the crowd moved off center, so they stay.

**[NOTE: The handout says any AI use has to be documented with the prompt, the output, how you iterated and how you verified it. I drafted these parts, so they count: the MathJax script, the LaTeX for the method of joints and the average force calculations, the tube explanation and examples, the unit load explanation and this closing. Add that documentation (a section or an appendix) and rewrite my text in your own words. Also double-check my numbers.]**
