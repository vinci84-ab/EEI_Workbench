# EEI_Workbench

No installation is needed: it is a single HTML file that runs in any modern browser (Chrome, Edge, Firefox, Safari). You create it yourself in about a minute:
-	Open a plain text editor: Notepad on Windows, or TextEdit on Mac (choose Format → Make plain Text first).
-	Paste the whole code block below.
-	Save it as eei.html. On Windows, set "Save as type" to All files so it doesn't become eei.html.txt.
-	Double-click the file. It opens in your browser.

It needs internet only the first time, to fetch React from a CDN, and your browser caches it afterwards. Your inputs auto-save in the browser, and you can keep named scenarios per well.

**How the maths works**

-	EEI: p = cosχ + sinχ, q = −8K sinχ, r = cosχ − 4K sinχ, with K = (Vs/Vp)² (auto = mean of your layers).
-	Interfaces: A and B come from the two-term Aki–Richards/Shuey equation. The reflectivity at any χ is R(χ) = A cosχ + B sinχ.
-	Background trend: this is the A–B vector of the overburden → brine-sand interface.
-	Fluid angle χ_F: the normal to the background trend, so wet sand and shale project to zero and only the hydrocarbon response remains.
-	Lithology angle χ_L: the angle where the HC-minus-brine A–B difference projects to zero, so the stack is fluid-blind.
-	Without a brine case: the background angle is a manual input, χ_L lies along the background and χ_F is perpendicular to it.
-	Stack recipe: the near/far weights show how to build each χ stack from your existing angle stacks.


**Reading the outputs**
-	Separation and capture: if χ_L and χ_F end up less than about 20° apart, the lithology and fluid stacks will be correlated. The capture percentages show how much of the HC-vs-brine and background signal each axis keeps.
-	Class thresholds: the AVO class labels use a rough ±0.02 intercept threshold, so treat them as indicative.


**Defaults and caveats**

-	Placeholder numbers: the pre-filled layer values are illustrative only. Overwrite them with your well-log values.
-	Zero-gradient interfaces: if an interface has essentially zero reflectivity, the app warns you and falls back to the manual background angle.
-	Dark mode: the layout is responsive and follows light or dark mode.

