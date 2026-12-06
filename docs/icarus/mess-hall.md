---
layout: default
title: Mess Hall
parent: Icarus Base
nav_order: 5
---

# Mess Hall

{: .warning }
In development. Available only in the NeoForge 1.21.1 development builds.

Furnish a USAF-style galley and dining hall: cook field meals on trays, stock steam tables and buffets, and serve side dishes and finger foods that give buffs. Every mess hall block and food is in the Destiny Technology creative tab and can be found in creative search with **mess hall** or **destiny**.

## Kitchen equipment

| Block | Use |
|:--|:--|
| Mess Hall Field Range | Works like a smoker: cooks uncooked field meals and other food. |
| Mess Hall Stockpot | Works like a smoker, same as the Field Range. |
| Mess Hall Pantry | Barrel-style storage. |
| Mess Hall Preparation Counter | Barrel-style storage. |
| Mess Hall Dish Rack | Barrel-style storage. |
| Mess Hall Serving Counter | Barrel-style storage with two pans under a glass canopy. Right-click with an empty hand to take one serving of the first food stored; sneak-right-click to open the storage. While it holds food, steam rises from its pans and two white heat lamps light them. |
| Mess Hall Steam Table | Four-section hot-food bar (see below). |

## Field meals

Field meals are cooked on a **Reusable Military Mess Tray**:

1. Craft an uncooked meal (shapeless) from a mess tray and its raw ingredients.
2. Cook it in a Field Range, Stockpot or ordinary smoker.
3. Eat it for its buffs. The empty tray is returned.

| | Meal | Craft: Mess Tray + |
|:-:|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/field_chicken_dinner.png' | relative_url }}" alt="Field Chicken Dinner" width="64" height="64"> | Field Chicken Dinner | raw chicken, potato, carrot, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_beef_stew.png' | relative_url }}" alt="Field Beef Stew" width="64" height="64"> | Field Beef Stew | raw beef, potato, carrot, brown mushroom |
| <img src="{{ '/assets/images/mess-hall/foods/field_fish_dinner.png' | relative_url }}" alt="Field Fish Dinner" width="64" height="64"> | Field Fish Dinner | raw cod, potato, dried kelp, carrot |
| <img src="{{ '/assets/images/mess-hall/foods/field_vegetable_stew.png' | relative_url }}" alt="Field Vegetable Stew" width="64" height="64"> | Field Vegetable Stew | beetroot, potato, carrot, brown mushroom |
| <img src="{{ '/assets/images/mess-hall/foods/field_breakfast.png' | relative_url }}" alt="Field Breakfast" width="64" height="64"> | Field Breakfast | egg, raw porkchop, potato, bread |

## Trays

Right-click the top of any solid block with an empty mess tray to set it down. **Sneak-right-click** to set down a cooked field meal or a loaded tray; a normal right-click eats it instead. Right-click a set-down tray with an empty hand to pick it up. It also drops if broken or if the block under it is removed.

Side dishes and buffet foods can be served onto an empty tray on a table, on the serving ledge or set down on a block. Right-click the tray with the food: each click adds one serving, filling the large compartment first and then the two small ones. Picking up the tray keeps its food, and its tooltip lists what is on it. Eating a loaded tray eats everything on it, gives each food's buffs and returns the empty tray.

{: .note }
A tray with all three compartments filled is a **square meal** and also gives Regeneration (0:10) and Absorption (1:00).

## Dining furniture

**Mess Hall Table.** One item places a five-block-long tabletop with two pedestal supports; leave all five spaces clear. Each table has ten place settings, two per block. Right-click the appropriate half with an edible item or a mess tray to set it down; right-click with an empty main hand to take it back. Contents are saved with the world and drop when the table is removed.

**Mess Hall Bench.** Place bench sections alongside a table, facing it. Each section seats one player: right-click to sit and use the normal dismount key to stand. Meals can be eaten while seated.

**Mess Hall Serving Ledge.** A one-block-deep, three-block-wide stainless ledge whose top is flush with the top of the wall block it is attached to. Click a wall to place it: there must be room for all three sections and at least one solid wall block behind it. Each section holds one edible item or tray, like a table setting. Removing any section, or the last wall support, removes the ledge and drops its contents.

## Buffet

Each **Mess Hall Buffet** section is two blocks tall and needs an empty block above it. Line sections up for a longer serving line. Each section has its own stock, shown in its two pans.

- Right-click with food to add the stack in your hand.
- Right-click a pan with an empty hand to take one serving of the food shown in it.
- Sneak-right-click with an empty hand, or right-click an empty buffet, to open the full stock.

Two white heat lamps under the sneeze guard switch on while the buffet holds food, and steam rises from each pan that holds food.

## Steam table

The **Mess Hall Steam Table** is a four-block hot-food bar with a water bath, four pans, a glass sneeze guard and red heat lamps. Place it facing where diners will stand; all four spaces and the blocks above them must be clear. Removing any section removes the whole table and drops each pan's contents.

Each pan holds one kind of food, up to that food's normal stack size. Right-click a pan with food to add the stack in your hand. Right-click it with anything else to take one serving, or sneak-right-click with an empty hand to take the whole pan. Side dishes fill the pan with matching food that rises and falls with the amount stocked. Steam rises while a pan holds food; the red heat lamps stay on.

{: .note }
With **Jade** installed, looking at a steam table or buffet pan shows the food in it and how much is left.

## Food buffs

Every mess hall food gives buffs, listed in its tooltip. Field meals give the strongest and longest buffs, side dishes medium ones and buffet foods short, light ones.

| Food | Buffs |
|:--|:--|
| Field Chicken Dinner | Regeneration 0:15, Absorption 3:00 |
| Field Beef Stew | Resistance 3:00, Regeneration 0:10 |
| Field Breakfast | Speed 3:00, Haste 3:00 |
| Field Fish Dinner | Water Breathing 3:00, Regeneration 0:10 |
| Field Vegetable Stew | Health Boost 3:00, Regeneration 0:10 |
| Mashed Potatoes and Gravy | Absorption 1:30 |
| Green Beans | Regeneration 0:08 |
| Mac and Cheese | Absorption 1:00 |
| Cornbread | Haste 1:00 |
| Meatloaf | Resistance 1:30 |
| Fried Chicken | Strength 0:45 |
| Scrambled Eggs | Haste 1:30 |
| Biscuits and Gravy | Resistance 1:00 |
| Apple Cobbler | Regeneration 0:06 |
| Chocolate Pudding | Speed 0:45 |
| Pancakes | Speed 1:30 |
| SGC Blue Jello | Speed 1:00, Jump Boost 1:00 |
| Chicken on a Stick | Resistance 0:15 |
| BBQ Ribs | Strength 0:20 |
| Turkey Leg | Regeneration 0:05 |
| Corn on the Cob | Night Vision 0:30 |
| Hot Dog | Speed 0:15 |
| Cheeseburger | Absorption 0:30 |
| Pizza Slice | Haste 0:30 |
| Dinner Roll | Regeneration 0:03 |

## Side dishes

All recipes are shapeless. Bowl dishes stack to 16 and return the bowl when eaten.

| | Dish | Recipe | Makes |
|:-:|:--|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/mashed_potatoes_and_gravy.png' | relative_url }}" alt="Mashed Potatoes and Gravy" width="64" height="64"> | Mashed Potatoes and Gravy | bowl, 2 baked potatoes, milk bucket, brown mushroom | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/green_beans.png' | relative_url }}" alt="Green Beans" width="64" height="64"> | Green Beans | bowl, 3 dried kelp | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/mac_and_cheese.png' | relative_url }}" alt="Mac and Cheese" width="64" height="64"> | Mac and Cheese | bowl, wheat, egg, milk bucket | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/cornbread.png' | relative_url }}" alt="Cornbread" width="64" height="64"> | Cornbread | 2 wheat, egg, sugar | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/meatloaf.png' | relative_url }}" alt="Meatloaf" width="64" height="64"> | Meatloaf | cooked beef, bread, egg, beetroot | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/fried_chicken.png' | relative_url }}" alt="Fried Chicken" width="64" height="64"> | Fried Chicken | cooked chicken, wheat, egg | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/scrambled_eggs.png' | relative_url }}" alt="Scrambled Eggs" width="64" height="64"> | Scrambled Eggs | cook an egg in a smoker, furnace or campfire | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/biscuits_and_gravy.png' | relative_url }}" alt="Biscuits and Gravy" width="64" height="64"> | Biscuits and Gravy | bowl, bread, cooked porkchop, milk bucket | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/apple_cobbler.png' | relative_url }}" alt="Apple Cobbler" width="64" height="64"> | Apple Cobbler | bowl, 2 apples, sugar, wheat | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/chocolate_pudding.png' | relative_url }}" alt="Chocolate Pudding" width="64" height="64"> | Chocolate Pudding | bowl, cocoa beans, sugar, milk bucket | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/pancakes.png' | relative_url }}" alt="Pancakes" width="64" height="64"> | Pancakes | wheat, egg, milk bucket, honey bottle | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/blue_jello.png' | relative_url }}" alt="SGC Blue Jello" width="64" height="64"> | SGC Blue Jello | bowl, slime ball, sugar, blue dye | 1 |

## Buffet foods

All recipes are shapeless.

| | Food | Recipe | Makes |
|:-:|:--|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/chicken_on_a_stick.png' | relative_url }}" alt="Chicken on a Stick" width="64" height="64"> | Chicken on a Stick | stick, cooked chicken | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/bbq_ribs.png' | relative_url }}" alt="BBQ Ribs" width="64" height="64"> | BBQ Ribs | 2 cooked porkchops, sugar, beetroot | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/turkey_leg.png' | relative_url }}" alt="Turkey Leg" width="64" height="64"> | Turkey Leg | cooked chicken, bone | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/corn_on_the_cob.png' | relative_url }}" alt="Corn on the Cob" width="64" height="64"> | Corn on the Cob | 2 wheat, yellow dye | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/hot_dog.png' | relative_url }}" alt="Hot Dog" width="64" height="64"> | Hot Dog | bread, cooked porkchop | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/cheeseburger.png' | relative_url }}" alt="Cheeseburger" width="64" height="64"> | Cheeseburger | bread, cooked beef, dried kelp, milk bucket | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/pizza_slice.png' | relative_url }}" alt="Pizza Slice" width="64" height="64"> | Pizza Slice | bread, beetroot, cooked porkchop, milk bucket | 4 |
| <img src="{{ '/assets/images/mess-hall/foods/dinner_roll.png' | relative_url }}" alt="Dinner Roll" width="64" height="64"> | Dinner Roll | 2 wheat, milk bucket | 4 |

## Furniture recipes

`I` = iron ingot, `N` = iron nugget, `_` = empty slot. Rows are top to bottom.

| Item | Recipe |
|:--|:--|
| Reusable Military Mess Tray (×6) | `N _ N` / `I I I` |
| Mess Hall Table | `I I I` / `_ I _` / `_ I _` |
| Mess Hall Bench (×2) | `I I I` / `N _ N` |
| Mess Hall Serving Ledge | `I I I` / iron block, `_`, iron block |
| Mess Hall Buffet | glass pane, `I`, glass pane / `I`, chest, `I` / `I I I` |
| Mess Hall Steam Table | glass pane, redstone lamp, glass pane / `I`, cauldron, `I` / `I I I` |
| Mess Hall Field Range | `I I I` / `I`, smoker, `I` / `I _ I` |
| Mess Hall Stockpot | `I I I` / `I`, cauldron, `I` / `I _ I` |
| Mess Hall Preparation Counter | `I I I` / `I`, crafting table, `I` / `I _ I` |
| Mess Hall Dish Rack | `I I I` / `I`, bowl, `I` / `I _ I` |
| Mess Hall Pantry | `I I I` / `I`, barrel, `I` / `I _ I` |
| Mess Hall Serving Counter | `I I I` / `I`, barrel, `I` / `I _ I` |
