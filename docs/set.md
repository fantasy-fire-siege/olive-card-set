---
title: Olive
---

# Olive — the set

> Ancient Greece, a set that stands alone.

(This is the set's canon — moved with the set when it became a repository of its own;
the game's copy lives in its git history. Grows with the waves.)

## Olive

**Olive** (`olive`) is a set that STANDS ALONE: its pool is its own cards
and nothing else — which is now true of every set: a league's pool is the
exact union of the sets it ticks. Ancient Greece in 125 cards of our own
(`own-cards.ts`): per faction two cities, a god, ten or eleven creatures and
nine to eleven spells — Gaian fifteen creatures (the counters, the curse breaker and
the set's main character among them) — and eight Neutral cards (six relics
and two equipment). Each faction ANSWERS IN ITS OWN WAY (card-script.md
"Olive"); every faction but the Empire holds a FOCUSSED STRIKE creature, the
one answer no peace can hold; and the fifth wave's six generics keep the
set's power humble. It uses the card script as it is — but for Ahren's Lamp
and the counters, which brought four lines of their own (card-script.md
0.54, 0.55), and for the SEVENTH WAVE's suppress (0.61), the one line that
switches a castle's bonus off.

- **The factions:** the Empire is Athens (the Long Walls, the owl,
  ostracism); the Red Banner is Sparta; Gaian is the hill country, its
  satyrs and the Grove Goat; the House of Nobles is the seafolk and their
  mariners; the Dark Legion is the Underrealm, the creatures of Tartarus.
- **Ahren is the main character**: a young alchemist with living vines in
  his arm and a golden lamp, from the Drifting Isles (Gaian). His lamp
  is a relic of its own, Ahren's Lamp.
- **Counters are Gaian's theme**: First Rain gives one to every creature cast,
  the Dryad and Watered by Hand give one, Ahren and the Scarred Bear grow, and
  the Keeper of the Orchard, Sudden Harvest and Ahren's Lamp reward them. Each
  other faction holds one answer.
- **The gods are never named.** Five rare creatures of the sub-type God,
  one per faction, go by what people called them. A test holds the names,
  texts and flavour lines of the set to it.
- **It is not finished.** Olive is a full set in the making, not a micro-set: it
  grows wave by wave until a league can live on it alone.
- **The seventh wave fills the top of the curve** (0.61): the set had nothing
  above five mana, so it grows heavies that cost real mana — the Siege-Breaker
  (7, the mechanic's "for good"), the Bronze Titan, the Strait Leviathan, the
  Fire-Drake and the Ancient of the Grove at six, War Elephant at five — with
  the in-between (the Grave Colossus at four) and the RAMP that pays for them
  (a mana burst per faction, the Grave Tither by `Sacrifice:`, the Campaign
  Chest a day earlier) and the SUPPRESS on the heavies' breach lines
  (card-script.md "The suppress").
- **It seats nine players and past them.** A standard roster is 11 cards;
  99 filled nine rosters exactly, and the sixth wave carried it past ten
  (docs/BACKLOG.md).
- **Cities of our own**, the first ones: each carries a bonus its faction
  has on no other city.
- Each card was measured on its own and tuned (changelog 0.34–0.36), and
  the whole set is in the power table since 0.37.

**Every card has its artwork** (the prompts of the focussed strikers and
the generic six: `card-assets/new/olive-set/prompts_strikers.md`,
`prompts_fillers.md`; the answers wave's: `prompts_answers.md`, 0.53's
eleven: `prompts_counters.md`, the seventh wave's: `prompts_heavies.md`)
— Olive's pictures lie in
`card-assets/new/olive-set/<guid>.webp` (card-print.md, "Bringing in the
artwork"). The brief each one was made from:

| Card | Faction | Guid | Picture |
|---|---|---|---|
| The Long Walls | Empire | `7db3a8f8-ee3e-4c09-8300-982df5cab916` | two parallel stone walls running from a hilltop city down to a harbour |
| The Grey-Eyed Strategist | Empire | `cd0497ef-00a0-4bbe-9c30-7b03718954f2` | a tall grey-eyed woman in helmet and draped robe, spear and round shield, calm before a battle line |
| Owl of the High City | Empire | `c77e7b11-c1eb-467a-9021-fe6a4304757f` | a small owl on a marble capital at night, the citadel behind |
| Citizen Phalanx | Empire | `518be761-c222-442e-9e25-d34361ef995a` | ordinary citizens shoulder to shoulder in mismatched armour, shields locked |
| Ostracism | Empire | `0187d1dd-023b-4130-88c1-3eab004f8de4` | a heap of inscribed pottery shards, a warrior walking away from the city |
| City Without Walls | Red Banner | `9c1fa8d1-28fc-4abd-b606-173741799202` | an unwalled town in a mountain valley, ranks of red-cloaked soldiers where a wall would be |
| The Bronze-Clad Fury | Red Banner | `95a0573a-de30-4a3a-a9ed-695f6d8c2966` | a huge warrior in blood-stained bronze, face lost in the helmet, striding through a battle |
| Spartan Recruit | Red Banner | `f6419215-2925-4fa5-acb9-f3c4c9e859bb` | a lean young soldier in a red cloak with a training spear, dawn drill yard |
| Shieldwall Veteran | Red Banner | `2e8aa412-b573-44ae-8238-9a8e06e5b763` | a scarred veteran in crested helmet and red cloak, round bronze shield covering the soldier beside him |
| Hold the Pass | Red Banner | `70e4f48e-2fa3-4c48-8c6c-852e7fdd6bb9` | a handful of red-cloaked spearmen blocking a narrow pass between cliff and sea |
| The Olive Grove | Gaian | `6d911926-2fb1-42ba-a525-d234b1147abb` | an ancient olive grove, gnarled silver trees around a small shrine |
| The Piper of the High Pastures | Gaian | `eefd8b82-ed20-450b-9bb1-3feffa7de4b6` | a horned, goat-legged old piper with reed pipes on a sunlit rock, shepherds keeping their distance |
| Grove Goat | Gaian | `c7a12c59-3bfb-49e4-9c58-8ad8c1baf4cb` | a smug mountain goat standing in the crown of an olive tree, a twig in its mouth |
| Satyr Reveller | Gaian | `f042cd9e-699e-4ac8-a271-d72cb9cc2a48` | two laughing satyrs with ivy in their hair, arms round each other, a spilling cup |
| New Wine | Gaian | `9539a1ce-2fa2-45c0-8fa5-d4714ba6dd12` | an armoured raider asleep against a huge wine jar, vines already growing over him |
| The Windless Harbour | House of Nobles | `65a88d6f-b218-4974-8664-b5c779a1609a` | a crowded harbour of beached triremes on a mirror-flat sea, sails hanging limp |
| The Earth-Shaker | House of Nobles | `c76f79ea-5471-4a15-b89b-fee907fe8867` | a bearded giant rising from a wave with a trident, a coastal wall cracking before him |
| Trireme Rower | House of Nobles | `19ddf705-4139-45da-bb03-26aeac25e629` | a blue-skinned seafolk mariner at an oar, rows of others behind |
| Siren of the Reef | House of Nobles | `0e1fa327-2c73-4d3c-8c27-a9a4745eb991` | a seafolk singer on a wet black reef at dusk, a wreck behind her |
| The Narrow Strait | House of Nobles | `32458756-44f5-46c8-8055-ff5981459e83` | a huge fleet jammed in a narrow strait, small triremes ramming its flank |
| The Bronze Threshold | Dark Legion | `95f57eb0-7867-466a-bfcb-871f9a071de4` | colossal bronze gates in a black abyss, a thin grey river before them |
| The Unseen King | Dark Legion | `1b189216-c26c-4efd-9a34-74b585f52310` | a pale crowned king on a dark throne, half invisible, a dog's shadow on the wall |
| Three-Headed Hound | Dark Legion | `b1ba4465-5d1b-4f28-a6cd-a9773673ff75` | a monstrous three-headed black hound chained at a bronze gate |
| Restless Shade | Dark Legion | `e1f13639-b0b9-47dd-aeb0-38b345f2582e` | a translucent grey figure wading through a misty river, others behind it |
| Coin for the Ferryman | Dark Legion | `871c8d46-d414-45c1-bf12-37ff8e1c5775` | a hooded ferryman holding out a hand, one small coin in it, a black boat |
| Olive Wreath | Neutral | `56624e7d-3020-4a12-8c8b-8e32a26082a1` | a victor's wreath of olive leaves on a marble block |
| Winged Sandals | Neutral | `8f77b619-4b51-45c5-8de5-145114f8c6e4` | a pair of golden sandals with small white wings, hovering just off the ground |
| Amphora of Oil | Neutral | `aa7c41b1-2eda-48e0-966e-f72264753669` | a painted black-figure amphora, golden oil running from the lip |
| Jar of Troubles | Neutral | `b76249ed-f2b2-4806-a75d-5d31eb037f41` | a large clay jar with its lid ajar, dark winged shapes streaming out |
| The Hollow Horse | Neutral | `e6dc9e5b-ec17-4239-bcea-f64231cb703a` | a towering wooden horse before a city gate at dusk, a hatch just open in its belly |

The second wave's briefs:

| Card | Faction | Guid | Picture |
|---|---|---|---|
| The Festival City | Empire | `00d4772d-7844-4217-8948-8f384178ed1d` | a marble city dressed for a festival, garlands on the columns, a procession climbing the main street |
| Barefoot Philosopher | Empire | `afaca546-adbb-44b8-ad0b-3b7f4d88a748` | a barefoot old man in a worn cloak raising one finger at two exasperated nobles in a market square |
| Runner of the Long Road | Empire | `dac73849-4830-4d96-ab80-99ecd03a24e3` | an exhausted messenger running alone along a dusty coastal road, the sea behind him, the city ahead |
| Silver-Shield Captain | Empire | `20af0291-ed22-4282-9a03-08c9cfe359a0` | a captain with a mirror-bright silver round shield raised high, soldiers rallying behind him |
| Trust the Wooden Wall | Empire | `16aa9299-d264-4690-b122-3edb519eaec3` | men hammering a tall palisade of fresh timber in front of a stone gate, ship hulls built into it |
| Burning Mirrors | Empire | `2da9e6ed-ab8e-455d-be0d-11bd91eaae93` | a row of huge polished bronze mirrors on a sea wall focusing sunlight into one beam that sets a raider's shield smoking |
| The Iron Barracks | Red Banner | `529c1c0e-8845-4695-972f-39c2b60021b3` | a grim, bare stone barracks court in the mountains, weapons racked in perfect rows, red cloaks on pegs |
| Hill Slinger | Red Banner | `e00a4c8d-b1df-4afc-85a2-55491d54c74d` | a wiry adult slinger in rough wool and a red scarf whirling a sling on a rocky slope |
| Mother of Soldiers | Red Banner | `e251944a-0613-4d0e-b422-9e59ee42e9b1` | a stern grey-haired woman in a dark red dress handing a round bronze shield to her grown son |
| Bull of the Labyrinth | Red Banner | `414589b1-becb-46d9-b5be-b6454b592efd` | a massive bull-headed warrior with a double axe breaking through a stone wall, red torchlight |
| War Hymn | Red Banner | `aa2a49c2-f845-4d9e-a815-806b2402dd9f` | red-cloaked soldiers singing in step as they advance, one playing a double flute at the front |
| Burning Pitch | Red Banner | `e408d73e-f557-40de-9286-14df6b406bc2` | defenders tipping a smoking cauldron of black pitch over a rampart, flames catching as it falls |
| The Valley of Echoes | Gaian | `ac479e48-4922-4a0d-a8c0-1d7391734600` | a narrow green valley between steep wooded cliffs, a small walled village at its end, mist |
| Goatherd | Gaian | `d2915745-65f1-4984-addb-f9ee90bb46af` | a weathered old goatherd with a crooked staff on a hillside, one goat walking proudly in front of him |
| Centaur Outrider | Gaian | `d0fcb065-b13e-4fd4-946b-58c17470e8f7` | a centaur with a bow at full gallop through an olive wood, looking back over the shoulder |
| Boar of the Black Valley | Gaian | `5b2c8658-0212-4327-92d9-b1ee7062a1a3` | a gigantic black boar charging out of undergrowth, broken spears stuck in its bristles |
| Turned to Laurel | Gaian | `33137b67-a004-4878-b4c8-88a5cc072948` | an armoured raider halfway turned into a laurel tree, feet rooted, leaves bursting from his arms |
| Stampede | Gaian | `8372fdbb-a306-44e8-a50b-f0531b075c99` | a herd of goats pouring down a mountain path through a smashed wooden gate, dust flying |
| The Whirlpool Gate | House of Nobles | `9e4afe2f-76ca-4a39-9543-6045c7373ef1` | a sea fortress on two rocks with a huge whirlpool turning in the channel between them |
| Pearl Diver | House of Nobles | `06414fee-c3a6-4c97-805e-2ce76e327c61` | a blue-skinned, finned adult seafolk diver in a plain wrapped tunic holding up a glowing pearl underwater |
| Dolphin Rider | House of Nobles | `5108b5c2-b67f-44e2-a6ab-f3c399994459` | a blue-skinned seafolk mariner with a short spear riding a leaping dolphin past a harbour chain |
| Six-Necked Horror | House of Nobles | `cef8c430-26b3-475a-ba9f-4394ec62e033` | a sea monster with six long serpent necks reaching down from a cliff cave towards a small ship |
| Wax in the Ears | House of Nobles | `a2c2d120-0fc0-4ea8-b6fd-e6018528bbf3` | seafolk sailors rowing calmly with wax in their ears, their captain tied to the mast |
| Drag to the Deep | House of Nobles | `8adc2f98-78c0-4314-abd5-4c945020e5e0` | a giant tentacle of dark water pulling an armoured soldier beneath the waves |
| The River of Forgetting | Dark Legion | `19e727a7-d945-41a7-a5de-81a129c47553` | a silent, pale river winding through black fields of grey flowers, a ruined fortress on its bank |
| Storm Harpy | Dark Legion | `e5e65dcc-d966-4eb5-bfec-8f199f80f347` | a harpy with a feathered body, grey wings and bronze claws diving out of a thundercloud |
| Boulder-Roller | Dark Legion | `0e16456a-4fa5-4610-ac86-effd07c8f28f` | a gaunt grey man straining to push a huge round boulder up a black slope |
| Snake-Haired Sister | Dark Legion | `82a3cc7d-fa34-4945-92c2-1a2465fec9c7` | a gorgon with living snakes for hair and bronze scales, petrified warriors around her in a dark temple |
| Stone Gaze | Dark Legion | `430a5ae7-d8a9-45d4-98d8-bc6ae3b8c38f` | a warrior caught mid-stride turning to grey stone from the feet up, two green eyes glowing in the dark behind |
| Cup of Forgetting | Dark Legion | `8faac11d-dd80-4488-8963-ac03b22c85d0` | a pale hand offering a black cup to a soldier whose sword is slipping from his fingers |

The briefs of the enchantments and the curse breaker, added later:

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Favour of the Owl | Empire | `76ac2063-dd37-4485-9aa9-dd7d6949b8d4` | a soldier in bronze standing a little taller in pale golden light, a small owl perched on the rim of his round shield |
| Blood Oath | Red Banner | `e80860a5-3331-401f-9129-57dd38573a01` | a red-cloaked warrior gripping a sword by the blade over an altar, red light running up his arm |
| Crown of Ivy | Gaian | `fdfd28eb-4df0-4be2-afe7-e13794e733e6` | a wild-eyed man crowned with living ivy, vines winding down his arms as he charges through a forest |
| Song in the Blood | House of Nobles | `169e0f51-eb3c-42e6-a41d-bb276a19209c` | a dazed warrior standing knee-deep in the sea at night, sword arm hanging limp, glowing blue ripples of song around him |
| Endless Thirst | Dark Legion | `7a383c06-ae09-42e7-8ae5-a994ed3fff69` | a gaunt man standing chin-deep in a dark pool, the water drawing away from his cracked lips |
| Keeper of the White Root | Gaian | `1057ff5b-e743-4021-ab49-073df438a495` | an adult herb-woman in a green cloak holding up a small white flower with a black root, a grey spell peeling off the soldier beside her |
| Ahren of the Drifting Isles | Gaian | `9cc02f52-dce7-4d3b-91e4-603ce6590474` | a grinning young man with dreadlocks, green vines glowing in his arm, a golden lamp in his hand, floating islands and blossom trees behind |
| Ahren's Lamp | Neutral | `4885eff7-3fd0-497b-b2be-5eceba60c4d2` | a golden oil lamp on a cracked stone, golden smoke rising from it, a castle on a cliff and blossom trees behind |
| First Rain | Gaian | `12f94bc7-a2c0-47a2-ab6d-69e3576e0c99` | the first warm rain of spring over dry hills, green shoots bursting out wherever a drop lands |
| Young Centaur | Gaian | `c8e0d720-494a-4e38-9e45-92982fd96143` | a lanky young centaur drawing a bow far too big for him |
| Dryad of the Young Olive | Gaian | `0ff74730-c516-4f9f-98ff-7285b0902346` | a dryad with silver-green leaves for hair, her palm on a wounded wolf that is growing under it |
| Scarred Bear | Gaian | `e3474858-bd3d-4cd3-813f-e61425056c80` | an enormous scarred brown bear rearing up, broken arrows in its hide with green shoots growing from them |
| Keeper of the Orchard | Gaian | `f566c2fb-d6f8-4876-b9b6-07f2d325c5e7` | a sturdy orchard woman with a pruning hook, huge beasts sitting around her like dogs |
| Watered by Hand | Gaian | `edd2533c-7923-46fb-9df0-c07535774277` | an old farmer pouring a clay jug over the roots of a small creature that is half plant |
| Sudden Harvest | Gaian | `77dc7235-ffad-47bd-a35c-6e746ab454f7` | a wheat field out of which huge beasts charge, the stalks glowing |
| Tall Poppies | Empire | `c6a30f89-4737-412f-8e2c-07aa31fcbd86` | a ruler walking through a wheat field, cutting off the tallest ears with his staff |
| The Iron Bed | Red Banner | `c9475deb-ecab-4890-8ba9-3ae1434ce079` | a hulking innkeeper beside a short iron bed, an axe behind his back, a giant in the doorway |
| Salt the Roots | House of Nobles | `150eaea1-6cf5-4a05-acae-caa8ab2b6f46` | a grey sea wave flooding an orchard, a giant tree-beast withering white with salt |
| Pride Before the Pit | Dark Legion | `2ae0acb8-058a-42fa-a4a8-c4e602d03195` | a swollen, crowned giant stepping off the edge of a black abyss, pale hands reaching up |

The third wave's briefs — the answers, two spells per faction in its
faction's own way:

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Sacred Truce | Empire | `f162a473-59ab-46e5-84f1-037ef050904a` | feuding armies laying down their arms before a calm marble altar, an olive branch raised over it |
| Marble Ramparts | Empire | `7feb39fd-ede7-41da-90de-7c528f7452c1` | masons raising a gleaming white marble wall around a hilltop city, bright daylight |
| Bronze Spearpoint | Red Banner | `02509827-c8cb-4c5b-80dc-c1d1e18b041b` | a Spartan hoplite's bronze spearpoint flashing in harsh sunlight over a locked shield, dust of the drill field |
| Ashen Volley | Red Banner | `30ba5374-c842-4e57-9b4b-0bbb6340658a` | a volley of burning arrows raining down on attackers before a stone wall at dusk, embers and smoke |
| Strangling Fig | Gaian | `763173de-d5ac-4177-9a03-468235e7b137` | a wild fig tree's thick roots coiling and crushing an old stone warrior statue in the olive hills |
| Goat-Gnawed Vines | Gaian | `4835327c-dcd7-4b1f-a179-0f23025ebdee` | goats stripping a tangled magical vine down to a withering stump on a sunlit hillside |
| Pulled by the Current | House of Nobles | `a09f2bcb-2757-44bb-9ab6-9c1c8edbd8b5` | a seizing undertow dragging a struggling armoured warrior out into deep dark-blue water |
| Numb of the Deep | House of Nobles | `bb33cc6b-a684-4a57-83c9-5e4d7fae1a42` | a warrior half-encased in pale ice in shallow frigid seawater, a grey-green tide |
| Keres' Touch | Dark Legion | `ac5b7b14-02e6-4422-953d-db01213f3a85` | a shadowy winged death-spirit's clawed hand reaching for a doomed soldier on a dusk battlefield |
| Stygian Withering | Dark Legion | `c9c4dda1-9e1d-462c-a1b7-08017acffb3c` | a warrior greying and shrivelling as black river mist seeps into him, his spear slipping from his hands |

The fourth wave's briefs — one focussed striker for every faction the
Empire does not hold (their damage no peace can hold):

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Third-Rank Spear | Red Banner | `1d9ecfac-882d-4692-ae7e-b805a6c3e1ab` | one Spartan in the second rank thrusting his spear through a gap between two locked shields, only shields and helmets around |
| Ridge Boar | Gaian | `c003a65d-a4c8-4c73-83dc-b55970ca2d55` | one hillside boar charging head-down, tusks forward, dry grass whipping past it |
| Reef Lancer | House of Nobles | `174ebf26-9040-4cf5-9e98-089ce0ea3664` | one seafolk soldier rising from the trough of a wave, short lance poised to strike |
| Fallen Lancer | Dark Legion | `748d5e05-b1eb-4781-8701-34decb110d6c` | one gaunt grey shade standing in black mist, still gripping a broken spear, its point cold-lit |

The fifth wave's briefs — the generic six, below the curve on purpose:

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Gate Watchman | Empire | `6589a2fc-9213-4b01-a5fd-92461d92baa0` | one watchman with a wicker shield and a plain spear leaning against a huge stone gatehouse, at ease |
| Dust-Yard Boxer | Red Banner | `7740c566-9273-40da-a346-65cb733686de` | one scarred boxer with wrapped fists standing in a bare dusty yard, fists still raised |
| Hill Lark | Gaian | `2d140c29-5ace-4596-b6ea-0c15619fc2a1` | one small lark singing as it climbs away from a dry hillside, high above the valley |
| Deckhand | House of Nobles | `a3af194e-5a98-415e-aa85-902e33c1bba2` | one young deckhand with rope scars hauling a wet line across a ship's deck, spray behind |
| Tomb Moth | Dark Legion | `46bf074e-ef2a-466d-82b8-34e30a4fce28` | one pale grey moth with skull-marked wings resting on a leaning weathered gravestone at dusk |
| Shepherd's Crook | Neutral | `a06afe99-897f-40ef-bf36-c7b9bcee489c` | one gnarled olive-wood crook leaning against a low stone wall, evening light, no figures |

The sixth wave's briefs — the enchantments and the break, one boon or curse
for every faction that lacked one side, and a break creature for every
faction the Keeper does not stand for (`prompts_enchantments.md`):

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Heart of Marble | Empire | `08c2721f-32ad-40e3-b7d7-44177202a6e3` | a soldier standing calm in falling dust, his skin and armour gone white like carved marble, a battlefield frozen mid-motion around him |
| The Winged Standard | Red Banner | `012e7899-b0e2-4820-8d92-d689b700116c` | a great red war banner whose cloth has become two broad wings, carrying a soldier above a locked shield wall at dawn |
| The Reef's Sting | House of Nobles | `f257b244-c85f-4b0a-a2c2-e5cc4118928a` | a seafolk spear-fisher underwater holding a short coral spear with backward barbs, blue-green light from above, small drifting bones |
| Grave Garland | Dark Legion | `d9679c1c-f26d-42fb-b149-10191553b728` | a warrior wearing a wreath of pale grey funereal flowers, ghostly pale hands reaching up from cracked dark earth to tighten it |
| The Lead Coin | Empire | `fb50fbc1-9777-4303-b0af-5c2a03702b14` | a soldier's open palm holding a dull grey lead coin, tarnished silver coins spilling from his pouch onto a marble counter |
| The Trembler's Cloak | Red Banner | `aecea24a-f44e-4b70-8528-a948109b2e7f` | a lone soldier in a dull grey cloak standing apart from a marching column of red cloaks, staring at the ground, dusk |
| The Undertow | House of Nobles | `d324b6d1-9453-4428-b345-f8455bee5ca7` | a warrior wading into dark green water that swirls round his knees and pulls gently backwards towards deep water |
| The Long Withering | Dark Legion | `2828fad8-5464-4464-a3b4-f8f3994a4890` | a soldier greying from the feet up, black river mist winding up his legs and spear, his skin turning grey and cracked |
| Censer-Bearer | Empire | `0ea3cca6-55c1-4a5b-a327-cdc4b7923ec1` | a barefoot priest swinging a small bronze censer on chains, thick sweet smoke curling around a soldier's shoulders |
| Net-Cutter | House of Nobles | `92b4ba8b-559a-414d-b1a5-d268c428780c` | a blue-skinned seafolk sailor on a wet deck cutting through heavy net ropes with a curved knife, ropes springing apart |
| Oath-Breaker | Red Banner | `e95a021a-1504-4e8a-b873-6ce96d1caaff` | a red-cloaked warrior snapping a wax tablet over his knee, the halves falling, his face resolute, his squad watching from behind |
| Pale Attendant | Dark Legion | `9dd8b8af-7307-4546-b7b2-288eb1ac749c` | a tall translucent grey shade standing close behind a living soldier, gently peeling glowing wisps off the soldier's back |

And those of Power Creep's two that break an enchantment (the pictures lie in
`card-assets/new/`):

| Card | Faction | Guid | Picture |
|---|---|---|---|
| Curse Breaker | Empire | `871ad28e-22d5-4c83-8f60-52e1ef7e82d8` | a composed woman in a pale robe at a lamplit desk, drawing a dark, smoking thread out of a kneeling soldier's chest and studying the wax seal at its end |
| Cut the Knot | Red Banner | `b832fca8-9137-4bc1-ba95-7ba3682819e0` | a red-cloaked warrior bringing a sword down through a huge, intricate rope knot, strands bursting apart, old scholars recoiling behind |

And those of Power Creep's three for the defender, Wasp Sting and Thunderbolt
(the pictures lie in `card-assets/new/`):

| Card | Faction | Guid | Picture |
|---|---|---|---|
| The Emperor's Peace | Empire | `2a79a8dd-2569-4ee4-90ee-b89223be87bf` | two armies halted on either side of an open city gate at sunset, a lone imperial herald between them holding up a white banner, every spear lowered |
| Hush of the Forest | Gaian | `7d0ee6b6-eaf5-47a8-95c7-16a63fbe316e` | a raiding column standing dead still in a vast misty forest, drums silent, one empty helmet lying on the moss between the roots |
| Scorched Earth | Red Banner | `b1a8862c-dfe1-47e0-b5d9-c53950d5f64f` | a wall of fire rolling across wheat fields towards a distant army, red-cloaked defenders with torches watching from the rampart |
| Wasp Sting | Gaian | `e844ea6e-1622-450c-a6e0-01a9cf6f9c5d` | a single angry wasp driving its sting into the furry hide of an enormous white ape, the ape's red eyes just opening |
| Thunderbolt | Red Banner | `41c9d557-e980-47ba-b2b6-eddad3266f40` | a single blinding bolt of lightning striking the top of a city's watchtower out of a blood-red sky, stones bursting outwards, a red-robed caster's raised hand small in the foreground |

The prompts written for the eight before them:
`card-assets/new/olive-set/prompts_missing.md`.


**The curve rework — the creatures move down a mana** (the game's
card-design.md rule 1.8): more 1-2 drops, the 4-slot the exception,
the 5/5 class retired for a 4/4 tops. The bodies trim to their new
slot; the daily engines (a `Use:`), the monsters' 3-slot ("none is a
2-cost line", card-script.md) and the fast mana hold as they are. The
faces re-print; PRINT_EDITION rides.

**Wave sixteen — the heroes and their beasts (`b16`)** — eleven new
cards, all rare, the set's leaders' wave (laurel's wave ten is the
precedent): a hero and a beast for every faction, plus three effects.
The First Hero (Empire, 7 — focussed strike and two 2/2 Soldiers, the
set's first Soldier token maker), The Charioteer (Red Banner, 6 —
overrun and two to the enemy castle as it lands), The Oracle of the
Olives (House of Nobles, 5 — a `Use:` that draws, every day), The
Huntress of the Grove (Gaian, 6 — ranged, and deadly once wounded). The
beasts: The Gigante of the Pass (Dark Legion, 7 — 6/5, the biggest body
in the set), The Drakon of the Fleece (House of Nobles, 7 —
indestructible), The Hydra of the Fen (Gaian, 6 — it grows with every
wound), The Chimera of the Crags (Red Banner, 5 — overrun, and two to
the castle each dusk it gets through). The effects: Ichor of the Gods
(Empire, 4 — two +1/+1 counters, permanent), The Petrifying Mirror (Dark
Legion, 4 — a Legendary trap: `Neutralise a creature with cost 4 or
less.`, it STAYS IN PLAY, armed and seen — the frescoes are what it
caught), and The Fates' Loom (Dark Legion, 5 — a whole-cast trap,
`Neutralise a card with cost 4 or less.`, and the mock tribe cost cut:
`Your Giants cost 2 less.`, a Legendary Effect that waits all week).
The faction
counts move to Empire 25, Red Banner 26, Gaian 31, House of Nobles 24,
Dark Legion 26, Neutral 9 — 141 cards. Artwork:
`originals/manifest_wave16.md` (delivered as `card-assets/new/b16_*.webp`).

**The +0/+X rework** (the game's card-design.md pass, with wave
seven of Laurel): the lasting pure-toughness equipments were priced
right and did nothing — they take a point of attack now. The Olive
Wreath (+1/+1, and it keeps its ranged), the Salvaged Anchor (+1/+2).
The faces re-print; PRINT_EDITION rides.

**The draw prices rare** (card-design.md 7.5, the grandfather clause
gone): the Owl of the High City joins the rule — anything that draws
cards is a rare.
