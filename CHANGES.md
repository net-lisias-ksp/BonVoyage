# Bon Voyage :: CHANGES

* 2026-1221: 1.5.1.4 (LisiasT) for KSP >= 1.8
	+ Long due release with new QoL and bug fixes.
		- Using the local Calendar (day lenght *et all*) to calculate `ETA`
			- Like using 6 hours/day on Kerbin
		- Better Lat/Long input boxes
			- And now the current destination is fed back into them!
		- a `Resume` button to resume the current Path, and a `Deactivate` button to cancel it.
	+ Long due (many) bug fixes.
	+ Thanks to [@Stormbird](https://forum.kerbalspaceprogram.com/profile/216910-stormbird/), [@fluffyseavixen](https://forum.kerbalspaceprogram.com/profile/222157-fluffyseavixen/), [@richardemaine](https://forum.kerbalspaceprogram.com/profile/237026-richardemaine/), [@ItchyBrother](https://forum.kerbalspaceprogram.com/profile/1572-itchybrother/) (and others that I lost tracking!) for the reports and suggestions!
	+ Closes Issues
		- [#51](https://github.com/net-lisias-ksp/BonVoyage/issues/51) KSP Bon Voyage – Naval Navigation Not Moving.
		- [#44](https://github.com/net-lisias-ksp/BonVoyage/issues/44) Hiting `GO` (Contron Panel) on an ongoing Journey resets the craft to the initial state!.
		- [#43](https://github.com/net-lisias-ksp/BonVoyage/issues/43) Bug on System Check.
		- [#40](https://github.com/net-lisias-ksp/BonVoyage/issues/40) BV is using Earth Days instead of Kerbin Days on ETA!.
		- [#31](https://github.com/net-lisias-ksp/BonVoyage/issues/31) Rework a bit the lat/long text boxes.
		- [#23](https://github.com/net-lisias-ksp/BonVoyage/issues/23) Running out of juice is not deactivating Warp, and so the user is not being notified.
		- [#5](https://github.com/net-lisias-ksp/BonVoyage/issues/5) Check how to prevent the craft from being kicked into the skies.
* 2026-0426: 1.5.1.3 (LisiasT) for KSP >= 1.8
	+ Closes Issues
		- [#38](https://github.com/net-lisias-ksp/BonVoyage/issues/38) BonVoyage gets in the way if the Kerbal dies while under its control.
		- [#35](https://github.com/net-lisias-ksp/BonVoyage/issues/35) Rover overpowered . Regression from 1.5.0.0.
* 2026-0118: 1.5.1.2 (LisiasT) for KSP >= 1.8
	+ Works around an **very** unfortunate intervention at my default by `BackgroudResourceProcessing`. Thanks to [Agartha-KSP](https://github.com/Agartha-KSP) for the report!
	+ Merges a fix on related to . Thanks to [LouisB3](https://github.com/LouisB3) for the fix!
	+ Closes Issues/PRs:
		- [#34](https://github.com/net-lisias-ksp/BonVoyage/pull/34) Set PartUpgrades costs to zero to address VAB display issue.
		- [#33](https://github.com/net-lisias-ksp/BonVoyage/issues/33) Exception & Bon Voyage & BackgroundResourceProcessing.
* 2025-1220: 1.5.1.1 (LisiasT) for KSP >= 1.8
	+ Promotes 1.5.1.0 codebase to production
		- Allows configuring the wheels's drive settings to do long journeys using less energy;
		- Automatically engages the Brakes when switching to a BV controlled rover;
		- Allows rovering using only Batteries, if you want to manually refill them when they are exhausted (just like The Martian).
	+ Works around an apparent idiosyncrasy on KSP where Vessels are instantiated before a Scene is properly loaded (like KSC at savegame loading).
		- Apparently it happens only when the Scenario is created (i.e., loaded by the fist time).
		- In a way or another, this hack will allows the thing to be used without Log Drama from this point. It worked on my test bed at least.
	+ Closes Issues:
		+ [#26](https://github.com/net-lisias-ksp/BonVoyage/issues/26) 1.5.1.0 Report Issue.
* 2025-1018: 1.5.1.0 (LisiasT) for KSP >= 1.8 PRE RELEASE
	+ The Martian edition.
	+ Allows configuring the wheels's drive settings to do long journeys using less energy;
	+ Automatically engages the Brakes when switching to a BV controlled rover;
	+ Allows rovering using only Batteries, if you want to manually refill them when they are exhausted (just like The Martian).
	+ Closes Issues:
		+ [#12](https://github.com/net-lisias-ksp/BonVoyage/issues/12) Cap the wheels power using the PAW limits instead of using the max values.
		+ [#7](https://github.com/net-lisias-ksp/BonVoyage/issues/7)Add something that would allow BV to behave like the rover on the movie The Martian
		+ [#3](https://github.com/net-lisias-ksp/BonVoyage/issues/3) Add an option to engage brakes when vessel is focused and BV is engaged
* 2024-1007: 1.5.0.0 (LisiasT) for KSP >= 1.8
	+ Initial version under LisiasT's stewardship. 
	+ KSP compatibility set (and guaranteed) down to 1.8.0
