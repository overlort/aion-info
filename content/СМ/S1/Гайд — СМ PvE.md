---
publish: true
title: Гайд — СМ PvE
tags:
  - игры
  - гайд
  - spiritmaster
  - pve
type: заметка
updated: 2026-11-27
---

# Гайд — СМ PvE

> [!info] Что это и источники
> Сводный PvE-гайд по Спиритмастеру (Заклинателю) на актуальной мете глобала (конец ноября 2026, с учётом 5-го слота стигм из [[Новости — Tico Direct (ноябрь 2026)|патча 25 ноября]]). Применимо к: [[Персонажи|Higgs]]. Арканы — в [[Арканы — СМ]].
> **Источники:** описания скиллов и специализаций — базы `shugo.gg`, `aion2codex.com`, `metabot.gg`; макрос, ротация и стигмы — комьюнити-гайды `Grobs` ([базовый](https://www.youtube.com/watch?v=7QobCuAp-FI), [продвинутый](https://www.youtube.com/watch?v=lfD_yqkZuOs)), `Hemi` ([5-я стигма](https://www.youtube.com/watch?v=kCm3rc56-fE)), `Kynzo` и сводки агрегаторов (`Fextralife`, `Mobalytics`, `Odealo`, Reddit).

## Суть класса

- В PvE СМ играет от **постоянного присутствия духа**, **аптайма дотов** и быстрой прокрутки стихий под **![[elemental-fusion.webp|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>** + **![[combustion.webp|22]] <abbr title="Воспламенение">Combustion</abbr>**.
- Каждое действие призванных духов копит заряды **Four Elements** (4 стихии). На 4 зарядах разряжаешь **![[elemental-fusion.webp|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>** — это главный бурст-скилл.
- Основным «полевым» духом между циклами оставляют **![[summon-fire-spirit.webp|22]] <abbr title="Призыв: Дух огня">Summon: Fire Spirit</abbr>** (максимальный постоянный урон по боссу), а под бурст-окно держат **![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Summon: Ancient Spirit</abbr>**.

## Статы (приоритет PvE)

1. **<abbr title="АТК">Attack</abbr>** — основа всего: от атаки растут прямые касты, доты и урон духов.
2. **<abbr title="Меткость">Accuracy</abbr>** (до капа босса) — без неё промахи режут криты и сбивают аптайм дотов.
3. **<abbr title="Сокращение времени перезарядки">Cooldown Reduction</abbr> (CDR)** и **<abbr title="СКР боя">Combat Speed</abbr>** — ускоряют цикл прокрутки духов и откаты ![[combustion.webp|22]] <abbr title="Воспламенение">Combustion</abbr> / стигм.
4. **<abbr title="Крит. удар">Critical Hit</abbr>** — добираем с Компаса/доски/шмота после меткости.

## Приоритет скиллов

| Цель | Скиллы | Зачем |
| --- | --- | --- |
| **+20** | **![[elemental-fusion.webp\|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>**, **![[combustion.webp\|22]] <abbr title="Воспламенение">Combustion</abbr>** | Главные источники урона. На 16: ![[combustion.webp\|22]] <abbr title="Воспламенение">Combustion</abbr> открывает цепь **Ashy Call**; ![[elemental-fusion.webp\|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr> получает 25% шанс мгновенно вернуть 4 стихии |
| **+16** | ![[summon-fire-spirit.webp\|22]] <abbr title="Призыв: Дух огня">Summon: Fire Spirit</abbr>, ![[jointstrike-curse.webp\|22]] <abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr>, ![[dimensional-control.webp\|22]] <abbr title="Повелитель пространства">Dimensional Control</abbr>, ![[summon-water-spirit.webp\|22]] <abbr title="Призыв: Дух воды">Summon: Water Spirit</abbr> | Дух воды на 16 даёт +20% статов духу; ![[dimensional-control.webp\|22]] <abbr title="Повелитель пространства">Dimensional Control</abbr> сам прокает от атак духа и регенит ману |
| **+12** | ![[cold-shock.webp\|22]] <abbr title="Шоковая заморозка">Cold Shock</abbr> | Базовая цепь автоатак: держит MP и настакивает бафф Earth Tremor Attack |
| **Не качать** | ![[souls-cry.webp\|22]] <abbr title="Вопль души">Soul's Cry</abbr>, ![[rapid-scattershot.webp\|22]] <abbr title="Беспорядочный огонь">Rapid Scattershot</abbr>, ![[summon-wind-spirit.webp\|22]] <abbr title="Призыв: Дух воздуха">Summon: Wind Spirit</abbr> | ![[souls-cry.webp\|22]] <abbr title="Вопль души">Soul's Cry</abbr> вешает Fear и разгоняет мобов по данжу (ломает пулы танка); остальные два выпадают из оптимальной ротации |

### Заметки по специализациям

> [!note] Про номера кнопок в клиенте
> В этом конспекте зафиксированы приоритеты по эффектам из гайдов (номера позиций 1–5 в окне специализаций сверь по подсказкам в игре).

- **![[elemental-fusion.webp|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>:**
  - Варианты: **1** — AoE; **2** — доп. урон через 3 с; **3** — +10 All Element Boost при попадании; **4** (с 12) — Charge до +200% урона; **5** (с 16) — 25% шанс вернуть Four Elements.
  - **На 16:** **2, 5** (под соло-босса и макрос: скилл остаётся мгновенным, на треш/AoE меняешь 2 на **1**). **На 20:** **2, 3, 5** (или **2, 4, 5**, если жмёшь Fusion руками и готов стоять заряжать). До 16 — **2, 3**.
- **![[combustion.webp|22]] <abbr title="Воспламенение">Combustion</abbr>:**
  - Варианты: **1** — −20% MP; **2** — до +12% урона при меньшем числе целей (соло-босс); **3** — +100 меткости скилла; **4** (с 12) — +20% скорости каста; **5** (с 16) — цепной скилл **Ashy Call**.
  - **На 16:** **2, 5** (макс. урон в босса + цепь; если хочется быстрее анимацию в макросе — **4, 5**). **На 20:** **2, 4, 5**. До 16 — **2, 4**.
- **![[jointstrike-curse.webp|22]] <abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr>:** длительность (+2 с) и сокращение перезарядки ради 100% аптайма дота.
- **![[dimensional-control.webp|22]] <abbr title="Повелитель пространства">Dimensional Control</abbr>:** прокает от скиллов духа, регенит MP и замедляет (опционально мульти-хит / стяжка по ситуации).

## Пассивки

1. **![[element-unification.webp|22]] <abbr title="Слияние стихий">Element Unification</abbr>** и **![[spirit-strike.webp|22]] <abbr title="Удар элемента">Spirit Strike</abbr>** — в максимум первыми (прямой +% PvE-урона тебе и духам).
2. **![[consecutive-countercurrent.webp|22]] <abbr title="Обратный поток">Consecutive Countercurrent</abbr>** и **![[corrode.webp|22]] <abbr title="Порча">Corrode</abbr>** — множитель урона по целям, на которых висят твои доты.
3. **![[spirits-descent.webp|22]] <abbr title="Пришествие духа">Spirit's Descent</abbr>** (доп. прок урона после призыва: 10 с, а при Древнем духе — 30 с) и **![[mental-focus.webp|22]] <abbr title="Чистый разум">Mental Focus</abbr>**.
4. **![[spirit-revitalization.webp|22]] <abbr title="Оживление духа">Spirit Revitalization</abbr>** и **![[spirit-communion.webp|22]] <abbr title="Духовное единство">Spirit Communion</abbr>** — откат призыва духов и автоподхил духа при падении HP ≤ 50%.
5. **Остаток / защита:** ![[spirit-protection.webp|22]] <abbr title="Защита стихии">Spirit Protection</abbr>, ![[revitalization-contract.webp|22]] <abbr title="Контракт оживления">Revitalization Contract</abbr> (если не хватает выживаемости на освоении).

## Стигмы (5 слотов)

### Базовые 4 слота (основа PvE)

1. **![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Summon: Ancient Spirit</abbr>** — **приоритет №1** по прокачке: на 15 снижает цикл с 7 до 5 автоатак, на 20 даёт **+20% базовых статов духа**.
2. **![[enhance-spirits-benediction.webp|22]] <abbr title="Усиление: Благословение духа">Enhance: Spirit's Benediction</abbr>** — главный бурст-бафф урона духа.
3. **![[flame-blessing.webp|22]] <abbr title="Благословение пламени">Flame Blessing</abbr>** — бафф огненного урона; на 20 вдвое режет внутренний кд проков.
4. **![[jointstrike-corrode.webp|22]] <abbr title="Кооперация: Разложение">Jointstrike: Corrode</abbr>** — дот + усиление урона духа по боссу (на 20 длительность +10 с).

### 5-й слот (открыт с 25.11.2026)

- **В данжи и рейды (урон + стаггер):** **![[jointstrike-destructive-attack.webp|22]] <abbr title="Кооперация: Наступление погибели">Jointstrike: Destructive Attack</abbr>** — сильный урон по шкале стаггера и бурст; на 20 уровне первое попадание сбрасывает кд ![[jointstrike-curse.webp|22]] <abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr> и ![[jointstrike-corrode.webp|22]] <abbr title="Кооперация: Разложение">Jointstrike: Corrode</abbr>.
- **Для соло-фарма / сустейна:** **![[siphon.webp|22]] <abbr title="Поглощение">Siphon</abbr>** (в мире можно также ставить вместо ![[flame-blessing.webp|22]] <abbr title="Благословение пламени">Flame Blessing</abbr>).
- **Не брать в PvE:** ![[command-proxy.webp|22]] <abbr title="Свиток приказа: Жертва духа">Command: Proxy</abbr>, ![[kaisinels-power.webp|22]] <abbr title="Сила Кайсинеля">Kaisinel's Power</abbr> (PvP-утилити), ![[cry-of-terror.webp|22]] <abbr title="Крик ужаса">Cry of Terror</abbr> (Fear).

## Макрос и ротация

> [!tip] Главное правило макроса
> Селф-баффы (**![[enhance-spirits-benediction.webp|22]] <abbr title="Усиление: Благословение духа">Spirit's Benediction</abbr>** и **![[flame-blessing.webp|22]] <abbr title="Благословение пламени">Flame Blessing</abbr>**) в автоматический макрос **не кладём** — нажимаем руками перед пулом и под окно **![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Ancient Spirit</abbr>** / брейк.

### Опенер (пул босса)

1. Руками: **![[enhance-spirits-benediction.webp|22]] <abbr title="Усиление: Благословение духа">Spirit's Benediction</abbr>** + **![[flame-blessing.webp|22]] <abbr title="Благословение пламени">Flame Blessing</abbr>**.
2. Призвать **![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Summon: Ancient Spirit</abbr>**.
3. Навесить дебаффы: **![[jointstrike-corrode.webp|22]] <abbr title="Кооперация: Разложение">Jointstrike: Corrode</abbr>** → **![[jointstrike-curse.webp|22]] <abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr>**.
4. Между кастами вплетать **![[cold-shock.webp|22]] <abbr title="Шоковая заморозка">Cold Shock</abbr>** (автоатаки на ману и стаки).

### Схема макросов (2 ряда)

| Ряд | Назначение | Последовательность |
| --- | --- | --- |
| **Макрос 1** | Доты, прок, бурст | ![[jointstrike-corrode.webp\|22]] <abbr title="Кооперация: Разложение">Jointstrike: Corrode</abbr> → ![[jointstrike-curse.webp\|22]] <abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr> → ![[dimensional-control.webp\|22]] <abbr title="Повелитель пространства">Dimensional Control</abbr> → ![[combustion.webp\|22]] <abbr title="Воспламенение">Combustion</abbr> |
| **Макрос 2** | Прокрутка стихий и Fusion | ![[elemental-fusion.webp\|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr> → ![[summon-water-spirit.webp\|22]] <abbr title="Призыв: Дух воды">Summon: Water Spirit</abbr> → ![[summon-earth-spirit.webp\|22]] <abbr title="Призыв: Дух земли">Summon: Earth Spirit</abbr> → ![[summon-fire-spirit.webp\|22]] <abbr title="Призыв: Дух огня">Summon: Fire Spirit</abbr> |

- Крутишь духов через макрос 2, чтобы быстро набивать **Four Elements** и сливать их в **![[elemental-fusion.webp|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>**, оставляя **![[summon-fire-spirit.webp|22]] <abbr title="Призыв: Дух огня">Fire Spirit</abbr>** последним на поле.
- **![[jointstrike-destructive-attack.webp|22]] <abbr title="Кооперация: Наступление погибели">Jointstrike: Destructive Attack</abbr>** держи под стаггер-бар босса или для сброса кд ![[jointstrike-curse.webp|22]] <abbr title="Кооперация: Проклятие">Curse</abbr> / ![[corrode.webp|22]] <abbr title="Кооперация: Разложение">Corrode</abbr>.

См. также: [[Персонажи]], [[Арканы — СМ]], [[Глоссарий]]
