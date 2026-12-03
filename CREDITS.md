# Isles of War credits

The shore and support card illustrations are original OpenAI-generated artwork. The new ship cards are renders of the fleet models.

# Harbor models and materials

Isles of War features these models and textures. The earlier sailing ships and current environmental scans come from Poly Haven, which publishes these assets under CC0. [Poly Haven asset license](https://polyhaven.com/license) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

| Game asset | Original and creator | Preparation for this build |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Commander, versions 0.3–0.5 | [Pirate Captain by Shurt](https://sketchfab.com/3d-models/pirate-captain-bae2223031094f629ad86242e26a37e6), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Retrieved from the public Allen Institute Objaverse archive. The file retains the original author and license metadata. Reduced mesh and texture resolution, changed coat alpha handling, and renamed the original animation `Idle`, and added in-place `Walk` and `Run` loops. The original portraits used this mesh; v0.6 replaces them with the nine independent commanders below. |
| Crew | [Pirate Deckhand by vinish.dev](https://vinish.dev/free-3d-models/pirates#pirate-deckhand), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Reduced geometry, combined materials and baked a color atlas. Preserved the original skin and `Idle`, `Walk` and `Run` clips. |
| Palm, versions 0.3–0.5 | [Palm Tree by Polyfork](https://polyfork.dev/asset/palm-tree-a307da), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Original free GLB. [Polyfork mesh licensing](https://polyfork.dev/licensing) |
| Sailing ship (through 0.10) | [Ship Pinnace](https://polyhaven.com/a/ship_pinnace) by James Ray Cock, Rico Cilliers, Nicolò Zubbini and Yann Kervran | Reduced geometry and textures while keeping the seven separately addressable ship parts. |
| Second sailing ship (through 0.10) | [Dutch Ship Medium](https://polyhaven.com/a/dutch_ship_medium) by James Ray Cock, Nicolò Zubbini and Rico Cilliers | Reduced hull, canvas, rigging and material resolution for the fleet. |
| Harbor cottage (archived, replaced in v0.7) | [Huis5 by marlenegrol313](https://sketchfab.com/3d-models/huis5-4049df4c2de848d29ff761f0d00a8fa5), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Retrieved from Objaverse, centered at ground level, scaled to 7.4 metres tall, and resized textures. |
| Harbor storehouse | [Medieval house by DoniTodorov](https://sketchfab.com/3d-models/medieval-house-a8ad9d2723444b1b8ac054c232e61f12), credited as DonislavTodorov in the original GLB, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Downloaded the author-licensed Objaverse archival copy, joined and simplified the mesh, and centered, scaled and resized its PBR textures. |
| Dock barrel | [Wooden Barrels 01](https://polyhaven.com/a/wooden_barrels_01) by James Ray Cock | Selected one upright barrel, centered its origin and reduced mesh and texture size. |
| Dock chest | [Wooden Crate 01](https://polyhaven.com/a/wooden_crate_01) by James Ray Cock | Joined the body, lid and latch into a static prop and reduced resolution. |
| Coastal outcrop | [Coast Rocks 03](https://polyhaven.com/a/coast_rocks_03) by Rob Tuytel and Rico Cilliers | Reduced scan geometry and texture size. |
| Windswept tree | [Island Tree 01](https://polyhaven.com/a/island_tree_01) by Rob Tuytel and Rico Cilliers | Simplified bark and branches, sampled and enlarged the original crown leaves to preserve coverage at gameplay scale, and reduced texture size. The distant model uses photographed leaf clusters on 890 cutout cards. |
| Fort masonry | [Rustic Stone Wall](https://polyhaven.com/a/rustic_stone_wall) by Dimitrios Savva | Tiled albedo and OpenGL normal maps. |
| Weathered timber | [Weathered Brown Planks](https://polyhaven.com/a/weathered_brown_planks) by Dimitrios Savva and Rico Cilliers | Tiled albedo and OpenGL normal maps. |
| Shore rock | [Seaside Rock](https://polyhaven.com/a/seaside_rock) by Dimitrios Savva | Tiled albedo and OpenGL normal maps. |
| Ground | [Aerial Grass Rock](https://polyhaven.com/a/aerial_grass_rock) by Rob Tuytel | Tiled albedo and OpenGL normal maps. |

The standalone terrain maps use WebP at 1024 × 1024 for color and 512 × 512 for normals. [Original Sketchfab license record](https://api.sketchfab.com/v3/models/bae2223031094f629ad86242e26a37e6) · [Objaverse source file](https://huggingface.co/datasets/allenai/objaverse/resolve/main/glbs/000-139/bae2223031094f629ad86242e26a37e6.glb)

## Infantry, artillery and wildlife

| Game asset | Original artwork | Preparation |
| --- | --- | --- |
| Freewake duelist, versions 0.4–0.5 | “Chinese Pirate” by WardDermaut, after concept artwork by Cesar Vergara. [Original artwork](https://sketchfab.com/3d-models/chinese-pirate-c6182ad6a6ef48ba985a88d87912ab6a) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Removed the display base, made a game-resolution color and normal atlas, added a new skeleton, skinned the original two-handed stance and animated the character. |
| Crown light infantry, versions 0.4–0.5 | “Infantry - rigged for UE4/5 - free download” by Andy Woodhead. [Original artwork](https://sketchfab.com/3d-models/infantry-rigged-for-ue45-free-download-771050587ce248498178aee2c2f88f36) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Reduced geometry, baked the clothing, equipment, face and musket into one draw, simplified the rig, and animated it for play. |
| Tideborn coastal musketeer, versions 0.4–0.5 | “Pirate Captain” by Shurt and the musket from “Infantry” by Andy Woodhead. [Shurt’s original](https://sketchfab.com/3d-models/pirate-captain-bae2223031094f629ad86242e26a37e6) · [Woodhead’s original](https://sketchfab.com/3d-models/infantry-rigged-for-ue45-free-download-771050587ce248498178aee2c2f88f36) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Retargeted the body, adapted the outfit color and musket for one skinned draw, and authored gameplay animation. |
| Gun carriage | “Ship Cannon” by vinish.dev. [Artist’s original model collection](https://vinish.dev/free-3d-models/pirate-props#ship-cannon) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Simplified the iron gun, oak carriage and fittings and combined the materials. |
| Seagull | “Low-Poly Seagull (with Animation & Rigged)” by simonaskLDE. [Original artwork](https://sketchfab.com/3d-models/low-poly-seagull-with-animation-rigged-985024328902444c8270c0f09acc897e) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Rescaled the gull to a 1.45 m wingspan and retained the artist’s wing animation. |
| Dolphin (earlier versions only) | “Dolphin Animated” by Akshat (shooter24994). [Original artwork](https://sketchfab.com/3d-models/dolphin-animated-1049ca2426d74280831ef3bf9f2dbc57) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Normalized length and orientation, adjusted the materials and retained the artist’s swimming animation. |

The three faction portraits are rendered from the actual infantry models. Each faction model includes newly authored standing, walking, running, attack, brace, hit and fall animations. All character falls are non-graphic.

Version 0.5 adds medium- and far-distance infantry index tables derived from these same credited meshes with [meshoptimizer](https://github.com/zeux/meshoptimizer), used offline. Original textures, skinning attributes and author credits are retained. GPU animation palettes are baked from the existing faction clips at startup; the crowd renderer adds independent timing, transitions and formation placement.

## Faction commanders — v0.6

Nine commanders use Grab3D models released by their creator under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

| Game identity | Creator's model and source |
|---|---|
| Rook Vane | [Pirate](https://grab3d.com/models/characters/pirate/) |
| Elias Flint | [Steampunk Inventor](https://grab3d.com/models/characters/steampunk-inventor/) |
| Lady Elara | [Female Knight](https://grab3d.com/models/characters/female-knight/) |
| Lyra Fen | [Elf](https://grab3d.com/models/characters/elf/) |
| Soren Reed | [Hooded Rogue](https://grab3d.com/models/characters/hooded-rogue/) |
| Torren Moss | [Barbarian](https://grab3d.com/models/characters/barbarian/) |
| Ivo Salt | [Leather Armor Warrior](https://grab3d.com/models/characters/leather-armor-warrior/) |
| Jun Ember | [Samurai](https://grab3d.com/models/characters/samurai/) |
| Adrien Vale | [Winter King](https://grab3d.com/models/characters/king/) |

Grab3D describes these models as AI-assisted. Meshy generated the initial meshes and textures, which Grab3D then cleaned up, scaled, textured and checked in Blender.

For Isles of War, we reduced mesh and texture sizes, adapted the walking and running animations and added new breathing, idle, casting, bracing and attack animations. We rendered the portraits from these game models.

The earlier Shurt, Ward Dermaut and Andy Woodhead assets remain credited above for their legacy assets and the Woodhead musket still carried by the new infantry. The v0.6 hero roster does not reuse those bodies. None of the new identities changes the shared combat role keys or confers paid gameplay advantages.

## Detailed infantry — v0.6

The current three troop bodies use Grab3D's Pirate (Freewake), Leather Armor Warrior (Crown, navy-dyed leather) and Hooded Rogue (Tideborn), linked and licensed CC0 in the commander table above. Their same AI-assisted provenance applies. All three carry the actual Andy Woodhead musket, from the credited “Infantry – rigged for UE4/5” source, under CC BY 4.0.

The bodies were reduced to game geometry, retargeted to the shared 18-joint rig, normalized to 1.7 m, and repacked with the musket into one PBR atlas/material. Color, normal and metallic/roughness texture detail is preserved. Hands are adjusted around the stock, the musket is bound to the right hand, and both hands use firearm inverse kinematics. Standing, marching, running, firing, bracing, reloading, hit reactions and non-graphic falls are authored for the game. The reload retains the stock in the right hand while the left works the barrel.

Marines wear light shoulder guards. Wardens add a fitted breastplate and short mantle. Sappers wear a leather pack with a strapped chart roll. Sleeves, gloves, armor, insignia and shipboard dress are fitted to the rigs in game code. Stable small color variations use instancing, without copied textures. The faction portrait atlas was re-rendered from these current troop bodies.

The citadels, vaulted curtain walls, coastal villas, faction standards and destruction animations in v0.7 are original procedural artwork. Their masonry, timber and terrain use the textures credited above.

For Isles of War v0.9, we shortened and refinished Andy Woodhead’s digital prop, added gilded bands and adjusted the hands on all three infantry models. These edits use the same source attributions and licenses above.

## The Third Light

The opening paintings of the strait and the breached gate and the portrait of Captain Inez Maris were created with OpenAI image generation for Isles of War. The game uses them as story illustrations. The world and the gallery render in real time.

This update adds original procedural naval motion, wildlife, landmarks, commander regalia and infantry animation to the previously credited models. The Veiled reuse those character rigs with new outfits and effects. The original source licenses still apply.

## The Lightkeepers

The eighteen sailing ships, naval card renders, faction-specific city architecture, new clothing, accessories and weapon meshes are original procedural work. New accessories attach to the credited character rigs above. Older hulls are listed for earlier releases. The tide fairy portrait of Captain Maris and the vision of Orra are original story illustrations created with OpenAI image generation.


# Coastal daylight environment

Isles of War uses Secluded Beach by Greg Zaal, published under CC0 by Poly Haven. The build embeds the unmodified 1K Radiance HDR (1,582,472 bytes) for image-based illumination and sky/reflection cloud detail. Its brightest sky direction supplies the shared directional light, water highlight and shadow direction. [Original asset](https://polyhaven.com/a/secluded_beach) · [License](https://polyhaven.com/license)

SHA-256: `6dabc57dc42770ac20f87402d11246098caacc3de9a5fefd8444a229dbb70425`.

The earlier Kloofendal 48d Partly Cloudy remains in the source asset archive but is no longer included in the v0.6 build. [Original asset](https://polyhaven.com/a/kloofendal_48d_partly_cloudy).


# Music and field recordings

The web edition loads recordings as you play. The standalone edition includes them for offline play. The music slider controls the orchestral score. The effects switch controls shoreline ambience, combat and interface sounds.

| In the game | Original recording | Permission and adaptation |
| --- | --- | --- |
| Harbor and planning in rounds 2 and 4 | “The Great Sea” by Scott Buckley, www.scottbuckley.com.au. [Composer’s recording](https://www.scottbuckley.com.au/library/the-great-sea/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Edited into a 103-second passage with blended loop boundaries and level adjustment. |
| Planning in rounds 1 and 3 | “Three Sheets to the Wind” by Scott Buckley, www.scottbuckley.com.au. [Composer’s recording](https://www.scottbuckley.com.au/library/three-sheets-to-the-wind/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Edited into an 81-second stereo loop with a blended seam and level adjustment. |
| Battle in rounds 1 and 3 and victory | “Pathfinder” by Scott Buckley, www.scottbuckley.com.au. [Composer’s recording](https://www.scottbuckley.com.au/library/pathfinder/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adapted into a 92-second stereo loop and a separate 24-second finale with adjusted levels. |
| Battle in rounds 2 and 4 | “Legionnaire” (2022 Remaster) by Scott Buckley, www.scottbuckley.com.au. [Composer’s recording](https://www.scottbuckley.com.au/library/legionnaire-2022/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Edited into a 94-second passage with blended loop boundaries and level adjustment. |
| Harbor gulls | “Seagulls-M.wav” by DaveGould, recorded at Fort Taber, Massachusetts. [Original field recording](https://freesound.org/people/DaveGould/sounds/32930/) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Filtered and trimmed from the public MP3 preview. |
| Broadside, breaking timbers, stone impacts, rigging, ball splash and wreck | “Battle at sea” by Thimras. [Original sound collection](https://opengameart.org/content/battle-at-sea) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Excerpts from six effects, trimmed, level matched and encoded to MP3. |
| Land volleys | “Black Powder.wav” from “Gunshots” by kurt. [Original field recordings](https://opengameart.org/content/gunshots) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Three individual reports cut from the original stereo recording. |
| Storming the beach and entering the city | “CRWDBatl_Crowd Yells Charge, Continues” by Shane Vincent (ShangusBurger). [Original recording](https://freesound.org/people/ShangusBurger/sounds/764158/) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). A five-second excerpt from the public MP3 preview with high-pass filtering and fades. |
| Shoreline ambience | “Sea and river wave sounds” by RandomMind, recorded on the Vistula River. [Original field recording](https://opengameart.org/content/sea-and-river-wave-sounds) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). A 22.5-second stereo excerpt crossfaded into a continuous loop. |
| Sword clash | “20 Sword Sound Effects (Attacks and Clashes)” by StarNinjas. [Original metal recordings](https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Trimmed and re-encoded for combat playback. |
| Boots ashore | “Impact Sounds” by Kenney. [Artist’s original sound collection](https://kenney.nl/assets/impact-sounds) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The grass footstep was trimmed and level matched. [Archived source sample](https://cc0-sounds.exi.software/sounds/kenney_impactsounds/Audio/footstep_grass_000.ogg) |


## Software and typography

[Three.js license](licenses/THREE.txt) · [DM Sans font license](licenses/DM-Sans.txt)