---
title: "What Comes After Death: Designing the Temples"
cat: system
description: Temples belong to no nation, yet they collect every city's dead, bring them back to life, mend the mana barriers, and keep an army of their own.
tags: [faction, temple, faith, design]
featured: true
---
In "[How a War Begins](/en/devlog/2026/10/nation-army-overview/)" we mentioned that in *The Reincarnated*, the dead can be brought back to life by paying a temple. This post introduces the temples: who they are, how they make a living, and how they hold out against the undead that keep gathering outside the city walls.

## What a temple is

A temple **belongs to no nation**. Each religion is one temple, with churches in many cities, and a single city can have churches of several religions. For now the test world has two religions: the **Holy God faith** and the **Evil God faith**.

Much of what a temple does is borrowed from nations. Each church has its own warehouse and wallet, stocks up on goods and hands out supplies, and like a nation, the temple keeps an army. The difference is that a temple lives mostly on donations, and its work revolves around three things: **death, faith and mana**.

## The people of the temple

A temple has two kinds of people, with completely different jobs:

- **Clergy**: they preach and purify, and they don't fight. The clergy have five ranks, and they pay no tax.
- **Temple Knights**: the temple's army. Like a nation's army they have ranks and draw wages, but they belong to no nation. They fight and defend cities for the temple.

| Clergy rank (low → high) | Role |
| --- | --- |
| Friar | A convert, the most junior clergy |
| Deacon | Mid-ranking clergy |
| Priest | Senior clergy |
| Bishop | An apostle |
| Archbishop | A saint |

Temple Knights aren't recruited from just anyone. They come from the **faithful**: only residents with enough faith in that temple can join. How many to recruit works the same as for a nation's army, based on the city's population.

## Faith

Every person, every nation and every group of residents has a separate faith value for **each religion**. One person can believe in several religions at once, just to different degrees.

For a group of residents, the faith value is the share of believers. Say a city has 200 commoners, and their faith in the Holy God faith is 10. That means 20 of them are believers. Believers don't move into the temple. They go on living as before, and each one donates to the church every day.

Faith rises through:

- **Donations**: whoever gives money to a temple grows in faith toward it.
- **Preaching**: when the clergy go out to preach and succeed, the listener's faith rises, and the temple may receive a donation too.
- **Relief**: people who receive supplies from a temple grow a little more faithful toward it.

When a city has two religions, the two faiths together can't go above 100%. Once they reach it, it comes down to who preached harder that day: the side that preached more can keep rising, and the other side loses the same amount.

## Where a temple's money comes from

Almost all of a temple's income is donations:

- Daily donations from believers
- Donations the cities make on the nation's side
- Wealthy residents giving on their own (only to temples they have faith in)
- Donations collected when preaching succeeds
- Revival fees

All of it goes into the wallet of the local church, and none of it is taxed.

## After death

### Collecting the dead

When someone dies in a city, the body doesn't walk itself to the temple. The temple posts a **job to collect the body**. Clergy take it, go to where the body lies and bring it back to the temple. If nobody takes the job, the body stays where it is.

### Revival

Once a body is at the temple, the dead can come back, as long as the bill gets paid:

- **It costs money**: the revival fee comes out of the dead person's own wallet. Even the temple's own people pay. Otherwise they'd be immortal.
- **It costs mana ore**: every revival uses one mana ore from the church's warehouse. Run short of ore, and just like running short of money, fewer people come back that day.
- **There are discounts**: if the dead person believes in the temple, they get a discount based on their faith, up to half off. The temple's own people always get half off.
- **There's a price**: the revived person loses one level's worth of experience in their highest-level skill.

Groups counted by headcount, such as armies and guilds, work the same way. Their dead are added to that city's bodies, and when a group is short of people, it can pay the temple to bring some of them back. Fallen Temple Knights are revived by their own temple first.

### Serious wounds

Only the **seriously wounded and the dead** go to a temple. Ordinary injuries and illness are still treated at the hospital.

## Relief

Besides stocking up, a church's warehouse also hands out supplies. Anyone who is short of something and can't buy it in their own city, whether for lack of money or because nobody there sells it, can collect it from the temple. Doing so also raises their faith in that temple.

## The clergy's four jobs

Like the neutral guilds, temples post jobs, and the clergy head out in groups to take them (for how jobs work, see "[People Who Answer to No Nation](/en/devlog/2026/10/neutral-guilds-overview/)"):

| Job | What it does |
| --- | --- |
| **Preaching** | Raises residents' faith in the temple, and can bring in donations |
| **Exorcism** | Hunting the undead |
| **Mana gathering** | Collecting mana in the wilds, which comes back as mana ore |
| **Barrier repair** | Mending the mana barriers on the roads |

In one day, a group can gather mana equal to a tenth of its fighting strength. A group with a strength of 200 gathers 20 mana a day, which makes 4 mana ore. Wherever mana is gathered, that place's maximum mana drops too. It only grows back slowly, as monsters there die and their bodies decay.

## Barriers and the undead

Cities and roads both have two barriers: a **physical barrier** and a **mana barrier**.

Bodies left out in the wilds slowly turn into **undead**. The undead attack every living thing, animals and monsters included, and whatever they kill becomes new bodies. They gather wherever there's a mana barrier, and once enough of them have massed outside a city, they attack. First they break the mana barrier, then the physical barrier, and only when both are down do they reach the people inside.

<figure class="post-fig" role="img" aria-label="Cycle of death and the undead: death leaves bodies; bodies in the city are collected by the temple and revived with mana ore; bodies in the wilds turn into undead, who mass to attack cities and kill living things, causing more deaths; the clergy's mana gathering brings back mana ore for revivals and barrier repair, and exorcism reduces the undead">
<svg viewBox="0 0 640 336" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="tp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0 L10 5 L0 10 Z" fill="#8b6b34"/>
    </marker>
  </defs>
  <g font-family="Georgia,'Noto Serif TC',serif" fill="#3a2a10">
    <g stroke="#8b6b34" stroke-width="1.5" fill="#f7f0dc">
      <rect x="20" y="143" width="120" height="44"/>
      <rect x="180" y="143" width="120" height="44"/>
      <rect x="360" y="40" width="120" height="44" fill="#ecd9a4"/>
      <rect x="360" y="143" width="120" height="44" fill="#ecd9a4"/>
      <rect x="360" y="246" width="120" height="44" fill="#6b2f24" stroke="#6b2f24"/>
      <rect x="515" y="246" width="110" height="44"/>
      <rect x="515" y="143" width="110" height="44" stroke-dasharray="5 4"/>
      <rect x="190" y="250" width="120" height="36" stroke-dasharray="5 4"/>
    </g>
    <g font-size="16" text-anchor="middle">
      <text x="80" y="170">Death</text>
      <text x="240" y="170">Bodies</text>
      <text x="420" y="67">Revival</text>
      <text x="420" y="170">Mana ore</text>
      <text x="420" y="273" fill="#f7f0dc">Undead</text>
      <text x="570" y="273">Barriers</text>
    </g>
    <g font-size="13" text-anchor="middle">
      <text x="570" y="162">Clergy</text>
      <text x="570" y="179">gather mana</text>
      <text x="250" y="273">Clergy exorcise</text>
    </g>
    <g stroke="#8b6b34" stroke-width="1.5" fill="none" marker-end="url(#tp-arrow)">
      <path d="M140 165 H178"/>
      <path d="M270 143 L358 74"/>
      <path d="M270 187 L392 244"/>
      <path d="M420 143 V86"/>
      <path d="M515 165 H482"/>
      <path d="M472 187 L540 244"/>
      <path d="M480 268 H513"/>
      <path d="M310 268 H358"/>
      <path d="M420 290 V320 H80 V189"/>
    </g>
    <g font-size="12" fill="#5a4520">
      <text x="176" y="100">In the city: collected</text>
      <text x="176" y="232">In the wilds: left</text>
      <text x="428" y="120">One per revival</text>
      <text x="520" y="214">Repair</text>
      <text x="497" y="262" text-anchor="middle">Siege</text>
      <text x="334" y="262" text-anchor="middle">Thin</text>
      <text x="250" y="310" text-anchor="middle">They kill every living thing, causing more deaths</text>
    </g>
  </g>
</svg>
<figcaption>The temples and the undead compete for the same bodies: those in the city go back to the temple to be revived, while those in the wilds become undead. Mana ore keeps both revivals and barriers going.</figcaption>
</figure>

Temple Knights aren't the only defenders. When the undead attack a city, the nation's army, the Temple Knights, the city's guilds and any teams still in town all fight back together. Undead struck down by the Temple Knights leave no bodies behind; those killed by anyone else leave their bodies in the city.

Broken barriers need mending:

- **A city's mana barrier**: repaired by the city's church with mana ore from its own warehouse.
- **A road's mana barrier**: the city responsible for that stretch of road pays for a job, and the clergy go out to repair it.
- **Physical barriers**: repaired by the city itself, with cut stone and lumber. Each piece of cut stone restores 10 points, and each piece of lumber restores 5.

Once a road's barriers are broken, the undead can follow the road straight to the city gates. The city responsible for that road then pays the Temple Knights to go and clear them out.

## Still on the way

The temples' framework is already running in the test world, but plenty is still unfinished:

- A temple's own roster is empty for now, and most clergy are still counted as numbers.
- How serious wounds are treated, and whether it costs anything, is still being worked out.
- Bodies out in the wilds will later be collected by people the temple sends out.
- Borrowing from friends or institutions when someone can't afford their revival.
- Bishops are apostles. Gods sending apostles into battle, and the rivalry between the gods and the evil gods, only have a place reserved for now.
- Nations with deep enough faith becoming **theocracies**.

The gods of this world are still being designed too. We'll introduce them once they're settled.
