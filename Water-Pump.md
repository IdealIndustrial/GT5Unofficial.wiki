# Water Pump (водяной насос)
Позволяет получать воду из природных водоемов не уничтожая блоки воды. Может работать с реками, озерами (биомы River, FrozenRiver), добывая пресную воду, и с океанами (биомы Ocean, Deep Ocean, FrozenOcean), получая соленую воду.<br>

<img src="https://raw.githubusercontent.com/IdealIndustrial/IdealIndustrial.github.io/main/wiki/water-pump.jpg" alt="Water Pump Image" width="500"/>  

Имеет 6 тиров: паровой + 5 электрических LV - IV. Самый примитивный вариант доступен с появлением первой бронзы и питается паром. Каждому такому насосу для эффективной работы требуется определенная область водоема (проверяется расстояние до соседнего насоса и свободная площадь поверхности водоема). С ростом тира растет скорость получения воды, а также минимально необходимая свободная зона водоема. Каждую игровую неделю Water Pump теряет эффективность (она становится 0.99 от предыдущей). Клик вантузом (Plunger) восстанавливает эффективность. Если две помпы находятся в радиусах работы друг друга, то они обе снижают эффективность и работают как одна.<br><br>

## Сборка Water Pump
Для постройки водяной помпы нужны сам контроллер, внутренняя труба для соединения контроллера с блоком Output Hatch, внешние трубы для закачивания жидкостей, Pump Intake, Input Hatch (для примитивной) или Energy Hatch (для электрической), Output Hatch. Сначала ставится помпа, сверху внутренняя труба, сбоку от трубы - Output Hatch, далее к выходу контроллера ставится внешняя труба и, если нужно, добавляются ещё трубы, чтобы конечная труба оказалась в биоме River, FrozenRiver, Ocean, Deep Ocean или FrozenOcean. Под трубу устанавливается Pump Intake, он должен находиться в воде. Заключительным шагом ставится принимающий Hatch. В процессе закачки внешние трубы не сразу отдают воду, а сначала заполняют свой объём, и только тогда, когда вода дойдёт таким образом до контроллера, вода начнёт появляться в Output Hatch'е.

|   | Primitive Water Pump | Electric Water Pump | Advanced Electric Water Pump | Advanced Electric Water Pump II | Advanced Electric Water Pump III | Advanced Electric Water Pump IV |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Внутренняя труба | Bronze Fluid Pipe | Bronze Fluid Pipe | Steel Fluid Pipe | Stainless Steel Fluid Pipe | Titanium Fluid Pipe | Tungstensteel Fluid Pipe |
| Pump Intake | Primitive Pump Intake | Simple Pump Intake | Advanced Pump Intake | Advanced Pump Intake II | Advanced Pump Intake III | Advanced Pump Intake IV |
| Принимающий Hatch | любой Input Hatch | LV Energy Hatch | MV Energy Hatch | HV Energy Hatch | EV Energy Hatch | IV Energy Hatch |
| Потребление, еу/т | пар 10 л/т | 4 | 16 | 64 | 256 | 1024 |
| Закачивает воды, л/с | 125 | 500 | 1000 | 2000 | 4000 | 8000 |
| Максимальное число внешних труб | 10 | 14 | 18 | 22 | 26 | 30 |
| Блоков воды требуется | 128 | 160 | 192 | 224 | 256 | 288 |
| в радиусе, блоков | 18 | 20 | 24 | 28 | 32 | 36 |

Примечание. Внешние трубы нужно подбирать такие, чтобы они могли пропускать через себя указанный объём жидкости в секунду. Иначе конструкция не соберётся.