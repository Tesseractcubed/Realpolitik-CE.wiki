Welcome to the Realpolitik-CE wiki!

What are we doing? Trying to build a diplomacy tool similar to Realpolitik, updated for modern times.

vDiplomacy, WebDiplomacy, Backstabbr, Diplicity, PlayDiplomacy, DipBounced, etc. all have a number of limitations as web based tools; projects like DiploGM from the Imperial Diplomacy team have custom issues those particular projects resolve, but make the configuration for other variants partially difficult to integrate.

Realpolitik CE looks to be different from the above, and build on the same premise as the original Realpolitik software, with specific goals for features:
* Playing Diplomacy via a communication medium of choice (webserver, email, discord server, etc).
* Creating, playing, and sharing variants (with basemaps being PNG, SVG, etc; with different rulesets; with other unique features).
* Managing tournaments and leagues using statistics and other built in tools.
* Be easy to modify and adapt for special uses, and allow sharing of these adaptation.

## Technical decisions:
The biggest technical decision for this project is separating several different layers of scale in order to build the project and tailor each specific deployed version. Currently, the non-graphical logic is the highest priority.

The software chosen will have a decently large impact on final packaging: current candidates for software are Python, Java, or C++; all should perform well enough, but user accessibility to the coding language will probably determine what happens.
I would love plug and play modules that don't care about language and can interface well across languages...