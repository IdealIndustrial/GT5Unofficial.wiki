# Огород на жёрдочках

## Бонусы от биомов

В игре все биомы имеют ряд признаков, описывающих температуру, природу, тип биома. Так, к примеру, биому Cold Taiga соответствуют признаки COLD, CONIFEROUS, FOREST, SNOWY. Всего используется 26 признаков: BEACH, COLD, CONIFEROUS, DEAD, DENSE, DRY, END, FOREST, HILLS, HOT, JUNGLE, MESA, MOUNTAIN, MUSHROOM, NETHER, OCEAN, PLAINS, RIVER, SANDY, SAVANNA, SNOWY, SPARSE, SPOOKY, SWAMP, WASTELAND, WET. Так как биомы могут называться по-разному, называться разными языками или иметь множество вариаций, удобно контролировать некоторые параметры через эти указанные признаки.

Влажность и питательность почвы привязаны к признакам биомов и имеют числовые значения. Эти числа называются бонусами влажности и питательности, соответственно. Они прописаны вручную:

|   | Бонус влажности | Бонус питательности |
| --- | --- | --- |
| JUNGLE | 7 | 10 |
| SWAMP | 10 | 10 |
| MUSHROOM | 5 | 5 |
| FOREST | 5 | 5 |
| RIVER | 10 | 2 |
| PLAINS | 2 | 0 |
| SAVANNA |  | -2 |
| HILLS |  | -5 |
| MOUNTAIN |  | -5 |
| WASTELAND |  | -8 |
| END |  | -10 |
| NETHER |  | -10 |
| DEAD |  | -10 |

Когда биом имеет несколько признаков из таблицы бонусов, бонусы не складываются, а берётся максимальное значение.

Например, биом JungleHills помечен тегами HOT, DENSE, WET, JUNGLE, HILLS. По таблице бонусов видим, что JUNGLE имеет бонус питательности +10 и HILLS имеет бонус питательности -5. Из этих двух чисел +10 и -5 конечным бонусом питательности почвы станет +10, как наибольшее.

Из-за бага в IC2 отрицательные бонусы не учитываются, и считается, что их нету. Потому огород будет расти одинаково, что на Луне, что в Пустыне, что в холодной тайге, что в океане.

| **Название биома**   | Бонус влажности | Бонус питательности |
| -------------------- | --------------- | ------------------- |
| asteroids            | 0               | 0                   |
| Beach                | 0               | 0                   |
| Birch Forest         | 5               | 5                   |
| Birch Forest Hills   | 5               | 5                   |
| Birch Forest Hills M | 0               | 0                   |
| Birch Forest M       | 0               | 0                   |
| Cold Beach           | 0               | 0                   |
| Cold Taiga           | 5               | 5                   |
| Cold Taiga Hills     | 5               | 5                   |
| Cold Taiga M         | 0               | 0                   |
| Deep Ocean           | 0               | 0                   |
| Desert               | 0               | 0                   |
| Desert M             | 2               | 0                   |
| DesertHills          | 0               | 0                   |
| Extreme Hills        | 0               | 0                   |
| Extreme Hills Edge   | 0               | 0                   |
| Extreme Hills M      | 0               | 0                   |
| Extreme Hills+       | 5               | 5                   |
| Extreme Hills+ M     | 0               | 0                   |
| Flower Forest        | 5               | 5                   |
| Forest               | 5               | 5                   |
| ForestHills          | 5               | 5                   |
| FrozenOcean          | 0               | 0                   |
| FrozenRiver          | 10              | 2                   |
| Hell                 | 0               | 0                   |
| Ice Mountains        | 0               | 0                   |
| Ice Plains           | 0               | 0                   |
| Ice Plains Spikes    | 0               | 0                   |
| Jungle               | 7               | 10                  |
| Jungle M             | 0               | 0                   |
| JungleEdge           | 7               | 10                  |
| JungleEdge M         | 0               | 0                   |
| JungleHills          | 7               | 10                  |
| marsFlat             | 0               | 0                   |
| Mega Spruce Taiga    | 5               | 5                   |
| Mega Spruce Taiga    | 5               | 5                   |
| Mega Taiga           | 5               | 5                   |
| Mega Taiga Hills     | 5               | 5                   |
| Mesa                 | 0               | 0                   |
| Mesa (Bryce)         | 2               | 0                   |
| Mesa Plateau         | 0               | 0                   |
| Mesa Plateau F       | 0               | 0                   |
| Mesa Plateau F M     | 5               | 5                   |
| Mesa Plateau M       | 2               | 0                   |
| moon                 | 0               | 0                   |
| MushroomIsland       | 5               | 5                   |
| MushroomIslandShore  | 5               | 5                   |
| Ocean                | 0               | 0                   |
| Plains               | 2               | 0                   |
| River                | 10              | 2                   |
| Roofed Forest        | 5               | 5                   |
| Roofed Forest M      | 0               | 0                   |
| Savanna              | 2               | 0                   |
| Savanna M            | 0               | 0                   |
| Savanna Plateau      | 2               | 0                   |
| Savanna Plateau M    | 0               | 0                   |
| Sky                  | 0               | 0                   |
| space                | 2               | 0                   |
| Stone Beach          | 0               | 0                   |
| Storage Cell         | 2               | 0                   |
| Sunflower Plains     | 2               | 0                   |
| Swampland            | 10              | 10                  |
| Swampland M          | 10              | 10                  |
| Taiga                | 5               | 5                   |
| Taiga M              | 0               | 0                   |
| TaigaHills           | 5               | 5                   |