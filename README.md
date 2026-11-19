# *Phascolarctos cinereus* (Goldfuss, 1817) — Koala

**Repository:** `https://github.com/intenteco/phascolarctos-cinereus`  
**Taxon Locators:** `urn:qualia:taxon:phascolarctos_cinereus` · `did:q42:taxon:phascolarctos_cinereus`  
**Work-Packet Status:** `ECO-WP-06A` (Species Ontology, `.q42` Compilation & Claims Dossier) and `ECO-WP-06B` (3-Layer Zoological CAD, 24-Joint PGA Rig, `.hmc` & Orthographic Previews — `intenteco-pcin-06b-r7`, `strict_replay_verified: true`) complete; `ECO-WP-GATE-W1` human review pending.

---

## 1. Taxonomic Concept & Verified Identifiers

*Phascolarctos cinereus* (Goldfuss, 1817) is the sole extant member of the monotypic marsupial family **Phascolarctidae** (order Diprotodontia, suborder Vombatiformes). Across the South-Eastern Australian biogeographic corridor ($28^\circ\text{S}$ to $39^\circ\text{S}$), it exhibits a continuous north–south Bergmann morphological cline: larger body mass (up to `14.0 kg`) and longer, thicker cinnamon-grey/brown-grey dorsal pelage in Victoria and Southern NSW versus smaller body mass (`6.5–9.0 kg`) and shorter, paler silver-grey dorsal pelage in Northern Rivers NSW and South-East Queensland.

| Scheme | Identifier / URI | Status | Notes |
|---|---|---|---|
| Qualia Taxon URN | `urn:qualia:taxon:phascolarctos_cinereus` | Asserted | Primary QualiaDB concept URI |
| Q42 DID Locator | `did:q42:taxon:phascolarctos_cinereus` | Asserted | Unallocated mathematical locator |
| Australian Faunal Directory (AFD) | `https://biodiversity.org.au/afd/taxa/e9d6fbbd-1505-4073-990a-dc66c930dad6` | Verified | Accepted taxon *Phascolarctos cinereus* (Goldfuss, 1817) |
| Atlas of Living Australia (ALA) | `https://bie.ala.org.au/species/https://biodiversity.org.au/afd/taxa/e9d6fbbd-1505-4073-990a-dc66c930dad6` | Verified | Species profile & regional records |
| GBIF Backbone (Species) | `https://www.gbif.org/species/2440012` (`GBIF:2440012`) | Verified | Accepted species (*Phascolarctos* genusKey `2440011`, familyKey `9373`) |
| NCBI Taxonomy | `NCBITaxon:38626` | Verified | *Phascolarctos cinereus* (genus `NCBITaxon:38625`) |
| DCCEEW SPRAT (EPBC Act) | `https://www.environment.gov.au/cgi-bin/sprat/public/publicspecies.pl?taxon_id=85104` | Verified | Endangered (combined populations of QLD, NSW, and ACT) |
| NSW BioNet / Threatened Species | `https://www.environment.nsw.gov.au/threatenedspeciesapp/profile.aspx?id=10616` | Verified | Endangered in NSW (`id=10616`) |
| Victorian DEECA / VBA | `https://www.wildlife.vic.gov.au/our-wildlife/koalas` | Verified | Victorian Koala Management Strategy & VBA context |

---

## 2. Anatomical & Physiological Subsystems (`UBERON`)

All anatomical and visceral subsystems are keyed to `UBERON` identifiers in [`ontology/taxon.ttl`](ontology/taxon.ttl) and [`ontology/index.ttl`](ontology/index.ttl):

- **Osteology (`UBERON:0001434`, 24-joint arboreal vombatiform rig):**
  - Broad cranium & deeply flanged mandible (`UBERON:0003129`) with diprotodont incisors, wide diastema, and selenodont shearing molars (`UBERON:0001759`)
  - Cervical/thoracic/lumbar spine (`UBERON:0001130`), compact 11-pair ribcage & sternum (`UBERON:0002228`), robust curved clavicle & pectoral girdle (`UBERON:0001421` / `UBERON:0002102`)
  - **Vestigial coccygeal tail** (`UBERON:0001353`, ~7 reduced coccygeal vertebrae) coupled with a dense fibro-cartilaginous rump pad for prolonged upright sitting in branch forks
  - Pelvic girdle (`UBERON:0001271`) & marsupial epipubic bones (`UBERON:0003661`) supporting a backward-opening pouch
  - Hindlimb skeleton (`UBERON:0000981`) with rotatable fibula for trunk clasping
  - **Schizodactylous manus (`UBERON:0002398`):** digits **I and II oppose digits III, IV, and V** (`2-vs-3` forceps grip) with long, strongly curved keratinous claws and rough palmar friction pads
  - **Grasping hind pes (`UBERON:0002387`):** broad clawless opposable hallux (digit I), **syndactylous grooming digits II–III** (`UBERON:0001452`), and stout clawed digits IV–V
- **Climbing Myology (`UBERON:0001630`):**
  - Hypertrophied *biceps brachii*, *brachioradialis*, *latissimus dorsi*, pectoralis, and deep digital flexors (`UBERON:0003663` / `UBERON:0002356`), high slow-twitch oxidative muscle fiber fraction for sustained isometric branch clinging
  - Hypertrophied masseter/temporalis (`UBERON:0003662`), epaxial erector spinae (`UBERON:0002255`), and gluteal/adductor trunk-clasping propulsors (`UBERON:0001377`)
- **Pelage, Head, Rhinarium, Sternal Gland & Tufted Pinnae (`UBERON:0002416`):**
  - Dense woolly water-repellent dorsal pelage (`UBERON:0002099`, ash-grey to cinnamon-brown along the N–S cline), white chin/chest/ventral fur, and diagnostic dappled white-and-grey rump patch
  - Broad round head (`UBERON:0001756`) with prominent dark leathery curved **rhinarium/nose pad** (`UBERON:0004096`), vertical-slit pupils, and bare dark oily **sternal scent gland** (`UBERON:0000029`) in adult males
  - Large round furry **external pinnae** (`UBERON:0001757`) with long white marginal and inner ear hair tufts
- **Visceral Detoxification & Bioacoustic Apparatus:**
  - **2-metre coiled caecum (`UBERON:0001153`):** specialized hindgut fermentation chamber housing *Lonepinella koalarum* symbionts
  - **Hepatic detoxification (`UBERON:0002107`):** expanded cytochrome P450 **`CYP2C`** monooxygenase gene family clearing eucalypt monoterpenes (1,8-cineole) and formylated phloroglucinol compounds (FPCs)
  - **Velar vocal folds (`UBERON:0001737` / `UBERON:0001734`):** descended larynx + extralaryngeal velar vocal folds in the soft palate generating deep `25–60 Hz` male bellows

---

## 3. Biophysical, Morphometric, Allometric & ROM Parameters

| Parameter | Range / Value | Notes |
|---|---|---|
| Head–body length | `0.60 – 0.85 m` | Adult morphometric range |
| Adult mass | `6.5 – 14.0 kg` | Females `6.5–10.5 kg`, males `8.5–14.0 kg` (Bergmann N–S cline) |
| Basal Metabolic Rate (BMR) | `12.8 W` | ~`50%` of placental mammal mean ($\text{BMR}(M) = 2.02 \cdot M^{0.75}\text{ W}$; $T_b \approx 36.1^\circ\text{C}$) |
| Arboreal fork-resting | `18.0 – 20.0 hr/day` | Upright fork-wedged posture supported on rump pad |
| Climbing & terrestrial gaits | Vertical trunk-bound (`0.3–1.8 m/s`) / Quadrupedal bound (`0.5–2.8 m/s`) | Schizodactylous forepaw anchor + hind pes thrust |
| Male bellow vocalization | `25 – 60 Hz` fundamental (nominal `32 Hz`) | Produced via extralaryngeal velar vocal folds |
| Caecum length | `~2.0 m` | $L_{\text{caecum}} = 0.88 \cdot M^{0.35}\text{ m}$ |

### Joint Range of Motion (`q42:rom:*`, Radians)

| Joint | Healthy Min (rad) | Healthy Max (rad) | Injury Threshold (rad) | Post-Injury Guarding |
|---|---|---|---|---|
| `shoulder` | `-0.70` | `+2.25` | `2.48` | `q42:obligateForepawProtectiveGuarding` |
| `elbow` | `-2.10` | `-0.12` | `-2.30` | `q42:obligateForepawProtectiveGuarding` |
| `wrist` | `-1.15` | `+1.05` | `1.30` | `q42:obligateForepawProtectiveGuarding` |
| `hip` | `-0.50` | `+1.68` | `1.90` | `q42:obligateInjuredAsymmetricLimpGait` |
| `knee` | `-1.95` | `-0.15` | `-2.15` | `q42:obligateInjuredAsymmetricLimpGait` |
| `ankle` | `-0.98` | `+1.10` | `1.32` | `q42:obligateInjuredAsymmetricLimpGait` |
| `spine` | `-0.38` | `+0.95` | `1.12` | `q42:obligateNociceptiveCurledGuardPosture` |
| `neck` | `-0.65` | `+0.85` | `1.05` | `q42:obligateNociceptiveCurledGuardPosture` |

### `InstanceState64` Ontogenetic Stages & Cline Parameterization

Deterministic 64-byte per-instance phenotype parameterization (`seed`, `ontogenetic_age_norm`, `height_scale`, `site_vigor`, `environmental_stress`, `sex_dimorphism_flag`, `pouch_occupancy_flag`, `latitudinal_cline_01`, `coat_cinnamon_shift`) spans:
1. `pouch_joey` (`0.00–0.16`, backward-opening pouch & maternal pap transition)
2. `back_riding_juvenile` (`0.16–0.36`, maternal clinging & eucalypt leaf weaning)
3. `subadult_disperser` (`0.36–0.60`, terrestrial tree-to-tree dispersal)
4. `adult_female` (`0.60–1.00`, `6.5–10.5 kg`, `supportsPouchOccupancy: true`)
5. `adult_male` (`0.60–1.00`, `8.5–14.0 kg`, `sternalScentGlandActive: true`, `velarBellowCapable: true`)

---

## 4. Ecology & South-Eastern Australian Biocultural Provenance

- **Obligate Eucalypt Folivory (`ro:0002470`):** Feeds and shelters across preferred SE Australian eucalypts including *Eucalyptus camaldulensis*, *Eucalyptus viminalis*, *Eucalyptus tereticornis*, *Eucalyptus dalrympleana*, *Eucalyptus punctata*, *Eucalyptus globulus*, and *Eucalyptus ovata* (`0.40–0.70 kg` fresh leaf/day).
- **Biocultural Custodianship (Social Permissive Commons `SPC`):**
  Attributed across **Bundjalung (*Borobi*), Gumbaynggirr (*Dunggirr*), Dharug/Gadigal (*Gula* / *Koala*), Yuin, Ngarigo, Wiradjuri, GunaiKurnai, Wurundjeri (*Kur-bo-roo*), Boonwurrung, and Gadubanud Country** under Local Contexts TK/BC and CARE Principles.

---

## 5. Repository Artifacts & Verification

| Artifact | Purpose | Status |
|---|---|---|
| [`synth.project.json`](synth.project.json) | Synth project descriptor (`synth.project/v1`) | Authored |
| [`.synth/bookmarks.json`](.synth/bookmarks.json) | Authoritative AFD, ALA, GBIF, NCBI, DCCEEW SPRAT, NSW BioNet, Vic DEECA/VBA, TERN & TK/BC URLs | Authored |
| [`.synth/jobs.json`](.synth/jobs.json) | Reproducible Turtle → `.q42` compile job definitions | Authored |
| [`ontology/taxon.ttl`](ontology/taxon.ttl) | Taxon concept, `UBERON` subsystems, ROM bounds, `InstanceState64`, trophic & Country graph | Compiled (`554` quins) |
| [`ontology/index.ttl`](ontology/index.ttl) | DCAT dataset & distribution manifest | Compiled (`76` quins) |
| [`dist/taxon.q42`](dist/taxon.q42) | Sealed NQuin taxon & biophysical ontology | Compiled & queried via `query_sparql` (`554` bindings) |
| [`dist/index.q42`](dist/index.q42) | Sealed NQuin package index | Compiled & queried via `query_sparql` (`76` bindings) |
| [`dossier/claims.json`](dossier/claims.json) | Pinned 193-row claims ledger (`2026-10-24.2`) | Initialized (`15 partial`, `178 unassessed`, `reported_status: "incomplete"`) |
| [`source/phascolarctos-cinereus.vibe`](source/phascolarctos-cinereus.vibe) / [`actuation.vibe`](source/actuation.vibe) | 101-part 3-layer zoological CAD + arboreal eucalypt fork + 24-joint PGA rig + PBR + `.emf` + `.qac` + `InstanceState64`/CYP2C actuation | Authored & verified (`vibe_check` + `strict_replay_verified: true`) |
| [`dist/phascolarctos-cinereus.hmc`](dist/phascolarctos-cinereus.hmc) / [`.10d`](dist/phascolarctos-cinereus.10d) / [`.emf`](dist/phascolarctos-cinereus-field.emf) / [`.qac`](dist/phascolarctos-cinereus-call.qac) | Replay-verified Hypermedia Container (`2,946,786` bytes, `--reopen` verified), 10D manifold, bioelectric/IR `.emf`, velar bellow `.qac` | Produced (`intenteco-pcin-06b-r7`) |
| [`previews/`](previews/three-quarter-view-assumed.png) | Native 2048×2048 `.10d` orthographic renders (`front`, `side`, `three-quarter`), `turnaround.png`, `blueprint.svg`, PBR maps & `spectral-slice.png` | Rendered & visually inspected (`ECO-WP-GATE-W1` pending) |
