---
title: "People Who Answer to No Nation: Designing the Neutral Guilds"
cat: system
description: How the adventurers', mercenaries', thieves' and assassins' guilds take jobs and split the pay, and why they don't serve any nation.
tags: [faction, guild, quest, design]
featured: true
---
In *The Reincarnated*, nations have their own armies, but a lot of the work isn't done by armies. Escorting a merchant's goods, hunting monsters in the wilds, robbing someone else's caravan on the road: the people who take these jobs mostly come from the **neutral guilds**.

This post introduces the four neutral guilds, and what happens to a job between the moment it's posted and the moment it's done.

## The four neutral guilds

| Guild | Main work | Ranks (low → high) |
| --- | --- | --- |
| **Adventurers' Guild** | Hunting monsters, escorting goods, driving wild animals back to town | Iron, Bronze, Silver, Gold, Mithril, Orichalcum |
| **Mercenaries' Guild** | Fighting in wars, escorting goods, patrols | Recruit, Mercenary, Veteran, Captain, Vice Commander, Commander |
| **Thieves' Guild** | Robbing caravans, patrols, scouting | Pickpocket, Thief, Nightwalker, Shadowwalker, Master Thief, Thief King |
| **Assassins' Guild** | No jobs open yet | Apprentice, Dagger, Venom Fang, Night Blade, Hand of Shadow, Reaper |

Every guild has six ranks, they just call them different things. An adventurer's "Iron" and a mercenary's "Recruit" stand on the same rank and fight with the same strength. Each rank up doubles a member's fighting strength.

## Why "neutral"

The neutral guilds **belong to no nation**. At the start of the game, a guild is neutral toward every nation, and from then on its dealings with a nation depend on their goodwill, the same as between two nations (for how goodwill works, see "[How a War Begins](/en/devlog/2026/10/nation-army-overview/)").

- **Guilds of the same kind are friends**: each kind of guild has a headquarters and branches, and guilds of the same kind start out friendly.
- **Mercenaries only fight for their own side**: the Mercenaries' Guild may be neutral, but in a war it only takes war jobs from the nation its town belongs to (or that nation's overlord). It won't fight for an enemy against the place it lives.
- **Taxes still apply**: when a guild buys and sells, it pays tax to the town where its building stands. Neutral doesn't mean tax-free. Rewards from jobs, though, aren't taxed.

## The people in a guild

A guild has two kinds of members:

1. **Named members**: residents who actually live in the world. When someone with a talent for fighting looks for work, they're referred to the matching guild: someone with an adventurer's talent goes to the Adventurers' Guild, someone with a thief's talent to the Thieves' Guild. Guilds have trainers who run classes, so members can train their way up the ranks.
2. **Members counted by number**: a town can't simulate every adventurer one by one, so each guild also has a **manpower pool** that only tracks how many people it has at each rank. People in the pool still go out on jobs and can still die. When the numbers drop, the guild recruits new people from the town's residents, starting at the lowest rank.

Members also form **teams** of three to ten and go out on jobs together. Once a team delivers its goods, it simply joins the local guild of the same kind and stays there for its next job, instead of making the trip back home.

## The life of a job

A guild doesn't produce anything itself. All of its work comes from **jobs**. Whoever needs something posts a job, and whoever can handle it takes it on:

<figure class="post-fig" role="img" aria-label="Job flow diagram: buyers, nations, hunter's lodges and the guilds themselves post jobs; named members, teams and the guild's manpower pool take them, with the army taking jobs last; when a job is done, the reward goes to the people who did the work, the guild takes a cut, and loot goes to the Merchant Guild to be sold">
<svg viewBox="0 0 600 350" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="ng-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0 L10 5 L0 10 Z" fill="#8b6b34"/>
    </marker>
  </defs>
  <g font-family="Georgia,'Noto Serif TC',serif" fill="#3a2a10">
    <g font-size="16" font-weight="700" text-anchor="middle">
      <text x="100" y="30">Who posts</text><text x="480" y="30">Who takes it</text>
    </g>
    <g stroke="#8b6b34" stroke-width="1.5" fill="#f7f0dc">
      <rect x="20" y="45" width="160" height="38"/><rect x="20" y="95" width="160" height="38"/>
      <rect x="20" y="145" width="160" height="38"/><rect x="20" y="195" width="160" height="38"/>
      <rect x="380" y="45" width="200" height="38" fill="#ecd9a4"/><rect x="380" y="95" width="200" height="38" fill="#ecd9a4"/>
      <rect x="380" y="145" width="200" height="38" fill="#ecd9a4"/>
      <rect x="380" y="195" width="200" height="38" stroke-dasharray="5 4"/>
      <rect x="230" y="104" width="100" height="70" fill="#ecd9a4" stroke-width="2"/>
      <rect x="20" y="268" width="560" height="68"/>
    </g>
    <g font-size="13" text-anchor="middle">
      <text x="100" y="69">Buyers: haul goods</text><text x="100" y="119">Nations: hunts, raids</text>
      <text x="100" y="169">Lodges: drive animals</text><text x="100" y="219">Guilds: patrol, scout</text>
    </g>
    <g font-size="14" text-anchor="middle">
      <text x="480" y="69">Named members</text><text x="480" y="119">Teams (3–10 people)</text>
      <text x="480" y="169">Manpower pool</text><text x="480" y="219" fill="#6b5530">Army: last in line</text>
    </g>
    <text x="280" y="138" font-size="20" font-weight="700" text-anchor="middle">Job</text>
    <text x="280" y="160" font-size="12" fill="#6b5530" text-anchor="middle">waiting to be taken</text>
    <g stroke="#8b6b34" stroke-width="1.5" fill="none" marker-end="url(#ng-arrow)">
      <path d="M180 64 L228 128"/><path d="M180 114 L228 134"/><path d="M180 164 L228 144"/><path d="M180 214 L228 150"/>
      <path d="M330 130 L378 66"/><path d="M330 136 L378 114"/><path d="M330 142 L378 162"/><path d="M330 148 L378 210"/>
      <path d="M480 234 L480 266"/>
    </g>
    <text x="300" y="295" font-size="15" font-weight="700" text-anchor="middle">Done: the workers get paid, and the guild takes a cut</text>
    <text x="300" y="320" font-size="14" fill="#6b5530" text-anchor="middle">Loot and monster parts go up to the Merchant Guild to be sold</text>
  </g>
</svg>
<figcaption>Every job follows the same path: whoever needs something posts a job, and guild members take it on.</figcaption>
</figure>

Many different parties post jobs:

- **Buyers trading across borders**: goods bought from another nation need someone to bring them home, and the shipping fee is the escort's reward.
- **Nations**: when monsters in the surrounding wilds grow numerous enough, a nation posts a hunt. When it falls out with an enemy, it also posts jobs to raid that enemy's caravans.
- **Hunter's lodges**: when a town has hunted out some kind of animal, the lodge asks adventurers to go into the nearby wilds and drive animals back to the town's hunting grounds. The reward is a fifth of the market value of the animals they bring back.
- **The guilds themselves**: the Thieves' Guild posts its own patrols, scouting runs and raids, the Adventurers' Guild posts its own hunts, and the Mercenaries' Guild posts its own patrols.

A nation's army can take jobs too, but it has to stay home and keep order, so it's **last in line**. It only gets the jobs guild members haven't taken.

## Who gets paid

Guild members have **no fixed wage**. Only when a job succeeds does the reward reach the people who did the work, and then the guild takes a commission. The manpower pool works the same way: whatever money a pool earns belongs to that pool, and its members' living costs come out of what they earned themselves. The guild doesn't pay to keep them. The higher someone's rank, the more they cost to keep each day.

When a team is paid, half of the reward goes into the team's shared purse and the rest is split evenly among its members.

As for goods taken in raids and materials from defeated monsters, the guild doesn't open a shop to sell them. It passes them up to the town's **Merchant Guild**, which buys them and puts them on the market (for the economy side, see "[How a Loaf of Bread Reaches You](/en/devlog/2026/10/economy-overview/)").

## Out on a job

A party on a job really walks across the map. From setting out, to picking up the goods, to delivering them, it can run into monsters anywhere along the way, and it can also gather resources as it goes.

**First, it sizes up the road.** The party compares its own strength with how dangerous the road is, and decides how to travel:

- Strong enough: gather along the way and fight whatever it meets.
- Middling: only gather, and avoid fights where it can.
- Weak: steer clear of everything it can.

A party ideally has people for fighting, support and scouting, and brings medicine. With all three roles covered, far fewer members get hurt or killed.

**Each guild keeps its own map.** A guild remembers how many monsters are in each area and when it last saw them, and that knowledge fills in over time from scouting runs and passing parties. When the Adventurers' Guild goes hunting, it picks the area on its map with the strongest monsters. If it can't take on the whole area, it starts with the part it can handle.

Defeated monsters leave behind mana, which can be gathered into **mana ore**. That's also the material temples need to repair a town's mana barrier.

## How the Thieves' Guild robs

Thieves don't pounce on every caravan they see. When the guild acts on its own, it only robs caravans **it spotted while scouting and that are still on the road**.

- When both sides are equally strong, nobody dies. The thieves take a random share of the goods, at most half, and the caravan delivers the rest as usual.
- When goods are stolen, the buyer still pays for them, but whoever was carrying them pays the buyer back half, so the two sides each absorb half the loss.
- Thieves who strike between neutral nations feel guilty about it, and their loyalty and faith both drop.

---

The Assassins' Guild has no jobs open yet. For now, adventurers and mercenaries mostly make their living from escorts and hunts. We'll add jobs like gathering later, so the guilds don't have to rely on escort work alone.
