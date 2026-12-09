# Fiche de rendu — NS_CrystalBurst (« Le cristal qui se brise »)

**Projet :** TechArtProject (UE 5.8)
**Système :** `/Game/VFX/NiagaraSystem/NS_CrystalBurst`
**Niveau de démo :** `/Game/VFX/LVL_CrystalBurst` (scène sombre, piédestal, caméra fixe, PlayerStart)
**Vidéo :** `2026-12-09 02-03-51.mp4` (≈18 s, 1920×1080, capture de la fenêtre PIE uniquement, en jeu)

---

## 1. Structure du système (6 émetteurs, tous en CPUSim, Local Space = off)

| Émetteur | Renderer | Rôle | Points clés |
|---|---|---|---|
| **CrystalIdle** | Mesh (`diamond`, matériau DiamondOutside) | Cristal au repos | Apparition en fondu d'échelle, rotation lente sur Z, flottement sinusoïdal ; vibration croissante sur les 20 derniers % de vie (≈0,4 s avant l'éclatement), puis disparition à t = 2 s |
| **Shards** | Mesh (3 fragments Chaos + M_Crystal ×2 slots) | Éclats | Burst 28 ; Persistent IDs ; tailles aléatoires 0,25–0,5 ; rotation aléatoire (axe et vitesse par particule, ralentit avec la vitesse) ; gravité −980 ; drag 0,5 ; collision sol (CPU Ray Traced, restitution 0,35, friction 0,5, rest state) ; rétrécissement sur les 25 % finaux ; **couleur unique fixée ici** |
| **ShardTrails** | Ribbon (M_Ribbon) | Traînées des éclats | Spawn from Other Emitter (Shards, 55/s par éclat) ; Sample Particles → position + couleur héritées ; **Ribbon ID = ID de l'éclat** ; largeur 7 → 0 (effilement) ; alpha 1 → 0 avec l'âge ; vie 0,35 s |
| **Flash** | Sprite (M_Flash) + **Light Renderer** | Éclair d'impact | 1 particule, vie 0,15–0,17 s (< 0,2 s) ; grossit ×3,5 et s'estompe ; lumière liée à l'alpha (rayon ×6) |
| **Sparks** | Sprite Velocity Aligned (M_Spark) | Étincelles | Burst 150 ; cône 170°, 600–1300 u/s ; drag 2,5–3,5 ; gravité −400 ; étirement selon la vitesse ; fondu alpha |
| **Dust** | Sprite Unaligned (M_Dust) | Poussière scintillante | Burst 100 ; lent (40–140 u/s) ; drag 1,2–1,8 ; gravité −80 ; taille en cloche et opacité qui suivent l'âge ; scintillement via le matériau |

**Source de couleur unique :** la couleur est définie une seule fois dans *Shards* (Initialize Particle → Color = (0,25 ; 1,4 ; 3,0 ; 1)). *ShardTrails* l'hérite par échantillonnage. Les sprites (Sparks, Dust, Flash) utilisent la même teinte cyan, poussée en HDR pour le bloom.

**Fragmentation Chaos :** le mesh `diamond` a été fracturé dans le Fracture Mode, puis converti en Static Meshes avec l'outil *ToMesh* (Per Bone, Center Pivots). Trois fragments distincts sont utilisés : `GC_diamond_SMSM_Shard_1_`, `_4_` et `_6_`. Le Mesh Renderer les choisit au hasard (*Array Visibility Mode = Random*).

---

## 2. Timing et boucle

- **Auto Activate :** activé sur l'acteur du niveau (aucun Blueprint).
- **Boucle :** Loop Duration 4,5 s et Loop Delay 1,2 s (Delay First Loop Only désactivé), soit un cycle de 5,7 s avec une pause de 1,2 s (≥ 1 s).
- **Déroulé d'un cycle :**
  - 0 s : apparition du cristal.
  - ≈1,6 s : début de la vibration.
  - **2,0 s : éclatement.** Tous les bursts sont instantanés (Spawn Burst Instantaneous), donc l'éclatement dure **< 0,3 s**. Le flash dure ≈0,16 s.
  - ≈4,6 s : dernière particule morte (éclats 2–2,6 s, poussière ≤ 2,4 s). **Tout est propre en ≈2,6 s, donc en moins de 3 s.**

---

## 3. Budget de particules (< 2000)

### Calcul théorique (pic, scalabilité Epic/High)

| Émetteur | Calcul | Particules |
|---|---|---|
| CrystalIdle | 1 | 1 |
| Shards | burst | 28 |
| ShardTrails | 28 éclats × 55 /s × 0,35 s de vie | ≈ 539 |
| Sparks | burst | 150 |
| Dust | burst | 100 |
| Flash | burst | 1 |
| **Total (borne haute)** | | **≈ 819** |

Ce total est une borne haute : les pics ne sont pas simultanés. Les étincelles meurent avant que les traînées atteignent leur régime maximal, et les traînées s'arrêtent quand les éclats se posent (vélocité nulle) ou meurent.

### Mesure en jeu

`stat Niagara`, colonne « # CPU Particles » : **pic mesuré = 416 particules**, soit bien en dessous de 2000.

### Scalabilité Low

Avec les Scalability Overrides (Low uniquement) : Spawn Count Scale ×0,5 sur Shards, Sparks et Dust. ShardTrails suit automatiquement, puisqu'il y a deux fois moins d'éclats sources.

- Théorique Low : 1 + 14 + 14 × 55 × 0,35 (≈ 270) + 75 + 50 + 1 ≈ **411**
- Mesuré attendu : ≈ **210**

---

## 4. Conformité aux consignes

| Consigne | Statut |
|---|---|
| 6 émetteurs nommés (CrystalIdle, Shards, ShardTrails, Flash, Sparks, Dust) | ✅ |
| Shards : ≥ 2 meshes, taille et rotation aléatoires, gravité, collision sol, couleur pilotée par Niagara | ✅ (3 fragments Chaos) |
| ShardTrails : Ribbon ID par éclat, couleur héritée, effilement, fondu selon l'âge | ✅ |
| Flash < 0,2 s, grossit puis s'estompe | ✅ (≈ 0,16 s) |
| Sparks alignées sur la vélocité, avec drag | ✅ |
| Dust lente, taille et opacité selon l'âge, scintillement | ✅ |
| Shards et ShardTrails en CPUSim avec le même Local Space | ✅ (off / off) |
| Persistent IDs sur Shards | ✅ |
| Source de couleur unique | ✅ |
| < 2000 particules (stat Niagara) | ✅ (416 mesurées) |
| Pas de Blueprint, Auto Activate, boucle avec pause ≥ 1 s | ✅ (pause de 1,2 s) |
| Éclatement < 0,3 s, tout propre en < 3 s | ✅ |
| Réglage de scalabilité Low | ✅ |
| Vidéo de 10 à 20 s en 1080p, dans le niveau, en jeu | ✅ (≈ 18 s, PIE) |

### Bonus

- ✅ **Light Renderer** sur le Flash.
- ✅ **Dégradé vers le blanc le long de la traînée**, géré dans le matériau M_Ribbon (coordonnée U du ruban).
- ❌ Coupe au sol : non réalisée.
- ❌ Onde de choc : non réalisée. Le matériau M_Shockwave est déjà importé, ce serait la prochaine étape.

---

## 5. Notes techniques

- Les matériaux (M_Crystal, M_Ribbon, M_Spark, M_Flash, M_Dust, M_Shockwave, M_Pedestal) et SM_Pedestal ont été repris du projet d'exemple, sous `/Game/CrystalBurst/`. Le système, les réglages, le cristal et les fragments ont été refaits dans TechArtProject.
- Les comportements fins (vibration, rotation des éclats, largeur et alpha des rubans) utilisent des expressions HLSL dans des modules *Set Parameters*. Ils n'utilisent ni module custom ni Blueprint.
- Éclairage du niveau de démo : DirectionalLight à 0,1 lux, SkyLight à 0,08 et exposition fixée à EV100 = 0, pour faire ressortir l'effet.
