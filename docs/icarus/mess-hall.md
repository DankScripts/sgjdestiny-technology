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

| | Block | Use |
|:-:|:--|:--|
| <img src="{{ '/assets/images/icarus/mess_hall_stove.png' | relative_url }}" alt="Mess Hall Field Range item model" width="96" height="96"> | Mess Hall Field Range | Works like a smoker: cooks uncooked field meals, heats assembled meals into hot meals, and cooks other food. |
| <img src="{{ '/assets/images/icarus/mess_hall_cooking_pot.png' | relative_url }}" alt="Mess Hall Stockpot item model" width="96" height="96"> | Mess Hall Stockpot | Works like a smoker, same as the Field Range. |
| <img src="{{ '/assets/images/icarus/mess_hall_pantry.png' | relative_url }}" alt="Mess Hall Pantry item model" width="96" height="96"> | Mess Hall Pantry | Barrel-style storage. |
| <img src="{{ '/assets/images/icarus/mess_hall_prep_counter.png' | relative_url }}" alt="Mess Hall Preparation Counter item model" width="96" height="96"> | Mess Hall Preparation Counter | Barrel-style storage. |
| <img src="{{ '/assets/images/icarus/mess_hall_dish_rack.png' | relative_url }}" alt="Mess Hall Dish Rack item model" width="96" height="96"> | Mess Hall Dish Rack | Barrel-style storage. |
| <img src="{{ '/assets/images/icarus/mess_hall_serving_counter.png' | relative_url }}" alt="Mess Hall Serving Counter item model" width="96" height="96"> | Mess Hall Serving Counter | Barrel-style storage with two pans under a glass canopy. Right-click with an empty hand to take one serving of the first food stored; sneak-right-click to open the storage. While it holds food, steam rises from its pans and two white heat lamps light them. |
| <img src="{{ '/assets/images/icarus/mess_food_warmer.png' | relative_url }}" alt="Mess Hall Steam Table item model" width="96" height="96"> | Mess Hall Steam Table | Four-section hot-food bar (see below). |

The steam-table preview shows one section; placing the item creates the full four-section assembly.

## Field meals

Every field meal is served on a **Reusable Military Mess Tray**. When you eat a meal, the empty tray goes into your own inventory (it replaces the meal in your hand, or drops at your feet if your inventory is full) so you can reuse it. There are two kinds: cooked meals and assembled meals.

### Cooked meals

Cooked meals start from raw ingredients:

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
| <img src="{{ '/assets/images/mess-hall/foods/field_steak_and_eggs.png' | relative_url }}" alt="Field Steak and Eggs" width="64" height="64"> | Field Steak and Eggs | egg, raw beef, potato, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_chicken_breakfast.png' | relative_url }}" alt="Field Chicken Breakfast" width="64" height="64"> | Field Chicken Breakfast | egg, raw chicken, potato, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_mutton_breakfast.png' | relative_url }}" alt="Field Mutton Breakfast" width="64" height="64"> | Field Mutton Breakfast | egg, raw mutton, potato, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_rabbit_breakfast.png' | relative_url }}" alt="Field Rabbit Breakfast" width="64" height="64"> | Field Rabbit Breakfast | egg, raw rabbit, potato, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_salmon_breakfast.png' | relative_url }}" alt="Field Salmon Breakfast" width="64" height="64"> | Field Salmon Breakfast | egg, raw salmon, potato, bread |
| <img src="{{ '/assets/images/mess-hall/foods/field_sweet_breakfast.png' | relative_url }}" alt="Field Sweet Breakfast" width="64" height="64"> | Field Sweet Breakfast | egg, wheat, sugar, sweet berries |

The raw porkchop in the Field Breakfast is the vanilla porkchop dropped by pigs. When cooked, the breakfast is served with sausage links.

### Assembled meals

Assembled meals are built from mess hall foods the cooks have already made, so they are ready to eat straight from the crafting grid. Craft them shapelessly from a mess tray and the three foods listed. Bowls from bowl sides are handed back.

**Hot meals:** put an assembled meal in a Field Range, Stockpot or smoker to heat it. It becomes a steaming **Hot** meal that also gives **Health Boost 3:00 and Regeneration 0:10** on top of its normal buffs. Heated meals stack separately from cold ones.

| | Meal | Craft: Mess Tray + |
|:-:|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/field_meatloaf_dinner.png' | relative_url }}" alt="Meatloaf Dinner" width="64" height="64"> | Meatloaf Dinner | Meatloaf, Mashed Potatoes and Gravy, Green Beans |
| <img src="{{ '/assets/images/mess-hall/foods/field_fried_chicken_dinner.png' | relative_url }}" alt="Fried Chicken Dinner" width="64" height="64"> | Fried Chicken Dinner | Fried Chicken, Mac and Cheese, Cornbread |
| <img src="{{ '/assets/images/mess-hall/foods/field_bbq_rib_plate.png' | relative_url }}" alt="BBQ Rib Plate" width="64" height="64"> | BBQ Rib Plate | BBQ Ribs, Corn on the Cob, Cornbread |
| <img src="{{ '/assets/images/mess-hall/foods/field_turkey_dinner.png' | relative_url }}" alt="Turkey Dinner" width="64" height="64"> | Turkey Dinner | Turkey Leg, Mashed Potatoes and Gravy, Green Beans |
| <img src="{{ '/assets/images/mess-hall/foods/field_biscuits_and_gravy_breakfast.png' | relative_url }}" alt="Biscuits and Gravy Breakfast" width="64" height="64"> | Biscuits and Gravy Breakfast | Biscuits and Gravy, Scrambled Eggs, Apple Cobbler |
| <img src="{{ '/assets/images/mess-hall/foods/field_cheeseburger_plate.png' | relative_url }}" alt="Cheeseburger Plate" width="64" height="64"> | Cheeseburger Plate | Cheeseburger, Corn on the Cob, Chocolate Pudding |
| <img src="{{ '/assets/images/mess-hall/foods/field_hot_dog_plate.png' | relative_url }}" alt="Hot Dog Plate" width="64" height="64"> | Hot Dog Plate | Hot Dog, Mac and Cheese, Green Beans |
| <img src="{{ '/assets/images/mess-hall/foods/field_pizza_plate.png' | relative_url }}" alt="Pizza Plate" width="64" height="64"> | Pizza Plate | Pizza Slice, Green Beans, SGC Blue Jello |
| <img src="{{ '/assets/images/mess-hall/foods/field_sgc_special.png' | relative_url }}" alt="SGC Commissary Special" width="64" height="64"> | SGC Commissary Special | Chicken on a Stick, Mac and Cheese, SGC Blue Jello |
| <img src="{{ '/assets/images/mess-hall/foods/field_pancake_breakfast.png' | relative_url }}" alt="Pancake Breakfast" width="64" height="64"> | Pancake Breakfast | Pancakes, Scrambled Eggs, 4 Bacon |
| <img src="{{ '/assets/images/mess-hall/foods/field_catfish_dinner.png' | relative_url }}" alt="Fried Catfish Dinner" width="64" height="64"> | Fried Catfish Dinner | Fried Catfish, Baked Beans, Cornbread |
| <img src="{{ '/assets/images/mess-hall/foods/field_tilapia_dinner.png' | relative_url }}" alt="Baked Tilapia Dinner" width="64" height="64"> | Baked Tilapia Dinner | Baked Tilapia, Glazed Carrots, Mashed Potatoes and Gravy |
| <img src="{{ '/assets/images/mess-hall/foods/field_grilled_pork_chop_dinner.png' | relative_url }}" alt="Grilled Pork Chop Dinner" width="64" height="64"> | Grilled Pork Chop Dinner | Grilled Pork Chop, Mashed Potatoes and Gravy, Glazed Carrots |
| <img src="{{ '/assets/images/mess-hall/foods/field_smothered_pork_chop_dinner.png' | relative_url }}" alt="Smothered Pork Chop Dinner" width="64" height="64"> | Smothered Pork Chop Dinner | Smothered Pork Chop, Mac and Cheese, Green Beans |
| <img src="{{ '/assets/images/mess-hall/foods/field_breaded_pork_chop_dinner.png' | relative_url }}" alt="Breaded Pork Chop Dinner" width="64" height="64"> | Breaded Pork Chop Dinner | Breaded Pork Chop, Baked Beans, Apple Cobbler |
| <img src="{{ '/assets/images/mess-hall/foods/field_sausage_pancake_breakfast.png' | relative_url }}" alt="Sausage and Pancake Breakfast" width="64" height="64"> | Sausage and Pancake Breakfast | Pancakes, Scrambled Eggs, 3 Sausage Links |
| <img src="{{ '/assets/images/mess-hall/foods/field_country_breakfast.png' | relative_url }}" alt="Country Breakfast" width="64" height="64"> | Country Breakfast | Biscuits and Gravy, Scrambled Eggs, 3 Sausage Links |
| <img src="{{ '/assets/images/mess-hall/foods/field_pork_chop_and_eggs.png' | relative_url }}" alt="Pork Chop and Eggs" width="64" height="64"> | Pork Chop and Eggs | Grilled Pork Chop, Scrambled Eggs, Cornbread |
| <img src="{{ '/assets/images/mess-hall/foods/field_hearty_breakfast.png' | relative_url }}" alt="Hearty Breakfast" width="64" height="64"> | Hearty Breakfast | Scrambled Eggs, 4 Bacon, 3 Sausage Links |

| <img src="{{ '/assets/images/mess-hall/foods/field_pancake_breakfast_hot.png' | relative_url }}" alt="Hot Pancake Breakfast" width="64" height="64"> <img src="{{ '/assets/images/mess-hall/foods/field_turkey_dinner_hot.png' | relative_url }}" alt="Hot Turkey Dinner" width="64" height="64"> | *Hot meals steam on the tray.* | |

### Sharing a meal

Hold a field meal, sneak and right-click in the air to empty the tray. You get the empty mess tray back plus the meal's individual foods, ready to hand to another player:

- **Assembled meals** give back the three foods they were made from (the Pancake Breakfast gives pancakes, scrambled eggs and 4 bacon).
- **Cooked meals** give back their cooked parts, for example the Field Chicken Dinner gives cooked chicken, a baked potato, a carrot and bread, and the Field Breakfast gives scrambled eggs, 3 sausage links, a baked potato and bread. The other field breakfasts give scrambled eggs, their cooked meat or fish, a baked potato and bread; the Field Sweet Breakfast gives scrambled eggs, bread and sweet berries. Stews lose their mushroom in the pot.

Unpacked foods are **shared portions**. They still fill hunger and saturation, but they give **no buffs**, and their tooltip says so. Shared portions don't count toward a tray's square meal bonus, and shared bowl dishes don't return another bowl because the bowl was already handed back when the meal was made. A hot meal loses its heat when unpacked.

## Trays

<img src="{{ '/assets/images/icarus/mess_tray.png' | relative_url }}" alt="Reusable Military Mess Tray item model" width="128" height="128">

Right-click the top of any solid block with an empty mess tray to set it down. **Sneak-right-click** to set down a cooked field meal or a loaded tray; a normal right-click eats it instead. Right-click a set-down tray with an empty hand to pick it up. It also drops if broken or if the block under it is removed.

Side dishes and buffet foods can be served onto an empty tray on a table, on the serving ledge or set down on a block. Right-click the tray with the food: each click adds one serving, filling the large compartment first and then the two small ones. Picking up the tray keeps its food, and its tooltip lists what is on it. Eating a loaded tray eats everything on it, gives each food's buffs and returns the empty tray.

{: .note }
A tray with all three compartments filled is a **square meal** and also gives Regeneration (0:10) and Absorption (1:00). Shared portions unpacked from a field meal don't count toward it.

## Dining furniture

| Mess Hall Table | Mess Hall Bench | Mess Hall Serving Ledge |
|:-:|:-:|:-:|
| <img src="{{ '/assets/images/icarus/mess_table.png' | relative_url }}" alt="Mess Hall Table item model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/mess_bench.png' | relative_url }}" alt="Mess Hall Bench item model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/mess_serving_ledge.png' | relative_url }}" alt="Mess Hall Serving Ledge item model" width="128" height="128"> |

**Mess Hall Table.** One item places a five-block-long tabletop with two pedestal supports; leave all five spaces clear. Each table has ten place settings, two per block. Right-click the appropriate half with an edible item or a mess tray to set it down; right-click with an empty main hand to take it back. Contents are saved with the world and drop when the table is removed.

**Mess Hall Bench.** Place bench sections alongside a table, facing it. Each section seats one player: right-click to sit and use the normal dismount key to stand. Meals can be eaten while seated.

**Mess Hall Serving Ledge.** A one-block-deep, three-block-wide stainless ledge whose top is flush with the top of the wall block it is attached to. Click a wall to place it: there must be room for all three sections and at least one solid wall block behind it. Each section holds one edible item or tray, like a table setting. Removing any section, or the last wall support, removes the ledge and drops its contents.

## Buffet

<img src="{{ '/assets/images/icarus/mess_buffet.png' | relative_url }}" alt="Mess Hall Buffet item model" width="128" height="128">

The item preview shows the base; the placed buffet also has a sneeze guard.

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
| Field Steak and Eggs | Strength 3:00, Resistance 3:00 |
| Field Chicken Breakfast | Slow Falling 3:00, Regeneration 0:10 |
| Field Mutton Breakfast | Health Boost 3:00, Haste 3:00 |
| Field Rabbit Breakfast | Jump Boost 3:00, Speed 3:00 |
| Field Salmon Breakfast | Water Breathing 3:00, Night Vision 3:00 |
| Field Sweet Breakfast | Speed 3:00, Luck 3:00 |
| Field Fish Dinner | Water Breathing 3:00, Regeneration 0:10 |
| Field Vegetable Stew | Health Boost 3:00, Regeneration 0:10 |
| Meatloaf Dinner | Resistance 3:00, Absorption 3:00 |
| Fried Chicken Dinner | Strength 3:00, Regeneration 0:10 |
| BBQ Rib Plate | Strength 3:00, Resistance 1:30 |
| Turkey Dinner | Absorption 3:00, Regeneration 0:20 |
| Biscuits and Gravy Breakfast | Resistance 3:00, Haste 3:00 |
| Cheeseburger Plate | Absorption 3:00, Strength 1:30 |
| Hot Dog Plate | Speed 3:00, Haste 1:30 |
| Pizza Plate | Haste 3:00, Night Vision 3:00 |
| SGC Commissary Special | Speed 3:00, Jump Boost 3:00, Resistance 1:30 |
| Pancake Breakfast | Speed 3:00, Absorption 1:30 |
| Fried Catfish Dinner | Water Breathing 3:00, Strength 1:30 |
| Baked Tilapia Dinner | Dolphin's Grace 3:00, Water Breathing 3:00 |
| Grilled Pork Chop Dinner | Resistance 3:00, Regeneration 0:10 |
| Smothered Pork Chop Dinner | Absorption 3:00, Resistance 1:30 |
| Breaded Pork Chop Dinner | Strength 3:00, Speed 1:30 |
| Sausage and Pancake Breakfast | Speed 3:00, Haste 1:30 |
| Country Breakfast | Resistance 3:00, Absorption 1:30 |
| Pork Chop and Eggs | Strength 3:00, Resistance 1:30 |
| Hearty Breakfast | Haste 3:00, Strength 1:30 |
| Destiny Space Deer Dinner | Strength 3:00, Regeneration 0:15 |
| Destiny Hydroponics Plate | Health Boost 3:00, Regeneration 0:10 |
| Any **Hot** assembled meal | + Health Boost 3:00, Regeneration 0:10 |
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
| Glazed Carrots | Night Vision 1:30 |
| Baked Beans | Absorption 0:45 |
| Fried Catfish | Water Breathing 1:00 |
| Baked Tilapia | Dolphin's Grace 0:45 |
| Grilled Pork Chop | Resistance 1:00 |
| Smothered Pork Chop | Absorption 1:15 |
| Breaded Pork Chop | Strength 1:00 |
| Space Deer Steak | Strength 1:00 |
| Mashed Alien Sweet Potato | Resistance 0:45 |
| Stewed Sour Tomatoes | Haste 0:45 |
| Chicken on a Stick | Resistance 0:15 |
| BBQ Ribs | Strength 0:20 |
| Turkey Leg | Regeneration 0:05 |
| Corn on the Cob | Night Vision 0:30 |
| Hot Dog | Speed 0:15 |
| Cheeseburger | Absorption 0:30 |
| Pizza Slice | Haste 0:30 |
| Dinner Roll | Regeneration 0:03 |
| Bacon | Haste 0:15 |
| Sausage Links | Speed 0:20 |
| Kiwi Fruit Slices | Speed 0:20 |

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
| <img src="{{ '/assets/images/mess-hall/foods/glazed_carrots.png' | relative_url }}" alt="Glazed Carrots" width="64" height="64"> | Glazed Carrots | bowl, 2 carrots, sugar | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/baked_beans.png' | relative_url }}" alt="Baked Beans" width="64" height="64"> | Baked Beans | bowl, 2 pumpkin seeds, beetroot, sugar | 1 |
| <img src="{{ '/assets/images/mess-hall/foods/fried_catfish.png' | relative_url }}" alt="Fried Catfish" width="64" height="64"> | Fried Catfish | cooked cod, wheat, egg | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/baked_tilapia.png' | relative_url }}" alt="Baked Tilapia" width="64" height="64"> | Baked Tilapia | cooked cod, 2 dried kelp | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/grilled_pork_chop.png' | relative_url }}" alt="Grilled Pork Chop" width="64" height="64"> | Grilled Pork Chop | 2 cooked porkchops, charcoal | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/smothered_pork_chop.png' | relative_url }}" alt="Smothered Pork Chop" width="64" height="64"> | Smothered Pork Chop | 2 cooked porkchops, brown mushroom, milk bucket | 2 |
| <img src="{{ '/assets/images/mess-hall/foods/breaded_pork_chop.png' | relative_url }}" alt="Breaded Pork Chop" width="64" height="64"> | Breaded Pork Chop | cooked porkchop, wheat, egg | 2 |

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
| <img src="{{ '/assets/images/mess-hall/foods/bacon.png' | relative_url }}" alt="Bacon" width="64" height="64"> | Bacon | cooked porkchop | 4 |
| <img src="{{ '/assets/images/mess-hall/foods/sausage_links.png' | relative_url }}" alt="Sausage Links" width="64" height="64"> | Sausage Links | cooked porkchop, sugar | 3 |

## Destiny galley

Destiny's crew lived on whatever they could grow in the hydroponics lab or bring back through the gate. These foods use only what the crew had on the show: the space deer from "The Hunt", plus the potato-like tubers, sour tomatoes and kiwi-like fruit from the hydroponics garden and alien planets. Earth Ration Packs stand in for the supplies that came through with the crew, and Brody's moonshine is still on the menu.

### Destiny meals

Both meals are assembled meals: craft them shapeless from a mess tray and three foods, eat them cold, or heat them in a Field Range or smoker for the hot bonus. Sneak + right-click in the air to unpack and share, like any other field meal.

| | Meal | Recipe |
|:-:|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/destiny_space_deer_dinner.png' | relative_url }}" alt="Destiny Space Deer Dinner" width="64" height="64"> | Destiny Space Deer Dinner | mess tray, Space Deer Steak, Mashed Alien Sweet Potato, Stewed Sour Tomatoes |
| <img src="{{ '/assets/images/mess-hall/foods/destiny_hydroponics_plate.png' | relative_url }}" alt="Destiny Hydroponics Plate" width="64" height="64"> | Destiny Hydroponics Plate | mess tray, Mashed Alien Sweet Potato, Stewed Sour Tomatoes, Kiwi Fruit Slices |

### Destiny foods

| | Food | How to get it |
|:-:|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/space_deer_steak.png' | relative_url }}" alt="Space Deer Steak" width="64" height="64"> | Space Deer Steak | Cook Raw Space Deer Meat in a furnace, smoker or campfire. |
| <img src="{{ '/assets/images/mess-hall/foods/mashed_alien_sweet_potato.png' | relative_url }}" alt="Mashed Alien Sweet Potato" width="64" height="64"> | Mashed Alien Sweet Potato | bowl, 3 Alien Sweet Potatoes (shapeless). Returns the bowl. |
| <img src="{{ '/assets/images/mess-hall/foods/stewed_sour_tomatoes.png' | relative_url }}" alt="Stewed Sour Tomatoes" width="64" height="64"> | Stewed Sour Tomatoes | bowl, 3 Sour Tomatoes (shapeless). Returns the bowl. |
| <img src="{{ '/assets/images/mess-hall/foods/kiwi_fruit_slices.png' | relative_url }}" alt="Kiwi Fruit Slices" width="64" height="64"> | Kiwi Fruit Slices | 1 Kiwi Fruit makes 2. Buffet food. |
| <img src="{{ '/assets/images/mess-hall/foods/earth_ration_pack.png' | relative_url }}" alt="Earth Ration Pack" width="64" height="64"> | Earth Ration Pack | paper and any 2 Icarus mess hall side dishes or buffet foods (shapeless). Restores 7 hunger, stacks to 16. |
| <img src="{{ '/assets/images/mess-hall/foods/brodys_moonshine.png' | relative_url }}" alt="Brody's Moonshine" width="64" height="64"> | Brody's Moonshine | glass bottle, 2 Alien Sweet Potatoes, sugar (shapeless). Drink it to cure poison (with 10 seconds of nausea), or right-click another player or mob to disinfect them: cures poison and gives Regeneration for 5 seconds. Either way the bottle is used up and you get the empty glass bottle back. |

### Ingredients and crops

| | Item | Source |
|:-:|:--|:--|
| <img src="{{ '/assets/images/mess-hall/foods/raw_space_deer_meat.png' | relative_url }}" alt="Raw Space Deer Meat" width="64" height="64"> | Raw Space Deer Meat | Dropped by Space Deer on the [Forest Planet]({{ '/guides/hunt-planet.html' | relative_url }}) (cooked if it was on fire). |
| <img src="{{ '/assets/images/mess-hall/foods/alien_sweet_potato.png' | relative_url }}" alt="Alien Sweet Potato" width="64" height="64"> | Alien Sweet Potato | Grows wild on the Jungle Planet. Plant it on farmland, dirt or a Destiny Hydroponics Tray. |
| <img src="{{ '/assets/images/mess-hall/foods/sour_tomato.png' | relative_url }}" alt="Sour Tomato" width="64" height="64"> | Sour Tomato | Harvest a fully grown sour tomato crop. |
| <img src="{{ '/assets/images/mess-hall/foods/sour_tomato_seeds.png' | relative_url }}" alt="Sour Tomato Seeds" width="64" height="64"> | Sour Tomato Seeds | wheat seeds, beetroot seeds, bone meal makes 2 (shapeless); mature crops drop more. Plant on farmland or a hydroponics tray. |
| <img src="{{ '/assets/images/mess-hall/foods/kiwi_fruit.png' | relative_url }}" alt="Kiwi Fruit" width="64" height="64"> | Kiwi Fruit | Wild Kiwi Fruit Bushes grow on Eden. Right-click a fruiting bush to pick it, and plant the fruit to grow a new bush. Unlike sweet berries, the bush has no thorns. |

<img src="{{ '/assets/images/icarus/destiny_hydroponics_tray.png' | relative_url }}" alt="Destiny Hydroponics Tray item model" width="128" height="128">

**Destiny Hydroponics Tray** (×2): `I D I` / `I W I` where `I` = iron ingot, `D` = dirt and `W` = water bucket. It is always hydrated, so alien sweet potatoes, sour tomatoes and kiwi bushes grow on it without water nearby.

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
| Mess Hall Serving Counter (dev.60+) | glass pane, `I`, glass pane / `I`, barrel, `I` / `I _ I` |

{: .warning }
In dev.59 the Serving Counter instead uses the Pantry's pattern. A standard crafting table cannot distinguish those two recipes; use the creative tab for the item you cannot obtain, or update to dev.60 or later.
