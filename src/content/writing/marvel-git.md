---
title: "The Marvel Cinematic Universe Is One Giant Git Repository"
description: "Understanding Git through the Infinity Saga, the TVA, and Avengers: Doomsday."
published: 2026-12-24
category: Software
aiAssisted: true
readingMinutes: 8
socialImage:
  src: /images/marvel-git/doctor-doom.jpg
  width: 768
  height: 432
  type: image/jpeg
  alt: Doctor Doom raises one arm beneath a green hood, his face hidden by a metal mask.
---

The entire Marvel Cinematic Universe can be interpreted as one giant Git repository. Every historical event is a commit, every alternate timeline is a branch, and the Time Variance Authority (TVA) are the repository administrators.<sup>[[1]][loki-101]</sup>

The Multiverse Saga is essentially a case study in version control, repository governance, infrastructure failure, and the consequences of unauthorized merges.

<figure class="timeline-psa">
  <div>So. You force-pushed to the Sacred Timeline.</div>
  <a href="https://tenor.com/view/captain-america-sit-down-so-you-made-high-quality-gif-24634036" title="Spider-Man: Homecoming (2017) · GIF via Tenor">
    <img class="letterbox-crop" src="https://media1.tenor.com/m/eL4KbR-1KsQAAAAd/captain-america-sit-down.gif" width="640" height="360" alt="Captain America pulls up a chair to have a word with you." />
    <span>Watch Captain America’s PSA on Tenor</span>
  </a>
  <figcaption>And now we have an incursion.</figcaption>
</figure>

**Spoilers ahead.**

<details class="spoiler">
<summary><h2>1. The Sacred Timeline</h2></summary>

**`main`**

The TVA calls its approved history the Sacred Timeline.<sup>[[1]][loki-101]</sup> In Git terms, that’s `main`. Every major event is recorded as a commit, forming a continuous history.

<figure class="film-still">
  <img src="/images/marvel-git/sacred-timeline.webp" width="750" height="314" loading="lazy" alt="A TVA monitor shows a bright line for the Sacred Timeline with a smaller offshoot between two red boundaries." />
  <figcaption>
    The TVA’s version of <code>git log --graph</code>. Follow the bright line to the point where the two histories split.
    <small>Marvel Studios’ <cite>Loki</cite> (Season 1). <a href="https://www.darbyfui.com/loki">Still via TVA screen design portfolio</a>.</small>
  </figcaption>
</figure>

<figure class="git-graph">
<svg height="119" role="img" aria-label="Five commits on main, from the Big Bang to Infinity War. HEAD points to main.">
  <text x="9%" y="24" class="ref start">main</text>
  <text x="91%" y="24" class="ref end">HEAD → main</text>
  <line x1="9%" y1="48" x2="91%" y2="48"/>
  <circle cx="9%" cy="48" r="5"/>
  <circle cx="29%" cy="48" r="5"/>
  <circle cx="49%" cy="48" r="5"/>
  <circle cx="69%" cy="48" r="5"/>
  <circle cx="91%" cy="48" r="6" class="tip"/>
  <text x="9%" y="79">Big</text>
  <text x="9%" y="100">Bang</text>
  <text x="29%" y="79">Asgard</text>
  <text x="49%" y="79">Iron</text>
  <text x="49%" y="100">Man</text>
  <text x="69%" y="79">The</text>
  <text x="69%" y="100">Avengers</text>
  <text x="91%" y="79">Infinity</text>
  <text x="91%" y="100">War</text>
</svg>
<figcaption>Each circle marks a commit. HEAD follows main as the timeline advances.</figcaption>
</figure>

| Git concept | Marvel equivalent |
|--------|--------|
| Repository | The Multiverse |
| `main` | The Sacred Timeline |
| Commit | Historical event |
| Branch | Alternate timeline |
| HEAD | Currently checked-out timeline or event |
| Variant | Alternate version of a character |
| Repository administrator | TVA |
| Repository owner | He Who Remains<sup>[[2]][loki-106]</sup> |

Under normal circumstances, history progresses through successive commits on `main`.

</details>

<details class="spoiler">
<summary><h2>2. Infinity War</h2></summary>

**A catastrophic production commit**

Thanos collects all six Infinity Stones and executes the Snap, eliminating half of all living beings.<sup>[[3]][infinity-war]</sup>

<figure class="film-still">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="/images/marvel-git/thanos-snap.jpg" width="780" height="439" />
    <img src="/images/marvel-git/thanos-snap.gif" width="600" height="251" loading="lazy" alt="Thor watches as Thanos raises the Infinity Gauntlet and snaps his fingers in a flash of light." />
  </picture>
  <figcaption>
    Thor has already struck. Thanos still has one hand free and write access to <code>main</code>.
    <small>Marvel Studios’ <cite>Avengers: Infinity War</cite> (2018). <a href="https://i.pinimg.com/originals/25/cb/2e/25cb2e8922b1ec72857c2bd229d3cb59.gif">GIF via Pinterest</a> · <a href="https://www.looper.com/148862/how-thanos-really-got-all-the-infinity-stones/">Still via Looper</a>.</small>
  </figcaption>
</figure>

```bash
git add .
git commit -m "Restore balance to the universe"
git push origin main
```

The changes have been committed, pushed and deployed to production.

Five years pass between the Snap and the Avengers’ attempt to undo it.<sup>[[4]][endgame]</sup> Simply resetting `main` would discard everything that happened during those five years.

<figure class="git-graph">
<svg height="153" role="img" aria-label="The Snap remains in the history of main, followed by five years of commits.">
  <svg viewBox="0 0 100 153" preserveAspectRatio="none">
    <path class="conflict dashed" d="M92 73 V107 Q92 120 88 120 H8"/>
  </svg>
  <svg x="8%" y="120" width="1" height="1" overflow="visible"><path class="conflict" d="M6 -5 L0 0 L6 5"/></svg>
  <text x="8%" y="24" class="ref start">main</text>
  <text x="92%" y="24" class="ref end">HEAD · 2023</text>
  <line x1="8%" y1="50" x2="92%" y2="50"/>
  <circle cx="8%" cy="50" r="5"/>
  <circle cx="44%" cy="50" r="5"/>
  <circle cx="56%" cy="50" r="5"/>
  <circle cx="68%" cy="50" r="5"/>
  <circle cx="80%" cy="50" r="5"/>
  <circle cx="26%" cy="50" r="6" class="conflict tip"/>
  <circle cx="92%" cy="50" r="6" class="tip"/>
  <text x="26%" y="83" class="conflict ref">The Snap</text>
  <text x="58%" y="83">Five years</text>
  <text x="50%" y="143" class="ref conflict">git reset</text>
</svg>
<figcaption>The arrow shows where main would land after a reset to the last commit before the Snap.</figcaption>
</figure>

</details>

<details class="spoiler">
<summary><h2>3. Endgame</h2></summary>

**`checkout`, `branch`, `cherry-pick` and `revert`**

Tony Stark works out how to navigate the Quantum Realm and return to a specific point in time.<sup>[[4]][endgame]</sup> That gives the Avengers access to historical commits.

```bash
git log --oneline
git checkout <2012-commit>
git switch -c time-heist-2012
```

Checking out an earlier commit does not modify existing history. Creating a branch allows independent changes to occur from that point onwards.

The Avengers establish multiple branches to retrieve the Infinity Stones from different points in history.<sup>[[4]][endgame]</sup>

<figure class="film-still">
  <img src="/images/marvel-git/time-heist.jpg" width="750" height="422" loading="lazy" alt="The Avengers bring their red and white gloves together in a circle on the time platform." />
  <figcaption>
    The Avengers split into teams after this huddle. The clever part of the Time Heist is how little they bring back from each timeline.
    <small>Marvel Studios’ <cite>Avengers: Endgame</cite> (2019). <a href="https://www.gamesradar.com/avengers-endgame-easter-eggs/">Still via GamesRadar+</a>.</small>
  </figcaption>
</figure>

Historical branches allow the Avengers to retrieve resources without rewriting the original timeline.

Rather than merging entire timelines, the Avengers selectively retrieve the required resources. This resembles cherry-picking changes from individual commits.

```bash
git switch main
git cherry-pick <time-heist-commit>
```

<figure class="git-graph">
<svg height="243" role="img" aria-label="Time Heist branches fork from four historical commits. The dashed arrow copies the 2012 change onto main in 2023.">
  <svg viewBox="0 0 100 243" preserveAspectRatio="none">
    <path d="M7 194 C20 194 10 24 30 24 H47" class="variant"/>
    <path d="M20 194 C33 194 23 66 40 66 H63" class="branch"/>
    <path d="M33 194 C46 194 38 108 52 108 H60" class="variant"/>
    <path d="M46 194 C58 194 54 150 66 150" class="branch"/>
    <path d="M63 66 C85 66 85 129 85 180" class="branch dashed"/>
  </svg>
  <line x1="7%" y1="194" x2="85%" y2="194"/>
  <circle cx="7%" cy="194" r="5"/>
  <circle cx="20%" cy="194" r="5"/>
  <circle cx="33%" cy="194" r="5"/>
  <circle cx="46%" cy="194" r="5"/>
  <circle cx="59%" cy="194" r="5"/>
  <circle cx="72%" cy="194" r="5"/>
  <circle cx="85%" cy="194" r="6" class="branch tip"/>
  <circle cx="30%" cy="24" r="5" class="variant"/>
  <circle cx="47%" cy="24" r="5" class="variant"/>
  <circle cx="40%" cy="66" r="5" class="branch"/>
  <circle cx="63%" cy="66" r="5" class="branch"/>
  <circle cx="52%" cy="108" r="5" class="variant"/>
  <circle cx="60%" cy="108" r="5" class="variant"/>
  <circle cx="66%" cy="150" r="5" class="branch"/>
  <svg x="85%" y="181" width="1" height="1" overflow="visible"><path class="branch" d="M-4 -5 L0 0 L4 -5"/></svg>
  <text x="51%" y="29" class="ref variant start">1970</text>
  <text x="63%" y="49" class="ref branch">2012</text>
  <text x="64%" y="113" class="ref variant start">2013</text>
  <text x="70%" y="155" class="ref branch start">2014</text>
  <text x="7%" y="224" class="ref start">main</text>
  <text x="85%" y="224" class="ref">2023</text>
</svg>
<figcaption>The dashed arrow copies the 2012 change into a new commit on main. The 2012 branch stays intact.</figcaption>
</figure>

Using the recovered Infinity Stones, Hulk reverses the effects of the Snap.<sup>[[4]][endgame]</sup>

```bash
git revert <thanos-snap-commit>
```

Unlike `git reset`, `git revert` creates a new commit that reverses the changes introduced by an earlier commit while preserving subsequent history.

<figure class="git-graph">
<svg height="125" role="img" aria-label="The Snap, five years of history and the recovered Stones remain on main. Hulk’s revert adds one final commit.">
  <text x="8%" y="25" class="ref start">main</text>
  <text x="92%" y="25" class="ref branch end">git revert</text>
  <line x1="8%" y1="52" x2="92%" y2="52"/>
  <circle cx="8%" cy="52" r="5"/>
  <circle cx="36%" cy="52" r="5"/>
  <circle cx="47%" cy="52" r="5"/>
  <circle cx="58%" cy="52" r="5"/>
  <circle cx="21%" cy="52" r="6" class="conflict tip"/>
  <circle cx="70%" cy="52" r="6" class="branch tip"/>
  <circle cx="92%" cy="52" r="6" class="branch tip"/>
  <text x="21%" y="83">Thanos’</text>
  <text x="21%" y="104">Snap</text>
  <text x="47%" y="83">Five years</text>
  <text x="70%" y="83">Stones</text>
  <text x="92%" y="83">Hulk’s</text>
  <text x="92%" y="104">Snap</text>
</svg>
<figcaption>Hulk’s revert adds a new commit. The five years between the two Snaps stay in the log.</figcaption>
</figure>

Production is restored. However, several unauthorized branches have been created.

</details>

<details class="spoiler">
<summary><h2>4. Loki Season 1</h2></summary>

**Repository administration**

During the Time Heist, the 2012 variant of Loki escapes with the Tesseract, creating an unauthorized timeline.<sup>[[4]][endgame][[1]][loki-101]</sup>

<figure class="film-still">
  <img src="/images/marvel-git/loki-tesseract.jpg" width="780" height="438" loading="lazy" alt="A handcuffed Loki holds the glowing blue Tesseract in the Stark Tower lobby just before his escape." />
  <figcaption>
    This is where 2012 forks. On <code>main</code>, Thor takes Loki back to Asgard.<sup><a href="https://www.disneyplus.com/browse/entity-d2ab699b-67da-4906-a7a4-5bc542c953cf" title="The Avengers (2012)">[5]</a></sup> On the new branch, Loki takes the Tesseract and disappears.<sup><a href="https://movies.disney.com/avengers-endgame" title="Avengers: Endgame (2019)">[4]</a></sup>
    <small>Marvel Studios’ <cite>Avengers: Endgame</cite> (2019). <a href="https://www.looper.com/428081/ranking-lokis-greatest-mcu-moments/">Still via Looper</a>.</small>
  </figcaption>
</figure>

```bash
git switch -c loki-escapes-2012
```

The TVA detects the divergence and intervenes. Its original mandate is to maintain the Sacred Timeline by eliminating unauthorized branches.<sup>[[1]][loki-101]</sup>

```bash
git switch main
git branch -D loki-escapes-2012
git push origin --delete loki-escapes-2012
```

Deleting a Git branch does not immediately destroy its underlying commits. Unreachable objects may remain until they become eligible for garbage collection.

<figure class="git-graph">
<svg height="163" role="img" aria-label="Loki’s 2012 branch loses its reference. The abandoned commits remain in the Void while main continues.">
  <svg viewBox="0 0 100 163" preserveAspectRatio="none">
    <path d="M22 48 C40 48 28 115 48 115 H86" class="old dashed"/>
  </svg>
  <line x1="8%" y1="48" x2="89%" y2="48"/>
  <circle cx="8%" cy="48" r="5"/>
  <circle cx="22%" cy="48" r="5"/>
  <circle cx="44%" cy="48" r="5"/>
  <circle cx="66%" cy="48" r="5"/>
  <circle cx="89%" cy="48" r="5" class="tip"/>
  <circle cx="48%" cy="115" r="5" class="old"/>
  <circle cx="67%" cy="115" r="5" class="old"/>
  <circle cx="86%" cy="115" r="5" class="old"/>
  <text x="22%" y="26" class="ref">2012</text>
  <text x="89%" y="26" class="ref end">main</text>
  <text x="86%" y="144" class="ref old end">loki-escapes-2012</text>
  <text x="86%" y="94" class="end">The Void</text>
</svg>
<figcaption>The TVA deletes the branch name. Its commits linger in the Void until garbage collection.</figcaption>
</figure>

In Marvel, this is represented by the Void, where pruned variants and timelines are sent to be consumed by Alioth.<sup>[[6]][loki-105]</sup>

```bash
git gc
```

Alioth is essentially Git’s garbage collector. If you checked out the lost commit, `git reflog` can help you find its hash. Once the commit is old enough and no reference or reflog protects it, `git gc` can prune it.

<figure class="timeline-psa">
  <figcaption>That one commit I was definitely coming back for</figcaption>
  <a href="/images/marvel-git/classic-loki-gc.webp" title="Loki, S1E5 · Journey Into Mystery (2021)">
    <img src="/images/marvel-git/classic-loki-gc.webp" width="544" height="288" loading="lazy" alt="Classic Loki laughs under the caption “git reflog”. As Alioth swallows him, it switches to “git gc”. Only his horned helmet remains." />
    <span>Play the animation: git reflog → git gc</span>
  </a>
</figure>

</details>

<details class="spoiler">
<summary><h2>5. Loki Season 1 finale</h2></summary>

**He Who Remains — Repository governance**

He Who Remains founded the TVA and is a variant of Kang the Conqueror.<sup>[[2]][loki-106][[7]][quantumania]</sup> In Git terms, He Who Remains is the original repository owner.

Having survived a multiversal war between his variants, he establishes a strict repository policy:

```yaml
repository: marvel-universe

branching:
  canonical_branch: main
  unauthorized_branches: forbidden
  automatic_pruning: enabled

administrators:
  - TVA

owner: he-who-remains
```

The objective is to prevent the emergence of other Kang variants and another multiversal war.<sup>[[2]][loki-106]</sup>

Every Kang variant is essentially a developer convinced that his branch should be `main`.

<figure class="film-still">
  <img src="/images/kang-quantumania.jpg" width="768" height="391" loading="lazy" alt="Kang in green and purple armour, seated inside a circular gold throne." />
  <figcaption>
    The throne makes Kang the Conqueror look like he owns the repository. In <em>Loki</em>, He Who Remains is the variant who sets the branch rules.
    <small>Marvel Studios’ <cite>Ant-Man and the Wasp: Quantumania</cite> (2023). <a href="https://d23.com/answering-import-ant-questions-about-marvel-studios-ant-man-and-the-wasp-quantumania/">Still via Disney’s D23</a>.</small>
  </figcaption>
</figure>

In the *Loki* Season 1 finale, the timeline starts branching as Loki and Sylvie confront He Who Remains. Sylvie kills him, leaving the TVA without its original authority.<sup>[[2]][loki-106]</sup>

<figure class="git-graph">
<svg height="236" role="img" aria-label="The main branch splits into Earth-838 and Earth-10005. Two Kang variants branch again.">
  <svg viewBox="0 0 100 236" preserveAspectRatio="none">
    <path d="M16 118 C30 118 21 71 32 71 H46 M16 118 C30 118 21 165 32 165 H46" class="branch"/>
    <path d="M32 71 C40 71 37 24 46 24 M32 165 C40 165 37 212 46 212" class="variant"/>
  </svg>
  <line x1="5%" y1="118" x2="46%" y2="118"/>
  <circle cx="5%" cy="118" r="5"/>
  <circle cx="16%" cy="118" r="5"/>
  <circle cx="26%" cy="118" r="5"/>
  <circle cx="36%" cy="118" r="5"/>
  <circle cx="46%" cy="118" r="5" class="tip"/>
  <circle cx="32%" cy="71" r="5" class="branch"/>
  <circle cx="32%" cy="165" r="5" class="branch"/>
  <circle cx="46%" cy="71" r="5" class="branch tip"/>
  <circle cx="46%" cy="165" r="5" class="branch tip"/>
  <circle cx="46%" cy="24" r="5" class="variant tip"/>
  <circle cx="46%" cy="212" r="5" class="variant tip"/>
  <text x="51%" y="29" class="ref variant start">kang-variant-001</text>
  <text x="51%" y="76" class="ref branch start">earth-838</text>
  <text x="51%" y="123" class="ref start">main</text>
  <text x="51%" y="170" class="ref branch start">earth-10005</text>
  <text x="51%" y="217" class="ref variant start">kang-variant-002</text>
</svg>
<figcaption>Each Earth branches from main. Each Kang variant then branches from its own Earth.</figcaption>
</figure>

```bash
git branch -a

# main
# earth-838
# earth-10005
# kang-variant-001
# kang-variant-002
# ...
```

The repository is no longer restricted to a single canonical timeline.

<figure class="film-still">
  <img src="/images/marvel-git/tva-branches.png" width="1400" height="700" loading="lazy" alt="Mobius and Hunter B-15 watch as dozens of timelines branch past the red lines on the TVA monitor." />
  <figcaption>
    That <code>...</code> is doing a lot of work.
    <small>Marvel Studios’ <cite>Loki</cite>. <a href="https://static0.srcdn.com/wordpress/wp-content/uploads/2023/06/branching-timelines-in-the-tva-in-mcu-loki.png">Still via Screen Rant</a>.</small>
  </figcaption>
</figure>

</details>

<details class="spoiler">
<summary><h2>6. Loki Season 2</h2></summary>

**Infrastructure failure**

O.B. explains that the Temporal Loom weaves raw time into a physical timeline.<sup>[[8]][loki-201]</sup> He Who Remains built in a failsafe that preserves the Sacred Timeline when too many branches form.<sup>[[9]][loki-206]</sup>

<figure class="film-still">
  <img src="/images/marvel-git/temporal-loom.jpg" width="970" height="546" loading="lazy" alt="Mobius in a protective suit walks towards the Temporal Loom as glowing strands of time converge on it." />
  <figcaption>
    Follow the strands to the narrow opening at the end of the walkway. Every new branch has to pass through that same bottleneck.
    <small>Marvel Studios’ <cite>Loki</cite> (Season 2). <a href="https://www.techradar.com/streaming/disney-plus/loki-season-2s-temporal-loom-explained">Still via TechRadar</a>.</small>
  </figcaption>
</figure>

The proliferation of timelines exceeds its capacity.<sup>[[10]][loki-204]</sup>

Loki eventually destroys the Temporal Loom and assumes responsibility for sustaining the timelines himself.<sup>[[9]][loki-206]</sup>

<figure class="git-graph">
<svg height="194" role="img" aria-label="The Temporal Loom protects the Sacred Timeline. Loki sustains the same branches side by side, each with its own tip.">
  <text x="24%" y="25">Temporal Loom</text>
  <text x="76%" y="25">Yggdrasil</text>
  <line x1="4%" y1="108" x2="44%" y2="108"/>
  <line x1="56%" y1="108" x2="96%" y2="108"/>
  <svg viewBox="0 0 100 194" preserveAspectRatio="none">
    <path d="M11 108 C21 108 17 63 29 63 H36 M11 108 C21 108 17 153 29 153 H36" class="old dashed"/>
    <path d="M63 108 C73 108 69 63 81 63 H96 M63 108 C73 108 69 153 81 153 H96" class="branch"/>
    <path d="M75 108 C85 108 81 84 91 84 H96 M75 108 C85 108 81 132 91 132 H96" class="variant"/>
  </svg>
  <circle cx="4%" cy="108" r="5"/>
  <circle cx="11%" cy="108" r="5"/>
  <circle cx="23%" cy="108" r="5"/>
  <circle cx="35%" cy="108" r="5"/>
  <circle cx="56%" cy="108" r="5"/>
  <circle cx="63%" cy="108" r="5"/>
  <circle cx="75%" cy="108" r="5"/>
  <circle cx="87%" cy="108" r="5"/>
  <circle cx="44%" cy="108" r="5" class="tip"/>
  <circle cx="96%" cy="108" r="5" class="tip"/>
  <circle cx="29%" cy="63" r="5" class="old"/>
  <circle cx="29%" cy="153" r="5" class="old"/>
  <circle cx="81%" cy="63" r="5" class="branch"/>
  <circle cx="81%" cy="153" r="5" class="branch"/>
  <circle cx="96%" cy="63" r="5" class="branch tip"/>
  <circle cx="96%" cy="153" r="5" class="branch tip"/>
  <circle cx="96%" cy="84" r="5" class="variant tip"/>
  <circle cx="96%" cy="132" r="5" class="variant tip"/>
  <text x="24%" y="185" class="ref">One timeline</text>
  <text x="76%" y="185" class="ref branch">Many timelines</text>
</svg>
<figcaption>Loki sustains the timelines together while each branch keeps its own history.</figcaption>
</figure>

The entire repository has effectively undergone an infrastructure migration.

The TVA transitions from enforcing a single-branch policy to monitoring potentially dangerous variants across multiple branches.<sup>[[9]][loki-206]</sup>

Loki is now the hosting infrastructure, although the multiverse still has a single point of failure.

<img class="timeline-meme" src="/images/marvel-git/glorious-purpose.png" width="720" height="655" loading="lazy" alt="Loki holds the branching timelines. “I am burdened with glorious purpose.” The purpose: Maintaining every branch of a repo I accidentally forked in 2012." />

</details>

<details class="spoiler">
<summary><h2>7. Multiverse of Madness</h2></summary>

**Merge conflicts**

On Earth-838, Reed Richards explains what happens when two universes collide. He calls it an incursion.<sup>[[11]][strange]</sup>

Different branches have independently accumulated changes that may be incompatible with one another.

<figure class="film-still">
  <img src="/images/marvel-git/incursion.jpg" width="800" height="450" loading="lazy" alt="Christine Palmer and Doctor Strange face a ruined New York street with cars suspended in midair." />
  <figcaption>
    Both branches put the same car on the same street. They disagree by three storeys on where the ground is.
    <small>Marvel Studios’ <cite>Doctor Strange in the Multiverse of Madness</cite> (2022). <a href="https://thedirect.com/article/captain-marvel-2-doctor-strange-2-incursion-scene">Still via The Direct</a>.</small>
  </figcaption>
</figure>

```bash
git switch earth-616
git merge earth-838
```

```text
CONFLICT (content): Merge conflict in reality
Automatic merge failed; fix conflicts and then
commit the result.
```

In Git, conflicting changes require manual resolution.

<figure class="git-graph">
<svg height="170" role="img" aria-label="Earth-616 and Earth-838 diverge. The attempted merge stops at a conflict, leaving HEAD at the Earth-616 tip.">
  <svg viewBox="0 0 100 170" preserveAspectRatio="none">
    <path d="M15 47 C33 47 20 128 41 128 H62" class="branch"/>
    <path d="M62 128 C81 128 78 47 93 47" class="conflict dashed"/>
    <path d="M57 47 H90" class="conflict dashed"/>
  </svg>
  <line x1="6%" y1="47" x2="57%" y2="47"/>
  <circle cx="6%" cy="47" r="5"/>
  <circle cx="15%" cy="47" r="5"/>
  <circle cx="32%" cy="47" r="5"/>
  <circle cx="44%" cy="47" r="5"/>
  <circle cx="57%" cy="47" r="6" class="tip"/>
  <circle cx="41%" cy="128" r="5" class="branch"/>
  <circle cx="62%" cy="128" r="5" class="branch tip"/>
  <text x="6%" y="23" class="ref start">earth-616</text>
  <text x="57%" y="23" class="ref">HEAD</text>
  <text x="62%" y="156" class="ref branch end">earth-838</text>
  <svg x="93%" y="47" width="1" height="1" overflow="visible"><path class="conflict" d="M-6 -6 L6 6 M-6 6 L6 -6"/></svg>
  <text x="96%" y="23" class="ref conflict end">Conflict</text>
</svg>
<figcaption>The conflict blocks the merge. Both branches keep their original tips until the merge commit.</figcaption>
</figure>

  ```diff
  <<<<<<< HEAD
  Reality according to Earth-616
  =======
  Reality according to Earth-838
  >>>>>>> earth-838
  ```

An incursion can destroy one or both universes.<sup>[[11]][strange]</sup>

</details>

<details class="spoiler">
<summary><h2>8. Avengers: Doomsday</h2></summary>

**`rebase` and `push --force`**

In *Avengers: Doomsday*, Doctor Doom faces a collision between universes.<sup>[[12]][doomsday]</sup> In Git terms, imagine Doom deciding that someone else’s changes have compromised his timeline.

Rather than resolving individual conflicts, Doom decides that the entire repository's history requires rewriting.

<figure class="film-still">
  <img src="/images/marvel-git/doctor-doom.jpg" width="768" height="432" loading="lazy" alt="Doctor Doom raises one arm beneath a green hood, his face hidden by a metal mask." />
  <figcaption>
    Give the man in the mask permission to force-push and his preferred timeline becomes everyone’s next pull.
    <small>Marvel Studios’ <cite>Avengers: Doomsday</cite> (2026). <a href="https://d23.com/what-to-know-before-avengers-doomsday-premieres/">Still via Disney’s D23</a>.</small>
  </figcaption>
</figure>

```bash
git switch main
git rebase -i <common-ancestor>
```

Interactive rebasing allows commits to be reordered, modified, combined or removed. The affected commits are recreated with new hashes, producing an alternative history.

Doom's objective: replace the canonical history with his preferred version.

The rewritten history is then forcibly pushed to the remote repository.

```bash
git push --force origin main
```

<figure class="git-graph">
<svg height="185" role="img" aria-label="Doom rewrites B, drops C and replays D. After a force push, origin/main points to D prime instead of D.">
  <svg viewBox="0 0 100 185" preserveAspectRatio="none">
    <path d="M12 88 C26 88 19 49 35 49 H85" class="old"/>
    <path d="M12 88 C26 88 19 127 35 127 H85" class="variant"/>
    <path d="M85 61 V112" class="variant dashed"/>
  </svg>
  <line x1="4%" y1="88" x2="12%" y2="88"/>
  <circle cx="12%" cy="88" r="5"/>
  <circle cx="35%" cy="49" r="5" class="old"/>
  <circle cx="60%" cy="49" r="5" class="old"/>
  <circle cx="85%" cy="49" r="5" class="old"/>
  <circle cx="35%" cy="127" r="5" class="variant"/>
  <circle cx="85%" cy="127" r="6" class="variant tip"/>
  <svg x="85%" y="114" width="1" height="1" overflow="visible"><path class="variant" d="M-4 -5 L0 0 L4 -5"/></svg>
  <text x="12%" y="69" class="ref">A</text>
  <text x="35%" y="28" class="ref old">B</text>
  <text x="60%" y="28" class="ref old">C</text>
  <text x="85%" y="28" class="ref old">D</text>
  <text x="35%" y="158" class="ref variant">B′</text>
  <text x="85%" y="158" class="ref variant">D′</text>
  <text x="81%" y="94" class="ref variant end">origin/main</text>
</svg>
<figcaption>Doom edits B and drops C. Replaying D on B′ creates D′. The force push moves origin/main to D′.</figcaption>
</figure>

Force-pushing can overwrite shared branch history, leaving other developers with incompatible local copies. Rewriting additional branches would require separate operations.

Doctor Doom's objective is effectively to establish a new Sacred Timeline, under his own administration.

**Doctor Doom is not a supervillain. He is a frustrated senior software engineer who has finally had enough of everyone else's Git practices.**

</details>

<details class="spoiler">
<summary><h2>The Marvel Git cheat sheet</h2></summary>

| Marvel concept | Git equivalent |
|--------|--------|
| Sacred Timeline | `main` |
| Historical event | `git commit` |
| Thanos' Snap | Catastrophic production commit |
| Time travel | `git checkout` |
| Nexus event | Branch divergence |
| Alternate timeline | `git branch` |
| Multiversal travel | `git switch` |
| Avengers' Time Heist | `git cherry-pick` |
| Hulk's Snap | `git revert` |
| TVA pruning | `git branch -D` |
| The Void | Unreachable Git objects |
| Alioth | `git gc` |
| He Who Remains | Repository owner |
| TVA | Repository administrators |
| Temporal Loom | Legacy hosting infrastructure |
| Loki | Replacement hosting infrastructure |
| Incursion | Merge conflict |
| Doctor Doom | Rogue developer with admin privileges |
| Doomsday | `git rebase -i` \+ `git push --force` |
| Secret Wars (hypothetically) | Repository-wide conflict resolution |

---

The Infinity Saga was a production incident.

The Multiverse Saga is a version control crisis.

**The real villain of the Marvel Cinematic Universe is poor Git governance.**

</details>

<details class="spoiler">
<summary><h2>Film and episode references</h2></summary>

1. [*Loki*, S1E1. “Glorious Purpose”][loki-101] · Disney+, 9 June 2021.
2. [*Loki*, S1E6. “For All Time. Always.”][loki-106] · Disney+, 14 July 2021.
3. [*Avengers: Infinity War*][infinity-war] · Marvel Studios, 2018.
4. [*Avengers: Endgame*][endgame] · Marvel Studios, 2019.
5. [*The Avengers*][avengers] · Marvel Studios, 2012.
6. [*Loki*, S1E5. “Journey Into Mystery”][loki-105] · Disney+, 7 July 2021.
7. [*Ant-Man and the Wasp: Quantumania*][quantumania] · Marvel Studios, 2023.
8. [*Loki*, S2E1. “Ouroboros”][loki-201] · Disney+, 5 October 2023.
9. [*Loki*, S2E6. “Glorious Purpose”][loki-206] · Disney+, 9 November 2023.
10. [*Loki*, S2E4. “Heart of the TVA”][loki-204] · Disney+, 26 October 2023.
11. [*Doctor Strange in the Multiverse of Madness*][strange] · Marvel Studios, 2022.
12. [*Avengers: Doomsday*][doomsday] · Marvel Studios, 2026.

</details>

[loki-101]: https://www.tvmaze.com/episodes/1984092/loki-1x01-glorious-purpose "Loki S1E1 · Glorious Purpose"
[loki-106]: https://www.tvmaze.com/episodes/2095478/loki-1x06-for-all-time-always "Loki S1E6 · For All Time. Always."
[infinity-war]: https://movies.disney.com/avengers-infinity-war "Avengers: Infinity War (2018)"
[endgame]: https://movies.disney.com/avengers-endgame "Avengers: Endgame (2019)"
[avengers]: https://www.disneyplus.com/browse/entity-d2ab699b-67da-4906-a7a4-5bc542c953cf "The Avengers (2012)"
[loki-105]: https://www.tvmaze.com/episodes/2095477/loki-1x05-journey-into-mystery "Loki S1E5 · Journey Into Mystery"
[quantumania]: https://movies.disney.com/ant-man-and-the-wasp-quantumania "Ant-Man and the Wasp: Quantumania (2023)"
[loki-201]: https://www.tvmaze.com/episodes/2550051/loki-2x01-ouroboros "Loki S2E1 · Ouroboros"
[loki-206]: https://www.tvmaze.com/episodes/2648016/loki-2x06-glorious-purpose "Loki S2E6 · Glorious Purpose"
[loki-204]: https://www.tvmaze.com/episodes/2648014/loki-2x04-heart-of-the-tva "Loki S2E4 · Heart of the TVA"
[strange]: https://movies.disney.com/doctor-strange-in-the-multiverse-of-madness "Doctor Strange in the Multiverse of Madness (2022)"
[doomsday]: https://movies.disney.com/avengers-doomsday "Avengers: Doomsday (2026)"
