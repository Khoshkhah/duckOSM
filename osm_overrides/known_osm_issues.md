# Known OSM data issues

A running catalogue of **OpenStreetMap source-data problems** that surface in the duckOSM output.

These are cases where duckOSM is behaving **correctly given its input** — the data is wrong (or
ambiguous) in OSM itself — so the fix usually belongs **upstream in OSM** (re-tag the element and
rebuild), or, when that is impractical, as a **local override** in the duckOSM pipeline. Pure duckOSM
logic bugs do **not** belong here; fix those in code + tests.

For each entry record: the affected element(s), the symptom in the output, the verified root cause,
the recommended fix, and a status.

---

## 1. Hökens Gata — missing `oneway` tag (rendered two-way)

| field | value |
| --- | --- |
| **Area** | Södermalm (`pbf/sodermalm_pbf.osm.pbf`) |
| **OSM way** | `4392632` (`highway=residential`, `name=Hökens Gata`) |
| **Edges** | `6739996069361458541` (forward) + `491685589105352415` (reverse twin) |
| **Status** | **CONFIRMED OSM error** — the adjacent Hökens Gata segment is tagged `oneway=yes`; way `4392632` is just missing the tag |

**Symptom.** Hökens Gata comes out as a **two-way** street: one OSM way → a forward edge plus a
reverse twin (same `osm_id`, identical length, mirror-image geometry, `oneway=False`). A user expected
it to be one-way.

**Confirmed (it IS one-way).** The *adjacent* Hökens Gata segment — edge `8115774911033883256`, OSM way
`676781760`, which connects end-to-end with `4392632` — **is** explicitly tagged `oneway=yes`
(`highway=residential, name=Hökens Gata, oneway=yes, oneway:bicycle=no, maxspeed=30, …`). So the street
is genuinely one-way; way `4392632` is simply **missing the tag**, which is why only that stretch came
out two-way. This is a real OSM tagging error, not a duckOSM bug.

**Root cause (verified).** The raw OSM way `4392632` carries **no `oneway` tag** (and no
`junction=roundabout`). Its full tag set is:

```
highway=residential, name=Hökens Gata, maxspeed=30, lit=yes,
sidewalk=both, sidewalk:both:surface=paving_stones, surface=sett
```

Per the OSM convention an untagged ordinary road is **two-way by default**, which is exactly what
`RoadFilter._oneway_expression` (`src/duckosm/processors/road_filter.py`) encodes — the `ELSE FALSE`
branch — and `GraphBuilder` then gives every `NOT oneway` edge a reverse twin. So **the output is
correct for the input**; if the street is one-way on the ground, the gap is the **missing OSM tag**,
not a duckOSM bug. (Confirmed by reading the way's tags straight from the pbf with `ST_READOSM`.)

**Recommended fix.**
1. Verify the real direction of travel on the ground / from imagery.
2. If it is genuinely one-way: add `oneway=yes` (or `-1`) to way `4392632` in **OpenStreetMap**, then
   rebuild the area. This benefits every downstream OSM consumer, not just duckOSM.
3. If you cannot wait on OSM: add a **local override** in the pipeline (force `oneway=TRUE` for this
   `osm_id`) before `GraphBuilder` adds reverse edges.

**Note — related duckOSM hardening (separate from this data error).** While investigating, the
implicit-one-way rule for `motorway` / `motorway_link` was added to `_oneway_expression` (untagged
motorways are implicitly one-way per OSM convention, with an explicit `oneway=no` still winning). That
is a logic improvement and is a **no-op on Södermalm** (0 motorways) — it does not change the Hökens
Gata result, which stays two-way because residential roads are correctly two-way-by-default.

---

## 2. Katarina Bangata — missing `oneway` tag (rendered two-way)

| field | value |
| --- | --- |
| **Area** | Södermalm (`pbf/sodermalm_pbf.osm.pbf`) |
| **OSM way** | `233761079` (`highway=residential`, `name=Katarina Bangata`) |
| **Edges** | `224569842445438623` (forward) + `8329252562982974380` (reverse twin) |
| **Status** | **WITHDRAWN 2026-09-10** — the override was wrong and is removed. This stretch is **two-way**; OSM is right to omit the tag. |

Same class as #1. The raw way `233761079` carries **no `oneway` tag** and no `junction=roundabout`
(full tags: `highway=residential`, `lit=yes`, `maxspeed=30`, `name=Katarina Bangata`,
`parking:both=no`, `parking:both:restriction=no_parking`, `surface=asphalt`, `wikidata=Q1692894`,
`wikipedia=sv:Katarina Bangata`), so duckOSM correctly defaults it to **two-way** — faithful to the input.

**Withdrawn — the street is NOT uniformly one-way.** The 2026-07 Overpass count of "56 segments
tagged `oneway=yes`" was taken across every way named *Katarina Bangata*, and read as proof that the
untagged ones were omissions. Checked against two sources on 2026-09-10:

| source | way `233761079` |
| --- | --- |
| OSM raw tags (this extract) | no `oneway` — two-way |
| Overture Maps (`w233761079@6`) | `access_restrictions` NULL — two-way |

And Overture's 22 Katarina Bangata segments split **11 two-way / 11 one-way**, so the street changes
character along its length rather than being one-way with a few tags missing. Kaveh confirmed on the
ground that this stretch is two-way. The left turn at node `1392932069` is **allowed** on the ground - the
junction there is laid out differently from what the edge geometry suggests - so no turn-restriction
override belongs here. duckOSM permitting that movement was never the defect; the suppressed reverse
edge was.

**What the wrong override cost.** `oneway: true` is *topological* — it suppresses the reverse twin.
With the reverse edge gone, node `1392932069` had 8 veh/h arriving and 360 leaving in the Södermalm
flow-map priors: a 45x conservation break that looked like a matching error and was not one. The
lesson is in the file's own warning, which was already there: *"an unverified `oneway` flip silently
drops the reverse edge."* Here it was flipped on evidence that had not been checked against the
individual way.

**A related gap.** `oneway` in the rules file is a **bool**, so it can only mean "one-way along the
way's digitisation". OSM itself distinguishes `oneway=yes` from `oneway=-1`, and `road_filter.py`
already reads both. A rule cannot currently express "one-way against the node order", so any street
that needs that correction cannot be fixed here at all.

**Fix.** Add `oneway=yes` to way `233761079` in OpenStreetMap (benefits every consumer), or — as now
applied — a local override (`osm_id: 233761079, oneway: true`) in `osm_overrides.yaml`.

---

## 3. Trans-Canada Highway westbound (Second Narrows approach) — undercounted `lanes`

| field | value |
| --- | --- |
| **Area** | Vancouver (City of Vancouver, built from `metro_vancouver.osm.pbf` via `config/vancouver_city.yaml`) |
| **OSM way** | `507979055` (`highway=motorway`, `name=Trans-Canada Highway`, one-way westbound) |
| **Edge** | `1868603694539326257` (single directed edge — the way is one-way) |
| **Status** | OPEN — probable OSM under-count; BC MoTI per-lane counts show **3** WB lanes vs OSM `lanes=2` |

**Symptom.** The westbound Trans-Canada carriageway near the east end of the Second Narrows crossing
comes out with `lanes=2`, but three separate BC MoTI **per-lane** traffic-count stations sit across it,
implying **3** through lanes.

**Evidence (BC MoTI).** The `aadt_moti` map-match (in the `vancouver_traffic_data` project) landed
three per-lane WB stations on this one directed edge:

- `P-15-21` "WB SLOW LANE" — AADT 13,115
- `P-15-22` "WB MIDDLE LANE" — AADT 23,404
- `P-15-23` "WB FAST LANE" — AADT 22,566  → **3 lanes, ≈59,085 veh/day total**

The **eastbound twin** (OSM way `23795653`) *is* correctly tagged `lanes=3` (with full
`turn:lanes` / `destination:lanes`), so the WB carriageway reading `2` is an asymmetry that points to a
tagging gap, not a real lane drop.

**Root cause (verified).** Raw OSM way `507979055` is tagged `lanes=2`, `oneway=yes`, with no
`lanes:forward`/`lanes:backward`. duckOSM's one-way branch in
`RoadFilter._create_ways_table` (`src/duckosm/processors/road_filter.py`) takes
`COALESCE(n_total, class_default)` = the tagged **2**, so the output is faithful to the input — the
count is wrong in **OSM**, not in duckOSM. (Confirmed by reading the way's tags from the pbf.)

**Caveat.** The MoTI reading is old (`LAST_YEAR = 2002`); a lane count is structural and unlikely to
have dropped since, but confirm against current imagery before editing OSM — and check the exact
station location isn't a spot where a temporary merge/auxiliary lane briefly makes 3.

**Recommended fix.**
1. Verify on current imagery / on the ground that the WB carriageway carries 3 through lanes here.
2. If so, set `lanes=3` on way `507979055` in **OpenStreetMap** and rebuild the area.
3. If you cannot wait on OSM, apply a **local override** for this `osm_id` in the pipeline.

> **Not listed here:** Lions Gate Bridge / Stanley Park Causeway reading `lanes=1` per direction was a
> **duckOSM logic bug** (ignored `lanes:reversible`), fixed in code — OSM tags them correctly
> (`lanes=3` + `lanes:reversible=1`). Per this file's scope, code bugs are fixed in code + tests, not
> catalogued here.

---

## 4. Bohusgatan — missing `oneway` tag on 5 of its 6 ways (rendered two-way)

| field | value |
| --- | --- |
| **Area** | Södermalm (`pbf/sodermalm_pbf.osm.pbf`) |
| **OSM ways** | untagged: `140726414` (asked), `34425155`, `34425156`, `1277761939`, `1277761941` · **tagged `oneway=yes`: `151083837`** |
| **Edges (way 140726414)** | `3351157701764431365` (forward) + `7237647270561809940` (reverse twin) |
| **Status** | **CONFIRMED OSM error** — a Bohusgatan segment (way `151083837`) is `oneway=yes`; the other five ways are missing the tag. (Verify the *whole* street is one-way, not just that stretch.) |

Same class as #1/#2, at larger scale: **five of Bohusgatan's six ways carry no `oneway` tag** (e.g. way
`140726414`: `highway=residential`, `name=Bohusgatan`, `maxspeed=30`, `lit=yes`, `parking:both=no`,
`surface=asphalt`), so duckOSM renders them two-way. But one segment — **way `151083837` — is tagged
`oneway=yes`**, strong evidence Bohusgatan is a one-way street whose other segments simply lack the tag.
Fix: add `oneway=yes` (matching way `151083837`'s direction) to the five untagged ways in OSM and
rebuild, or apply a local override. Verified via `ST_READOSM`.

---

## 5. Tartu underground-parking ramp — whole way mis-tagged `layer=-1`

| field | value |
| --- | --- |
| **Area** | Tartu (`config/tartu.yaml`) |
| **OSM way** | `1429337399` (`highway=service`, `service=driveway`, `layer=-1`) — an underground-parking ramp |
| **Edges** | split at junction node `13139650528` into `761090243668882770` (17.4 m, junction side) + `2063175062303482770` (75.2 m) — plus reverse twins; **all inherit `layer=-1`** |
| **Neighbour** | way `1429337400` (`6219894338208087916`, `service=driveway`, no `layer` = grade) **joins at the shared node** `13139650528` |
| **Status** | **CONFIRMED OSM mapping shortcut** — override **enabled** in `osm_overrides.yaml`. |

The ramp descends from the surface (where it meets the level-0 driveway `1429337400` at a shared node)
down to underground parking, but the **whole OSM way carries a single `layer=-1`** — there is no
`tunnel`/`bridge` structure (`layer` is just a relative stacking number, not a physical object). When
duckOSM splits the way at the junction, **every segment inherits `layer=-1`**, so the surface end
(`761090…`) is stacked below — and, because the renderer styles anything `layer<0` like a tunnel, drawn
faded/dashed — even though it is at grade with the driveway it joins.

Properly this way should be **split in OSM at the level-transition node** into a `layer=0` part and a
`layer=-1` part. As a shortcut we bring the whole way to grade: local override
`osm_id: 1429337399, layer: 0` in `osm_overrides.yaml` (there is no real tunnel, so rendering it
at grade end-to-end is acceptable). Takes effect on the next rebuild.

---

## 6. Tartu Tähe junction — missing `no_u_turn` (spurious U-turn onto opposing carriageway)

| field | value |
| --- | --- |
| **Area** | Tartu (`config/tartu.yaml`) |
| **Junction** | node `330045016` (two-way Tähe meets a one-way link) |
| **OSM ways** | from `1307524008` (one-way inbound) · via node `330045016` · to `997402723` (Tähe, opposing/westbound) |
| **Movement** | `2048307190992484263 → 5604449516676458023` (typed `uturn`, mvmt_code `EBU`) |
| **Status** | **CONFIRMED OSM gap** — no restriction relation at the node; synthetic override **enabled** (`turn_restrictions:` in `osm_overrides.yaml`; takes effect on the next driving rebuild) |

At node `330045016` the one-way link `2048307190992484263` (way `1307524008`) arrives heading ~101°
(ESE). It has a legitimate `thru` onto **eastbound** Tähe (`8788328652948037784`, way `207110404`,
leaves ~124°). But duckOSM also emits a movement onto the **westbound / opposing** Tähe carriageway
(`5604449516676458023`, way `997402723`, leaves ~295°) — a **−166° turn back onto oncoming traffic**,
typed `uturn`. That maneuver is physically forbidden at this merge; OSM simply carries **no
`restriction=no_u_turn` relation** there, so duckOSM — which connects all node-adjacent edge pairs
minus same-way immediate reversals — generates it. (This is why it surfaced in the lanestyle
lane-connectivity view as an extra "outgoing" from that lane.)

**Fix.** Add the restriction upstream in OSM (`type=restriction`, `restriction=no_u_turn`; from way
`1307524008`, via node `330045016`, to way `997402723`) and rebuild — or, locally, the synthetic
turn-restriction override in `osm_overrides.yaml` (mechanism in
`docs/design/turn-restriction-overrides.md`). Verified against the movement / edge-graph tables: the
`thru` movement is correct and untouched; only the U-turn is spurious.

## 7. Katarina Västra Kyrkogata — missing `oneway` tag on way 120860763 (rendered two-way)

| field | value |
| --- | --- |
| **Area** | Södermalm (`config/sodermalm.yaml`) |
| **OSM way** | `120860763` (`highway=residential`, `name=Katarina Västra Kyrkogata`) |
| **Edges** | `8889359159650646290` (forward, `1354121015 → 194903`) + `6435483818528014804` (reverse twin, `194903 → 1354121015`) |
| **Status** | **CONFIRMED OSM error** — override **enabled** (`osm_overrides.yaml`); takes effect on the next Södermalm rebuild |

Found 2026-09-27 from SonoFlow's Model Explorer: the reverse twin `6435483818528014804` had no
turning movement at all - its only way on at node `1354121015` was a U-turn back onto itself.
At that node the street continues as way `1280759567` (same name, **`oneway=yes`**), which runs
`11888148255 → 1354121015` INTO the node, and the traffic goes on along `120860763` forward. So the
street is one-way end to end; `120860763` carries only `highway, name, maxspeed=30, lit, surface`
and no `oneway`, and the OSM default made it two-way. The reverse twin runs against the one-way.

**The other candidates, checked 2026-09-27 against LIVE OpenStreetMap.** In SonoFlow's Södermalm
network, 12 of the 28 edges with no turning movement end at a node where a one-way way begins or
ends. For each, the question is whether a SAME-NAME one-way continues in this way's own drawn
direction - only then does `oneway: true` remove the right edge (it keeps the forward one):

| way | street | verdict |
| --- | --- | --- |
| `120860763` | Katarina Västra Kyrkogata | **enabled** - continues `1280759567` forward |
| `1280522019` | Kapellgränd | **enabled** - continues `323129897` forward |
| `140726414` | Bohusgatan | **enabled** - continues `151083837` forward (also issue #4) |
| `1280486052` | Hökens Gata | not needed - live OSM now tags it `oneway=yes`; a newer extract fixes it |
| `1197353428` | Maria Prästgårdsgata | one-way AGAINST its drawn direction (continues `30678670` in reverse). `oneway: true` would drop the wrong edge; needs a reversed override, which this file cannot express yet |
| `525976008` | (service) | unsure - the one-way it meets (`106080038`) is also unnamed, so "same name" proves nothing |
| `24488730`, `1281907887`, `388628833`, `1280486031`, `24682324`, `821371670` | Timmermansgatan, Tjurbergsgatan, Pustegränd, Peter Myndes Backe, Hornsgatan, Noe Arksfaret | not this error - each ends where a DIFFERENT one-way street arrives, a real dead end for that direction |

**Also found:** `RoadFilter` documents `oneway=-1` as one-way against the drawn direction, but
`GraphBuilder` has no `-1` branch, so such a way would be built in its drawn direction - the wrong
one. Södermalm has none; other areas are unchecked.

## 8. Noe Arksfaret tunnel ramps — tagged drivable, possibly not drivable (UNVERIFIED)

| field | value |
| --- | --- |
| **Area** | Södermalm |
| **OSM ways** | `1422725593` (up, edge `2968865871607388503`) · `1422725594` (down, edge `603796184701625785`) |
| **Status** | **UNVERIFIED** — an impression from Street View (Kaveh, 2026-09-27), not a confirmed fact; rules written but NOT enabled |

Two 21-24 m one-way ramps, `highway=service, tunnel=yes, layer=-1, oneway=yes`, no `access` tag,
joining the underground parking aisle Noe Arksfaret (`821371670`, `service=parking_aisle`,
`indoor=level`) at one end and nothing mapped at the other. OSM's default makes an untagged service
road drivable, so both came into the driving network. On Street View the tunnel part looked as if
it might not be drivable, but that is an opinion, not a confirmation. Found from SonoFlow's Model
Explorer, where the down ramp had no turning movement at all. If it is confirmed, the fix is the
`exclude_modes: [driving]` field (it removes a way from a mode's network before any edge is built,
`OsmOverrides(mode=...)`) - the two rules are written, commented out, in `osm_overrides.yaml` - and
upstream an `access=no` (or `motor_vehicle=no`) tag in OpenStreetMap.

## 9. Monaco roundabout entry - `lanes=2` on a one-lane roundabout

| field | value |
| --- | --- |
| **Area** | Monaco (`data/sample/monaco.osm.pbf`) |
| **OSM way** | `1435532404` (`highway=primary`, `oneway=yes`, `name=Boulevard du Larvotto`, 10 m) |
| **Edge** | `1435532404#1f` |
| **Status** | **CONFIRMED by Street View** (Kaveh, 2026-10-05); override enabled |

**Symptom.** In roadstyle the roundabout bulges where this edge sits: it is drawn twice as wide as
the edges next to it.

**Root cause (verified).** The way carries `lanes=2` in OpenStreetMap itself (version 3, 2026-06-09);
duckOSM copied it unchanged. The adjacent roundabout ways `1435532402` and `1435532403` have
`lanes=1`, and Street View shows a single lane.

**Fix.** `lanes: 1` in `osm_overrides.yaml`; upstream, set `lanes=1` on the way in OpenStreetMap.


## 10. Monaco, Boulevard du Larvotto - `lanes=2` on one-lane one-way ways

| field | value |
| --- | --- |
| **Area** | Monaco (`data/sample/monaco.osm.pbf`) |
| **OSM ways** | `93137596`, `93137569`, `93137578`, `93137560` (Boulevard du Larvotto), `25103774`, `35092477` (Boulevard Louis II), `51691775` (a link), all 11 ways of Avenue Princesse Grace (its `lanes=2` counts the left bike lane: two lanes in all on Street View), `788120420` (Boulevard Princesse Charlotte; `39838824` checked again: two lanes and a parking space, as OSM says), the one-way loop Tunnel Aureglia - Boulevard du Larvotto - Tunnel Aureglia (`120062272`, `120062660`, `1024393368`, `120062661`, `120062658`, `120062662`, `177425460`, `1024393367`, `120062663`) (`highway=primary`, `oneway=yes`, `lanes=2`, `name=Boulevard du Larvotto`) |
| **Edges** | `93137596#1f`, `93137569#2f` (and the other pieces of the two ways) |
| **Status** | **CONFIRMED by Street View** (2026-10-10); override enabled |

**Symptom.** The lane map draws two lanes where the street has one.

**Root cause (verified).** The ways carry `lanes=2` in OpenStreetMap; duckOSM reads it as OSM defines it (on a one-way way, every lane runs
its way). Each got `lanes=2` in ONE mass edit, changeset 32866762 (2015-07-25), which set `lanes=2` on 3,956 ways across Monaco and
north-west Italy, one-way and two-way alike; later edits kept it. 67 one-way Monaco ways still carry `lanes=2` from it: each is a
candidate for the same error, but some one-way roads really have two lanes, so each is fixed only once checked. Street View shows one
lane. The sidewalks are separate `footway=sidewalk` lines (e.g. `1342546102`, about 3.3 m from the road line), so they
are not counted in `lanes`. On `93137560` the aerial photo shows one travel lane and a strip of parked cars, which OSM counts
as a lane; upstream, there `lanes=1` with `parking:right=lane` (or the side it is on).

**Fix.** `lanes: 1` for each in `osm_overrides.yaml`; upstream, set `lanes=1` on these ways in OpenStreetMap.


## 11. Monaco, Avenue Albert II roundabout - no `lanes` tag on a two-lane ring

| field | value |
| --- | --- |
| **Area** | Monaco |
| **OSM ways** | `503462476`, `503462459`, `503462460`, `804900035`, `4229900` (`highway=secondary`, `junction=roundabout`, no `lanes`) |
| **Status** | **CONFIRMED by Street View** (2026-10-10); override enabled |

**Symptom.** The ring was drawn with one lane (the lane profile's default, `source = default`); the 2-lane road entering it
(`92627408`) had a lane with no way in (SUMO let it end before the ring).

**Fix.** `lanes: 2` for the five ways in `osm_overrides.yaml`; upstream, tag `lanes=2` on them in OpenStreetMap.


## 12. Monaco, Larvotto roundabout - rebuilt smaller, OSM still has the old shape

| field | value |
| --- | --- |
| **Area** | Monaco |
| **OSM way** | `93137600` (`highway=primary_link`, last changed 2023-12-14), entered by a left turn from `503783382` (Boulevard du Larvotto) at node `273244126` |
| **Status** | **CONFIRMED by Street View** (photos 2026); override enabled |

**Symptom.** GMNS allowed a left turn from Boulevard du Larvotto into this link; on Street View (2026) the roundabout is smaller
and the link is not there. The roundabout is a loop of one-way ways without `junction=roundabout`.

**Fix.** `exclude_modes: [driving, cycling, walking]` for way `93137600` in `osm_overrides.yaml` (an override cannot change a road's
shape); upstream, redraw the roundabout in OpenStreetMap from current imagery and tag its ring `junction=roundabout`.

## Beausoleil: building under the Avenue de France interchange (way 138590891)

**What.** A `building=yes` outline from the 2011 French cadastre (717 m²) lies 41 % under the bridge deck of Avenue de France /
Avenue Princesse Grace (ways 4230085, 39838822). In 3D the deck ran through it.

**Fix.** `remove: true` for way `138590891` in `osm_overrides.yaml` (the way is dropped from `raw.ways`, so no building is made from
it). Upstream: check the outline against current imagery and correct or delete it in OpenStreetMap.

## 13. Vancouver, Granville Bridge and Fir Street - lane counts

| field | value |
| --- | --- |
| **Area** | Vancouver (Granville Bridge, its ramps, Fir Street, West 5th Avenue) |
| **OSM ways** | `473319095`, `1316244492`, `37226820`, `1419040137`, `1419040132`, `1285848467`, `1419040133`, `1419040138`, `35354210`, `299511148`, `1210125710`, `1210125711`, `37127118` |
| **Status** | **CONFIRMED** by Kaveh from the 2018 aerial photo and Street View (2026-10-11 to 2026-10-16); overrides enabled |

**Symptom.** OSM's lane counts on these ways are lower or split differently than the road: for example the bridge's a10 has 3
lanes forward and 2 backward, OSM says 2 and 1. urbanstyle corrected them in its own `corrections/lanes.json`, so SUMO (`duckosm
gmns`) did not know the lanes and gave no geometry for 9 of the bridge's lanes.

**Fix.** The lane counts in `osm_overrides.yaml` (each rule's note gives the count and its evidence). Upstream: correct `lanes`,
`lanes:forward` and `lanes:backward` on these ways in OpenStreetMap.

## 14. Stockholm, Centralbron at Tegelbacken - lane counts

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (Centralbron northwest-bound, at Tegelbacken) |
| **OSM ways** | `4830965`, `1126757835` (`highway=trunk`, `oneway=yes`) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-10-20); overrides enabled |

**Symptom.** OSM has `lanes=1` on these ways. The road has 2 lanes. The Trafikverket sensor point at Tegelbacken has 4 lanes:
lanes 1 and 2 are the Herkuleskopplet ramp, lanes 3 and 4 are Centralbron. Lanes 3 and 4 together count 1195 veh/h, near the 1146 veh/h
on the next 2-lane edge. With 1 lane, the cross-section step of sensor-matching drops a real lane.

**Fix.** `lanes: 2` for the two ways in `osm_overrides.yaml`. Upstream: tag `lanes=2` on them in OpenStreetMap.

## 15. Stockholm, Rödbodgatan - two-way, not one-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm |
| **OSM way** | `23089329` (`highway=unclassified`, `oneway=yes` northwest, `lanes=2`) |
| **Status** | **CONFIRMED** by a city tube count and by Kaveh in Street View (2026-10-20); override enabled |

**Symptom.** OSM has the street one-way northwest with 2 lanes. The city pneumatic tube at site `01181215` (December 2020) counted
about 180 veh/h in each direction. A tube detects the direction, not the lane, so the street has traffic both ways. Street View
shows a van that goes southeast. With `oneway=yes` there is no southeast edge, and sensor-matching cannot put that direction on the network.

**Fix.** `oneway: false` and `lanes: 1` (1 lane each way) in `osm_overrides.yaml`. Upstream: tag `oneway=no`, `lanes=2` in OpenStreetMap.

## 16. Stockholm, Fredsgatan - a car road, not a pedestrian street

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm |
| **OSM way** | `755033491` (`highway=pedestrian`, 478 m) |
| **Status** | **CONFIRMED** by Kaveh in Street View and Google 3D (2026-10-20) and by city tube counts; override enabled |

**Symptom.** OSM tags the street `highway=pedestrian`, so duckOSM puts its 8 edges in `driving.private_edges` (`access=pedestrian`).
Street View shows "Fredsgatan" painted on the road and turn arrows for cars. The Google 3D view shows all of the street as drivable.
City tubes counted 200-400 veh/h on it: `01182324` (406 veh/h, 2019), `01182425`, `01182526`, `01182691` (2017-2018).
sensor-matching cannot match these four counters, because its network has no car edge there.

**Fix.** `tags: {highway: unclassified, oneway: "yes"}` in `osm_overrides.yaml`. The class is the class of its car neighbours
Rödbodgatan, Malmtorgsgatan and Gustav Adolfs Torg. The way has no `access` tag in OSM, so the new class is sufficient.
`oneway=yes`: NVDB (2026-10-20) has `prohibited_direction_fwd=-1` on all the Fredsgatan segments, which are drawn east to west, so
the cars go east. The OSM way is drawn west to east (`180929` → `527259467`). Upstream: retag the way in OpenStreetMap.

## 17. Stockholm, car link from Vasabron to Fredsgatan - tagged as a cycleway

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (south of the building at the north end of Vasabron, along the water) |
| **OSM way** | `40274443` (`highway=cycleway`, 132 m, nodes `266272124` → `119663` → `1740740220` → `1740740223` → `180929`, drawn west to east) |
| **Status** | **CONFIRMED** by NVDB (2026-10-20); override enabled. Kaveh said to use NVDB for the Fredsgatan area |

**Symptom.** Fredsgatan (#16) has no car link at its west end. NVDB has a car road on this line: segment `3678314`, named
Fredsgatan, tertiary, 46 m, drawn east to west with `prohibited_direction_fwd=-1`, so the cars go east, from the northbound Vasabron
carriageway (OSM node `1740740220`) to the Fredsgatan west end. The Fredsgatan tube `01182324`/2 "Mot Rödbodtorget" agrees.
OSM has only a two-way cycleway on it.

An earlier version of this fix (commit 6ba15f2) made the link one-way west, from a wrong reading of the Google 3D top view.

**Fix.** In `osm_overrides.yaml`, the way is cut at `1740740220`:

- The OSM way keeps only its west part, `266272124` → `119663` → `1740740220` (`keep_nodes`), as a cycleway. NVDB has no car road there.
- The east part, `1740740220` → `1740740223` → `180929`, is the new way `9000003678314` (9,000,000,000,000 + NVDB segment `3678314`),
  with the OSM tags of the cycleway plus `highway=unclassified`, `oneway=yes`, `lanes=2`, `oneway:bicycle=no`. The cars go east.
  `lanes=2` is from the Google 3D top view; NVDB has no lane count here. `oneway:bicycle=no` keeps the two directions of the cycle path.

Before the cut (commit 907862f), a rule on the whole way also gave 2 car edges on the west part. They are gone now.
See `docs/design/osm_override_new_ways.md`. Upstream: split the way in OpenStreetMap and tag the east part as a road.

## 18. Stockholm, Rödbodtorget - no OSM way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (east of the building at the north end of Vasabron, west of Konstakademiens hus) |
| **OSM way** | none. New way `9000001049107` in `osm_overrides.yaml` (`new_ways`) |
| **Status** | **CONFIRMED** by NVDB (2026-10-20); Kaveh approved the new way and branch B only |

**Symptom.** NVDB has a car road here: Rödbodtorget, tertiary, one-way north (`prohibited_direction_bwd=-1`), from the Fredsgatan
west end to Tegelbacken, in two branches. OSM has no way. Kaveh saw the road as drivable in Google 3D.

**Fix.** Branch B only (NVDB segments `1049107`, `1049108`, `1049109`, `1049110`, 69 m): the new way `9000001049107`, from OSM node
`180929` (12.8 m from the NVDB start) through the NVDB vertices to OSM node `180933` (1.9 m from the NVDB end).
Branch A (NVDB `3678311`, `3929353`, `3678312`) is left out. It would end at Tegelbacken node `12957251840`, 22.8 m from the NVDB end,
and cut Tegelbacken edge `4271686175640876552`. Upstream: add Rödbodtorget in OpenStreetMap.

**Lanes.** 2 lanes (`lanes: "2"` on the new way): Street View (Kaveh, 2026-11-30). Without the tag duckOSM gave it 1 lane.
Tegelbacken after it (way `27344331`, 52 m, one-way, no `lanes` tag) has 2 lanes too: Street View (Kaveh, 2026-11-30), rule `lanes: 2`.

## 19. Stockholm, Malmtorgsgatan (north part) - one-way with 2 lanes, not two-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm |
| **OSM way** | `382749409` (`highway=unclassified`, no `oneway` tag, no `lanes` tag, drawn north to south: `498348022` → `180927`) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-10-20), by NVDB and by a city tube; override enabled |

**Symptom.** OSM has no `oneway` tag, so duckOSM makes the street two-way with 1 lane in each direction. Street View shows one-way
with 2 lanes. NVDB has the street one-way south. City tube `01182290` on the next way (`1126945063`, one-way in OSM) counts only the
direction toward Gustav Adolfs torg. With the reverse edges, SonoFlow gets a north direction that does not exist.

**Fix.** `tags: {oneway: "yes", lanes: "2", "oneway:bicycle": "no"}` in `osm_overrides.yaml`. The way is drawn north to south, so
`oneway=yes` is south. `oneway:bicycle=no` keeps the OSM state for cyclists (two-way), as on Fredsgatan (#16), until Kaveh decides.
The edge ids do not change: `lanes` is not in the hash. Upstream: tag `oneway=yes`, `lanes=2` in OpenStreetMap.

## 20. Stockholm, Olofsgatan at Olof Palmes Gata - one-way north-west, not two-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (the 33 m of Olofsgatan at Olof Palmes Gata) |
| **OSM way** | `38048758` (`highway=residential`, no `oneway` tag, drawn north-west to south-east: `21665015` → `447281012`) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-10-20) and by NVDB; override enabled |

**Symptom.** OSM has no `oneway` tag, so duckOSM makes the piece two-way. Street View shows it is not two-way. NVDB has it one-way
north-west. In OSM, the only other edge at its south-east end (`4594558177974992702`, way `38048759`) is one-way north-west into this
piece, so the south-east direction is a dead end.

**Fix.** `tags: {oneway: "-1", "oneway:bicycle": "no"}` in `osm_overrides.yaml`. The way is drawn south-east, so the cars go against
the drawing direction: `oneway=-1`. The `oneway:` field of a rule takes only true or false, so the rule sets the tag.
`oneway:bicycle=no` keeps the OSM state for cyclists, as in #19. Upstream: tag `oneway=-1` in OpenStreetMap.

## 21. Stockholm, Jakobsbergsgatan (Biblioteksgatan to Birger Jarlsgatan) - one-way east, not two-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm |
| **OSM way** | `17404226` (`highway=unclassified`, no `oneway` tag, drawn west to east: `11418032300` → `180202270`) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-10-20) and by NVDB; override enabled |

**Symptom.** OSM has no `oneway` tag, so duckOSM makes the street two-way. Street View shows one-way. NVDB has it one-way east, from
Norrlandsgatan to Birger Jarlsgatan.

**Fix.** `tags: {oneway: "yes", "oneway:bicycle": "no"}` in `osm_overrides.yaml`. The way is drawn west to east, so `oneway=yes` is east.
`oneway:bicycle=no` keeps the OSM state for cyclists, as in #19. Upstream: tag `oneway=yes` in OpenStreetMap.

**Known side effect (accepted).** In OSM, the west end of this car part connects to no car road. After the fix, no car can drive
into it. NVDB has a car link of about 55 m from Norrlandsgatan, which OSM has as the pedestrian way `39691465`. This link is not added
(not checked). Upstream: check way `39691465` in OpenStreetMap.

## 22. Stockholm, Mellangatan (tunnel) - one-way north, not two-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm |
| **OSM way** | `569074663` (`highway=living_street`, tunnel, `layer=-1`, 58 m, no `oneway` tag, drawn south to north: `5473717483` → `5473717482`) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-10-20) and by NVDB; override enabled |

**Symptom.** OSM has no `oneway` tag, so duckOSM makes the tunnel two-way. Street View shows one-way. NVDB has it one-way north.
In OSM it connects to no other car road.

**Fix.** `tags: {oneway: "yes", "oneway:bicycle": "no"}` in `osm_overrides.yaml`. The way is drawn south to north, so `oneway=yes` is
north. `oneway:bicycle=no` keeps the OSM state for cyclists, as in #19. Upstream: tag `oneway=yes` in OpenStreetMap.

## 23. Vancouver, Granville Bridge - merge lanes that do not end

| field | value |
| --- | --- |
| **Area** | Vancouver (Granville Bridge: north-bound before Hemlock, and ramp a3) |
| **OSM ways** | `256879265` (`turn:lanes=\|\|merge_to_left`, 3 lanes) → `1285848467` (3 lanes); `1419040131` (`turn:lanes=\|merge_to_left`, 2 lanes) → `37226820` (2 lanes) |
| **Status** | **CONFIRMED** by Kaveh from the 2018 aerial photo (2026-10-22); overrides enabled |

**Symptom.** OSM tags the right lane `merge_to_left`, but the next way has the same number of lanes (#13 gives those counts). SUMO
ends the merging lane at the joint and moves every other lane one to the right, so each lane stepped a full lane width (3.2 m) and
the next way's left lane got no traffic.

**Fix.** `turn_lanes_forward: "none|none|none"` and `"none|none"` in `osm_overrides.yaml`: no lane ends at the joint. Upstream:
remove `merge_to_left` from `turn:lanes` on these ways in OpenStreetMap, or move it to where the lane really ends.

## 24. Vancouver, Granville Bridge - no lane arrows before the west ramps fork

| field | value |
| --- | --- |
| **Area** | Vancouver (Granville Bridge: a4 into the ramps a2 and a7) |
| **OSM way** | `992936499` (2 lanes, one-way, no `turn:lanes`) → `35354210` (a2, 2 lanes) and `35354235` (a7, 1 lane) |
| **Status** | **CONFIRMED** by Kaveh (2026-10-22); override enabled |

**Symptom.** With no arrows, SUMO split lane 2 into a7 and a2, and lane 1 went to a2's lane 1 only. On the road, only lane 1 goes to
a2 and splits into its two lanes; lane 2 goes to a7.

**Fix.** `turn_lanes_forward: "slight_left|slight_right"` in `osm_overrides.yaml` (lane 1 is the left lane). duckOSM's lane-split
rule (`sumo._split_lone_lanes`) then feeds both of a2's lanes from lane 1. Upstream: tag `turn:lanes=slight_left|slight_right` on
this way in OpenStreetMap.

## 25. Stockholm, Västra Järnvägsgatan - not a car road

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (along the west side of the Central Station, north of Kungsbron) |
| **OSM way** | `66723857` (`highway=service`, no `oneway` tag) |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-11-30); override enabled |

**Symptom.** duckOSM made the way a two-way car road. Street View shows a wide pavement with people walking and
cycling, and no cars, lanes or road markings. In SonoFlow's one-shot model the junction balance at Kungsbron put
129 veh/h on it: the flow of an uncounted piece of Kungsbron, because this way had the widest uncertainty there.
NVDB has it as unclassified and two-way, functional road class 7 (the lowest class in the area).

**Fix.** `exclude_modes: [driving]`: the way stays in the walking and cycling networks only.

## 26. Stockholm, Sveavägen - surface carriageways with 2 lanes, tagged lanes=1

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (Sveavägen beside the tunnel opening, between Kungsgatan and Mäster Samuelsgatan) |
| **OSM ways** | `623564886` (one-way north, 129 m) and `20151422` (one-way south, 77 m), both `highway=tertiary`, `lanes=1` |
| **Status** | Seen in Street View by Claude (2026-12-01, at Kaveh's request); override enabled. Kaveh can confirm or undo |

**Symptom.** Street View shows each carriageway with two lanes divided by a dashed line, a narrow strip at the
right curb, and the tunnel trough behind a barrier. SonoFlow's counts on them (638 and 511 veh/h) are as high
as the 2-lane secondary parts of Sveavägen; with 1 lane the tertiary class gave them 171 and 195.

**Fix.** `lanes: 2` on both ways. The other 6 short tertiary ways of Sveavägen were not checked (one Street View
picture showed the bridge of Mäster Samuelsgatan above, not the road).

## 27. Danderyd, E18 and its ramps - lane counts lower or higher than NVDB

| field | value |
| --- | --- |
| **Area** | Danderyd (E18 / Norrtäljevägen from Stocksund to Arninge, its ramps, Roslagsvägen at Stocksund) |
| **OSM ways** | 24 one-way ways, listed in `osm_overrides.yaml` under "Danderyd" |
| **Status** | Taken from NVDB (`nvdb.road_network.lane_count` in fetching-sweden-data's `danderyd_traffic.duckdb`) by Claude, 2026-12-09, at Kaveh's request; override enabled |

**Symptom.** E18 northbound has a bus lane that OSM does not count: `lanes=2` where the road has 3 (Street View, Kaveh,
2026-12-09) and `lanes=3` where it has 4. Trafikverket has one sensor per lane, so sensor-matching found one sensor
more than the edge had lanes at 15 counting points and dropped a busy lane as surplus.

**Fix.** `lanes` = NVDB's `lane_count` on each one-way motorway, trunk or primary way (and their links) where one NVDB
value covers at least 80 % of the part of the way NVDB has a value for, NVDB covers at least 25 % of the way, and
the value differs from OSM. Each sample is matched to the closest NVDB segment within 3 m that runs parallel (within
20°), so a ramp beside the carriageway is not read. Check: on 17 counting points on these ways, 16 have as many
sensors as NVDB has lanes; the other (site 2941, a ramp) has 1 sensor on 2 lanes. 4 ways go down (NVDB has fewer
lanes than OSM): 4617198, 1215360943, 4606485 and 40803004. Ways whose lane count changes along their length
(for example 205899354: 2, 3 and 4) have no rule. One more way, 93864537 at the north border, has a rule outside this test: NVDB covers
only 15 % of it, and its two counting points have the 3-sensor pattern (two lanes and the bus lane) of the E18 ways
before it. And way 205899354, the Mörby exit gore northbound (NVDB 4, 3 and 2 along it): 3, the two lanes and
the bus lane at counting point 2896-2899; the exit lane is on the ramp.

## 28. Nacka, Södra länken east of Sicklatunneln - one lane where the road has two

| field | value |
| --- | --- |
| **Area** | Nacka (Södra länken, eastbound, between Sicklatunneln and Värmdöleden) |
| **OSM ways** | 8018989 |
| **Status** | Taken from NVDB (`nvdb.road_network.lane_count` in fetching-sweden-data's `nacka_traffic.duckdb`) by Claude, 2026-12-09; override enabled |

**Symptom.** The way has `lanes=1`. The ways before and after it on the same carriageway have `lanes=2`. NVDB has
`lane_count` 2 on all of it. A chain takes the smallest lane count of its edges, so sensor-matching read the whole
Södra länken chain (12 counting points) as a one-lane road: a point with one sensor looked like a full count.

**Fix.** `lanes: 2`. Only this way: the other NVDB differences on Nacka's counted roads (Värmdöleden weave sections,
3 against 4 and 2 against 3) change no counting point.

## 29. Stockholm, Malmskillnadsgatan to Brunkebergstorg - one-way, not two-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (Malmskillnadsgatan from Kungsgatan down to Brunkebergstorg, and Brunkebergstorg west to Benny Fredrikssons Torg) |
| **OSM ways** | `27347968` (Malmskillnadsgatan, 55 m), `382749414` (Malmskillnadsgatan, 5 m), `4492357` (Brunkebergstorg, 47 m), all with no `oneway` tag |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-12-10); override enabled |

**Symptom.** The ways of Malmskillnadsgatan before these (`34210635`, `572704118`) are `oneway=yes` south, but the
last two pieces and Brunkebergstorg have no `oneway` tag, so duckOSM gave them a reverse twin. Street View shows a
no-entry sign (with an exception plate) on each side of Brunkebergstorg at its west end. Kaveh: the southbound
direction (edge `5543203290146721322`) and its whole chain are the correct direction. The reverse twins made a
chain (SonoFlow chain 613: Brunkebergstorg east, then Malmskillnadsgatan north) that ends in a U-turn.

**Fix.** `oneway: true` on the three ways, the direction of the drawing. The reverse edges `6768427057523837110`,
`8006213334107598962` and `7316337860104110458` go.

## 30. Stockholm, Jakobsgatan (Regeringsgatan to Malmtorgsgatan) - two-way, not one-way

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (Jakobsgatan, the 75 m from Regeringsgatan west-southwest to Malmtorgsgatan) |
| **OSM ways** | `1278724835` (20 m), `1278724834` (24 m), `4695860` (31 m), all `highway=tertiary`, `oneway=yes` west-southwest |
| **Status** | **CONFIRMED** by Kaveh in Street View (2026-12-10); override enabled |

**Symptom.** OSM has the three ways one-way west-southwest. Kaveh: edge `8588184053767345076` and its chain (SonoFlow
chain 405, the four edges of these ways) are two-way. Found while checking why the roads around Fredsgatan and
Rödbodtorget carry more counted traffic (about 600 veh/h out) than their only way in, Vasabron, brings (at most
about 165 veh/h).

**Fix.** `oneway: false` on the three ways: duckOSM adds the east-northeast edges.

## 31. Stockholm, Tegelbacken along the water - a one-way road east that OSM does not have

| field | value |
| --- | --- |
| **Area** | Stockholm, Norrmalm (Tegelbacken, from Vasagatan east along the water to the north end of Vasabron) |
| **NVDB** | `3577987`, `3578201`, `3578200` (Tegelbacken, `prohibited_direction_fwd=-1`, drawn west: one-way east), about 100 m |
| **OSM** | none; only cycleway `24488878` on this line |
| **Status** | **CONFIRMED** by Kaveh (Esri base map and Google 3D, 2026-12-10): one-way, 3 lanes; override enabled |

**Symptom.** The Fredsgatan west end (new way `9000003678314`, edges `5303288607804115350`, `7134198027847302787`) had one way
in: Vasabron northbound. Fredsgatan tube 01182324/2 counts 2.5 to 5 times more per day than the Vasabron northbound tube
01185253/1 on the same days in April 2019.

**Fix.** New way `9000003578201` (tertiary, one-way east, lanes 3): from OSM node `12957251836` (start of way `40859308`) on the
NVDB vertices, through OSM node `12957251850` (start of Vasabron southbound, way `179043386`), to OSM node `1740740220` (start of
`9000003678314`). Cars can then turn onto Vasabron southbound or go on into Fredsgatan.

**Second fix (Kaveh, 2026-12-10: "9049267163465123854 and 7046726041880640316 are the same road"; yes to both changes).** OSM way
`40859308` (one-way east) runs about 15 m beside westbound way `176356751` and is a second copy of it; NVDB has only the westbound
road. `keep_nodes: [12957251836, 12957251835]` keeps its first 13 m (edge `4346854816298192324`) and removes edges
`9049267163465123854` and `3064587035034282351`.

**Third fix (Kaveh, 2026-12-10: "9174976549612509724 is not another way?!", then yes to the correction).** Edge
`9174976549612509724` is not part of the copy: it is the southbound half of the road beside Vasabron, 7 m west of the northbound
half `5108738944530024002` (way `1410166383`, stays one-way north). It is kept as new way `9000001669029` (tags from `40859308`):
OSM node `12957251848` (the Tegelbacken junction, where NVDB `1669029` starts the southbound road) -> `12957251834` ->
`12957251850` (start of Vasabron southbound).

