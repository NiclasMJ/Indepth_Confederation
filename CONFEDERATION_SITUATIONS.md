# Confederation Situations — Revised Implementation Plan

Revision of *"CK3: Confederation Situations — Complete Political System Design Concept"*,
checked against the base CK3 game files (no AGOT, no other mods). Every mechanic is
marked with what the engine actually offers.

| Mark | Meaning |
|---|---|
| ✅ **Native** | Exists in base CK3; vanilla script uses it. Reuse. |
| 🔧 **Build** | Not native, but buildable from base-game effects, triggers, variables and events. |
| ⚠️ **Prototype** | Should work, but nothing in vanilla proves it. Test in-game before building on it. |
| ❌ **Scrap / replace** | Not possible as written, or duplicates a native system. A replacement is given. |

File paths below are relative to `Crusader Kings III/game/`.

---

## 0. Verdict in one page

The concept is **feasible**. Most of the hard engine problems already have a
vanilla solution:

| Concept need | Base CK3 answer |
|---|---|
| A confederation as an engine object | ✅ `common/confederation_types/` — data-driven types with join/leave hooks, validity check and **native cohesion (0–100)** |
| Situation covering exactly the members' lands | ✅ Non-unique situation + empty sub-region filled at runtime with `add_character_realm_to_sub_region` / `add_dejure_title_to_sub_region` (the natural-disaster situation does exactly this) |
| One situation per confederation | ✅ `is_unique = no`; `start_situation = { type = … save_scope_as = … }` |
| Political factions inside the confederation | ✅ Participant groups as "movements" — the dynastic cycle (`tgp_dynastic_cycle.txt`) sorts characters into groups by a character variable, and groups can carry variables |
| Phases that move forwards *and* backwards | ✅ `future_phases` can list any phase; scripted `change_phase` on the sub-region |
| Kingdom/Empire from a confederation | ✅ `confederation_kingdom_decision` (`common/decisions/dlc_decisions/mpo/mpo_decisions.txt`) already does `create_dynamic_title` + mass `change_liege` |
| Elective crown for the new realm | ✅ `confederation_elective_succession_law`, `feudal_elective_succession_law` etc. |
| "Founding member privileges" | ✅ Vassal contract special rights: `succession_rights`, `war_declaration_rights`, `council_rights`, `coinage_rights`, `title_revocation_rights` (`common/subject_contracts/contracts/special_contracts.txt`), set with `vassal_contract_set_obligation_level` and lockable with `set_subject_contract_modification_blocked` |
| Coalition war against a would-be dictator | ✅ Custom CB + `add_attacker` / `add_defender` on the war scope |
| Foreign hegemony | ✅ Tributary system (`start_tributary`, `default_tributary.txt` contracts) |
| Secret ambitions | ✅ Custom `secret_types` + `add_secret` |
| Assemblies | ✅ Custom activity type (optional; an event chain is enough for the MVP) |
| A screen for the player | ✅ The vanilla **confederation tab** (HUD button, map icon, member list, cohesion bar) opens for any non-house-based type. It becomes the main screen; the situation window is secondary (§6) |

What does **not** exist and has to be built in script:
- A **leader** for character-based confederations. Only house-based blocs have `leading_house`.
- **Elections** between independent peers. CK3 elections only run for a held title's succession.
- **Every situation value except cohesion.**
- **Enforcement of "constitutional rights"** between independent rulers. Hard blocks would mean overriding every vanilla CB file, so violations are penalised instead.
- **Our content in the confederation tab.** The tab only knows vanilla data and two hardcoded vanilla decisions, so `gui/window_confederation.gui` needs a full-file override.

What gets **scrapped or merged**:
- *Autonomy* as a separate value. It mirrors Centralization.
- *Phase V* as a phase. Endings are outcomes, not phases.
- *Constitutional Transformation* as a third pipeline. It merges into Legitimate Unification.
- Four dictatorship governments. One law group replaces them.
- A literal shared army or shared diplomacy.
- Using CK3 *factions*. They only work vassal-against-liege.

---

## 1. Engine building blocks (verified in base files)

### 1.1 Confederation types — `common/confederation_types/`
Documented in `_confederation_types.info`. Vanilla ships `nomadic_confederation`
(character-based) and the `house_bloc_*` types (house-based).

Usable fields:
- `is_valid_member_character` (trigger)
- `on_member_character_joined` and `on_member_character_left` (effects; root = confederation, `scope:character` = the member)
- `is_valid_confederation` (trigger). On failure the engine destroys the confederation and runs `on_confederation_destroyed`.
- `cohesion_base_change_monthly` (scripted value)
- `cohesion_soft_cap` (scripted value)
- `cohesion_level = { cohesion_threshold, parameters, <member modifiers> }`

Effects and triggers:
- `create_confederation = { name type leader }`
- `add_confederation_member`, `remove_confederation_member`
- `disband_confederation`
- `set_confederation_name`, `set_confederation_color`
- `change_cohesion`, `set_cohesion`
- `cohesion` (trigger), `has_cohesion_level_parameter`
- `is_confederation_member`, `is_member_of_confederation`
- `every_confederation_member`
- Global on_actions: `on_confederation_join` and `on_confederation_leave`

Vanilla restrictions (they apply only to vanilla's decisions and interactions, not to the engine):
- Tribal or nomadic government only.
- Duchy tier or below.
- Gated behind `has_mpo_dlc_trigger`.

**→ Define our own type.** Don't reuse `nomadic_confederation`. A dedicated type lets feudal and clan
rulers join and avoids overriding a vanilla file. To also cover vanilla nomadic
confederations, the nomadic type's join/leave hooks must call our shared sync
effect. That means overriding `00_confederation_types.txt`, which is a compatibility cost. Make it optional.

### 1.2 Situations — `common/situation/situations/_situations.info`
- `is_unique = no` allows many instances of one type. Address each instance through a saved scope or variable, not `situation:<type>`.
- Sub-regions can start empty. These four effects work on a sub-region scope:
  - `add_dejure_title_to_sub_region`
  - `remove_dejure_title_from_sub_region`
  - `add_character_realm_to_sub_region`
  - `remove_character_realm_from_sub_region`
- Iterate the area with `every_situation_sub_region_county`.
- Participant groups:
  - `auto_add_rulers = yes`, `require_realm_in_sub_region`
  - `is_character_valid` (re-checked: "can stay in this group")
  - `on_join` and `on_leave`
  - A character lands in the **first** group they're valid for. Groups are re-sorted when the trigger's inputs change; the dynastic cycle switches a movement just by setting `var:movement_member`.
- Manual control: `add_manual_participant`, `remove_manual_participant`.
- Phases:
  - Each phase has `on_start` and `on_end`, `max_duration`, `future_phases` (catalyst points, `takeover_type`) and `parameters`.
  - `modifier_named_sets` hold modifiers per participant group.
  - Scripted switch: `change_phase = { phase = … }` on the sub-region.
- Catalysts: `common/situation/catalysts/`, fired with `trigger_situation_catalyst` / `activate_situation_catalyst`.
- Hooks: `on_start`, `on_end`, `on_monthly`, `on_yearly`, `on_join`, `on_leave`. End with `end_situation`.
- GUI: `gui_window_name` and `gui_participation_window_name` can point at **our own widget file**, so the situation window needs no vanilla `.gui` override. The main screen is the confederation tab, though (§6).

### 1.3 Other native systems used
| System | Where | Used for |
|---|---|---|
| `create_dynamic_title` (tier kingdom/empire), `create_title_and_vassal_change`, `change_liege`, `change_title_holder`, `resolve_title_and_vassal_change` | `confederation_kingdom_decision` | All unification endings |
| Title succession laws, `add_title_law` | `common/laws/01_title_succession_laws.txt` | Elective vs hereditary crown |
| Vassal contract rights, `vassal_contract_set_obligation_level`, `set_subject_contract_modification_blocked` | `common/subject_contracts/` | Founding privileges and concessions |
| `start_war`, `add_attacker`, `add_defender`, `remove_participant`, `end_war` | many CBs | War for Supremacy, Separatist War |
| `on_war_started`, `on_war_won_attacker`, `on_war_won_defender`, `on_war_white_peace` | `common/on_action/war_on_actions.txt` | Rights violations, external-threat crises |
| `on_death`, `on_title_gain`, `on_title_gain_inheritance`, `on_title_lost` | on_action files | Re-syncing the area, member succession |
| `start_tributary`, `end_tributary` | `00_tributarize.txt`, tributary contracts | Foreign hegemony |
| `create_alliance`, `break_alliance` | vanilla interactions | Common Foreign Policy institution |
| `spawn_army` | vanilla events | Treasury-funded confederal levies |
| Secrets (`add_secret`, custom `secret_types`) | `common/secret_types/` | Secret ambitions |
| Activities (custom `activity_types`) | `common/activities/` | Confederal Assembly (later stage) |
| Custom laws (realm law group) | `common/laws/` | Dictatorship regime |

### 1.4 Name collisions with native mechanics
Base CK3 already uses some of the concept's words for other things:
- **Influence** is a currency for administrative governments.
- **Legitimacy** is a native character mechanic (`has_legitimacy_flag`).
- **Cohesion** is the native confederation value (good: reuse it).

| Concept term | Plan term |
|---|---|
| Political Influence | **Standing** |
| Legitimacy of Leadership | **Mandate** (native legitimacy is an *input* to it) |
| Confederation Cohesion | native **cohesion** |

---

## 2. Section-by-section review of the concept

| § | Concept item | Verdict | Plan |
|---|---|---|---|
| 1 | Six outcomes | ✅/🔧 | Keep all. Preservation and Reform are states the situation can sit in, not endings. |
| 2 | Situation per confederation, members + whole realm | ✅ | Sub-region sync (§4.2). |
| 2 | Vassals influence liege, not participants | ✅ | No participant group accepts non-independent rulers. Vassal opinion feeds Standing. |
| 2 | No fixed duration | ✅ | No `max_duration` on the base phase. |
| 3.1 | Cohesion | ✅ Native | Use confederation `cohesion`. Monthly drift is a scripted value reading the situation's state. |
| 3.2/3.3 | Centralization **and** Autonomy | ❌ Merge | The concept defines low autonomy as accepting common authority, which is just high centralization. One axis, **Centralization 0–100**. "Autonomy" lives on as each member's *desire*, part of stance scoring. |
| 3.4 | Legitimacy of Leadership | 🔧 Move | Per-character **Mandate**, only on the leader and declared candidates. It isn't a property of the confederation. |
| 3.5 | Military Domination | 🔧 Move | Per-character **Domination**, only on declared aspirants. Earned by events (wars won against members, capitals occupied), never by army size alone. |
| 3.6 | Internal Tensions | 🔧 | Situation variable **Tension 0–100**. |
| 3 | Value interactions table | 🔧 | Becomes the drift formulas in §4.4. |
| 4 | Five factions | ✅ via participant groups | Five stance groups. The CK3 faction system can't be used: factions only form against one's own liege. |
| 4 | Stance calculation from traits, opinion etc. | 🔧 | Score per stance (scripted values) plus hysteresis (§4.6). |
| 5 | Confederation leader | 🔧 | `var:confed_leader` on the situation plus a character modifier. **Not a title**: a titular title would raise the leader's tier and break tier-based logic. |
| 5 | Elections | 🔧 | Scripted weighted vote (§4.7). Native elections need a held title, so they can't be used here. |
| 5 | "Recognized Protector" after several terms | 🔧 | Counter variable plus a permanent modifier; feeds Mandate. |
| 5 | Influence vs Support | 🔧 | Standing = computed scripted value, never stored. Support = sum of Standing of members whose `var:confed_backs` points at the candidate. |
| 5 | Seven ambitions | 🔧 Trim | Several duplicate stances (Preserve ≈ Confederalist, Reform ≈ Centralist, Dismantle ≈ Separatist). Keep only the four **personal-power** ambitions: *Unifier, Protector, Supremacy, Independence*. Secret ones are custom secret types, public ones a character variable. |
| 6 | Five phases | ❌ Trim to four | Phase V "Final Settlement" isn't a state you stay in. Endings fire from Phase IV (or III for dissolution) and either end the situation or reset it to Phase I. |
| 6 | Condition-based progression, backwards moves | ✅ | Catalyst points for event-driven pushes, plus a monthly threshold check calling `change_phase` (§4.5). |
| 7 | Event categories | ✅ | All buildable. Each event must touch a real CK3 lever (opinion, rivalry, claim, gold, hooks), not just a value. |
| 7.4 | "Flee" option in the ultimatum | ❌ Reword | Rulers don't flee their realm. Replace with **Seek foreign protection** (become a tributary of an outside power, §4.10). |
| 8 | ~35 decisions | 🔧 Trim | Too many for the decision list. Split into: (a) decisions for things you do alone, (b) **character interactions** for anything aimed at another member (back a candidate, mediate, demand recognition, ultimatum). §5 has the cut list. |
| 9.1 | Legitimate Unification | ✅ | Follow the vanilla `confederation_kingdom_decision` effect. Adds a recognition round and concessions mapped to vassal-contract rights. |
| 9.1 | Elective vs hereditary monarchy | ✅ | Pick the succession law on the new title. |
| 9.1 | "Permanent seats in the royal council" | ✅ | `council_rights` special contract right. |
| 9.1 | Founding Monarch / Member Privileges modifiers | ✅ | Timed character modifiers plus locked contract rights that unlock after N years (renegotiation). |
| 9.2 | Ultimatum + War for Supremacy | ✅/🔧 | Custom CB, resisters added as defenders (§4.9). |
| 9.2 | Four dictatorship regimes as governments | ❌ Replace | A new government is a huge cost: holdings, laws, AI, every `government_has_flag` check in vanilla. Use **one custom realm-law group** "Regime" (Military Rule / Personal Rule / Authoritarian Crown) plus a permanent founder modifier. |
| 9.2 | Dictatorship instability | ✅ | Free: once members are vassals, vanilla independence factions, schemes and succession apply. Add an opinion malus for ex-members and a factionalism modifier. |
| 9.3 | Constitutional Transformation | ❌ Merge | Ends with the same effects as Legitimate Unification; the only difference is who drives it and which law is chosen. One **Founding Assembly** pipeline with two entry routes (§4.8). |
| 9.3 | "Confederated Kingdom" / "Imperial Federation" | 🔧 | Elective law + maximum special rights locked + low crown authority. No new mechanic needed. |
| 10.1 | Peaceful dissolution | ✅ | Vote, then `disband_confederation` + `end_situation`. |
| 10.1 | Successor unions | 🔧 Later | Possible (`create_confederation` per bloc, start a new situation) but costly. Stage 6. |
| 10.1 | Transitional council | ❌ Scrap | No gameplay beyond a modifier. |
| 10.2 | Violent dissolution | ✅/🔧 | Separatist War CB (§4.11). |
| 10.3 | Forced dissolution | ✅ | `is_valid_confederation` in the type, e.g. fewer than 2 independent members. The engine destroys it and `on_confederation_destroyed` ends the situation. |
| 11 | Institutions | 🔧 | Situation flags plus effects. See §4.12 for what each really does. |
| 11 | Common Army as a real shared army | ❌ Replace | Men-at-arms can't be shared. Use: (1) defensive auto-join (vanilla `confederation_defensive_wars_tt` pattern with `add_defender`), (2) treasury-funded `spawn_army` levies for the leader in confederation-wide wars. |
| 11 | Common Chancellery / "unified diplomacy" | 🔧 Reduce | No shared diplomacy in CK3. The institution forms alliances between all members with `create_alliance` and blocks members from allying with confederation enemies (penalty-based). |
| 12 | Member rights | 🔧 Penalty-based | Rights are situation flags. **Hard blocks are scrapped**: stopping a CB means overriding vanilla CB files. Violations are detected in `on_war_started` and similar hooks and cost cohesion/tension/opinion (§4.13). |
| 12 | Right of Succession / Taxation / Diplomacy / Military Command | ❌ as engine rules | No way to stop an independent ruler changing their own laws or diplomacy without overriding vanilla files. Kept as flags that gate reforms and feed stance scores only. |
| 13 | Foreign Hegemony | ✅ | Each member becomes a tributary of the hegemon (`start_tributary`). The situation continues with a hegemony flag. |
| 14 | Crises | 🔧 | Event chains triggered from on_actions plus situation flags. |
| 15 | Seven individual member values | 🔧 Trim | Store only Stance, Backs (whom they support), Mandate (candidates), Domination (aspirants). Loyalty, Ambition, Unification Support, Military Commitment are *derived* scripted values. Storing them means keeping them in sync forever. |
| 16.6 | Successor inherits participation | ⚠️ | Situation side is automatic (`auto_add_rulers`). Confederation membership for heirs (and partition heirs) must be tested; character variables do **not** transfer and must be recalculated (§4.3). |
| 17 | Module split | ✅ | See §7 for the file map. |
| — | (not in concept) Player-facing screen | ✅/🔧 | Build on the vanilla confederation tab, which opens automatically for our type. Override it to show leader, values, stances and our decisions (§6). |
| 17 | Situation attached to the confederation, not the leader | ⚠️ | Store the situation on the confederation if confederation scopes accept variables; otherwise keep a global list of pairs (§4.1). |
| 19 | Three starting types | 🔧 | Starting values plus starting institution flags, chosen at creation. Same type, no extra files. |

---

## 3. What has to be built (summary)

1. **Confederation type** `political_confederation`, plus decisions and interactions to found, invite, join and leave. Vanilla's only work for tribal/nomadic rulers.
2. **Situation type** `confederation_fate`: one sub-region, five stance groups, four phases, catalysts.
3. **Sync layer**: confederation ↔ situation area and participants.
4. **Value layer**: Centralization and Tension on the situation; Mandate and Domination on characters; cohesion drift.
5. **Stance engine**: scoring, hysteresis, recalculation on succession.
6. **Leadership**: leader variable, elections, no-confidence.
7. **Event packs**: general, centralization, legitimacy, domination, dissolution, crises.
8. **Decisions and interactions**, trimmed (§5).
9. **Endings**: Founding Assembly, Ultimatum + War for Supremacy, Peaceful and Violent Dissolution, Foreign Hegemony.
10. **Institutions and rights**: flags, monthly effects, violation detection.
11. **GUI**: override of the vanilla confederation tab as the main screen, a few scripted GUIs for checks and buttons, and later an optional custom situation window (§6).
12. **Localization and custom loc** for leader titles per culture or government ("Speaker", "High Chief", "Protector").

---

## 4. Pseudocode for the parts that aren't straightforward

All blocks below are **pseudocode**: they describe logic, not final CK3 syntax.

### 4.1 Lifecycle: creating the pair
```
ON confederation founded (our decision/interaction):
    create_confederation(type = political_confederation, name, leader = founder)   # ⚠️ see §8 #1
    start_situation(type = confederation_fate, start_phase = established) → SIT
    link(CONF, SIT):
        if confederation scope accepts variables:   CONF.var:fate_situation = SIT     # ⚠️ §8 #7
        else: global list "confed_pairs" of {conf, sit}; resolve via every_in_global_list
    SIT.var:confederation   = CONF
    # Values live on CONF if it accepts variables: the confederation tab reads them directly (§6.3).
    # Otherwise they live on SIT and the tab reads the player's own confederation's situation
    # through a mirror variable on the player character. "SIT.var:" below means "the values home".
    SIT.var:confed_leader   = founder
    SIT.var:centralization  = start_type.centralization   # loose 15 / organized 40 / military 30
    SIT.var:tension         = start_type.tension
    set starting institution + right flags on SIT from start_type
    for each member M: sync_add_member(SIT, M)

ON_CONFEDERATION_DESTROYED (type hook) or dissolution ending:
    SIT.cleanup_effect   # remove modifiers, flags, char vars listed in §4.14
    end_situation(SIT)
```
**Guard against duplicates** (concept §17): founding is blocked if the founder is already a
member, and `start_situation` is only ever called from this one effect.

### 4.2 Keeping the area equal to the members' realms
`add_character_realm_to_sub_region` probably copies the realm once and does **not**
follow later changes. The dynastic cycle re-syncs its area itself, which suggests this. So the
area needs explicit re-syncing.

```
sync_add_member(SIT, M):
    remove_from_other_situation_areas(M)          # sub-regions of different situations may not be allowed to overlap ⚠️ §8 #3
    SIT.sub_region:confed_lands.add_character_realm_to_sub_region(M)
    M.var:confed_situation = SIT
    recalc_stance(M)                               # §4.6 – puts M into a stance group

sync_remove_member(SIT, M):
    SIT.sub_region:confed_lands.remove_character_realm_from_sub_region(M)
    clear M.var:confed_situation, confed_stance, confed_backs, confed_mandate, confed_domination
    if M == SIT.var:confed_leader: start_leadership_election(SIT)

rebuild_area(SIT):                                 # run yearly and after big title shuffles
    for each county C in sub_region:
        if C.holder.top_liege NOT member of SIT.confederation: remove C
    for each member M: add_character_realm_to_sub_region(M)

Triggers that call these:
    type.on_member_character_joined  → sync_add_member
    type.on_member_character_left    → sync_remove_member
    on_title_gain / on_title_lost    → if top_liege is member: add/remove that county only (cheap)
    on_yearly (situation)            → rebuild_area (safety net)
```

### 4.3 Member succession (concept §16.6)
```
ON on_title_gain_inheritance (root = heir, title = old member's primary title):
    if previous holder had var:confed_situation = SIT:
        if heir is now independent AND not a confederation member:
            ⚠️ test whether the engine already carries membership over (§8 #5)
            if not: add_confederation_member(heir)       # fires sync_add_member
        recalc_stance(heir, fresh = yes)                 # no inherited stance; personality decides
        heir.var:confed_backs = none                     # must re-declare support
        if heir held a public ambition: drop it (ambitions are personal)
    partition heirs who end up independent: same treatment, each one becomes a member
```

### 4.4 Value drift (monthly, situation `on_monthly`)
Use real CK3 inputs rather than abstract numbers. Clamp everything to 0–100.

```
Δcentralization/month =
      +0.3 per active institution
      + 0.5 * (centralist_standing_share − particularist_standing_share)
      − 0.3 if a member is at war with another member
      + leader bonus if leader is Centralist (0.2)

Δtension/month =
      + 0.4 * (number of members at war with each other)
      + 0.2 * (stance spread: standing share of the two most opposed blocs)
      + 0.3 if centralization > 60 AND mandate_of_leader < 40       # "centralization without legitimacy"
      − 0.3 if leader is mediating (active mediation flag)
      − 0.5 if confederation is at war with an outside power        # rally-round-the-flag
      natural decay −0.2

cohesion_base_change_monthly (native, in the confederation type) =
      + 0.1 * average opinion between members / 10
      − 0.05 * tension
      + 0.5 if Common Foreign Policy institution
      − 1   per member who violated a right this year (decays)
```
These are starting numbers for tuning, not balance.

### 4.5 Phase transitions
Four phases: `established` → `awakening` → `struggle` → `crisis`. Each lists every other phase
in `future_phases`, so it can move backwards.

```
monthly_phase_check(SIT):
    P = current phase
    target = P
    if P == established and (centralization > 35 OR tension > 30)              → awakening
    if P == awakening   and count(stance groups with standing share ≥ 20%) ≥ 2 → struggle
    if P == struggle    and (leadership_dispute OR constitution_proposed
                             OR member_vs_member_war)                          → crisis
    # regressions
    if P in {awakening, struggle, crisis} and tension < 15 and cohesion > 70
         and no pending proposal for 2 years                                    → one phase back
    if P == crisis and proposal failed                                          → struggle
    if target != P: sub_region.change_phase(target)

Catalysts (event-driven pushes; takeover_type = points):
    catalyst_reform_proposed       → awakening +30, struggle +10
    catalyst_member_war            → struggle +40, crisis +20
    catalyst_leader_died           → struggle +25
    catalyst_external_threat_won   → established +40   (pulls back)
```
Endings never happen through a phase change. They're decisions or events available only in
`crisis` (unification, supremacy) or from `struggle` onward (dissolution).

### 4.6 Stance engine
Stances = participant groups, in this order (first valid wins):
`separatist`, `authoritarian`, `centralist`, `particularist`, `confederalist` (catch-all).

```
stance_score(M, S) = scripted value per stance:
    centralist:    +ambitious, +diligent, +high Standing, +shares faith/culture with majority,
                   +opinion of leader, +holds Unifier ambition (large)
    particularist: +stubborn, +paranoid, +greedy, +small realm, +right flags that protect them
    authoritarian: +wrathful, +arrogant, +high military strength vs average,
                   +opinion of current Supremacy aspirant, +holds Supremacy ambition (large)
    separatist:    +different culture/faith from majority, +low opinion of leader,
                   +rights violated against them (memory/var), +border with outside ally
    confederalist: +content, +just, +trusting, +high cohesion, +rights intact
    all:           + memory of recent political events (var counters, decay yearly)

recalc_stance(M, fresh):
    best = argmax_S stance_score(M, S)
    current = M.var:confed_stance
    if fresh OR current missing:           M.var:confed_stance = best
    elif score(best) > score(current) + 15:  M.var:confed_stance = best     # hysteresis
    # setting the var is enough: group membership re-sorts (vanilla dynastic cycle does the same)

Run: yearly per member, on_join, on succession, and after any event that changes opinions a lot.
```
Players choose their stance through a decision. The AI is recalculated.

### 4.7 Leadership and elections
```
start_leadership_election(SIT):            # leader died / abdicated / no-confidence passed
    SIT.var:election_open = yes, ends in 6 months
    candidates = members who took the "Stand for Leadership" decision
                 (AI: ai_will_do from Standing + ambition)
    if none: richest-Standing member auto-candidate

each month while open:
    for each member V (not a candidate):
        choice = argmax_C vote_score(V, C)
        vote_score = opinion(V,C) + 20 * same_stance(V,C) + 10 * Standing(C)/max
                     + 15 if V has hook on... (no: hooks force vote, see below)
                     + concessions promised by C to V (var)
        if V is player: event lets them pick; default = choice
        V.var:confed_backs = choice
    a candidate may "Use Hook" interaction on a voter → forces V.var:confed_backs

close election:
    support(C) = Σ Standing(V) where V.var:confed_backs == C   (+ C's own Standing)
    winner = argmax support
    SIT.var:confed_leader = winner; winner.var:confed_mandate += 10
    winner.var:terms_served += 1; if ≥ 3 → "Recognized Protector" modifier
    losers with support ≥ 30% → tension +10, catalyst_contested_election

no-confidence (decision for any member, cooldown):
    passes if Σ Standing of members backing "remove" > 50% → start_leadership_election
```
Standing is a scripted value, never stored:
`Standing = sub_realm_size + max_military_strength/100 + prestige_level*5 + (leader ? 15 : 0) + vassal_opinion_avg/10`.

### 4.8 Founding Assembly (Legitimate Unification + Constitutional Transformation)
Two entry routes, one pipeline:
- **Unifier route:** a member with Mandate ≥ 60 and the Unifier ambition takes "Convene a Founding Assembly".
- **Constitutional route:** in `crisis`, with centralization ≥ 70 and cohesion ≥ 60, the leader takes "Proclaim a New Constitution". The crown goes to an election (§4.7) or, for the elective constitutions, to the current leader.

```
founding_assembly(SIT, crown_candidate K, constitution):
    for each member M ≠ K:  fire recognition event
        options (AI weight from stance + opinion + Standing ratio):
            recognize                         → M.var:recognizes = yes
            recognize_for_concessions(list)   → M.var:recognizes = yes, store requested rights
            demand_autonomy_guarantees        → recognizes only if K accepts (K gets event)
            oppose                            → M.var:recognizes = no
            back_rival(R)                     → M.var:confed_backs = R
    after 3 months:
        share = Σ Standing(recognizers) / Σ Standing(all members)
        if share < 0.6: fail → tension +20, catalyst_failed_constitution, phase back to struggle
        else: proclaim(K, constitution)

proclaim(K, constitution):     # mirrors vanilla confederation_kingdom_decision
    create_dynamic_title(tier = kingdom | empire, name from culture) → NEW
    create_title_and_vassal_change(type = created); NEW.change_title_holder(K)
    for each recognizer M: change_liege(M → K)
    resolve change
    NEW.add_title_law( elective constitution ? feudal_elective / confederation_elective
                                              : K's current succession law )
    for each recognizer M:
        for each conceded right R: M.vassal_contract_set_obligation_level(R, granted)
        set_subject_contract_modification_blocked = yes      # locked for N years
        add modifier founding_member_privileges (timed)
        schedule unlock event after N years → renegotiation
    opposers: removed from confederation, become independent
              K gets a "Claim of the Founding" CB against them (§4.9 uses the same war shape)
    K: add modifier founding_monarch
    disband_confederation; end_situation
```
"Confederated Kingdom" / "Imperial Federation" = elective law + all rights granted + locked
longer + a low starting crown authority.

### 4.9 Ultimatum and War for Supremacy
```
Domination gain (aspirant A only, i.e. A has Supremacy ambition):
    + war won against a member       +20
    + member capital occupied         +5 each (on_war_won check / monthly occupation scan)
    + "Seize Confederal Institutions" +15 (needs Domination ≥ 40)
    − war lost against a member      −25
    decays −1/year while no conflict

Issue Ultimatum (decision, A with Domination ≥ 60, phase = crisis):
    for each member M ≠ A: event
        submit           → M.var:ultimatum = submit
        negotiate        → A gets event: grant rights to M (→ submit) or refuse (→ resist)
        resist           → M.var:ultimatum = resist
        seek_protection  → §4.10 with an outside power; M leaves the confederation
    after 2 months:
        submitters → change_liege to A immediately (as in proclaim, no locked privileges)
        if any resisters:
            leader_of_resistance = resister with highest Standing
            start_war(A vs leader_of_resistance, cb = war_for_supremacy)
            for each other resister R: war.add_defender(R)
            for each authoritarian-stance member: invited as attacker (add_attacker if accepts)

war_for_supremacy CB:
    on_victory (A wins): every defender → change_liege to A; create title if A < kingdom tier;
                         apply Regime law group; A gets dictator modifier; end situation
    on_white_peace:      A Domination −30, tension +15
    on_defeat:           A removed from confederation, loses Supremacy ambition,
                         resisters gain prestige; tension −10; phase → struggle
```
Military unification should be **easier to start, harder to keep**:
- Former members get a 20-year opinion malus towards the dictator.
- Vanilla independence factions have a lower threshold while the `dictatorship_unstable` modifier lasts.
- The regime law can't be changed for 10 years.

### 4.10 Foreign protection and Foreign Hegemony
```
seek_protection(M, Outsider O):   # option in ultimatum / secession events
    if O accepts (ai_accept based on O's interest in M's lands):
        O.start_tributary(M)            # vanilla tributary contracts handle obligations
        M leaves confederation
        tension +10; if O at war with dictator later → O joins as defender

foreign_hegemony (event when an outside ruler H defeats the leader in war or members vote it):
    for each member M: H.start_tributary(M)
    SIT.flag:under_hegemony; situation continues
    while flagged: Common Foreign Policy and independent war rights are suspended
    ends when a member breaks free (vanilla tributary break-free) and cohesion > 50
```

### 4.11 Dissolution
```
peaceful_dissolution (decision, any member, phase ≥ struggle, cohesion < 30):
    vote like §4.7 but yes/no; passes if Standing share of Separatist + Particularist ≥ 60%
    pass → every member +prestige (agreed peacefully); disband_confederation; end_situation
    fail → tension +10, proposer opinion malus from confederalists

violent_dissolution:
    trigger: cohesion < 15 AND tension > 70 AND separatist share ≥ 30%
    separatist leader S declares separatist_war on SIT leader L
        add_defender: confederalist + centralist members
        add_attacker: separatist + particularist members who accept
    S wins → disband_confederation; L −prestige; end situation
    L wins → separatists lose a "right of secession" flag, cohesion +20,
             centralization +15, L mandate +15

forced_dissolution (native):
    type.is_valid_confederation = { count(independent members) ≥ 2 }
    → engine destroys it → on_confederation_destroyed → cleanup + end_situation
```

### 4.12 Institutions — what each one *actually* does
| Institution | Flag on SIT | Real effect |
|---|---|---|
| Confederal Assembly | default | Unlocks "Call for an Assembly" (event chain; activity in Stage 6) |
| Permanent Council | `inst_council` | Leader can use "Propose Reform" without an assembly; +0.2 centralization/month |
| Common Treasury | `inst_treasury` | `SIT.var:treasury`; monthly contribution = x% of each member's income (`remove_short_term_gold`); leader spends via decisions (subsidy, levies, buy-off) |
| Common Army | `inst_army` | Defensive auto-join for all members (`add_defender` in `on_war_started` when an outsider attacks a member); leader can `spawn_army` paid from treasury |
| Confederal Court | `inst_court` | Unlocks the Mediate interaction; disputes resolved by court give less tension |
| Common Chancellery | `inst_chancellery` | `create_alliance` between all members; allying with a confederation enemy = rights violation |
| Written Constitution | `inst_constitution` | Required for the Constitutional route of §4.8 |
| Permanent Executive | `inst_executive` | Leader gets extra decisions; no-confidence needs 66% |

```
treasury_monthly(SIT):
    for each member M with right_of_taxation NOT protected:
        due = M.monthly_income * SIT.var:contribution_rate
        if M.gold ≥ due: M.remove_short_term_gold(due); SIT.var:treasury += due
        else: tension +0.5; M.var:arrears += 1 → after 6: catalyst_economic_crisis
```

### 4.13 Rights as penalties, not blocks
```
ON on_war_started (attacker A, defender D):
    SIT = A.var:confed_situation
    if exists SIT AND D.var:confed_situation == SIT:          # member vs member
        if SIT has right_of_war restricted (reform passed):
            violation(A): cohesion −10, tension +15, all members opinion of A −20,
                          A.var:violations += 1, catalyst_member_war
        else:
            tension +8, catalyst_member_war
    if A outside AND D member AND SIT has inst_army:
        every other member → war.add_defender (if not allied to A, not imprisoned by A)
        SIT.var:external_threat = yes → crisis "Foreign Crisis"
```
Taxation, diplomacy, succession and military-command rights are tracked as flags that:
- decide whether reforms like the Treasury can pass (members with the right protected get a veto weight),
- feed particularist and separatist stance scores when revoked.

### 4.14 Cleanup checklist (dissolution and unification)
Remove from every ex-member:
- variables `confed_situation`, `confed_stance`, `confed_backs`, `confed_mandate`, `confed_domination`, `recognizes`, `ultimatum`, `arrears`, `violations`, `terms_served`
- leader and aspirant modifiers
- public ambition variables (secret ambitions: let vanilla secret logic expire them or remove them)

Also: clear the `confed_pairs` global-list entry, then `end_situation`.

---

## 5. Decisions and interactions — trimmed list

**Decisions** (things you do alone):
| Name | When |
|---|---|
| Found a Confederation / Join / Leave | Always (own type) |
| Choose Political Stance (player) | Member |
| Promote Confederal Unity / Defend Member Rights | Member, cooldown; ±centralization, ±cohesion |
| Stand for Leadership | Election open |
| Call for an Assembly | Leader, or Standing ≥ X |
| Propose Reform (one decision, reform picked in event) | Leader or Permanent Council |
| Call a Vote of No Confidence | Member, phase ≥ awakening |
| Declare Ambition (Unifier / Protector / Supremacy / Independence) | Member; can be done secretly (adds secret) |
| Convene a Founding Assembly | Unifier route |
| Proclaim a New Constitution | Constitutional route |
| Gather Military Supporters / Seize Confederal Institutions / Issue Ultimatum | Supremacy aspirant |
| Propose Dissolution | Phase ≥ struggle |
| Demand Secession | Tension high; leads to leaving + possible war |

**Interactions** (aimed at another member):
| Name | Effect |
|---|---|
| Back Candidate | Set `confed_backs` |
| Offer Concession | Promise a right; stored, honored at proclamation |
| Mediate Dispute | Needs Court or leader; resolves an active dispute event |
| Demand Contribution | Leader → member; uses Treasury rules |
| Pressure Vote (hook) | Forces a vote |
| Seek Protection | Member → outsider (tributary) |

**Scrapped as duplicates or folded into the above:**
- Support a Political Faction → Choose Stance.
- Withdraw Cooperation → arrears and violations.
- Establish Common Laws / Treasury / Army / Council / Chancellery → one Propose Reform.
- Secure Dynastic Legitimacy → an event in the Unifier chain that raises Mandate.
- Establish Personal Retinue → vanilla men-at-arms already exist.
- Declare State of Emergency → an Executive-institution leader option.
- Proclaim Kingdom vs Proclaim Empire → a choice inside the assembly.

---

## 6. GUI plan

### 6.1 Principle
- **Confederation tab = main screen.** Who is in it, who leads, where the values stand, what I can do.
- **Situation window = detail screen.** Which phase, what pushes the next phase, what each stance group gets this phase.
- **Nothing that matters for gameplay exists only in the GUI** (multiplayer). Every button runs a decision, an interaction or a scripted-GUI effect, all of which are synced. `GetVariableSystem` is only used for cosmetic state (open sub-tab, collapsed section).

### 6.2 What the vanilla tab gives for free (no override)
All verified in base `gui/`:

| Feature | Where |
|---|---|
| HUD button, visible when the player's confederation is **not house-based**, opens `confederation_window` | `hud.gui:4030-4037` |
| Map icon opening the same window | `map_icon_layer.gui:5889-5925` |
| `confederations` map mode (colour from `set_confederation_color`) | `hud.gui:5936` |
| Member list: one `widget_confederation_member_list_item` per member character | `window_confederation.gui:118-129`, `:969` |
| Combined military strength (current / max) | `ConfederationWindow.GetCurrentCombinedMilitaryStrength` |
| Cohesion name, level, progress bar and monthly-change tooltip, shown when `Confederation.HasCohesion` | `window_confederation.gui:220`, `:746`, `:889` |
| Debug: watch window on the confederation scope | `AddWatchWindow( Confederation.MakeScope )`, `:246` |
| Situation reachable from the situation list (`ToggleGameViewData( Situation.GetWindowName, Situation.GetID )`) | `window_situation_list.gui:365` |

So a founded confederation of our type is visible and clickable from day one, before any GUI work.

### 6.3 Data-access patterns (all used in vanilla GUI)
| Need | Pattern | Vanilla proof |
|---|---|---|
| Value stored on the confederation | `Confederation.MakeScope.Var('confed_centralization').GetValue` | `Confederation.MakeScope` in `window_confederation.gui:246`; `MakeScope.Var(…).GetValue` used 85× |
| Value stored on the situation | `Situation.MakeScope.Var('tension').GetValue` | `window_tgp_natural_disaster.gui:512` |
| Leader portrait | `…Var('confed_leader').Char` | `.Char` getter used 19× |
| Member stance (flag variable) | `Character.MakeScope.Var('confed_stance').GetFlagName` → icon/loc by flag name | `.GetFlagName` used 12× |
| Computed values (Standing, bloc shares) | `GuiScope.SetRoot( Character.MakeScope ).ScriptValue('confed_standing')`, tooltip via `GetScriptValueBreakdown('confed_standing')` | debate, hunt and inspection windows |
| Our decisions as buttons | `datacontext = GetDecisionWithKey('…')` + `OpenGameViewData('decision_detail', Decision.Self)` | `window_confederation.gui:306-337` |
| Per-member action buttons | `Character.IsPlayerInteractionShown / IsPlayerInteractionValid / OpenPlayerInteraction('…')` | house-bloc buttons, `window_confederation.gui:502-546` |
| Buttons that are neither decision nor interaction (e.g. "cast vote") and complex visibility checks | `common/scripted_guis/`: `ScriptedGui.Execute / IsShown / IsValid( GuiScope.SetRoot( GetPlayer.MakeScope ).AddScope('target', Character.MakeScope).End )` | `Execute`, `IsShown` and `AddScope` all used in vanilla |
| Cosmetic UI state | `GetVariableSystem.Set / HasValue` | situation list tabs |

### 6.4 Overriding `window_confederation.gui`
A full-file copy into the mod (1,075 lines). Vanilla offers no blockoverride hook for this content.
Neither AGOT nor AgotAI overrides this file today.

**Gate:** our content shows only for our type. Vanilla nomadic confederations keep the vanilla layout.
```
gate = scripted_gui "confed_is_political" .IsShown( root = player, scope:confederation = Confederation )
       is_shown trigger: scope:confederation = { has_variable = is_political_confed }   # ⚠️ §8 #7
       fallback if confederations can't hold variables:
       GetPlayer.MakeScope … has_variable = confed_situation  (only answers for the player's own)
vanilla nomadic block:   visible = Not(gate)
our blocks:              visible = gate
```

**Layout** (sidebar width; four internal sub-tabs switched with `GetVariableSystem`):
```
┌──────────────────────────────────────────┐
│ [CoA]  The Free League of X       (vanilla header)
│ Speaker: [portrait] Lord Y  · term 2 · Mandate 64
│ Phase:  [icon] The Struggle for Authority  [View ▸]
│ Cohesion      ███████░░░  (native bar or our own)
│ Centralization ████░░░░░░  42  (tooltip: breakdown)
│ Tension        ██████░░░░  58
├──[Members]──[Politics]──[Institutions]──[Actions]──┤
│ Members:  vanilla grid, each row + stance icon,
│           Standing (breakdown tooltip), "backs ▸ [mini portrait]",
│           buttons: Back · Mediate · Offer Concession · Pressure Vote
│ Politics: share bar per stance bloc (Standing-weighted),
│           election panel while open (candidate slots + support)
│ Institutions: one row per institution and right: ✔ / ✖, treasury gold
│ Actions:  our decisions as GetDecisionWithKey buttons
└──────────────────────────────────────────┘
```

**Things the tab cannot do directly, and how to handle them:**
| Problem | Workaround |
|---|---|
| No proven GUI way to turn a stored variable into a **situation** object, so a "View ▸" button can't be wired straight to the situation window | (a) test for a getter (§8 #11); (b) open the situation list (`OpenGameView('situations')`); (c) mirror what's needed on the confederation: `var:confed_phase` (flag set in each phase's `on_start`) drives the phase icon and name in the tab |
| Listing election candidates: no proven GUI iteration over a script variable list | Fixed candidate slots `var:candidate_1 … candidate_4` (cap of 4 candidates is fine for gameplay) |
| Bloc shares need a confederation-root script value | `ScriptValue` with `Confederation.MakeScope` as root (§8 #13); fallback: player-root value that walks `confederation` |
| Native cohesion bar may stay empty for a character-based type | §8 #10; fallback: cohesion as our own variable, draw our own bar, hide the native one |

### 6.5 Situation window
- **Stages 1–5:** use the generic `window_situation`. It already shows phases, catalyst progress, participant groups (= stance blocs) and the per-group modifier sets.
- **Stage 6 (optional):** `gui_window_name = window_confederation_fate` in a **new** file (no override), with a "Back to Confederation" button: `OpenGameViewData('confederation_window', GetPlayer.GetConfederation.GetID)` (works for the player's own confederation; `GetPlayer.GetConfederation` is verified in `hud.gui`).
- `situation_group_type`: own foldable group "Confederations" so all confederation situations sit together in the situation list.

### 6.6 Maintenance
- `window_confederation.gui` is now a full vanilla copy, like AgotAI's `hud.gui` and `frontend_main.gui`. Re-merge it after every CK3 patch that touches confederations.
- Keep all our widgets in `type` blocks at the end of the file, with only `visible`-gated insertion points in the vanilla body, so re-merging means re-adding a handful of lines.
- Every text goes through localisation keys; the leader title per culture or government uses custom loc (`common/customizable_localization/`).

---

## 7. File map (base CK3 folders)

| Module | Files |
|---|---|
| confederation type | `common/confederation_types/xx_political_confederation.txt` |
| situation | `common/situation/situations/xx_confederation_fate.txt`, `common/situation/catalysts/xx_confederation_catalysts.txt`, `common/situation/situation_group_types/` (own foldable group) |
| values / stance / standing | `common/script_values/xx_confed_values.txt` |
| triggers | `common/scripted_triggers/xx_confed_triggers.txt` |
| sync, cleanup, elections, assembly, ultimatum | `common/scripted_effects/xx_confed_*_effects.txt` |
| on_actions | `common/on_action/xx_confed_on_actions.txt`: append to `on_title_gain`, `on_title_lost`, `on_title_gain_inheritance`, `on_death`, `on_war_started`, `on_war_won_*` |
| decisions | `common/decisions/xx_confed_decisions.txt` |
| interactions | `common/character_interactions/xx_confed_interactions.txt` |
| CBs | `common/casus_belli_types/xx_confed_wars.txt` (supremacy, separatist, founding claim) |
| regime law group | `common/laws/xx_confed_regime_laws.txt` |
| modifiers | `common/modifiers/xx_confed_modifiers.txt`; opinion modifiers in `common/opinion_modifiers/` |
| secrets | `common/secret_types/xx_confed_secrets.txt` |
| events | `events/confederation/*.txt` split by category (general, centralization, mandate, domination, dissolution, crises) |
| GUI | `gui/window_confederation.gui` (**full override** of the vanilla tab, §6.4); `common/scripted_guis/xx_confed_scripted_guis.txt` (gate, vote and other buttons); Stage 6: `gui/window_confederation_fate.gui` (custom situation window via `gui_window_name`, new file) |
| loc | `localization/english/confed_*_l_english.yml`, custom loc for leader titles |
| (Stage 6) assembly activity | `common/activities/activity_types/xx_confed_assembly.txt` |

Two vanilla files get overridden: `gui/window_confederation.gui` (required for the tab), and
`common/confederation_types/00_confederation_types.txt` (only for the optional "also run on
vanilla nomadic confederations" hook). Everything else is additive.

---

## 8. Prototype checklist (Stage 0 — before anything else)

Things the base files don't prove. Build a throwaway test mod and check each one:

| # | Question | Why it matters | Fallback if "no" |
|---|---|---|---|
| 1 | Does `create_confederation = { type = <character-based type> leader = <character> }` work from script? Vanilla only calls it for house blocs (`leader = house`); nomadic confederations are created by the interaction itself. | Foundation of the whole design | (a) A house-based type with `leading_house`, or (b) no engine confederation: the situation *is* the confederation (membership = character variable). Loses native cohesion, confederation window and map mode; cohesion becomes a situation variable. |
| 2 | Is `add_character_realm_to_sub_region` a one-time copy or does it track the realm? | Decides how much sync §4.2 needs | Already planned for the copy case |
| 3 | Can two separate situation instances own the same county? | Counties changing hands between confederations | Always remove before add (already in §4.2) |
| 4 | Does setting `var:confed_stance` re-sort the participant immediately, or only on a later pulse? | Stance UI responsiveness | Call `remove_manual_participant` then `add_manual_participant` |
| 5 | Do heirs and partition heirs inherit confederation membership? (`on_apply_inherited_confederation` exists but is documented for vassals) | Succession §4.3 | Explicit `add_confederation_member` in `on_title_gain_inheritance` |
| 6 | ~~Can the GUI read situation variables?~~ **Answered: yes.** `window_tgp_natural_disaster.gui:512` reads `Situation.MakeScope.Var('severity').GetValue`. | — | — |
| 7 | Can a confederation scope hold variables (`set_variable` in script, `Confederation.MakeScope.Var` in GUI)? | Linking confederation → situation; where values live (§4.1); the tab's gate (§6.4) | Global list of `{confederation, situation}` pairs; values on the situation, mirrored to member characters for the tab |
| 8 | Does `confederation_elective_succession_law` work on a non-nomadic kingdom? Its `should_show_for_title` needs `var:confederation_culture` on the title. | Elective constitutions | Use `feudal_elective_succession_law` |
| 9 | Do vanilla `confederation_*` features need the MPO DLC at engine level, or only in vanilla script? | Players without DLC | Gate the feature with a game rule |
| 10 | Does the engine compute **native cohesion** for a character-based type? All cohesion-contribution fields are described for houses/blocs. Check that `Confederation.HasCohesion` is true and the bar moves. | Native cohesion bar and levels | Cohesion as our own variable + own bar; hide the native bar |
| 11 | Is there a GUI getter from a stored variable to a **situation** object (to open the situation window from the tab)? Only `.Char`, `.Title`, `.Artifact`, `.GetValue`, `.GetFlagName` appear in vanilla. | "View ▸" button | Open the situation list; mirror phase info on the confederation (§6.4) |
| 12 | Does the tab's member list fill for our type the same way as for nomadic confederations (`CharacterSelectionList`)? | Members sub-tab | Our own list from candidate-style slots or a scripted list |
| 13 | Does `ScriptValue` / `GetScriptValueBreakdown` accept `Confederation.MakeScope` as root? (vanilla only shows character and activity roots) | Bloc-share bars | Player-root script values that walk `confederation` |

---

## 9. Revised roadmap

| Stage | Content | Done when |
|---|---|---|
| **0 Prototype** | §8 checklist | Every row answered; fallbacks chosen |
| **1 Skeleton** | Type, situation, sync (§4.1–4.3), four phases with monthly check, Centralization/Tension/cohesion drift, leader variable (founder), cleanup. **GUI v1:** tab override with gate, header (leader, phase, three value bars) and Actions sub-tab | Found → join → leave → succession → destroy works; area always matches members' realms; the tab shows live values |
| **2 Politics** | Stance groups + engine (§4.6), Standing, elections + no-confidence (§4.7), ambitions + secrets, general and centralization events. **GUI v2:** Members sub-tab (stance, Standing, backs, buttons), Politics sub-tab (bloc shares, election panel) | AI members switch stances believably over 50 observed years |
| **3 Constitution** | Institutions (§4.12), rights + violation detection (§4.13), Propose Reform chain, treasury. **GUI v3:** Institutions sub-tab | Each institution has a measurable effect and a political cost |
| **4 Endings** | Founding Assembly (§4.8), Ultimatum + Supremacy War (§4.9), Peaceful/Violent/Forced Dissolution (§4.11) | Each ending reachable in observer runs; cleanup leaves nothing behind |
| **5 AI tuning** | `ai_will_do` and `ai_chance` on everything from the same stance and Standing values; observer runs | No ending happens in > 50% of runs; some confederations survive 150+ years |
| **6 Depth** | Foreign hegemony (§4.10), crises, assembly activity, successor unions, starting-type flavor; optional custom situation window (§6.5) | — |

### Multiplayer note
Keep all logic in script (events, effects, variables). No GUI-only state or `is_local_player`
logic outside the window: everything the player chooses goes through a decision,
interaction or event option, so it is synced.

---

## 10. Design principles kept from the original concept
- No mandatory progression. Phase I can last forever, and phases regress.
- Power alone never decides. Standing feeds votes, but stances, opinion and concessions decide them.
- Dictatorship is cheaper to start and expensive to keep: vanilla factions and schemes do the punishing once members are vassals.
- The situation belongs to the confederation, never to the leader. Leader death starts an election, never an ending.

---

## 11. Implementation status (v0.1, 2026-11-11)

Built against the plan with every §8 prototype question assumed **yes**. Nothing has been loaded in game yet.

| Area | Files |
|---|---|
| Confederation type | `common/confederation_types/idc_political_confederation.txt` |
| Situation, catalysts, group | `common/situation/situations/idc_confederation_fate.txt`, `common/situation/catalysts/idc_confederation_catalysts.txt`, `common/situation/situation_group_types/idc_situation_group_types.txt` |
| Values, triggers | `common/script_values/idc_values.txt`, `common/scripted_triggers/idc_triggers.txt` |
| Effects | `common/scripted_effects/idc_core_effects.txt` (lifecycle, sync, stance, drift, phases, succession), `idc_politics_effects.txt` (leader, elections, votes, reforms, treasury, wars), `idc_endings_effects.txt` (Founding Assembly, ultimatum, dictatorship, hegemony, dissolution, secession) |
| On actions | `common/on_action/idc_on_actions.txt` (death, title gain, inheritance, war start/end, political pulse) |
| Decisions (18), interactions (8), CBs (4) | `common/decisions/idc_decisions.txt`, `common/character_interactions/idc_interactions.txt`, `common/casus_belli_types/idc_confederation_wars.txt` |
| Regime law group, modifiers, opinions, secret | `common/laws/idc_regime_laws.txt`, `common/modifiers/idc_modifiers.txt`, `common/opinion_modifiers/idc_opinion_modifiers.txt`, `common/secret_types/idc_secrets.txt` |
| Events (48) | `events/idc_*_events.txt` (core, election, vote, mandate, domination, dissolution, general, crisis) |
| GUI | `gui/window_confederation.gui` (full override, changes marked `IDC`), `common/scripted_guis/idc_scripted_guis.txt`, `common/customizable_localization/idc_custom_loc.txt` |
| Localisation | `localization/english/idc_l_english.yml` |

**Where the build differs from the plan:**
- **Founding is an interaction** (`idc_propose_confederation_interaction`), not a decision: `is_valid_confederation` needs two independent members from the first day.
- **Values live on the confederation** (§8 #7 assumed yes); the situation only links back with `var:idc_confederation`.
- **"View ▸" opens the situation list** (`OpenGameView('situations')`); no variable-to-situation getter was assumed (§8 #11).
- **The phase is mirrored** as `idc_phase_index` on the confederation so the tab can show it.
- **The vote topic in the tab** uses custom loc on the player, so it is only shown for your own confederation.
- **Assemblies are an event chain** (`idc_vote.0030`); the activity stays in Stage 6.
- **Not built yet:** successor unions, the optional hook into vanilla nomadic confederations, a custom situation window.

**Fixes after the first in-game test (2026-11-11):**
- §8 #1 answered from the engine's own effect help: `create_confederation = { name type leader }` adds the *scoped character* as first member and saves the result as `scope:new_confederation`; `leader` only accepts a **house**. Passing a character aborted the whole effect, so no confederation was created. The founding effect now omits `leader`.
- The same help text says `add_confederation_member` "will also make the character a vassal of the confederation leader". Vanilla behaviour suggests this is outdated, but watch for it in the next test.
- Kingdom-tier members are supported everywhere: the proclamation forces an empire whenever any member holds a kingdom, a crown that already holds a title of that rank rules from it, and members who rank as high as the crown stay independent instead of swearing fealty.
