---
title: "Beyond the Walls: Monsters, Undead and Vagrants"
cat: system
description: Outside the city walls live monsters, the undead, and vagrants with no home. They eat and grow, and when enough of them gather a leader appears, forms a tribe that moves, and eventually comes knocking at a city's gates.
tags: [monster, undead, vagrant, tribe, design]
featured: true
---
In "[What Comes After Death: Designing the Temples](/en/devlog/2026/11/temple-overview/)" we mentioned that bodies left in the wilds turn into undead, and that once the undead gather in enough strength they attack cities. This post looks past the city walls. Besides the undead, the wilds are home to **monsters** and **vagrants**. Here's how they survive, how they band together, and how scattered wild groups become a **tribe** that comes to lay siege.

## Who lives outside the walls

At the start of the game, every piece of land outside the cities gets a few wild groups, counted as numbers. For now there are three kinds:

| Kind | Current races | What they live on |
| --- | --- | --- |
| Monsters | Slimes, goblins, kobolds | The mana in their land |
| Undead | Skeletons, zombies, vampires | Corpses |
| Vagrants | The various peoples | Goods and animals |

A group can be a single race, or a mix of two or three. Each race spreads out from one piece of land at its center into the land around it. Vagrants mostly show up near cities of their own race.

The undead are the exception: at the start there are **no undead and no corpses** in the wilds. They only grow out of death.

## Three kinds, one way of living

Monsters, undead and vagrants each eat something different, but they all live by the same rules:

- **Growing**: when they have food, their numbers slowly rise. When they don't, they stop growing. Wild groups **don't starve to death**. They just stop getting bigger.
- **Upkeep**: every one of them eats a little each day. The more slimes on a piece of land, the faster its mana runs out.
- **Refilling**: when a kind drops below half its starting numbers, the land starts refilling it, bit by bit, until it's back to where it started. Monsters are summoned with mana, vagrants come from goods and animals, and the undead can only come from new corpses.

The undead are hungrier than the rest. With enough corpses, they slowly eat through the corpses. Without enough, they kill the living on the same land, whether animals, monsters or vagrants, and eat the new corpses. So the more undead there are, the more dangerous that land becomes.

## Gathering: undead tides, monster frenzies, revolts

Wild groups usually keep to themselves. But on some days, a piece of land sets off a **gathering**: an undead tide, a monster frenzy, or a vagrant revolt.

- A gathering belongs to **one race**. A slime gathering won't pull in the goblins.
- A gathering has progress. The stronger that race is on that land, and the more there is to eat, the faster it fills.
- When the progress is full, nearby groups of the same race all move to that land and start waiting for a leader.
- The bigger the gathering, the better the odds a leader appears: there's a small chance starting at about the strength of 100 slimes, and at 1000 slimes a leader is certain.

Not every race can start a gathering. Only a race that **has no city of its own**, or that **once had a city taken**, will do it. A race living comfortably in its cities doesn't rally a mob outside the walls for no reason.

Nations don't just sit and watch, either. When scouting finds a gathering, nations, temples and the neutral guilds **send troops right away to subdue it**, and the danger of that land goes up too. Break up the groups gathered there completely, and the gathering is over.

## Tribes: nations that move

The moment a leader appears, the gathering ends and the group becomes a **tribe**.

A tribe is really **a nation that can move**. It has no diplomacy and doesn't trade, but it has its own army: every member is placed into the army's ranks, and its strength is counted the way an army's is. Each race has **at most one tribe** on the whole map. Once the slimes have a tribe, there won't be a second slime tribe, but the goblins can still gather as usual.

Once formed, a tribe stops taking in new members and grows by eating instead:

- **Stays if fed**: if the land it's on can still let it grow, it stays put.
- **Moves if not**: it heads for nearby land that still has food, one square a day. After a move it has to rest a few days before moving again, and while it rests it can eat from everything within two squares.
- **No sharing land**: two tribes never stand on the same square. When they get too close, the weaker one moves away on its own.
- **Roads are only for crossing**: a tribe can cross a road, but never stops on one.
- **When there's nothing left to eat nearby, it attacks a city**: cities with a mana barrier come first, then the closest ones, and never a city of its own race.

When a tribe takes a city, it **founds a nation** on the spot, just like the undead nations mentioned in "[How a War Begins](/en/devlog/2026/10/nation-army-overview/)". In a city taken by the undead, the people are turned into undead. Monster and vagrant tribes don't turn anyone: the original residents die, and new residents of the winning race take their places.

<figure class="post-fig" role="img" aria-label="Path of the wild groups: monsters eat mana, undead eat corpses, and vagrants eat goods and animals, and all three can start a gathering; when a leader appears the gathering becomes a tribe, which stays if fed and moves if not, attacks a city when there is nothing left to eat nearby, and founds a nation when it takes the city; nations that scout a gathering send troops to subdue it, breaking it up or slowing it down; the undead set off to attack barriers even without a leader, but cannot take cities">
<svg viewBox="0 0 640 360" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="wd-arrow-en" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0 L10 5 L0 10 Z" fill="#8b6b34"/>
    </marker>
  </defs>
  <g font-family="Georgia,'Noto Serif TC',serif" fill="#3a2a10">
    <g stroke="#8b6b34" stroke-width="1.5" fill="#f7f0dc">
      <rect x="20" y="30" width="130" height="50"/>
      <rect x="20" y="110" width="130" height="50"/>
      <rect x="20" y="190" width="130" height="50"/>
      <rect x="190" y="110" width="130" height="50" fill="#ecd9a4"/>
      <rect x="345" y="110" width="120" height="50"/>
      <rect x="495" y="110" width="130" height="50" fill="#6b2f24" stroke="#6b2f24"/>
      <rect x="495" y="215" width="130" height="44"/>
      <rect x="495" y="300" width="130" height="44" fill="#ecd9a4"/>
      <rect x="185" y="215" width="170" height="44" stroke-dasharray="5 4"/>
      <rect x="300" y="300" width="150" height="44" stroke-dasharray="5 4"/>
    </g>
    <g font-size="16" text-anchor="middle">
      <text x="85" y="52">Monsters</text>
      <text x="85" y="132">Undead</text>
      <text x="85" y="212">Vagrants</text>
      <text x="255" y="132">Gathering</text>
      <text x="405" y="132">Leader</text>
      <text x="560" y="132" fill="#f7f0dc">Tribe</text>
      <text x="560" y="243">Siege</text>
    </g>
    <g font-size="14" text-anchor="middle">
      <text x="560" y="318">Take a city,</text>
      <text x="375" y="321">Attack barriers</text>
    </g>
    <g font-size="13" text-anchor="middle">
      <text x="270" y="242">Nations scout &amp; subdue</text>
    </g>
    <g font-size="12" text-anchor="middle" fill="#5a4520">
      <text x="85" y="70">eat mana</text>
      <text x="85" y="150">eat corpses</text>
      <text x="85" y="230">eat goods, animals</text>
      <text x="255" y="150">one race, one spot</text>
      <text x="405" y="150">appears</text>
      <text x="560" y="150" fill="#ecd9a4">a moving nation</text>
      <text x="560" y="336" fill="#3a2a10">found a nation</text>
      <text x="375" y="337">can't take cities</text>
    </g>
    <g stroke="#8b6b34" stroke-width="1.5" fill="none" marker-end="url(#wd-arrow-en)">
      <path d="M150 55 L188 125"/>
      <path d="M150 135 H188"/>
      <path d="M150 215 L188 145"/>
      <path d="M320 135 H343"/>
      <path d="M465 135 H493"/>
      <path d="M525 110 V82 H595 V108"/>
      <path d="M560 160 V213"/>
      <path d="M560 259 V298"/>
      <path d="M270 215 V162"/>
      <path d="M20 145 H8 V322 H298"/>
    </g>
    <g font-size="12" fill="#5a4520">
      <text x="560" y="72" text-anchor="middle">Stay if fed, else move</text>
      <text x="552" y="192" text-anchor="end">Nothing to eat nearby</text>
      <text x="278" y="192">break up, slow down</text>
      <text x="150" y="314" text-anchor="middle">Undead: go without a leader</text>
    </g>
  </g>
</svg>
<figcaption>All three kinds of wild groups walk the same path: they gather, a leader appears, they become a tribe, and in the end they attack a city for food. Only the undead don't wait for a leader before setting off in a swarm to hit the barriers.</figcaption>
</figure>

## The undead don't wait for a leader

Of the three, only the undead **attack without a leader**. That's the siege described in the temple post: the undead gather toward places with a mana barrier and strike once they're strong enough.

This leaderless attack **can't take a city**. If they spend a while on a city without breaking it, they move on to the next target instead of circling the same city forever. What can actually turn a city into an undead nation is an undead tribe with a leader.

## Defending a city: everyone fights

When a tribe lays siege, the city under attack pays for a **defense commission**, and everyone in the city with any fighting strength joins in: the nation's army, the church's Temple Knights and clergy, the neutral guilds, and any teams that call the city home and aren't out on a job.

Losses are spread evenly across every group of defenders, so no single squad gets wiped out first. A city only falls once its barriers are broken and its defenders are all down. Monsters and undead struck down while defending a city still give back mana, which becomes mana ore and goes to each side's own warehouse.

## How nations deal with vagrants

Unlike monsters, vagrants were people to begin with. Nations have three ways of handling them:

- **Subdue**: send troops to break them up, the same as with monsters.
- **Drive off**: no fighting, just chase them away, which pushes their gathering's progress back down.
- **Recruit**: bring the vagrants into the city as its citizens.

Driving off and recruiting are a nation's own work. They aren't contracted out to the guilds, and there's no reward.

## What they drop

The undead, goblins and kobolds carry materials that drop when they're struck down:

- **Undead**: ingredients for life potions and mana potions. Vampires drop **vampire ash**.
- **Goblins and kobolds**: ingredients for stamina potions.

## Still on the way

This line has already gone through several runs in the test world, and tribes have really taken cities, but plenty is still being tuned:

- How fast gatherings fill, how hard it is for a leader to appear, and how fast each kind grows are all still being adjusted from test runs.
- Whether parties crossing the wilds should clash with vagrants isn't decided yet.
- The new materials already drop, but the three potion recipes haven't changed yet, and workshops can't produce with these materials directly yet.
- Recruiting vagrants is still being tested.

Like the gods, the races outside the walls may still change. We'll share more as things are settled.
