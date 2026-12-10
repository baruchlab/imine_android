# The Economics of iMine

### A note on the game, its subject, and the hardware of its own restoration

**Baruch Gottlieb — December 2026** *(draft, for editing)*

Companion to *The Materiality of Digital Utopias* (ISEA 2011, Istanbul) and to
the restored iMine (2010/2026). The game lives at
[baruchlab.github.io/imine-web](https://baruchlab.github.io/imine-web/); the
code at [github.com/baruchlab](https://github.com/baruchlab).

---

## 1. The game's economy

iMine puts the player in the position of an artisanal coltan miner. Two clocks
run the life: every eight swings of the pick the game performs a *sync* — the
2010 server recorded the miner's production here, and this is where death is
rolled — and every twenty seconds a payday, where a small salary is paid and
the soldiers may take what little there is.

In the 2010 build, which survives today as the game's "2010 mode", the risk
engine was recovered intact from the recovered server source. The relevant
formulae are:

```
price    = (200 / recent_eff) × wage  +  200 / eff
cod, cot = cod_cot(price)             // a bathtub-shaped table
alive    = fate(cod)                  // per sync
stolen   = fate(cot) ? 0 : rand(0,1)  // per payday, flat
```

`price` is a simulated iPhone price computed from the collective labour of the
miner pool. The table converts it to a chance of death (`cod`) and a chance of
theft (`cot`): above $720 the risk is 40% per sync; between **$380 and $420 it
falls to 1.25% — which is what an iPhone actually cost in 2010**. The design
argument was encoded directly in the lookup table: the safest possible world
is one in which the phone costs its real price. A cheaper phone means
hyper-exploitation; a more expensive one, a broken and desperate mining
economy. Both extremes kill.

What the player is paid bears no structural relation to what they produce: a
steady digger earns on the order of nine dollars an hour at perfect, unbroken
compliance, while the tantalum they pull — worth a hundred and thirty dollars
a kilogram at reference prices — accrues to everyone but them. The game's
"exploitation rate" line shows the gap: savings against the value mined,
starting at one hundred per cent and grudgingly declining.

Two observations belong to the historical record. First, the production server
shipped with three bugs (a broken clamp function, an undefined variable, an
operator-precedence error) which together pinned every miner's risk at the
maximum within seconds of starting: *"it is not possible to win at iMine"*
was, accidentally, a true description of the server's arithmetic. The
restoration implements the documented intent and preserves the broken code in
the site archive. Second, the wage slider was a trap in the original design:
demanding four times the pay moved the simulated price into the lethal band —
thirty-two times the risk for four times the salary. Compliance was the only
surviving move, which was the point.

In the "survival mode" added in 2026 the pay structure was changed to the
piece-rate system of the real Kivu economy: ore is bought per kilogram at a
trader's price that swings daily between roughly a fifth and a third of
reference value, and each game-day of five minutes a food bill of two dollars
must be paid. Miss it and malnourishment erodes the miner's strength; three
missed days and the miner is dead. This is closer to the recorded reality —
two to four dollars a day at Rubaya-type sites, minus soldiers' taxes, minus
the store credit, minus everything.

## 2. What the equation omits

The 2010 price relation prices the *handset*. But the useful phone — the
object about which all the emancipatory rhetoric is uttered — is the handset
*plus* the amortized service stack without which it is a glass brick: cloud
accounts, application infrastructure, cellular and fibre networks, and the
generating plant behind all of it. This hardware budget is entirely missing
from the game's formula, and, what is more, it is missing from the accounting
of the phone itself.

Apple's lifecycle reports — the most honest such documents available — draw
the boundary exactly at the wall socket. An iPhone's lifetime footprint is on
the order of **78 kg CO₂e, of which about 81% is emitted before the phone is
ever switched on**; the use stage, some 16%, counts charging only. The
per-device amortized share of the datacenters that give the device its
purpose, the base stations, the turbines, is precisely the term that the
standard methodology cannot attribute and therefore does not count. Some 225
million iPhones sold in a single recent year implies, on Apple's own figures,
on the order of 17 megatonnes of CO₂e — before a single one of them has
performed its first search.

The consequence for the game is sobering. The exploitation rate, shocking at
roughly ninety-five per cent, is a *lower bound*: measured against the true
denominator of the useful phone — handset plus services plus energy
infrastructure — the miner's share of the value chain is smaller still. The
game, if anything, was generous.

## 3. The successor mine

The 2010 economy extracted tantalum at the mine gate. The stack on which this
restoration runs extracts something else, but at the same structural
position. Data centres consumed roughly **485 TWh in 2025 — about 1.5% of all
electricity generated on Earth** — and are projected to double by 2030; the
United States alone accounts for some 45% of the current draw. AI-optimized
server racks draw 40 to 60 kilowatts each, several times a conventional rack,
and the electricity demanded by the manufacture of AI chips reportedly rose
by more than 350% in a single year. The grammar of the essay repeats itself
at higher voltage: material labour and energy at the bottom, weightless
rhetoric at the top.

*"The electricity which glows this screen-full of hopeful emancipatory
meritocratic rhetoric is generated by turbines which have to be built in
highly hegemonic systems all the way down."* I wrote that about the phone in
2011. It now describes the rebuild's own tools.

## 4. This restoration's ledger

If hardware is "a record, an archive of the social conditions of its
emergence," then this restoration must inscribe itself in the same account.
What follows is the ledger of this rebuild, as far as it can be honestly
estimated. The provider side cannot be metered from here; where a figure is a
guess, it is labelled a guess.

| Item | Estimate | Confidence |
|---|---|---|
| LLM-assisted reconstruction of the game (parsing, porting, testing; a long session over some weeks) | order of 0.2–2 kWh of datacenter GPU energy | low — provider-side, undisclosed |
| Cloud CI builds of the APK (ephemeral VMs, SDK and dependency downloads) | roughly 0.05–0.15 kWh per run; several runs | medium |
| — including the false starts: oversized pushes retried more than once | several times the above | high |
| Static hosting and CDN delivery of the ~600 KB game | negligible per visit; the fixed, replicated infrastructure hums regardless | structurally certain, numerically small |
| Development machine, home router, ISP, the cables between | tens of watts, many hours | high |
| The handset that will run the APK | 55–78 kg CO₂e embodied, ~81% before first power-on | high (manufacturer's own figure) |

Two confessions belong in this column. First, the restoration's most
wasteful episode — pushing a 345-megabyte repository, repeatedly, because a
content-management system had been swept into the commit — is recorded here
in the spirit in which it occurred: the cloud makes waste invisible, and this
note declines the invisibility. Second, the "offline edition" of the game is
not offline in its provenance. It is a *snapshot* of a cloud process — parsed
by datacenter GPUs, assembled in ephemeral build machines, ferried through
content-delivery networks. The APK that never phones home still carries the
datacenter inside it, the way the iPhone carries the pit inside its
capacitors.

## 5. The loop closes

One last entry, and it is the reason for this note. Tantalum's unique
properties — heat resistance, stability — make its capacitors the components
of choice for the voltage regulation of high-density computing equipment.
The servers that performed this restoration regulate their power, in part,
with capacitors built from coltan. The mine is inside the machine that tells
the mine's story.

This is not an irony to be resolved but a fact to be inscribed. I have
claimed elsewhere that hardware persists as an archive of the conditions of
its emergence; the restored iMine is now also an archive of its own
conditions — GPU clusters, build farms, undersea cables, and Kivu's labour
running quietly underneath all of them. The game says of the phone what the
note says of the game. The player who taps the miner taps through sixteen
years and several mines, and the stack hums, imperceptibly, either way.

---

*Sources: the recovered iMine server source (imine_functions.php, pay.php,
diging.php; recovered December 2026); Apple Product Environmental Reports
(iPhone lifecycle; accessed December 2026); IEA, Energy & AI (2025);
Greenpeace East Asia / Data Center Dynamics reporting on AI manufacturing
electricity (2025); IPIS and Fairphone field studies of Kivu miner earnings
(2016–2021); B. Gottlieb, "The Materiality of Digital Utopias," ISEA 2011.
Uncertainty is asserted, not hidden, wherever the infrastructure's owners
decline to meter themselves.*
