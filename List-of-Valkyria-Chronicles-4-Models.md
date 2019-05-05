# Table of Contents

This list is not comprehensive.

* [Models in `BASE.CPK` (Base Game)](#models-in-basecpk-base-game)
  * [Primary Characters](#primary-characters)
  * [Secondary Characters](#secondary-characters)
  * [Shocktroopers](#shocktroopers)
  * [Snipers](#snipers)
  * [Scouts](#scouts)
  * [Lancers](#lancers)
  * [Engineers](#engineers)
  * [Grenadiers](#grenadiers)
  * [Medics](#medics)
  * [Vehicles](#vehicles)
  * [Weapons](#weapons)
  * [Maps](#maps)
  * [Objects](#objects)
* [Models in `DLC_001_EN.CPK` (A United Front with Squad 7)](#models-in-dlc_001_encpk-a-united-front-with-squad-7)
* [Models in `DLC_002_EN.CPK` (Squad E, to the Beach!)](#models-in-dlc_002_encpk-squad-e-to-the-beach)
* [Models in `DLC_005_EN.CPK` (The Two Valkyria)](#models-in-dlc_005_encpk-the-two-valkyria)
* [Models in `DLC_006_EN.CPK` (Advance Ops)](#models-in-dlc_006_encpk-advance-ops)

# Models in `BASE.CPK` (Base Game)

## Primary Characters

Note: Many character model files contain multiple versions of the model at different levels of detail. If you import a character model file and some parts of the character look really blurry, that's why. Most often, the levels of detail are arranged in Blender's **Outliner** panel like this:

* `HMDL-000` (Body)
  * `KFMD-000` (High Detail)
  * `KFMD-001` (Medium Detail)
  * `KFMD-002` (Low Detail)
  * `KFMD-003` (Very Low Detail: Hitbox?)
* `HMDL-001` (Head)
  * `KFMD-000` (High Detail)
  * `KFMD-001` (Medium/Low Detail)

If you only want the high-detail models, you can right-click the lower-detail `KFMD` objects and choose "Delete Hierarchy".

| File(s) | Contents |
| - | - |
| `vla001*.mlx` | Claude Wallace |
| `vla002*.mlx` | Riley Miller |
| `vla003*.mlx` | Kai (Leena) Schulen |
| `vla004*.mlx` | Raz |
| `vla005*.mlx` | Forseti (Kai Schulen) |
| `vla006*.mlx` | Angelica Farnaby |
| `vla007*.mlx` | Minerva Victor |
| `vla101*.mlx` | Heinrich Belgar |
| `vla102*.mlx` | Fenrir |
| `vla103*.mlx` | Klaus Walz |
| `vla111*.mlx` | Crymaria Levin |
| `vla112*.mlx` | Nikola Graf |
| `vla113*.mlx` | Chiara Rocino |

## Secondary Characters

### Male

| File(s) | Contents |
| - | - |
| `vlb101*.mlx` | Roland Morgen |
| `vlb102*.mlx` | Brian Haddock |
| `vlb103*.mlx` | Sergio Mousquelaire |
| `vlb104*.mlx` | André Dunois |
| `vlb105*.mlx` | Anonymous Male Navy Officer |
| `vlb106*.mlx` | Miles Arbeck |
| `vlb107*.mlx` | Dan Bentley |
| `vlb108*.mlx` | Ronald Albee |
| `vlb109*.mlx` | Anonymous Male Ranger Corps Soldier |
| `vlb110*.mlx` | Male Ranger Corps Soldier with Brown Hair, Beard, and Moustache |
| `vlb112*.mlx` | Mika |
| `vlb113*.mlx` | Civilian Man |
| `vlb114*.mlx` | Civilian Man |
| `vlb115*.mlx` | Civilian Man |
| `vlb116*.mlx` | Civilian Man |
| `vlb117*.mlx` | Civilian Boy |
| `vlb118*.mlx` | Civilian Boy |
| `vlb119*.mlx` | Male Ranger Corps Soldier with Black Spiky Hair |
| `vlb120*.mlx` | Male Ranger Corps Soldier with Light Brown Hair and Stubbly Beard |
| `vlb121*.mlx` | Male Ranger Corps Soldier with Square Jaw and Tiny Eyes |
| `vlb122*.mlx` | Einhemt Shop Owner |
| `vlb124*.mlx` | Imperial Soldier | 
| `vlb125*.mlx` | Imperial Soldier |
| `vlb126*.mlx` | Civilian Man |
| `vlb127*.mlx` | Imperial Soldier |
| `vlb128*.mlx` | Imperial Soldier |

### Female

| File(s) | Contents |
| - | - |
| `vlb201*.mlx` | Marie Bennett |
| `vlb202*.mlx` | Louffe |
| `vlb203*.mlx` | Anonymous Female Navy Officer |
| `vlb204*.mlx` | Civilian Girl |
| `vlb205*.mlx` | Civilian Woman |
| `vlb206*.mlx` | Civilian Woman |
| `vlb207*.mlx` | Civilian Woman |
| `vlb208*.mlx` | Civilian Woman |
| `vlb209*.mlx` | Civilian Woman |
| `vlb210*.mlx` | Civilian Girl |
| `vlb211*.mlx` | Selvaria Bles |

## Shocktroopers

| File(s) | Contents |
| - | - |
| `vlc001*.mlx` | Zaiga |
| `vlc002*.mlx` | Simon Bale |
| `vlc003*.mlx` | Scott Aldiss |
| `vlc004*.mlx` | Stanley Barclay |
| `vlc005*.mlx` | Ryan Ford |
| `vlc011*.mlx` | Vancey Fioré |
| `vlc012*.mlx` | Viola Bryce |
| `vlc013*.mlx` | Emmy Mistral |
| `vlc014*.mlx` | Fleuret Valois |
| `vlc015*.mlx` | Ferrier Blancheur |
| `vlc016*.mlx` | Lily Ashley |
| `vlc021*.mlx` | Anonymous Squad E Male |
| `vlc022*.mlx` | Anonymous Squad F Male |
| `vlc023*.mlx` | Anonymous Ranger Corps Male |
| `vlc031*.mlx` | Anonymous Squad E Female |
| `vlc051*.mlx` | Imperial |

## Snipers

| File(s) | Contents |
| - | - |
| `vld001*.mlx` | Aladdin Ballard |
| `vld002*.mlx` | Norid Saarinen |
| `vld003*.mlx` | Leonhardt Strauch |
| `vld011*.mlx` | Neige LePreton |
| `vld012*.mlx` | Mabel Drake |
| `vld021*.mlx` | Anonymous Squad E Male |
| `vld022*.mlx` | Anonymous Squad F Male |
| `vld023*.mlx` | Anonymous Ranger Corps Male |
| `vld031*.mlx` | Anonymous Squad E Female |
| `vld051*.mlx` | Imperial |

## Scouts

| File(s) | Contents |
| - | - |
| `vle001*.mlx` | Curtis Blackwell |
| `vle002*.mlx` | Godwin |
| `vle003*.mlx` | Jester Mooney |
| `vle004*.mlx` | Odin (Thomas Kevin) |
| `vle005*.mlx` | Brian Haddock |
| `vle006*.mlx` | Rosetta Valeriano |
| `vle011*.mlx` | Teresa Leach |
| `vle012*.mlx` | Azusa Tsukikage |
| `vle013*.mlx` | Christel Ward |
| `vle014*.mlx` | Nico Emery |
| `vle015*.mlx` | Millennia Hudson |
| `vle021*.mlx` | Anonymous Squad E Male |
| `vle022*.mlx` | Anonymous Squad F Male |
| `vle023*.mlx` | Anonymous Ranger Corps Male |
| `vle031*.mlx` | Anonymous Squad E Female |
| `vle051*.mlx` | Imperial |

## Lancers

| File(s) | Contents |
| - | - |
| `vlf001*.mlx` | Laurent McCloud |
| `vlf002*.mlx` | Keigel Hohmann |
| `vlf003*.mlx` | Jimmy Frank |
| `vlf004*.mlx` | Sergio Mousquelaire |
| `vlf011*.mlx` | Gertrude Albright |
| `vlf012*.mlx` | Jean Matrix |
| `vlf013*.mlx` | Hanna Carroll |
| `vlf014*.mlx` | Brittany Scarlett |
| `vlf021*.mlx` | Anonymous Squad E Male |
| `vlf022*.mlx` | Anonymous Squad F Male |
| `vlf023*.mlx` | Anonymous Ranger Corps Male |
| `vlf031*.mlx` | Anonymous Squad E Female |
| `vlf051*.mlx` | Imperial |

## Engineers

| File(s) | Contents |
| - | - |
| `vlg001*.mlx` | André Dunois |
| `vlg002*.mlx` | Aulard Abington |
| `vlg011*.mlx` | Rebecca Longhurst |
| `vlg012*.mlx` | Rita Raywater |
| `vlg013*.mlx` | Eileen Blackwell |
| `vlg021*.mlx` | Anonymous Squad E Male |
| `vlg022*.mlx` | Anonymous Squad F Male |
| `vlg023*.mlx` | Anonymous Ranger Corps Male |
| `vlg031*.mlx` | Anonymous Squad E Female |
| `vlg051*.mlx` | Imperial |

## Grenadiers

| File(s) | Contents |
| - | - |
| `vlh001*.mlx` | Stahlschrott (Ben Smith) |
| `vlh002*.mlx` | Jascha Alatt |
| `vlh003*.mlx` | Connor Doherty |
| `vlh011*.mlx` | Aoife |
| `vlh012*.mlx` | Louffe |
| `vlh021*.mlx` | Anonymous Squad E Male |
| `vlh022*.mlx` | Anonymous Squad F Male |
| `vlh023*.mlx` | Anonymous Ranger Corps Male |
| `vlh031*.mlx` | Anonymous Squad E Female |
| `vlh051*.mlx` | Imperial |

## Medics

| File(s) | Contents |
| - | - |
| `vli001*.mlx` | Ragnarok |
| `vli011*.mlx` | Karen Stuart |

## Vehicles

| File(s) | Contents |
| - | - |
| `vl_bs*.mlx` | Bosses |
| `vl_vc*.mlx` | Other Vehicles |

## Weapons

| File(s) | Contents |
| - | - |
| `vl_cb*.mlx` | Crossbows |
| `vl_fg*.mlx` | Flags |
| `vl_ft*.mlx` | Flamethrowers |
| `vl_gr*.mlx` | Grenades |
| `vl_mg*.mlx` | Machine Guns |
| `vl_mo*.mlx` | Mortars |
| `vl_mp*.mlx` | ?? Won't open |
| `vl_pf*.mlx` | Lances |
| `vl_rb*.mlx` | Ragnaid |
| `vl_rf*.mlx` | Rifles |
| `vl_rg*.mlx` | Rifle Grenade |
| `vl_sr*.mlx` | Sniper Rifle |
| `vl_va*.mlx` | Valkyrian Weapons |
| `vl_wc*.mlx` | Wrenches |

## Maps

**Warning:** Some maps take a very long time to import. On my computer, importing `evmap_ground_01_01_a.mxe` takes almost five minutes!

| File(s) | Contents | 
| - | - |
| `evmap_ground_*.mxe` | Event Maps (Cutscenes) |
| `evmap_ground_01_01_a.mxe` | Base Camp |
| `evmap_ground_01_05_a.mxe` | Tent Interior | 
| `evmap_ground_01_06_a.mxe` | Medical Tent Interior |
| `evmap_ground_02_01_a.mxe` | Centurion Bridge |
| `omap_ground_*.mxe` | Operation Maps (Action Mode) |
| `omap_ground_00_01_a.mxe` | Prologue - Milt Outskirts / Kane's Farm |
| `opr_chapter_*.hmd` | Operation Maps (Command Mode) |
| `set_chapter_*.hmd` | Operation Maps (Command Mode) - Sets of Objects Placed Throughout Map |

## Objects

| File(s) | Contents |
| - | - |
| `obj000.hmd` | Claude's Notebook (Open) |
| `obj001.hmd` | Claude's Notebook (Closed) |
| `obj002.hmd` | Flag |
| `obj010.hmd` | Old Book |
| `obj011.hmd` | Pen |
| `obj013.hmd` | Operation Northern Cross Mission Briefing |
| `obj014.hmd` | Claude's Notebook (Closed) |
| `obj015.hmd` | Rifle |
| `obj017.hmd` | 21 cm Howitzer (Destroyed) |
| `obj018.hmd` | Camera |
| `obj019.hmd` | Creeper |
| `obj021.hmd` | Cart |
| `obj022.hmd` | Einhemt Shop Owner (Hanged) |
| `obj023.hmd` | Mug of Coffee |
| `obj024.hmd` | Bread |
| `obj026.hmd` | Scepter |
| `obj028.hmd` | Burning Barrel |
| `obj030.hmd` | Open-End Wrench |
| `obj032.hmd` | Binoculars |
| `obj033.hmd` | Stretcher |
| `obj034.hmd` | Vulcan Procus |
| `obj035.hmd` | Key (Circular) |
| `obj037.hmd` | Blimp |
| `obj038.hmd` | Electrified Net |
| `obj039.hmd` | Cigarette Butt |
| `obj041.hmd` | Red Button on Pedestal |
| `obj042.hmd` | Pistol |
| `obj045.hmd` | Harpoon |
| `obj047.hmd` | Bouquet |
| `obj048.hmd` | Wheelchair |
| `obj049.hmd` | Old Book |
| `obj053.hmd` | Bottom of Ferrier's Helmet |
| `obj054.hmd` | Three-Wheeled Truck |
| `obj055.hmd` | Bomb |
| `obj056.hmd` | Machine Gun |
| `obj057.hmd` | Sniper Rifle |
| `obj060.hmd` | Shell Casing |
| `obj061.hmd` | Clothesline |
| `obj062.hmd` | Periscope |
| `obj063.hmd` | Cigarette Butt |
| `obj064.hmd` | Rifle |
| `obj065.hmd` | Machine Gun |
| `obj066.hmd` | Sniper Rifle |
| `obj067.hmd` | Hatch A2 |
| `obj068.hmd` | Hatch Wheel |
| `obj069.hmd` | Drill or something |
| `obj070.hmd` | Caution Fence |
| `obj071.hmd` | Caution Fence |
| `obj072.hmd` | Caution Gate |
| `obj073.hmd` | Console |
| `obj074.hmd` | Key (Angled) |
| `obj075.hmd` | Operation Northern Cross Map |
| `obj076.hmd` | Vault Door |
| `obj077.hmd` | Main Reactor in Ice |
| `obj079.hmd` | Circular Thing |
| `obj080.hmd` | Parabomb |
| `obj081.hmd` | Parachute |
| `obj082.hmd` | Switchbox |
| `obj083.hmd` | Broken Tank |
| `obj084.hmd` | Bent Pipe |
| `obj085.hmd` | Book |
| `obj086.hmd` | Large Red Stain? |
| `obj087.hmd` | Small Red Stain? |
| `obj088.hmd` | Two-Way Radio |
| `obj089.hmd` | Mounted Cannon |
| `obj090.hmd` | Bloody Handprints |
| `obj092.hmd` | Hatch A2 |
| `obj92.hmd` | Hatch A2 |
| `obj093.hmd` | Hatch A2 Window |
| `obj93.hmd` | Hatch A2 Window |
| `obj094.hmd` | Rifle |
| `obj095.hmd` | Machine Gun |
| `obj096.hmd` | Lance |
| `obj097.hmd` | Imperial Lance |
| `obj098.hmd` | Ice Cliffs |
| `obj099.hmd` | Hole in Ice |
| `obj100.hmd` | Icy Landcape |
| `obj101.hmd` | Icy Landcape |
| `obj102.hmd` | Blimp and Electrified Nets |
| `obj103.hmd` | Hatch A2 (Glowing Window) |
| `obj104.hmd` | Ausbruch Flag |
| `obj105.hmd` | Wooden Panel |
| `obj106.hmd` | Broken Caution Fence |
| `obj107.hmd` | Broken Caution Fence |
| `obj108.hmd` | Broken Caution Gate |
| `obj109.hmd` | Atlantic Federation Flag |
| `obj110.hmd` | Multi-Ray |
| `obj200.hmd` | Hafen |
| `obj201.hmd` | Federate Tank (Minute) |
| `obj202.hmd` | Cavalier |
| `obj203.hmd` | Centurion |
| `obj204.hmd` | Comet |
| `obj205.hmd` | Imperial Assault Tank (Kafer) |
| `obj206.hmd` | Imperial Light Tank |
| `obj207.hmd` | Imperial Ultimate Tank (Jubatus) |
| `obj208.hmd` | Vulcan Procus |
| `obj209.hmd` | Orcinus Magnus |
| `obj210.hmd` | Lophius |
| `obj211.hmd` | Cactus |
| `obj212.hmd` | Hafen (White) |
| `obj215.hmd` | Glory |
| `obj216.hmd` | Glory (White) |
| `obj217.hmd` | Mounted Cannon |
| `obj218.hmd` | Mounted Cannon |
| `obj219.hmd` | Mounted Cannon |
| `obj220.hmd` | Elite Imperial Assault Tank (Kafer) |
| `obj221.hmd` | Vulcan |
| `obj222.hmd` | Imperial Medium Tank (Fatherland) |
| `obj223.hmd` | Imperial Heavy Tank |
| `obj224.hmd` | Cactus (White) |
| `obj300.hmd` | Bricks |
| `obj307.hmd` | Chunks of Ice |
| `obj312_ev09090_c01.hmd` | Snowfield |
| `obj316.hmd` | Ice |
| `obj801.hmd` | Atlantic Federation Flag |
| `obj901.hmd` | Hafen |
| `obj990.hmd` | Green Cube |
| `obj992.hmd` | Debugger Screenshot? |
| `obj993.hmd` | Vehicle Interior Backdrop |
| `obj994.hmd` | Vehicle Interior Backdrop |
| `obj995.hmd` | Vehicle Interior Backdrop |
| `obj996.hmd` | Vehicle Interior Backdrop |
| `obj997.hmd` | Vehicle Interior Backdrop |
| `obj998.hmd` | Centurion Bridge Backdrop |
| `obj999.hmd` | Centurion Bridge Backdrop |
| `obj1000.hmd` | Centurion Bridge Backdrop |
| `obj1001.hmd` | Centurion Bridge Backdrop |
| `obj1002.hmd` | Centurion Bridge Backdrop |
| `obj1003.hmd` | Centurion Bridge Backdrop |
| `obj1004.hmd` | Centurion Engineering Backdrop |
| `obj1005.hmd` | Centurion Engineering Backdrop |
| `obj1006.hmd` | Centurion Engineering Backdrop |
| `obj_crest_canon_01.hmd` | 21 cm Howitzer |
| `obj_crest_canon_01_b.hmd` | 21 cm Howitzer (Destroyed) |
| `vm0*.hmd` | Various Objects (as named) |

# Models in `DLC_001_EN.CPK` (A United Front with Squad 7)

## Characters

| File(s) | Contents |
| - | - |
| `vlj002*.mlx` | Alicia Melchiott |
| `vlj003*.mlx` | Rosie |
| `vlj004*.mlx` | Largo |
| `vlj005*.mlx` | Isara Gunther |
| `vlj011*.mlx` | Welkin Gunther |
| `vlj012*.mlx` | Alicia Melchiott |
| `vlj013*.mlx` | Rosie |
| `vlj014*.mlx` | Largo |
| `vlj018*.mlx` | Jean Townshend |

# Models in `DLC_002_EN.CPK` (Squad E, to the Beach!)

## Characters

| File(s) | Contents |
| - | - |
| `vla001*.mlx` | Claude Wallace |
| `vla002*.mlx` | Riley Miller |
| `vla003*.mlx` | Kai (Leena) Schulen |
| `vla004*.mlx` | Raz |
| `vla007*.mlx` | Minerva Victor |

# Models in `DLC_005_EN.CPK` (The Two Valkyria)

## Characters

| File(s) | Contents |
| - | - |
| `vla111*.mlx` | Crymaria Levin |
| `vla112*.mlx` | Nikola Graf |
| `vla113*.mlx` | Chiara Rocino |
| `vlj006*.mlx` | Selvaria Bles |
| `vlj016*.mlx` | Selvaria Bles |

### Weapons

| File(s) | Contents |
| - | - |
| `vl_va003.mlx` | Beam Weapon |
| `vl_va004.mlx` | Multi-Ray |
| `vl_va005.mlx` | Valkyrur Shield |

### Maps

| File(s) | Contents |
| - | - |
| `DL005_evmap_ground_54_01_a.mxe` | Crymaria's Room |
| `DL005_evmap_ground_54_02_a.mxe` | Siegval Line |

# Models in `DLC_006_EN.CPK` (Advance Ops)

## Characters

| File(s) | Contents |
| - | - |
| `vlj007*.mlx` | Edy Nelson |