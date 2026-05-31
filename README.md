# 🚀 BMAD Non-Development Leadership Flow

Tento workspace slúži na transformáciu surových myšlienok, poznámok z porád a teoretických znalostí z NotebookLM do nepriestrelných manažérskych a architektonických rozhodnutí.

---

## 🔄 Workflow prepojenia (NotebookLM -> OpenCode -> NotebookLM)

### Krok 1: Syntéza v NotebookLM
1. Urob si rešerš nad svojimi zdrojmi v NotebookLM.
2. Výsledok (syntézu) skopíruješ a vložíš do `context_inputs/FROM_NOTEBOOK_LM.md`.

### Krok 2: Exekúcia cez BMAD v OpenCode (Copy-Paste do chatu)

👉 **1. Fáza: Produktová / Organizačná Analýza**
> `@.agents/skills/[bmad-create-prd] Na základe analýzy v @context_inputs/FROM_NOTEBOOK_LM.md a podľa mantinelov v @bmad-context.md vygeneruj špecifikáciu do priečinka _bmad-output/planning-artifacts/1_vsm_brief.md`

👉 **2. Fáza: Architektúra a Tímy (Team Topologies)**
> `@.agents/skills/[bmad-create-architecture] Vezmi špecifikáciu zo súboru _bmad-output/planning-artifacts/1_vsm_brief.md a navrhni organizačný/technický blueprint. Rešpektuj @bmad-context.md. Výstup ulož do _bmad-output/planning-artifacts/2_topology_design.md`

👉 **3. Fáza: Leadership & Coaching (1-on-1 Playbook)**
> `@.agents/skills/[bmad-cis-design-thinking-coach] Na základe blueprintu v _bmad-output/planning-artifacts/2_topology_design.md priprav akčný plán pre rozvoj ľudí a 1-on-1 rozhovory. Rešpektuj @bmad-context.md. Výstup ulož do _bmad-output/planning-artifacts/3_coaching_playbook.md`

### Krok 3: Uzavretie kruhu učenia
Finálne plány z priečinka `_bmad-output/planning-artifacts/` skopíruj (alebo presuň) do tvojej synchronizačnej zložky pre NotebookLM a nahraj ich tam ako nový zdroj. Tvoj cloudový mozog tak porastie s tvojimi reálnymi manažérskymi rozhodnutiami.