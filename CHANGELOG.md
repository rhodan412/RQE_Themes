12.1.7.0 (2026.12.24)

	**HIGHLIGHTS**
		- Updated Titan Archive's default picture opacity to 35% for the Helper and 25% for both the Tracker and Magic Button macro text tooltip.
		- Matched Titan Archive's font color defaults to named palette choices: Cream Can window headers, Maya Blue section headers, steps, and quest descriptions, Yellow quest IDs and names, and Cyan directions.
		- Replaced Titan Archive's Quest Helper preview in both settings windows with the supplied in-game screenshot.
		- Replaced Emerald Dream's Quest Helper preview in both settings windows with the supplied in-game screenshot.
		- Updated Emerald Dream's default quest IDs and names to Golden Yellow and its directions and quest descriptions to Cyan.
		- Updated Emerald Dream's default picture opacity to 25% for the Helper, 20% for the Tracker, and 35% for the Magic Button macro text tooltip.
		- Replaced Goblin Workshop's Quest Helper preview in both settings windows with the supplied in-game screenshot.
		- Updated Goblin Workshop's default quest IDs and names to Golden Yellow, directions to Yellow, and quest descriptions to Cream Can.
		- Updated Goblin Workshop's default picture opacity to 35% for the Helper, 30% for the Tracker, 45% for Quest ID and Quest Name tooltips, and 60% for the Magic Button macro text tooltip.
		- Replaced Pandaren Scroll's Quest Helper preview in both settings windows with the supplied in-game screenshot.
		- Updated Pandaren Scroll's default section headers and quest descriptions to Infernal Orange, quest IDs and names to Yellow, steps to Canary, and directions to Carnation Pink.
		- Updated Pandaren Scroll's defaults to 30% icon button borders, 25% Helper and Tracker pictures, 25% Quest ID and Quest Name tooltip pictures, and 20% Magic Button macro text tooltip pictures.
		- Replaced Voidbound's Quest Helper preview in both settings windows with the supplied in-game screenshot.
		- Updated Voidbound's default section headers, directions, and quest descriptions to Maya Blue and its quest IDs and names to Cyan.
		- Updated Voidbound's default tooltip picture opacity to 30% for Quest IDs and Quest Names and 45% for Magic Button macro text.
		- RQE Themes now provides the Return to Previous Quest artwork for all six optional themes and the red-and-gold version for Scarlet Crusade.

	RQE_Themes.lua
		- Increased Titan Archive's Helper background picture opacity from 15% to 35%, Tracker background picture opacity from 5% to 25%, and Magic Button macro text tooltip picture opacity from 20% to 25% to match the supplied in-game settings; these shared theme defaults apply across supported clients while preserving saved player overrides. (2026.11.14.1001)
		- Changed Titan Archive's quest ID and quest name defaults to Yellow, directions to the shared Cyan palette value, and quest descriptions to Maya Blue; retained Cream Can window headers and Maya Blue section headers and steps, so all seven font roles resolve to named choices on every supported client. Added an optional direction color in the companion theme builder so directions can differ from descriptions without changing other themes. (2026.11.14.1005)
		- Added a one-time Titan Archive font migration through RQE's existing registration hook: saved quest IDs, quest names, directions, and descriptions matching their previous default colors receive the new defaults, while different custom colors, font sizes, and typefaces are preserved. (2026.11.14.1005)
		- Added optional per-theme Helper preview dimensions and set Titan Archive's visible preview area to 765 x 646 for the supplied screenshot, stored at the top-left of its 1024 x 1024 transparent TGA. Both the standalone configuration window and Blizzard AddOn Settings use these dimensions to crop padding and preserve the screenshot's aspect ratio; other theme and Tracker preview dimensions retain their existing defaults. (2026.11.14.1031)
		- Set Emerald Dream's Helper preview dimensions to 780 x 649 for the supplied in-game screenshot, stored at the top-left of its 1024 x 1024 transparent TGA; both the standalone configuration window and Blizzard AddOn Settings crop the padding and preserve its original proportions. (2026.11.14.1041)
		- Changed Emerald Dream's quest ID and quest name defaults from F4E6C5 to the shared Golden Yellow palette value and its direction and quest description defaults from F4E6C5 to the shared Cyan value. Retained Cream Can window headers, Canary section headers and steps, and the existing font sizes and typefaces to match the supplied Font Settings screenshot across supported clients. (2026.11.14.1041)
		- Added a one-time Emerald Dream font migration through the existing theme hook: the four changed font roles adopt their new colors when saved colors match the previous defaults, while different custom colors, sizes, and typefaces are preserved. (2026.11.14.1041)
		- Increased Emerald Dream's Helper picture opacity from 15% to 25%, Tracker picture opacity from 15% to 20%, and Magic Button macro text tooltip picture opacity from 20% to 35%. Retained the screenshot's matching defaults of 20% icon button borders, 80% frame borders, and 15% Quest ID and Quest Name tooltip pictures; existing profile opacity overrides remain respected. (2026.11.14.1042)
		- Changed Goblin Workshop's quest ID and quest name defaults from Canary to Golden Yellow, directions from F4E6C5 to Yellow, and quest descriptions from F4E6C5 to Cream Can, using shared palette values and the existing separate direction-color override. Retained Infernal Orange window headers, Cream Can section headers and steps, and the existing sizes and typefaces to match the supplied Font Settings screenshot across supported clients. (2026.11.14.1049)
		- Added a one-time Goblin Workshop font migration through the existing theme hook: saved quest IDs and names matching FFFFD9 and directions and descriptions matching F4E6C5 adopt their new defaults, while different custom colors, font sizes, and typefaces are preserved. (2026.11.14.1049)
		- Increased Goblin Workshop's Helper picture opacity from 15% to 35%, Tracker picture opacity from 20% to 30%, Quest ID and Quest Name tooltip picture opacity from 30% to 45%, and Magic Button macro text tooltip picture opacity from 35% to 60%. Retained the matching 30% icon button border, 100% frame border, and Workshop Machinery background defaults; saved profile opacity overrides remain respected. (2026.11.14.1049)
		- Set Pandaren Scroll's Helper preview dimensions to 775 x 654 for the supplied in-game screenshot, stored at the top-left of its 1024 x 1024 transparent TGA; the standalone configuration window and Blizzard AddOn Settings crop its padding and preserve the original proportions. (2026.11.14.1100)
		- Changed Pandaren Scroll's section headers and quest descriptions from F4E6C5 to Infernal Orange, quest IDs and names from Canary to Yellow, steps from F4E6C5 to Canary, and directions from F4E6C5 to Carnation Pink. Used the existing shared palette and separate direction-color override, retaining Cream Can window headers and the existing sizes and typefaces to match the supplied Font Settings screenshot across supported clients. (2026.11.14.1100)
		- Added a one-time Pandaren Scroll font migration through the existing theme hook: the six changed roles adopt their new colors only when saved colors match their respective previous defaults, preserving different custom colors, font sizes, and typefaces. (2026.11.14.1100)
		- Increased Pandaren Scroll's icon button border opacity from 20% to 30%, Helper and Tracker picture opacity from 10% to 25%, and Quest ID and Quest Name tooltip picture opacity from 20% to 25%; reduced Magic Button macro text tooltip picture opacity from 25% to 20%. Retained 100% frame borders and the Misty Mountain Bridge background default while respecting saved profile opacity overrides. (2026.11.14.1100)
		- Set Voidbound's Helper preview dimensions to 781 x 652 for the supplied in-game screenshot, stored at the top-left of its 1024 x 1024 transparent TGA; the standalone configuration window and Blizzard AddOn Settings crop its padding and preserve the original proportions. (2026.11.14.1107)
		- Changed Voidbound's section headers from DEE2F7 to Maya Blue, quest IDs and names from DEE2F7 to Cyan, and directions and quest descriptions from F4E6C5 to Maya Blue. Used existing shared palette values and retained Lavender window headers and steps, plus the existing sizes and typefaces, to match the supplied Font Settings screenshot across supported clients. (2026.11.14.1107)
		- Added a one-time Voidbound font migration through the existing theme hook: the five changed roles adopt their new colors only when saved colors match their respective previous defaults, preserving different custom colors, font sizes, and typefaces. (2026.11.14.1107)
		- Increased Voidbound's Quest ID and Quest Name tooltip picture opacity from 25% to 30% and Magic Button macro text tooltip picture opacity from 35% to 45%. Retained the screenshot's matching defaults of 20% icon button borders, 85% frame borders, 35% Helper pictures, 40% Tracker pictures, and the Obsidian Temple background; saved profile opacity overrides remain respected. (2026.11.14.1107)
		- Register each optional theme's return icon from the RQE_Themes icon directory. Supply Scarlet Crusade's dedicated return icon when its built-in theme is available, leaving its other artwork and saved settings unchanged. (2026.12.22.1831)


12.1.5.0 (2026.11.10)

	**HIGHLIGHTS**
		- Added Titan Archive, Emerald Dream, Voidbound, Pandaren Scroll, and Goblin Workshop appearances for the Quest Helper, Quest Tracker, and Magic Button.
		- Added three selectable background pictures and activity-card artwork for each new theme, with profile-saved theme choices and opacity controls.
		- Tuned Emerald Dream's default picture and opacity settings to the reviewed in-game appearance.
		- Tuned Goblin Workshop's opacity defaults to the reviewed in-game appearance.
		- Tuned Pandaren Scroll's default picture and opacity settings to the reviewed in-game appearance.
		- Tuned Titan Archive's default picture and opacity settings to the reviewed in-game appearance.
		- Tuned Voidbound's default picture and opacity settings to the reviewed in-game appearance.
		- Kept all five new looks as permanent RQE Themes choices.
		- RQE Themes now loads as a companion on TBC Anniversary, Classic Season of Discovery, and Classic Forever as well as Retail.

	Media/UI/Backgrounds:
		- Added one 1024 x 1024 illustrated background for each new theme, with a quiet center for quest text. (2026.10.17.1347)
		- Added two more selectable 1024 x 1024 backgrounds per theme for appearance choices. (2026.10.17.1356)

	Media/UI/Buttons:
		- Added matching normal, hover, pressed, disabled, and wide button textures at the established RQE canvas sizes. (2026.10.17.1347)
		- Refined the four square button states with theme-specific engraved artwork while preserving their 128 x 128 canvas and icon opening. (2026.10.17.1407)

	Media/UI/Icons:
		- Added the full semantic icon set for each new theme using the established 64 x 64 contours and transparent padding. (2026.10.17.1347)

	Media/UI/Panels:
		- Added matching frame headers and six activity-card textures for each theme, keeping the main card motifs clear of the left text area. (2026.10.17.1347)
		- Reduced and moved the card seals toward the right edge to clear RQE's live dungeon badge, Delve flag, timer, and Torghast fields. (2026.10.17.1356)
		- Kept seals on dungeon cards only, avoiding stretched circular artwork on timed, Delve, and Torghast cards at their live aspect ratios. (2026.10.17.1407)

	Media/UI/Previews:
		- Added 1024 x 1024 padded Helper and Tracker previews for each theme, with recorded visible dimensions. (2026.10.17.1347)

	README.md:
		- Documented the five new theme choices and their available artwork. (2026.10.17.1347)

	RQE_Themes-Camelot.TOC:
		- Added a Classic Forever TOC (Interface 16001) that depends on RQE and loads the shared RQE_Themes.lua, so the companion themes register on that client. (2026.11.10.1410)

	RQE_Themes-Classic.toc:
		- Added a Classic Season of Discovery TOC (Interface 11508, 11509) that depends on RQE and loads the shared RQE_Themes.lua, so the companion themes register on that client. (2026.11.10.1410)

	RQE_Themes-Tbc.toc:
		- Added a TBC Anniversary TOC (Interface 20506) that depends on RQE and loads the shared RQE_Themes.lua, so the companion themes register on that client. (2026.11.10.1410)

	RQE_Themes.lua:
		- Moved the five retained theme definitions into the main runtime file without changing their stable keys, card IDs, artwork paths, or color choices; set Voidbound's default picture to Obsidian Temple and matched its opacity defaults to the reviewed values. (2026.10.17.1438)

	RQE_Themes.toc:
		- Loaded the additional companion theme definitions after Burning Legion. (2026.10.17.1347)
		- Loaded all six retained themes from RQE_Themes.lua alone so each registers once. (2026.10.17.1438)


v12.1.0.0 (2026-10-06) -- Requires RQE 12.1.0.15 or newer and WoW Retail.

	**HIGHLIGHTS**
		- Initial release of RQE Themes, a companion addon for RQE – Rhodan's Quest Explorer.
		- Added the Burning Legion appearance for the Quest Helper, Quest Tracker, and Magic Button, including matching frames, headers, buttons, and icons.
		- Added Sargeras, Fel Reaver, and Legion Warships background pictures and theme-specific card artwork for timed scenarios, dungeons, Delves, and Torghast.
		- Added theme defaults and previews while keeping player adjustments in RQE's existing profiles.
