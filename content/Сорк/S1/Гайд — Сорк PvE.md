---
publish: true
title: Гайд — Сорк PvE
tags:
  - игры
  - гайд
  - sorcerer
  - pve
type: заметка
updated: 2026-12-13
---

# Гайд — Сорк PvE

> [!info] Источники и основа
> Конспект PvE-сборки **Hellfire Burst** для Sorcerer на актуальной мете глобала (декабрь 2026, с учётом 5-го слота стигм).
> **Источники:** обсуждения ротации и тестов на `r/Aion2`, базы скиллов и специализаций `shugo.gg` и `aion2codex.com`, сводные PvE-гайды (`mmogah`, `mobalytics` — проверены по фактическим механикам с Reddit).

## Суть класса

- Весь PvE-урон Сорка крутится вокруг **заряженного ![[hellfire.webp|22]] `Hellfire`** и максимально быстрого отката его КД через ![[firestorm.webp|22]] **`Firestorm`** (на 12+ каждый фаербол режет КД ![[hellfire.webp|22]] `Hellfire` на 2с) и ![[wish-of-concentration.webp|22]] **`Wish of Concentration`** (на 16+ режет КД всех скиллов на 10с).
- Бурст заливается в короткое окно под дебаффы/баффы ![[element-enhancement.webp|22]] **`Element Enhancement`**, ![[winters-shackles.webp|22]] **`Winter's Shackles`** (+20% PvE Damage Boost на 5с) и ![[delayed-explosion.webp|22]] **`Delayed Explosion`** (взрыв через 4с + увеличение урона по цели).

## Стигмы (5 слотов)

| Слот | Стигма | Роль |
| --- | --- | --- |
| **1** | ![[element-enhancement.webp\|22]] **Element Enhancement** | Главный бафф на Fire/Water урон (жать руками перед бурст-окном) |
| **2** | ![[delayed-explosion.webp\|22]] **Delayed Explosion** | Бомба с задержкой 4с + усиление твоего урона по цели |
| **3** | ![[fire-wall.webp\|22]] **Fire Wall** | Стабильный AoE-урон в ротации |
| **4** | ![[cold-storm.webp\|22]] **Cold Storm** | Мощный AoE-бурст льдом |
| **5** | ![[steel-barrier.webp\|22]] **Steel Barrier** *(сейв)* | На `r/Aion2` предупреждают: лишний долгий атакующий скилл в 5-м слоте часто **снижает ДПС**, потому что тормозит цикл отката ![[hellfire.webp\|22]] `Hellfire`. Щит позволяет спокойно додержать заряд ![[hellfire.webp\|22]] `Hellfire` под уроном босса. *(На лёгком фарме можно менять на ![[arctic-armor.webp\|22]] `Arctic Armor`)* |

## Скиллы и специализации (12 / 16 / 20)

> [!tip] Приоритет прокачки до +16
> 1. ![[hellfire.webp|22]] **`Hellfire`** и ![[firestorm.webp|22]] **`Firestorm`** — главная связка урона и отката.
> 2. ![[wish-of-concentration.webp|22]] **`Wish of Concentration`** (16) — без −10s КД всех скиллов цикл сильно проседает.
> 3. ![[winters-shackles.webp|22]] **`Winter's Shackles`** (16), ![[blaze.webp|22]] **`Blaze`** (16), ![[flame-arrow.webp|22]] **`Flame Arrow`** (16).
> *![[frost-burst.webp|22]] `Frost Burst` и ![[ice-chain.webp|22]] `Ice Chain` с панели/из макроса убираем, как только ![[blaze.webp|22]] `Blaze` и ![[flame-arrow.webp|22]] `Flame Arrow` доходят до 16 — они только воруют время анимации.*

| Скилл | Варианты специализаций (по базам `shugo.gg` / `aion2codex.com`) | 12 ур. | 16 ур. | 20 ур. |
| --- | --- | --- | --- | --- |
| ![[hellfire.webp\|22]] **Hellfire** | **1:** +30% Skill Speed<br>**2:** Fire DoT (10с)<br>**3:** каст на ходу<br>**4 (с 12):** Multi-Hit + игнор блока/уклонения<br>**5 (с 16):** **−15s КД** | **1, 4** *(или **3, 4** на мобильных боссах)* | **1, 5** *(или **4, 5**)* | **1, 4, 5** |
| ![[firestorm.webp\|22]] **Firestorm** | **1:** −50% MP<br>**2:** +20% Skill Speed<br>**3:** −60% входящего хила<br>**4 (с 12):** **−2s КД Hellfire** за фаербол<br>**5 (с 16):** +15% урона за фаербол (до +75%) | **2, 4** | **4, 5** *(макс. урон + откат)* **или 2, 4** *(быстрее анимация)* | **2, 4, 5** |
| ![[flame-arrow.webp\|22]] **Flame Arrow** | **1:** +20% MP<br>**2:** вампирик 1% HP<br>**3:** +50% Multi-Hit Chance<br>**4 (с 12):** +5% Fire Damage Boost (10с) при *Pyroclasm*<br>**5 (с 16):** сброс КД ![[blaze.webp\|22]] **Blaze** при *Pyroclasm* | **3, 4** | **4, 5** *(или **3, 4**)* | **3, 4, 5** |
| ![[blaze.webp\|22]] **Blaze** | С 8: доп. урон через 3с<br>**4 (с 12):** Multi-Hit<br>**5 (с 16):** **срез КД Wish of Concentration** | Доп. урон (3с) + **4** | **4 + 5** *(или доп. урон + 5)* | Доп. урон (3с) + **4 + 5** |
| ![[wish-of-concentration.webp\|22]] **Wish of Concentration** | Базовые: Attack / Accuracy<br>**5 (с 16):** **−10s КД всех скиллов** (+10% Combat Speed, +500 MP) | Атака + скорость / меткость | Атака/скорость + **−10s КД всех скиллов** | Атака + скорость + **−10s КД всех скиллов** |
| ![[winters-shackles.webp\|22]] **Winter's Shackles** | С 8: **+20% PvE Damage Boost (5с)** + каст на ходу<br>**4 (с 12):** цепь *Winter's Illusion*<br>**5 (с 16):** **−15s КД** | **+20% PvE Damage** + **4** | **+20% PvE Damage** + **5 (−15s КД)** | **+20% PvE Damage + 4 + 5** |
| ![[bittercold-wind.webp\|22]] **Bittercold Wind** | С 8: +1с длительности / на ходу / стяжка (Pull)<br>**4 (с 12):** гарант. крит + игнор блока/уклонения<br>**5 (с 16):** −1s КД *Frost* | +1с + **4 (гарант. крит)** | +1с + **4** *(5-я только под билд с Frost)* | +1с + стяжка/на ходу + **4** |

## Макрос и раскладка кнопок

> [!warning] Про ![[hellfire.webp|22]] `Hellfire` в макросе
> На автотапе макрос срывает зарядку ![[hellfire.webp|22]] `Hellfire` и теряет **20–30%+ урона**. Если держишь макрос зажатием (как `Deadshot` у Лука) и полоска точно доходит до фулл-заряда — можно, но самый надёжный и удобный вариант для контроля под войдзоны — **два макроса + ![[hellfire.webp|22]] `Hellfire` на отдельной кнопке**.

### Схема кнопок

| Кнопка | Назначение | Состав / как жать |
| --- | --- | --- |
| **ЛКМ** | Автоатака / вивинг | ![[flame-arrow.webp\|22]] **Flame Arrow** (зажимать между кастами) |
| **Отдельная кнопка** | Главный нюк | ![[hellfire.webp\|22]] **Hellfire** — заряжать на фулл руками после Макроса 1 |
| **Макрос 1** | Сетап + стигмы | ![[winters-shackles.webp\|22]] `Winter's Shackles` → ![[delayed-explosion.webp\|22]] `Delayed Explosion` → ![[fire-wall.webp\|22]] `Fire Wall` → ![[cold-storm.webp\|22]] `Cold Storm` |
| **Макрос 2** | Филлер + откат | ![[blaze.webp\|22]] `Blaze` → ![[bittercold-wind.webp\|22]] `Bittercold Wind` → ![[firestorm.webp\|22]] `Firestorm` → ![[wish-of-concentration.webp\|22]] `Wish of Concentration` *(если `Wish` ещё &lt;16 ур., вынести руками)* |
| **Отдельные кнопки** | Бафф и сейв | ![[element-enhancement.webp\|22]] **Element Enhancement** (перед пулом/бурстом), ![[steel-barrier.webp\|22]] **Steel Barrier** (сейв), уворот |

### Порядок в бою

1. Нажать ![[element-enhancement.webp|22]] **`Element Enhancement`**.
2. Прожать **Макрос 1** (![[winters-shackles.webp|22]] `Winter's Shackles` → ![[delayed-explosion.webp|22]] `Delayed Explosion` → ![[fire-wall.webp|22]] `Fire Wall` → ![[cold-storm.webp|22]] `Cold Storm`).
3. Сразу зарядить на фулл ![[hellfire.webp|22]] **`Hellfire`** руками (пока висят бафф ![[winters-shackles.webp|22]] `Winter's Shackles` и задержка ![[delayed-explosion.webp|22]] `Delayed Explosion`).
4. Зажать **Макрос 2** (![[blaze.webp|22]] `Blaze` → ![[bittercold-wind.webp|22]] `Bittercold Wind` → ![[firestorm.webp|22]] `Firestorm` → ![[wish-of-concentration.webp|22]] `Wish of Concentration`) — он прокрутит филлеры, срежет КД метеора через ![[firestorm.webp|22]] `Firestorm` и откатит всё через `Wish`.
5. Как только ![[hellfire.webp|22]] **`Hellfire`** готов — повторять с шага 2 (или 3, если сетап ещё в КД).

См. также: [[index|Все гайды]]
