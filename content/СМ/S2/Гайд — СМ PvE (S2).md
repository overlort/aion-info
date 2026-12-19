---
publish: true
title: Гайд — СМ PvE (S2)
tags:
  - игры
  - гайд
  - spiritmaster
  - pve
  - season2
source:
  - https://www.youtube.com/watch?v=suFBgARIGBE
  - https://guidemmo.com/guide-spirit-master-aion-2/
type: заметка
updated: 2026-12-20
---

# Гайд — СМ PvE (Season 2)

> [!warning] Предварительно / Тест
> Черновой разбор под **Season 2 (16.12.2026)** по [гайду мейнера СМа IruMinaTi](https://www.youtube.com/watch?v=suFBgARIGBE) ([текстовая версия](https://guidemmo.com/guide-spirit-master-aion-2/)) с проверкой по официальному патчноуту от 16 декабря.
> **Про макрос (спорный момент):** у IruMinaTi сам макрос ещё в тесте (он пробует выносить `Dimensional Control`, баффы и `Rapid Scattershot` из макроса), но по опыту мейнеров-СМов при выносе части кнопок могут ехать тайминги и проседать ДПС по сравнению со старой схемой полного макроса. Оба варианта оставлены ниже для проверки на кукле.
> Применимо к: [[Персонажи|Higgs]]. Арканы — в [[Арканы — СМ]].

## Ключевые изменения Season 2 (16.12.2026)

- **![[spirits-descent.webp|22]] <abbr title="Пришествие духа">Spirit's Descent</abbr> стал ключевой пассивкой (Tier 1):** теперь даёт `+All Element Damage Boost` на **10 с** при призыве любого духа (бафф от ![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Ancient Spirit</abbr> не перебивается обычными духами).
- **![[elemental-fusion.webp|22]] <abbr title="Синтез элементов">Elemental Fusion</abbr>:** базовый PvE-урон порезан на ~35%, но **удваивается (+100%)**, пока активен `Spirit's Descent`.
- **![[element-unification.webp|22]] <abbr title="Слияние стихий">Element Unification</abbr>:** бонус `Critical Damage Boost` увеличивается в **1.5×**, пока активен `Spirit's Descent`.
- **![[dimensional-control.webp|22]] <abbr title="Повелитель пространства">Dimensional Control</abbr>:** больше **не требует** наличия духа для каста, КД **30 с**, при применении даёт духу **+100% Combat Speed на 7 с** (руна 2 добавляет ещё `+2 с`).
- **![[spirit-revitalization.webp|22]] <abbr title="Оживление духа">Spirit Revitalization</abbr>:** теперь откатывает КД **только** ![[summon-ancient-spirit.webp|22]] <abbr title="Призыв: Древний дух">Summon: Ancient Spirit</abbr> (обычные духи сведены к ровному КД **10 с**).
- **5-я стигма и арканы:** 5 слотов стигм + 6 карт аркан (добавлена `Scales` и новый сет `Punishment`).

## Скиллы и специализации (S2)

> [!note] Набор до 20 уровня
> Схема для главных скиллов: **10 база + 4 Daevanion + 4 Арканы + 2 кольца = 20**.
> Главная пара в 20: **Elemental Fusion** и **Combustion**. Третьим скиллом в 20 (при наличии ресурсов на арканы/кольца) тянем **Summon: Fire Spirit**.

| Скилл | Цель | Специализации (12 / 16 / 20) | Заметки S2 |
| --- | :-: | --- | --- |
| ![[elemental-fusion.webp\|22]] **<abbr title="Синтез элементов">Elemental Fusion</abbr>** | **20** | **12:** 2, 3<br>**16:** 2, 5<br>**20:** 2, 3, 5 | Главный бурст; бьёт ×2 под `Spirit's Descent` |
| ![[combustion.webp\|22]] **<abbr title="Воспламенение">Combustion</abbr>** | **20** | **12:** 2, 4<br>**16:** 4, 5<br>**20:** 2, 4, 5 | Цепочка **Ashy Call** на 16 + `+20% Skill Speed` + `+12%` урона в соло-цель |
| ![[summon-fire-spirit.webp\|22]] **<abbr title="Призыв: Дух огня">Summon: Fire Spirit</abbr>** | **16 → 20** | **12:** 3, 5<br>**16:** 2, 3<br>**20:** 2, 3, 5 | Самый сильный дух; 3-й кандидат в 20 ур. |
| ![[summon-water-spirit.webp\|22]] **<abbr title="Призыв: Дух воды">Summon: Water Spirit</abbr>** | **16** | **12:** 3, 5<br>**16:** 2, 3 | Заряжает стихии для Fusion, `+20%` статов духа |
| ![[summon-earth-spirit.webp\|22]] **<abbr title="Призыв: Дух земли">Summon: Earth Spirit</abbr>** | **16** | **12:** 3, 5<br>**16:** 2, 5 | 3-й элемент в ротации на 3 духов |
| ![[cold-shock.webp\|22]] **<abbr title="Шоковая заморозка">Cold Shock</abbr>** | **12** | **12:** 3, 4 *(+50% Multi-Hit, +10% Attack)* | До 20 не качать. При просадке по мане заменить руну 3 на **руну 1 (`+20% MP`)** |
| ![[dimensional-control.webp\|22]] **<abbr title="Повелитель пространства">Dimensional Control</abbr>** | **12** | **12:** 2, 3 *(+2с Combat Speed духа, +300 Accuracy)* | Разгоняет скорость атаки духов на `+100%` |
| ![[jointstrike-curse.webp\|22]] **<abbr title="Кооперация: Проклятие">Jointstrike: Curse</abbr>** | **12** | **Рейд/данж:** каст на ходу + `−2с КД`<br>**Статика:** `+50% Multi-Hit` + `−2с КД` | В сложных данжах каст в движении профитнее |
| ![[rapid-scattershot.webp\|22]] **<abbr title="Беспорядочный огонь">Rapid Scattershot</abbr>** | **16** *(опц.)* | **16:** `−0.5с КД` всех скиллов + Multi-Hit | Работает **только в Stagger** босса для отката `Benediction` / `Flame Blessing` |
| ![[defiance.webp\|22]] **<abbr title="Снятие шока">Defiance</abbr>** | **12–16** | **12:** `+20% HP`, `+2с Tenacity`<br>**16:** `+20% HP`, `+50% PvE Dmg Tolerance` | Сейв-кнопка |
| **Не качать** | — | ![[souls-cry.webp\|22]] <abbr title="Вопль души">Soul's Cry</abbr>, ![[summon-wind-spirit.webp\|22]] <abbr title="Призыв: Дух воздуха">Summon: Wind Spirit</abbr> | `Wind Spirit` до 16 нужен только в тесте билда на **4 духов** |

## Пассивки

1. **Tier 0:** ![[spirit-strike.webp|22]] **<abbr title="Удар элемента">Spirit Strike</abbr>** — приоритет №1 (PvE Damage Boost и Perfect Chance тебе и духам).
2. **Tier 1:** ![[mental-focus.webp|22]] **<abbr title="Чистый разум">Mental Focus</abbr>**, ![[element-unification.webp|22]] **<abbr title="Слияние стихий">Element Unification</abbr>** (×1.5 Crit Dmg под `Spirit's Descent`), ![[spirits-descent.webp|22]] **<abbr title="Пришествие духа">Spirit's Descent</abbr>** (все 4 пассивки в максимум на шмоте/арканах).
3. **Tier 2:** ![[spirit-revitalization.webp|22]] **<abbr title="Оживление духа">Spirit Revitalization</abbr>** (откат `Ancient Spirit` и подхил духа).
4. **Tier 3:** ![[corrode.webp|22]] **<abbr title="Порча">Corrode</abbr>** — в остаток.

## Стигмы (5 слотов)

| Стигма | Порог | Заметки |
| --- | :-: | --- |
| ![[summon-ancient-spirit.webp\|22]] **<abbr title="Призыв: Древний дух">Summon: Ancient Spirit</abbr>** | **15 → 20** | Главный приоритет по уровню (на 15: 5 автоатак до прока, на 20: `+20%` статов) |
| ![[jointstrike-corrode.webp\|22]] **<abbr title="Кооперация: Разложение">Jointstrike: Corrode</abbr>** | **5+** | На 5 ур. даёт `+15%` урона духа по цели |
| ![[enhance-spirits-benediction.webp\|22]] **<abbr title="Усиление: Благословение духа">Enhance: Spirit's Benediction</abbr>** | **10 → 20** | На 10 ур. усиливает `Spirit Strike` в 1.5×, на 20 добавляет `+25% PvE Dmg Boost` |
| ![[flame-blessing.webp\|22]] **<abbr title="Благословение пламени">Flame Blessing</abbr>** | **15+** | На 15 ур. `+10% Critical Damage Boost` |
| ![[jointstrike-destructive-attack.webp\|22]] **<abbr title="Кооперация: Наступление погибели">Jointstrike: Destructive Attack</abbr>** | **20** | Сбрасывает КД двух других скиллов при 20 ур. |

## Макросы и ротация (Тест)

> [!tip] Как проверять на практике
> 1. **Вариант IruMinaTi (внутриигровой макрос на ПКМ + зажатый ЛКМ, 3 духа: Огонь, Вода, Земля):**
>    - В макросе (задержка `10 мс`): ![[elemental-fusion.webp|22]] `Elemental Fusion` → ![[jointstrike-corrode.webp|22]] `Jointstrike: Corrode` → ![[flame-blessing.webp|22]] `Flame Blessing` + основная цепь.
>    - Опционально выносить в ручной прожим: ![[dimensional-control.webp|22]] `Dimensional Control`, баффы и ![[rapid-scattershot.webp|22]] `Rapid Scattershot` (под стаггер).
> 2. **Альтернатива (старая 2-макросная схема из S1):**
>    - Если при выносе кнопок сбиваются тайминги и проседает ДПС на кукле/боссе — оставлять **полный старый макрос** с ручными баффами перед пулом ([[Гайд — СМ PvE|см. S1]]).

См. также: [[Арканы — СМ]], [[Гайд — СМ PvE|Старый гайд (S1)]], [[Персонажи]]
