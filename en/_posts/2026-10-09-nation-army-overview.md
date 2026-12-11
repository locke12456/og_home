---
title: "How a War Begins: Designing Nations and Armies"
cat: system
description: Where a nation's money comes from, how it feeds an army, and how two nations go from trading partners all the way to the battlefield.
tags: [faction, nation, army, diplomacy, design]
featured: true
---
The world of *The Reincarnated* has many factions: guilds, trading houses, temples, and nations. A nation isn't just a patch of color on the map. It has to feed its people and keep an army, and it trades with its neighbors, quarrels with them, and sometimes goes to war.

This post introduces the design behind nations and armies, and how the relationship between two nations changes step by step.

## A nation isn't one person's call

A nation is made up of a few units that split the work:

| Unit | What it handles |
| --- | --- |
| **The nation** | The big picture: diplomacy, tracking each city's stock, and deciding which city ships goods to which |
| **The finance department** | The books: paying allowances, collecting ore, minting coins, setting budgets |
| **The army** | Patrols, escorts, monster hunts, and war |

The ones who actually spend money are the **cities**. Each city has its own wallet and warehouse, and it pays its own citizens' living costs and its own army's wages. The nation itself neither collects nor pays anything. It only makes decisions, such as "City A is short on grain, so send a shipment over from City B."

Then there are the **temples**. A temple belongs to no nation. Each religion is one temple, with churches in many cities, and it collects the dead, heals the sick and brings the dead back to life.

## Citizens come in tiers

A nation's people are split into nobles, the wealthy, commoners, the poor and slaves, each with their own income and costs. A poor citizen who can no longer get by may sell themselves into slavery. Slaves work the state mines without pay and are fed from the city warehouse. Once they've paid off their debt, they rejoin the poor.

The daily needs to eat, sleep and have fun apply at the nation level too (see "[Why Do Residents Get Hungry?](/en/devlog/2026/10/needs-overview/)").

## The army: soldiers are citizens too

Every nation has an army with five ranks: **marshal, general, field officer, company officer and soldier**. The army's size follows the population. Right now that's about two hundred per nation, with at most twenty officers, so that officers' wages don't sink the nation.

- **Recruiting**: new recruits only join at the lowest rank. Higher ranks are filled by promotion from the rank below.
- **Wages**: paid by the city where the army is stationed. Each rank up doubles the pay.
- **Meals**: soldiers are citizens too. When their pockets run dry, the city warehouse feeds them just as it feeds any other citizen, with no special treatment for being in the army.

If a city doesn't have enough money for wages, this is the order:

> Draw on the national treasury → if the treasury won't last a week, open up the state mines → if that's still not enough, cut troops.

### Swords wear out

The army has its own gear: iron swords and steel swords. They're forged in smithies and wear down every day, roughly two iron swords per ten soldiers per day. So every city has to restock daily, which gives smithies and weapon shops steady business (for the economy side, see "[How a Loaf of Bread Reaches You](/en/devlog/2026/10/economy-overview/)").

### What the army does day to day

A soldier's main duty is to **patrol** the nation's roads and wilds. Jobs like hauling goods or hunting monsters are first contracted out to mercenaries and the Adventurers' Guild. Only what nobody takes falls to the army.

Who wins a fight isn't a dice roll. It comes down to **how many troops each rank has** and **the gear in their hands**. The side with more people and better swords is stronger.

## Diplomacy: it all starts with goodwill

Every pair of nations shares a **goodwill** value from −100 to 100. Goodwill decides what the two nations are to each other right now:

<figure class="post-fig" role="img" aria-label="Diplomacy goodwill gauge: a half-circle scale from minus one hundred to one hundred. Negative values are hostile, zero to fifty is neutral, fifty-one and up is friendly. Nations start at zero, war breaks out at minus fifty, and vassals sit at one hundred. Below, the actions that make relations worse and better">
<svg viewBox="0 0 600 410" xmlns="http://www.w3.org/2000/svg">
  <g font-family="Georgia,'Noto Serif TC',serif" fill="#3a2a10">
    <path d="M140.0 210.0 A160 160 0 0 1 298.7 50.0 L299.2 110.0 A100 100 0 0 0 200.0 210.0 Z" fill="#e8c4b3" stroke="#8b6b34" stroke-width="1.5"/>
    <path d="M298.7 50.0 A160 160 0 0 1 414.0 97.8 L371.3 139.8 A100 100 0 0 0 299.2 110.0 Z" fill="#f7f0dc" stroke="#8b6b34" stroke-width="1.5"/>
    <path d="M414.0 97.8 A160 160 0 0 1 460.0 210.0 L400.0 210.0 A100 100 0 0 0 371.3 139.8 Z" fill="#ecd9a4" stroke="#8b6b34" stroke-width="1.5"/>
    <text x="201" y="131" font-size="16" font-weight="700" fill="#3a2a10" text-anchor="middle">Hostile</text>
    <text x="350" y="95" font-size="16" font-weight="700" fill="#3a2a10" text-anchor="middle">Neutral</text>
    <text x="420" y="166" font-size="15" font-weight="700" fill="#3a2a10" text-anchor="middle">Friendly</text>
    <path d="M185.4 95.4 L177.0 87.0" stroke="#b5593a" stroke-width="2.5"/>
    <path d="M300.0 48.0 L300.0 36.0" stroke="#8b6b34" stroke-width="2"/>
    <path d="M416.3 97.3 L425.0 88.9" stroke="#8b6b34" stroke-width="2"/>
    <text x="166" y="81" font-size="14" font-weight="700" fill="#b5593a" text-anchor="middle">−50 war</text>
    <text x="300" y="29" font-size="14" font-weight="700" fill="#3a2a10" text-anchor="middle">0 start</text>
    <text x="436" y="82" font-size="13" fill="#6b5530" text-anchor="middle">51</text>
    <text x="170" y="232" font-size="13" fill="#6b5530" text-anchor="middle">−100</text>
    <text x="430" y="232" font-size="14" font-weight="700" text-anchor="middle">100 vassal</text>
    <text x="300" y="188" font-size="20" font-weight="700" text-anchor="middle">Goodwill</text>
    <text x="300" y="210" font-size="13" fill="#6b5530" text-anchor="middle">shared by both nations</text>
    <g stroke="#8b6b34" stroke-width="1.5" fill="#f7f0dc">
      <rect x="40" y="260" width="250" height="140"/><rect x="310" y="260" width="250" height="140" fill="#ecd9a4"/>
    </g>
    <g font-size="16" font-weight="700" text-anchor="middle">
      <text x="165" y="286">Makes things worse</text><text x="435" y="286">Makes things better</text>
    </g>
    <g font-size="14">
      <text x="60" y="314">Raid their caravans</text><text x="270" y="314" text-anchor="end">−5</text>
      <text x="60" y="338">Demand goods</text><text x="270" y="338" text-anchor="end">by value</text>
      <text x="60" y="362">Raise import tariffs</text><text x="270" y="362" text-anchor="end">−5</text>
      <text x="60" y="386">Break a trade pact</text><text x="270" y="386" text-anchor="end">−20</text>
      <text x="330" y="314">Gift goods they need</text><text x="540" y="314" text-anchor="end">by value</text>
      <text x="330" y="338">Lower import tariffs</text><text x="540" y="338" text-anchor="end">+5</text>
      <text x="330" y="362">Sign a trade pact</text><text x="540" y="362" text-anchor="end">+20</text>
      <text x="330" y="386">A war ends</text><text x="540" y="386" text-anchor="end">+30</text>
    </g>
  </g>
</svg>
<figcaption>Every nation starts out neutral. Each interaction after that pushes the relationship left or right.</figcaption>
</figure>

What nations can do with each other depends on their relationship. For example, say an army on patrol comes across another nation's caravan being robbed:

| Relationship | Imports | Patrol finds their caravan being robbed |
| --- | --- | --- |
| **Vassal** | Low tariffs, and cities can move goods between each other | Steps in for free |
| **Friendly** | Low tariffs | Steps in for free |
| **Neutral** | Normal tariffs | Steps in for a fee: a tenth of the cargo's value, only if they win. If the caravan can win on its own, no help is needed |
| **Hostile** | No imports | Treats it as smuggled goods and seizes it |

### Trading across borders takes someone to carry the goods

Trades inside one nation arrive instantly. Trades across borders need someone to haul the goods, and the shipping fee is the job's reward. While goods are on the road, they can be robbed.

A nation will send thieves or soldiers to raid an **enemy** nation's caravans, but every raid sours relations between the two a little more. Between neutral nations, only the Thieves' Guild raids on its own, and the raiders' consciences suffer for it: their loyalty and faith both drop.

### Nations weigh their options

Nations don't turn on each other at random. Before deciding whether to send gifts, whether to raid, and whom to raid, they look at **what they're short of and who supplies it**:

- If a nation is the very source of something you're short on, you won't raid its caravans. That would cut off your own supply, so it's better to win them over.
- A nation that has enough usually has no reason to raid.
- If you want to raise tariffs on someone, it's wise to send gifts first to lift goodwill a bit, so the relationship doesn't drop straight into hostility.

## How a war is fought

Once goodwill falls to **−50**, the two nations declare war.

1. **Meet on the battlefield**: both armies march to the battlefield between the two nations. If both have troops there on the same day, that's a battle.
2. **Decide the winner**: whoever still has troops standing at the end wins, and the loser must **pay war damages**.
3. **End the war**: once a war is over, goodwill between the two rises by 30. They're usually still enemies, just a little calmer.

### How war damages are paid

In this world, the dead can be brought back to life by paying a temple. War damages are based on that: **three tenths of the revival cost for every soldier the winner fielded**, whether or not they actually died.

When the loser can't pay, it hands over, in order:

> Money in its cities → goods in its warehouses → its vassals' money and goods → one of its vassals → itself, as the winner's vassal.

### No-shows, peace talks and surrender

- If one side fails to show up with an army three times in a row, it must hand over one of its vassals. With no vassal to give, it becomes the other side's vassal itself.
- A side that can't keep fighting can ask for a ceasefire, at a price. After a ceasefire, both nations go back to neutral. If it can't pay, all that's left is to surrender and become a vassal.
- Vassalage never ends. It only changes overlords: if a vassal is defeated by a third nation, it becomes that nation's vassal instead.

### Allies join the fight

During a war, other nations' armies can join in:

- **Vassals**: must come, and they don't charge.
- **Friendly nations**: send troops, but each time they do, it costs a little goodwill between the two.
- **Neutral nations**: can be paid to fight as mercenaries.

## Some nations will never make peace

Not every pair of nations can sit down and talk. Monster nations and undead nations, for example, are always hostile to human nations: no trade, no ceasefire, and no vassals. Those wars only end when one nation is **wiped out**, and the victor builds its own new city in its place.

The undead can even found nations by taking cities. A city taken by skeletons becomes a skeleton nation, and one taken by vampires becomes a vampire nation, complete with population, trade and guilds. This part is still in development, and we'll share more about it later.

---

For now, armies and citizens are still counted as numbers, so you won't see individual soldiers walking around the map yet. A law-and-order system for catching thieves, and gods sending apostles into battle, are also on the way. The temples have an army of their own too, the Temple Knights. We'll share more about them when we introduce the temple and faith storyline.
