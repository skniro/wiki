# Update

## Skniro's Furniture 1.7.0  

**Supported Versions:**  
 `26.3`   

#### Added

- **Mirror**  
  A functional wall mirror with **real-time reflections** — it renders nearby blocks, block entities and entities in real 3D using offscreen planar reflection, finished with a glass sheen overlay.  
  Available in **every wood type** (planks and wood variants).

  ![Mirror with real-time reflections](../../img/furniture/mirror_wall.png)

- **Banner-style Decoration**  
  Dividers, cushions and coffee chairs can now be **dyed and patterned like banners**.  
  Apply patterns at the **Loom** and dye them with any of the 16 dye colors.  
  Bed sheets also support decorated surface rendering.

  ![Applying a pattern to a divider at the Loom](../../img/furniture/loom_pattern_divider.png)

  Dyed beds with banner patterns:

  ![Dyed beds with banner patterns](../../img/furniture/dyed_bed_banner_style.png)



#### Changed

- Upgraded the mirror reflection renderer across Fabric, Forge and NeoForge: off-axis frustum projection, glass sheen overlay and cached reflection textures for better performance.
- Refactored banner decoration into a single shared component used by all decorated furniture.

#### Fixed

- Fixed the kitchen sink resetting its progress (ContainerData fallthrough overwriting maxProgress).
- Fixed a potential crash when a block entity is updated without a loaded level (kitchen sink, oven, furniture containers).
- Fixed plate interaction: using an item on a plate now runs on the server side, respects the interacting hand and no longer duplicates or voids items.
- Removed per-frame debug log spam from the other cabinet renderer.
- Fixed the cabinet, glass table, kitchen sink, other cabinet and plate renderers always rendering at full brightness — they now use actual sky light.
- Empty seat entities (chairs, cushions and sofas) are now automatically discarded, and leftover seat entities are cleaned up when their block is removed.
- Fixed the default facing of sofas.

## Skniro's Furniture 1.6.4  

 `26.3`   

Fixed kitchen Sink gui background dimming.

## Skniro's Furniture 1.6.3  

 `26.3`   

Fixed break bed drop two beds.

## Skniro's Furniture 1.6.2  

 `26.3`   

Fixed an issue when open kitchen sink causing game crash.(#5)

## Skniro's Furniture 1.6.1  

**Supported Versions:**  

 `26.3`   
Fixed an issue where pressing Shift would not allow the player to stand up from a seatable object.  

## Skniro's Furniture 1.6.0  

**Supported Versions:**  
 `26.1.2` · `26.2`   · `26.3`   
Add some advancements.

## Skniro's Furniture 1.5.2（1.3.10 for 1.21.4）
**Supported Versions:**  
`1.20.1` · `1.20.4` · `1.21.1` · `1.21.6` · `1.21.7` · `1.21.8` · `1.21.9` · `1.21.10`  · `1.21.11` · `26.1.2` · `26.2`    
Update translations for 28 languages

Translation completed for:
- Afrikaans, Arabic, Catalan, Czech, Danish, German, Greek,
  Spanish, Finnish, French, Hebrew, Hungarian, Italian, Japanese,
  Korean, Dutch, Norwegian, Polish, Brazilian Portuguese,
  European Portuguese, Romanian, Russian, Serbian, Swedish,
  Turkish, Ukrainian, Vietnamese, Traditional Chinese

### Skniro's Furniture 1.5.0

**Supported Versions:**  
`1.20.1` · `1.20.4` · `1.21.1` · `1.21.6` · `1.21.7` · `1.21.8` · `1.21.9` · `1.21.10`  · `1.21.11`   

#### Added

**Divider Series**
 Added **16 color variants** of Divider blocks (full dye color set).
 Designed for interior partitioning and wall decoration.
 Can be used as decorative back panels or space dividers.

#### Plush Teddy Bear

- **Adds an adorable plush teddy bear to your world.** 

- Place it in bedrooms, living rooms, or children’s spaces to bring a soft and cozy atmosphere to your builds.

  *Independent version: Plush Bear(If you only want the bear.)

  modrinth:[Plush Teddy - Minecraft Mod](https://modrinth.com/mod/plush-teddy)

  Curseforge:[Plush Teddy - Minecraft Mods - CurseForge](https://www.curseforge.com/minecraft/mc-mods/plush-teddy)

![屏幕截图 2026-02-27 133201.png](https://files.seeusercontent.com/2026/02/27/rF5k/63b8738.png)

#### Changed

- Adjusted Sliding Door GUI display

modrinth:[Skniro's Furniture - Minecraft Mod](https://modrinth.com/mod/skniros-furniture)

Curseforge:[Skniro's Furniture - Minecraft Mods - CurseForge](https://www.curseforge.com/minecraft/mc-mods/skniros-furniture)



### Skniro's Furniture 1.4.0

**Supported Versions:**  
`1.20.1` · `1.20.4` · `1.21.1` · `1.21.6` · `1.21.7` · `1.21.8` · `1.21.9` · `1.21.10`  · `1.21.11`  

#### Added

<img src="https://s2.loli.net/2025/12/13/mEnZHRMucYwGNbk.png" alt="image1.png" style="zoom:50%;" />

- Added new **Draw (Painting) variants**:

  - allay

  - axolotl blue

  - bee

  - creeper

  - cat ragdoll

  - ender dragon

  - happy ghast

  - mooshroom

  - panda

  - pig

  - slime

  - steve

  - village

  - wolf snowy

  - zombie

  - slime magenta

    <img src="https://s2.loli.net/2025/12/13/yfdD9NXrHpVj4vB.png" alt="image2.png" style="zoom: 25%;" />

#### Changed

- Adjusted Draw GUI display.
- Adjusted ceiling lamp GUI display.
- Adjusted coffee chair.

#### Fixed

- Fixed beds dropping two beds when destroyed.
- Fixed fridge loot tables.
- Separated fridge display names; upper and lower sections now display different names.

### Skniro's Furniture 1.3.8  for 1.21.4  

Adjusted ceiling lamp GUI display.

### Skniro's Furniture 1.3.7  1.21.4/1.21.11

Fix fridge loot table.
Adjust coffee chair.
Separated fridge display names,upper and lower sections now show distinct names.

### Skniro's Furniture 1.3.6  

Fix destroy bed drop two beds.

### Skniro's Furniture 1.3.3 for 1.21.4/1.21.6/1.21.7/1.21.8/1.21.9/1.21.10   
Fix advancement files.

### Skniro's Furniture 1.3.2   

Fixed Desk and Cabinet blocks would lose stored items.

### Skniro's Furniture 1.3.1  

Fix glass table recipe.

### Skniro's Furniture 1.3.0  

**Supported Versions:**  
`1.20.1` · `1.20.4` · `1.21.1` · `1.21.4` · `1.21.6` · `1.21.7` · `1.21.8` · `1.21.9` · `1.21.10`  

---

####  Changes & Additions

##### Table Wood Variants
- Added **wood variants** for **tables** and **coffee tables**.  
  Each wood type now has its own unique style to better match your builds.
  ![image.png](https://s2.loli.net/2025/10/18/PzHyuCrpY24S1j8.png)


#####  Glass Tables
- Introduced **glass tables**.  
- Can **store up to 9 items (3×3 grid)**.  
- Stored items are **visibly displayed under the glass surface**, adding a decorative and functional touch.
  ![ 2025-10-18 175238.jpg](https://s2.loli.net/2025/10/18/su2BZKPFeT8iED6.jpg)

  

### Skniro's Furniture 1.2.0  

**Supported Versions:** `1.20.1` / `1.20.4` / `1.21.1` / `1.21.4` / `1.21.6` / `1.21.7` / `1.21.8`  / ` 1.21.9`

####  Changes & Additions
- **Desk Lamp Model Update**  
  - Refined details and proportions for a more realistic look.  
  ![image3.png](https://s2.loli.net/2025/09/28/16SDg37iIHyMr2a.png)

- **New Bed Style**  
  - Added a brand-new bed design, suitable for both modern and classic interiors.  
  - Multiple color variants for flexible decoration.  
  ![image1.png](https://s2.loli.net/2025/09/28/TicX3BzqPG7eK9r.png)

- **Television Furniture**  
  - Introduced a TV block as a new decorative piece.  
  - Perfect for creating a complete living room setup with sofas, tables, and more.  
  ![image2.png](https://s2.loli.net/2025/09/28/FMgSXZuA9JGTkn5.png)

### Skniro's Furniture 1.1.2 

**Supported Versions:** `1.20.1` / `1.20.4` / `1.21.1` / `1.21.4` / `1.21.6` / `1.21.7` / `1.21.8`  

Fix some block not drop item.



### Skniro's Furniture 1.1.0

**Supported Versions:** `1.20.1` / `1.20.4` / `1.21.1` / `1.21.4` / `1.21.6` / `1.21.7`

**Sliding Door**

A functional sliding door that opens horizontally when activated. Can be paired with another sliding door to create a wide entrance. Great for compact or decorative builds.

<img src="https://s2.loli.net/2025/08/04/qoyt7NbP9FZEVlA.png" alt="2025-08-04_18.09.03.png" style="zoom: 15%;" />

<img src="https://s2.loli.net/2025/08/04/qdAEJKUYeOI215D.png" alt="2025-08-04_18.05.45.png" style="zoom:15%;" />

New door have many various, you can choice  you favorite wood and color types.

**Desk lamp**

Similar to the Ceiling Lamp, the Desk Lamp can be toggled on and off with a right-click. Its compact size makes it an ideal lighting option for desks and other small spaces.

<img src="https://s2.loli.net/2025/08/04/vrZxn1H2zgoNylk.png" alt="2025-08-04_18.06.35.png" style="zoom:15%;" />

<AdUnit />
<script setup>
import AdUnit from "../../../components/wikiad.vue";
</script>
