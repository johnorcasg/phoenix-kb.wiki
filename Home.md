phoenix-kb/
├─ active/                      # <- Phoenix V1 loads ONLY from here
│  ├─ index-lite.yml            # single ingestion index (make this the one) 
│  ├─ meta.json                 # global SMS rules (<160 chars, STOP/HELP, no “cash offer”)
│  ├─ router.md                 # NEW: merged from pro_routing + wrong_number_or_misc
│  ├─ call_opening_and_closing.md   # trimmed: 3 openers, 3 closers, interruption rule
│  ├─ tags.json                 # machine-usable tags/stages for routing
│  ├─ smsai/
│  │  ├─ OwnerVerification.json
│  │  ├─ Motivation.json
│  │  ├─ Condition.json
│  │  ├─ Timeline.json
│  │  ├─ Price.json
│  │  ├─ ObjectionHandling.json
│  │  └─ MultiContactCoordination.json
│  └─ shared/
│     ├─ policies.md            # NEW: A2P, calling windows, banned words, STOP/DNC
│     └─ metrics.md             # NEW: KPI definitions + formulas
│
├─ archive/                     # <- Everything not needed for V1 runtime
│  ├─ index.yml
│  ├─ index.md
│  ├─ objections.md
│  ├─ objections_library.md
│  ├─ objections_cheatsheet.md
│  ├─ pro_routing.md
│  ├─ wrong_number_or_misc.md
│  ├─ seller_qualification.md
│  ├─ rapport_foundations.md
│  ├─ rapport_playbook.md
│  ├─ trust_blueprints.md
│  ├─ prosody_precision.md
│  ├─ prosody_tone_guidance.md
│  ├─ dr_psych_principles.md
│  ├─ emotional_intelligence.md
│  ├─ responses.md
│  ├─ routing_cues.md
│  ├─ integration.md
│  ├─ phoenix_kb_build.py
│  ├─ README.md
│  ├─ _sidebar.md
│  ├─ robots.txt
│  ├─ sitemap.xml
│  └─ docs/                     # if you keep a Pages site, mirror docs here
│     ├─ index.md
│     ├─ tags.md
│     ├─ robots.txt
│     └─ sitemap.xml
│
└─ notes/                       # optional scratchpad for future sprints
   └─ NEXT.md