# Relations - Frozen Sick

*Last updated after Chapter 6*

---

## Party Relationships

```mermaid
flowchart LR
    Tidus["Tidus"]
    Zacarias["Zacarias"]
    Nixira["Nixira"]

    Tidus <-->|"battle brothers and shared code"| Zacarias
    Tidus <-->|"mutual loyalty"| Nixira
    Zacarias <-->|"protection and grounding"| Nixira
```

---

## Enemy Pressure Network

```mermaid
flowchart TD
    Dranlek["Dranlek 'El Oscuro'"]
    Dragonforce["Dragonforce"]
    Malacor["Malacor"]
    Crown["Corona Dorada"]
    BaldEnemy["The Bald Enemy"]
    Red["Red / Reto"]
    Farquad["Farquad Drasky"]
    Draksky["Casa Draksky"]
    ElvenTactician["Elven Tactician"]
    DragonTrainers["Dragon Trainers"]
    Borax["Borax"]
    StoneInvoker["Stone Invoker"]
    TidusRef["Tidus"]
    ZacariasRef["Zacarias"]

    Dranlek -->|"commands"| Dragonforce
    Malacor -->|"wields"| Crown
    Malacor -->|"used"| BaldEnemy
    Malacor -->|"directs"| Red
    BaldEnemy -->|"served in"| Dragonforce
    Red -->|"borrows methods from"| Dragonforce
    Red -->|"holds a secret over"| TidusRef
    Farquad -->|"belongs to"| Draksky
    Farquad -->|"commands"| ElvenTactician
    Farquad -->|"commands"| DragonTrainers
    Farquad -->|"holds a secret over"| ZacariasRef
    Borax -->|"trained under"| Dragonforce
    StoneInvoker -->|"served with"| Dragonforce
```

---

## PC to NPC Connections

```mermaid
flowchart TD
    subgraph PCs
        Tidus["Tidus"]
        Zacarias["Zacarias"]
        Nixira["Nixira"]
    end

    subgraph Allies
        Luney["Luney IcePeak"]
        Dracus["Dracus"]
        Nadie["Senor Nadie"]
        Hook["Hook"]
        Chimuelo["Chimuelo"]
        Robinson["Robinson"]
        Bixira["Bixira"]
    end

    subgraph Threats
        Malacor["Malacor"]
        Farquad["Farquad Drasky"]
        Velo["El Velo de las Siete Canciones"]
        Kaelan["Kaelan Thorne 'La Cuerda Rota'"]
        Borax["Borax"]
        StoneInvoker["Stone Invoker"]
        DwarfMother["Dwarf Mother"]
        Dranlek["Dranlek"]
    end

    Tidus -->|"served under"| Luney
    Tidus -->|"old companion"| Dracus
    Tidus -->|"tamed"| Chimuelo
    Tidus -->|"former member of"| DragonforceRef["Dragonforce"]
    Tidus -->|"killed in mercy"| Borax
    Tidus -->|"claimed by"| Bhaal["Bhaal"]

    Zacarias -->|"served under"| Luney
    Zacarias -->|"secret exposed to"| Farquad
    Zacarias -->|"pact with"| Malfas["Malfas"]
    Zacarias -->|"former friend turned enemy"| Malacor
    Zacarias -->|"ally of"| Nadie
    Zacarias -->|"maimed by"| StoneInvoker

    Nixira -->|"served under"| Luney
    Nixira -->|"former member of"| Velo
    Nixira -->|"betrayed by"| Kaelan
    Nixira -->|"rivalry with"| Rainbow["Rainbow"]
    Nixira -->|"companion of"| Robinson
    Nixira -->|"fighting beside"| Bixira
    Nixira -->|"cursed by"| DwarfMother

    Luney -->|"mutilated"| Victus["Victus"]
    Dracus -->|"entangled with"| Malacor
```

---

## World and Organization Relationships

```mermaid
flowchart TD
    LastDrop["La ultima Gota"]
    Dragonforce["Dragonforce"]
    Velo["El Velo de las Siete Canciones"]
    EraBlanca["Centinelas de la Era Blanca"]
    Piedra["La Piedra Sangrante"]
    OrdenSilencio["Orden del Silencio"]
    Rebels["Rebel Forces"]
    Limpiadores["Los Limpiadores"]
    Gremmory["Casa Gremmory"]
    IcePeak["Casa IcePeak"]
    DragonHeart["DragonHeart"]
    DeepWater["Casa DeepWater"]
    Draksky["Casa Draksky"]
    Kahel["Kahel Varos"]
    Farquad["Farquad Drasky"]
    Malacor["Malacor"]

    LastDrop -->|"run by Luney IcePeak"| IcePeak
    Farquad -->|"belongs to"| Draksky
    Malacor -->|"disrupts operations around"| EraBlanca
    LastDrop -->|"opposed by agents tied to"| Malacor
    Rebels -->|"fight against"| Dragonforce
    Limpiadores ---|"kept neutral terms with"| Dragonforce
    Limpiadores ---|"kept neutral terms with"| Rebels
    EraBlanca -->|"operative"| Kahel

    Kahel -->|"recognized through legacy code of"| Velo
    Kahel -->|"wears insignia of"| Dragonforce
    Kahel -->|"wears insignia of"| EraBlanca
    Kahel -->|"wears insignia of"| Piedra

    IcePeak --- Gremmory
    IcePeak --- DragonHeart
    IcePeak --- DeepWater
    IcePeak --- Draksky
```

---

## Timeline of Key Relationships

| When | Event | Relationships formed or broken |
|------|-------|--------------------------------|
| ~90 years ago | Southern elven tribe destroyed | Tidus loses his people and is displaced north |
| Years ago | Tidus joins Dragonforce | Tidus is tied to Dragonforce and Dragonborn rule |
| Years ago | Tidus and Dracus run missions together | Tidus and Dracus become old companions |
| Years ago | Borax serves under Tidus | Tidus and Borax form a bitter superior-subordinate bond |
| Years ago | Zacarias and Malacor are close friends | Zacarias and Malacor become spiritually entangled |
| Years ago | Zacarias pacts with Malfas | Zacarias gains a dangerous patron |
| More than 5 years ago | Nixira flees El Velo de las Siete Canciones | Nixira breaks with Kaelan Thorne "La Cuerda Rota" and the order |
| Around 2 years ago | The party settles into La ultima Gota | The three PCs become tied to Luney |
| Chapter 1 | Kahel Varos arrives at the tavern | Red and the Bald Enemy enter the conflict |
| Chapter 1 | Nixira is exposed | El Velo de las Siete Canciones can start closing in |
| Chapter 1 | Zacarias reveals the Malacor connection | Personal conflict with Malacor hardens |
| Chapter 2 | Dracus proposes an alliance | The party and Dracus become reluctant allies |
| Chapter 2 | Tidus tames Chimuelo | Rider bond established |
| Chapter 2 | Farquad captures the party | Conflict with Casa Draksky intensifies |
| Chapter 3 | Zacarias allies with Senor Nadie | Mutual respect and shared purpose form |
| Chapter 3 | Nixira kills Victus | Nixira closes one thread through mercy killing |
| Chapter 6 | Tidus kills Borax | A long rivalry ends violently |
| Chapter 6 | Nixira is cursed by the dwarf mother | Her social and spiritual burden deepens |
| Chapter 6 | Zacarias loses his right hand to the stone invoker | That feud becomes personal and permanent |
| Chapter 6 | Nixira aligns with Robinson and Bixira | Rebel ties strengthen |

---

## Barovia — Relationship Updates, Chapters 16–27

| When | Event | Relationships formed, strained or changed |
|------|-------|-------------------------------------------|
| Chapter 16 | The Vistani captain recognizes the travelers | She says the camp owes them a favor for clearing a hidden vampire's route near the Dragon Scar. Her warning that Blinsky's dolls take owners' souls and emotions is her claim. |
| Chapters 17–18 | Ismark brings Ireena Kolyana to Lucian | Ismark trusts Lucian, who once served under his father. Lucian's reported family connection to Vargas's wife and townspeople's complaints about Vargas are accounts, not independent findings. After his disguise is exposed, Lucian temporarily allies with the party, then angrily offers payment conditional on the bones' return. |
| Chapter 19 | The party meets the Martikovs and Rudolph van Richten | Urwin is Ismark's contact, reveals the Society of the Feather and offers the inn as a base. The Martikovs know van Richten, who was disguised as Rictavio. |
| Chapter 20 | The coffin maker's battle and flight | Tidus objects to the hunter's conditioning of a tiger against Vistani. Nixira kills Ismark during the effort to banish Iban; Ireena witnesses it, turns against the party and alerts the guards. |
| Chapters 21–22 | The mill and the rescued girl | An injured raven says it followed the carriage and sought refuge; the party debates whether it is an ally. After the fight the party becomes the girl's guardians and administrators of her father's mill. |
| Chapters 23–24 | Krezk and the abbey | Dimitri distrusts outsiders and is hostile to wolves; he suspects the Abbot of taking bodies, without proof at that point. Esmeralda d'Avenir says she is married to Rudolph van Richten; their relationship is strained. Vermilion and Dorotea are sisters; Dorotea dies after their rescue. |
| Chapters 25–26 | The werewolf pack captures the party | Zuleika says her husband Emil is imprisoned. Tirium defeats Kiril as Tidus's champion; Tidus becomes alpha. A birthmark confirms to Tidus that Tirium is his son. Nixira promises Anatolia to protect Luca and take him to Luney. |
| Chapter 26 | Reports of war | The party learns Ireena has gathered allies, Krezk's force died fighting a rat god, and rats have turned against Strahd and captured Mordecai. These are reports of events beyond the party's immediate observation. |
| Chapter 27 | Allies enter Ravenloft | Ireena wants Strahd dead, Esmeralda seeks the killing blow, Tirium seeks power and Zuleika seeks her husband Emil. Ireena rejects Strahd's claim that she is Tatyana and resolves to protect Vermilion from becoming another of his dolls. A witch magically compels Tirium to attack Ireena; Tidus kills the witch before she can dominate Tirium again, and Vermilion heals Ireena; Tirium's attack is not a voluntary betrayal. Nixira and Zuleika cooperate inside the sealed castle as the strike force separates. |

*The earlier relationship diagrams and timeline reflect their original chapter coverage; these later events do not rewrite them.*

## Barovia — Relationship Updates, Chapter 28: The House Offers No Hospitality

| When | Event | Relationships formed, strained or changed |
|------|-------|-------------------------------------------|
| Chapter 28 | Nixira and Zuleika escape Rahadin | Nixira carries them to the gargoyles by magic. They part because Nixira cannot enter consecrated ground and Zuleika wants to reach the chapel; Zuleika later tries to return when she hears Nixira fighting. |
| Chapter 28 | Zuleika faces the guardian | The guardian accepts her willingness to die for love of Emil and gives her the key to the sacred blade. A raven brings her a note in Martikov's handwriting urging her to sacrifice herself, without explaining why. Emil's rescue remains unresolved. |
| Chapter 28 | Strahd approaches Vermilion | Strahd offers her power and a bargain involving her sister if she submits to his ritual. She refuses, and he wounds her before leaving to seek Ireena. |
| Chapter 28 | Allies fight in the castle | Ireena removes Tirium's first spectral curse, though it is later inflicted again. Vermilion gives Nixira a supreme healing potion, and Ireena heals Tidus during the fight with Rahadin, who remains alive. |
