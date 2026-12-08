# Art Generation Queue（要作者生成嘅圖）

類型：working｜屬於：全作・美術（T-024）
依據：`ART_CONTENT_BACKLOG.md`、`ART_DEVELOPMENT_DEPENDENCY_AUDIT.md` §11
規則：只放而家要生成或者下一張準備好嘅圖。生成完、評估完 → 移去「已完成」並喺 continuation log 記評估；結果一律先標 HYPOTHESIS。

## 而家要生成
| 輪 | 圖 | 解決咩 | 對應 | 狀態 |
|---|---|---|---|---|
| R11 | 屍骸真貌：雜兵 vs 精英 | 戰鬥最常見兩級；濾鏡版已有（戰鬥員／半溶） | CB-005 | `PROMPT_ISSUED` |
| R17g | 維多利亞之淚：長身黑色、散發光芒 | 機械聖堂方向大致啱，只改形狀、顏色、光 | CB-401 | `PROMPT_ISSUED` |
| R16 | 世界強度階梯：同一間課室四級（日常→願望覆層→空間唔對→非現世滲漏） | 所有地點背景嘅共通規則：現實可以變形到幾盡、星空幾時先出 | 之後全部地點稿 | `PROMPT_ISSUED` |
| R08 | 屍骸：維多利亞之淚下嘅怪物外觀 vs 真貌 | 玩家同市民見到嘅屍骸未有設計（作者 2026-12-01 指出） | CB-016、CB-001、CB-003 | `SUPERSEDED`（作者 2026-12-01：歌德黑刺＝真貌，怪物外觀要另一套語言；方向揀緊） |


---

## R06c 一次施法 v3：可愛夢幻外觀（HYPOTHESIS）
v2 評估（`art/ConceptArt/VFX/MagicMaterials_2026-11-30/R06b_一次施法_v2.png`）：結構全過——舞台追光、觀眾剪影、直播框、碎片→砌成實物、殘留、代價、過載三格、物件狀態序列、憤怒對照 ✅。問題：水晶感太重，唔可愛唔夢幻（作者 2026-12-01）。
依據：`06_visual_bible.md` L311–321——觀眾見到嘅係「美觀層」，結晶碎片係**物理真相，唔應明說，要二周目先自己發現**；06 L926 第一幕色＝玫瑰粉、珍珠金、偶像粉全飽和。所以 v2 錯喺將真相畫咗做表面。
AI 暫定：表面＝夢幻魔法少女道具（粉色、珍珠金、絲帶、星星、泡泡、心形，軟光）；碎片改為「閃粉、小星星、花瓣、泡泡」飛出去砌成道具；**水晶真相只留兩處細節**：地上殘留結晶（細、似糖粒）同道具斷面一瞬間見到切面。過載時由可愛變黑刺，反差更大。
Reference：R06b v2（保持版面、舞台、九格次序、物件狀態序列）
```
Anime production settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, numbered panels with small labels. Keep the exact layout, stage lighting, audience silhouettes, livestream REC frame, nine-panel order and bottom object-state row from the reference image.

CHANGE THE LOOK: remove the hard crystal / glass / gem look from the magic. On the surface, magic must look CUTE and DREAMY, like a classic magical-girl show: soft rose-pink and pearl-gold, pastel glow, ribbons, little stars, hearts, soap bubbles, glitter dust, flower petals, gentle sparkles.

1 EMOTION RISES: pastel bubbles, feathers and little stars float into the chest; the heart vessel glows soft pink-gold.
2 SPARKLES: glitter dust, tiny stars and petals stream out along the arm (not crystal shards).
3 MATERIALIZE: the sparkles swirl and pop together into a solid cute magical-girl prop weapon: a pearl-gold sword with a pink ribbon bow at the hilt, a star at the pommel, soft rounded shapes, toy-like and lovely, like a stage prop. The small inset row shows it forming from ribbon swirl -> outline -> filled -> finished with a sparkle.
4 STRIKE: on impact it bursts into stars, petals and bubbles.
5 RESIDUE: the only hidden truth: on the floor, small sugar-grain-like gold emotion crystals with soft inner light remain - small and quiet, easy to overlook.
6 THE COST: fine porcelain crackle on the heart vessel; she still looks fine, audience applauding.
7-9 OVERLOAD: the cute prop's pink fades to dull beige-brown, ribbon wilts; then turns heavy matte black and sags, still sword-shaped with the drooping bow; then black symmetric thorns push out of the vessel cracks at wrist and collarbone, floor crystals darken. The contrast cute -> gothic should hurt.
Bottom object-state row: cute pink-gold prop -> faded beige -> matte black -> black with thorns, keep the bow silhouette throughout.
Keep the comparison inset (anger shard bursts into ash vs emotion crystal stays) - this is the only place where crystals are shown clearly.

RENDERING: TV anime cel shading, flat color blocks, soft dreamy glow but crisp shapes, diagram clarity first.

AVOID: glass, crystal facets, gem, ice, hard shards, liquid beam, specific character design, detailed face, hair, costume, blood, gore, starfield, galaxy, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`glass, crystal facets, gemstone, ice, hard shards, liquid beam, detailed face, character design, hairstyle, costume, blood, gore, starfield, galaxy, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：表面一睇係可愛夢幻魔法少女道具；水晶只喺地上殘留同對照欄見到；版面同 v2 一致；過載嘅可愛→黑刺反差夠強。

## R06b 一次施法 v2：具現化物件＋舞台感（HYPOTHESIS）
v1 評估（`art/ConceptArt/VFX/MagicMaterials_2026-11-30/R06_一次施法_v1.png`）：心之器、開片裂紋、結晶殘留、過度施法失光→尖刺、憤怒 vs 結晶對照 ✅（第 4–8 格同對照欄保留）。錯：第 2–3 格將魔法畫成金色流體光帶——canon 主能力係「用情緒力量將攻防具現成物件」（`01_world_rules_and_costs.md` L607），而且特效物理本質＝心之器碎裂飛出嘅燃燒結晶碎片（`06_visual_bible.md` L311）；冇舞台感（作者 2026-12-01）。
AI 暫定：具現化＝結晶碎片由心口飛出、喺手度砌成一件實物（中性道具：一把似舞台道具嘅水晶劍，唔屬任何角色）；舞台感＝公開場合施法有追光、觀眾看台剪影、直播鏡頭框（同濾鏡外觀嘅舞台反派成對：少女係主角、屍骸係反派）。
Reference：R06 v1（保持人偶、心之器、版面同第 4–8 格）
```
Anime production settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, numbered panels with small labels, read left to right. Keep the faceless mannequin girl, the porcelain heart vessel and panels 4-8 and the comparison inset from the reference image.

CHANGE: in this world, magic is NOT a liquid beam. A magical girl MATERIALIZES SOLID OBJECTS out of emotion. The physical truth: the heart vessel sheds tiny burning emotion-crystal shards, which fly out and assemble into a real object.

STAGE: every public cast looks like a stage performance. A hard white follow-spotlight from above on the girl, a pool of light on the floor, faint silhouettes of an audience and a floating livestream camera frame (rectangular viewfinder corners with a small red REC dot) at the panel edges.

TOP ROW - a normal cast, under the spotlight:
1 EMOTION RISES: gold "hope" particles (bubbles and feathers) gather into the chest; the porcelain heart vessel brightens. Spotlight switches on.
2 SHARDS: tiny glowing gold crystal shards break off the heart vessel and stream out along the arm, sparkling.
3 MATERIALIZE: at the hand the shards click together piece by piece into a SOLID object - a crystal-gold sword that looks like a beautiful stage prop - assembling from hilt to tip, still with visible facet seams. Pose like a hero's entrance; the camera frame zooms in.
4 STRIKE: the solid sword hits; on impact it does not explode as liquid, it sheds a burst of glittering crystal fragments.
5 RESIDUE: leftover shards that were not used solidify on the floor as small translucent gold emotion crystals with soft inner light, staying there.
6 THE COST: fine crackle lines like glazed porcelain on the heart vessel, with a few tiny gaps where shards came from. Spotlight still on, audience applauding silhouettes; she looks normal from outside.

BOTTOM ROW - overloaded cast: keep reference panels 6-8 but the materialized sword loses its light, turns brown, then heavy matte black and sags, while black symmetric thorns push out of the cracks; the spotlight flickers.

Keep the comparison inset: ANGER shard bursts and flakes into black ash vs EMOTION CRYSTAL stays.

RENDERING: TV anime cel shading, flat color blocks, crisp shadow shapes, restrained glow, diagram clarity first.

AVOID: liquid beam, ribbon of light, energy wave, specific character design, detailed face, hair, costume, blood, gore, starfield, galaxy, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`liquid beam, light ribbon, energy wave, detailed face, character design, hairstyle, costume, frills, blood, gore, starfield, galaxy, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：一睇明「魔法＝情緒砌出實物」；碎片由心之器嚟（代價同武器同一來源）；舞台元素（追光、觀眾、直播框）同屍骸舞台反派成對；第 4–8 格同 v1 一致。

## R05 易撞物料對照（已完成，見下）
Reference：`art/ConceptArt/VFX/MagicMaterials_2026-11-30/R04_五種情緒物質_v1.png`（絕望欄）、`R02_星空流體三態_v1.png`（暗態、虛無態欄）
```
Anime production FX settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, minimal small labels.

PURPOSE: a DIFFERENTIATION sheet. Four dark/cold magic materials that must never be confused with each other. Four columns, identical lighting, same scale, same small hand silhouette for scale. Each column: (a) a pool on the ground, (b) in motion, (c) close-up, (d) solid black silhouette.

1 DESPAIR: completely MATTE, zero highlights, no gloss at all. It absorbs light: the grey background around it is visibly darkened in a soft halo, and nearby light lines bend inward toward it. Deep purple-black body, thin deep-blue rim. Tar-like, very high surface tension, thick rounded beads that cling and spread slowly. Silhouette: heavy rounded beads.

2 DARK STATE (reference, keep as is): deep matte black, heavy sagging drips, small sharp black gothic thorns along its edges. Silhouette: drips plus thorns.

3 VOID STATE: deep blue-violet liquid with NO glow, a hard glossy SURFACE like dark glass with one clean reflection line on top, and BELOW the surface, clearly behind it, a very deep space: a few tiny stars at different depths, nearer ones bigger, distant ones tiny and dim, a feeling of looking down into a well. Few stars, not a galaxy pattern. Silhouette: thin flowing streams.

4 FEAR: almost invisible clear liquid hugging the floor. Shown ONLY by its effects: the floor tiles and objects behind it are warped and bent, a thin cold grey-blue outline at the edge, a faint frost-cold shimmer. No silver, no metal, no mercury. Long thin fast-moving tendrils reaching into cracks and shadows; a small area where light touches it and it evaporates into wisps. Silhouette: long thin creeping tendrils, very different from a round puddle.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, restrained effects. Clarity over beauty.

AVOID: glossy highlights on despair, silver or mercury look, metallic liquid, galaxy wallpaper, nebula, characters, buildings, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`glossy despair, specular highlight on despair, mercury, liquid metal, silver, galaxy wallpaper, nebula, character, building, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：絕望啞光吸光；虛無態深度喺表面以下；恐懼只靠扭曲見到；四個剪影分得開。

## R06 一次施法嘅完整過程
Reference：R02 光態／暗態／轉態序列；R04 希望欄
```
Anime production settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, numbered panels with small labels, read left to right like a process chart.

SUBJECT: "One cast, start to end" - how magic works in this world, shown on a SIMPLE FACELESS MANNEQUIN-LIKE GIRL FIGURE in a plain bodysuit (no hairstyle details, no costume design, not any specific character). Inside her chest, visible through the body as a soft glowing shape, is a "heart vessel": a small translucent white porcelain vessel.

TOP ROW - a normal cast:
1 EMOTION RISES: tiny gold bubble-and-feather particles (the "hope" substance) gather and swirl into the chest; the porcelain heart vessel brightens.
2 FILTERED: the heart vessel turns the particles into thick glowing golden liquid like molten honey with tiny star sparkles inside; it flows out along the arm to the hand.
3 CAST: the golden liquid shoots out as a sweeping glowing ribbon trail attack, hope particles scattering along it.
4 RESIDUE: leftover energy that could not be absorbed solidifies outside the body into small translucent gold crystals with a soft inner light; they fall and stay on the ground, beautiful and quiet.
5 THE COST: a few fine hairline cracks appear on the porcelain heart vessel, like the crackle pattern of old glazed porcelain. The figure looks normal from outside.

BOTTOM ROW - an overloaded cast (same figure):
6 TOO MUCH: the cracks on the heart vessel widen; the golden trail starts losing its light, turning dull brown at the edges.
7 LIGHT LOST: the liquid becomes deep matte black, heavy and sagging, absorbing the light around it.
8 THORNS: from the cracks, small sharp light-absorbing black gothic thorns, perfectly symmetric, push out through the skin at the wrist and collarbone; the gold crystals on the ground darken.

SMALL INSET (bottom right), labeled comparison: an ANGER shard (opaque red-orange, scorched black edges) bursts on impact and within a moment flakes into black ash; next to it an EMOTION CRYSTAL (translucent, inner light) stays on the ground unchanged.

RENDERING: TV anime cel shading, flat color blocks, crisp shadow shapes, restrained glow, clarity over beauty. Diagram clarity is the priority.

AVOID: specific character design, detailed face, hair, costume, blood, gore, realistic wounds, starfield, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`detailed face, character design, hairstyle, costume, frills, blood, gore, realistic wound, starfield, galaxy, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：八格唔使解釋都明代價；結晶係殘留；裂紋似瓷器開片；失光同轉態序列一致；尖刺吸光對稱；憤怒 vs 結晶一眼分到。

## R08c 屍骸濾鏡外觀 v2：加舞台元素（HYPOTHESIS）
v1 評估（`art/ConceptArt/Characters/MagicCorpse/Filtered_2026-12-01/R08b_濾鏡外觀_泥獸_v1.png`）：同真貌完全分開 ✅；求救／拒絕姿態清楚 ✅；彩紙退場 ✅；漏餡手 ✅；比例對照 ✅。問題：似萬聖節南瓜果凍，舞台味唔夠（作者 2026-12-01）。
AI 暫定加嘅舞台元素（揀「戲服＋燈光＋道具」三類，每類 1–2 樣，唔好堆滿）：
- 戲服：臉＝一塊戴上去嘅反派面具（有鬆緊帶繞去頭後）；背後一條隱約嘅戲服拉鍊（＝「入面有人」嘅第二粒漏餡種子，要細）；泥漿肩位似反派披風／肩章。
- 燈光：頭頂追光燈打落佢身；腳下地台有舞台走位膠紙十字。
- 出場道具：出場時乾冰煙同紫綠色舞台燈；退場彩紙保留，加一塊「落幕」帷幕邊。
- **人形版（作者 2026-12-01：「應該有一D係人型」）**：AI 暫定按侵蝕深度對應濾鏡外觀——輕度（真貌仍人形）＝人形「戰鬥員」：全身泥漿緊身戲服、一式一樣面具、冇個人特徵，似舞台劇嘍囉；深度＝半人半泥（人形上身溶落泥漿下身）；完全崩壞＝v1 嗰隻大泥獸。原則：濾鏡唔係抹走人形，係將人變成「角色」——戲服同面具令佢唔似一個人。
Reference：v1 圖（保持身體、質感、弱點心形）。
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels. Keep the body, sludge material and heart weak point from the reference image.

SUBJECT: the same "filtered monster" (a cartoon villain made of glossy dark purple emotional sludge, seen through a city-wide filter), now clearly a STAGE-SHOW VILLAIN, like a costumed villain in a live children's magical-girl stage show.

ADD STAGE ELEMENTS:
- COSTUME: the face is a worn VILLAIN MASK (glossy, painted grin and eyes) held on by an elastic strap that wraps around the back of the head. On the back view, a faint costume ZIPPER line runs down the spine, half hidden by sludge (small, subtle). Sludge on the shoulders shaped like a villain's cape and pointed epaulettes.
- LIGHTING: a hard white follow-spotlight from above with a circular light pool on the floor; tape cross stage marks on the floor under it.
- ENTRANCE panel: rises through dry-ice stage fog with purple and green theatrical gel lights and a small pyro burst, posing like a villain announcing itself.
- DEFEAT panel: keep confetti, glitter stars and ribbons, plus the edge of a red stage curtain closing, like the end of an act.
- Keep the CRYING and DENIAL variants and the small "leak" panel (a drip briefly forms a small hand on the chest).

FAMILY ROW (bottom, same style, side by side with height scale, all wear the same villain mask design):
1 HENCHMAN (humanoid, about 1.7 m): a human-shaped figure in a full-body glossy purple sludge bodysuit costume, identical villain mask, no hair, no individual features, posed like a stage-show minion, several identical ones in a line. It reads as a costumed role, not a person.
2 HALF-MELTED (about 2.2 m): humanoid upper body in the same costume and mask, the lower body melting into a sludge mass.
3 BIG MONSTER (about 2.5 m+): the full blob monster from the reference.

Main sheet = the big monster; family row shows the humanoid versions. Less Halloween, less jelly-candy cute: more theatrical, glossy, staged, slightly unsettling because it is too cheerful.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, bright stage lighting. Clarity over beauty.

AVOID: jack-o-lantern face, pumpkin, Halloween, black iron, gothic, cathedral, metal thorns, starfield, galaxy, mirror shards, real human face, visible skin, hair, real clothing, girl, zombie, gore, blood, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`jack-o-lantern, pumpkin, halloween, black iron, gothic, cathedral, metal thorns, starfield, galaxy, mirror shards, real human face, visible skin, hair, real clothing, girl, zombie, gore, blood, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：人形戰鬥員似「戲服角色」唔似人；三級一睇係同一家族；一睇似舞台劇反派（面具、追光、走位膠紙、帷幕）；拉鍊夠細；身體同 v1 一致；仍然冇任何歌德語言。

## R08b 屍骸濾鏡外觀：情緒廢料泥獸×舞台反派（HYPOTHESIS）
依據：作者 2026-12-01 揀「情緒廢料泥獸」同「舞台反派戲服」之間；歌德黑刺＝真貌（`ConcetpArt_MagicCorpse.png`）。`02_glossary.md` 光幕濾鏡（少女＝模糊發光天使，同一部機器嘅另一面）。過濾只改外形，求救／拒絕行為同聲音照舊（真貌 DRAFT L53）。
AI 暫定：同真貌徹底分開——冇黑鐵、冇尖刺、冇歌德、冇星空；泥漿物料取自暗態／絕望，但畫成兒童節目反派嘅誇張卡通造型；弱點標記位置＝藏住嗰個少女嘅心之器；打倒時爆成彩紙星光似表演完場。
Reference：只畀一張——`R04_五種情緒物質_v1.png` **裁淨絕望欄**（只借泥漿質感，唔裁會跟埋成張表嘅排版）。**唔好**畀：真貌稿／任何有黑刺嘅劇情圖（會拉返歌德）、其他動畫嘅反派圖（會抄嗰套作品造型）。反派造型靠文字。出咗第一輪，揀最啱嗰張做之後嘅造型 reference。
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels.

SUBJECT: the "filtered monster" - what ordinary people and magical girls SEE when they fight. A city-wide filter turns the real victims into a cartoon villain so killing feels like a stage show. It must look like a monster made of emotional sludge, styled like the villain of a children's TV magical-girl show.

DESIGN:
- Body: a big rubbery blob of thick glossy sludge, about 2.5 m, simple bold silhouette: round heavy mass, short stubby drip-limbs, sludge dripping and re-forming. No human silhouette, no human face, no hands with fingers.
- Face: two big simple glowing cartoon eyes and a wide jagged mascot-like mouth, like a costume character. Clearly fake, theatrical, not a person.
- Material: dark purple sludge like the "despair / dark" emotion substance, but with a candy-glossy over-sweet surface: sickly magenta and toxic violet highlights, syrupy shine, thick black outline. Dirty sludge puddles where it walks.
- Weak point: a bright heart-shaped target glow in the chest, like a game boss weak spot.
- Defeat panel: hit on the weak point, the blob pops into confetti, glitter stars and ribbons like the end of a stage show. No body left.

TWO BEHAVIOUR VARIANTS (same filtered body, only behaviour differs):
- CRYING type: sludge sags and droops, cartoon eyes leak, it shrinks and curls its drips around the chest glow, slow.
- DENIAL type: sludge puffs up larger, raises jagged sludge spikes (soft goo, not iron), mouth wide open roaring, shields the chest glow.

SMALL DETAIL PANEL - "the leak": for one frame, a drip on its side briefly forms the outline of a small hand pressed to the chest, then melts back. Subtle.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, bright stage-like lighting, slightly too cheerful. Clarity over beauty.

AVOID: black iron, gothic architecture, cathedral, thorns, spikes made of metal, starfield, galaxy, cosmic core, broken mirror, human face, human body, girl, zombie, gore, blood, realistic flesh, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`black iron, gothic, cathedral, metal thorns, starfield, galaxy, cosmic, mirror shards, human face, human body, girl, zombie, gore, blood, realistic flesh, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：同真貌稿放埋一齊完全唔似同一套語言；一睇係「應該打嘅反派」；泥漿物料睇得出係情緒物質；求救／拒絕靠姿態分；彩紙退場似表演；漏餡細節夠細。
解鎖：所有屍骸濾鏡外觀（雜兵／精英、六個變體、兒童屍骸、屍骸潮）；揭穿場面嘅前後對照。

## R08 屍骸：怪物外觀 vs 真貌（SUPERSEDED — 錯用咗真貌嘅歌德語言做怪物外觀，唔好生成）
依據：作者 2026-11-03 決定（人形一直保留；過濾令全部人見到一樣）＋2026-12-01 更正（現有稿＝真貌，缺怪物外觀）；`07_entities_and_devices.md` 屍骸視覺語言（星空核心、黑鐵哥德、碎鏡）、求救／拒絕型行為；`CORPSE_TRUE_FORM_HUMAN_SILHOUETTE_DRAFT.md` L53（過濾只改外形，聲音行為照舊）、L40（鏡子可以見真貌）。
Reference：`art/ConceptArt/Characters/MagicCorpse/ConcetpArt_MagicCorpse.png`（真貌）
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels.

PURPOSE: the SAME magical corpse shown two ways. In this world a citywide cognitive filter makes everyone see corpses as monsters, so magical girls can kill them without guilt. Underneath, they are still the eroded magical girl (see reference: a girl with black gothic thorns and a black iron cathedral shell).

LEFT HALF - "WHAT EVERYONE SEES" (the filtered monster), full body front and side, plus one action pose:
- NO human silhouette at all: no readable head, no two arms two legs, no face, no dress. A hunched, wrong-proportioned creature, about 3 m tall, built from black iron gothic plates, spires and ribs, like a broken cathedral that learned to crawl.
- Cosmic core: a deep blue-violet starry liquid core glowing through cracks in the iron chest.
- Broken mirror shards embedded between the iron plates, each reflecting a distorted image.
- Readable as a monster to kill: menacing, heavy, inhuman, but still beautiful-cruel, not rotting flesh.
- Two behaviour variants side by side (same body, the filter changes shape not behaviour): CRYING type - curls up, wraps its iron limbs around the core, thin blue starry liquid leaking from cracks; DENIAL type - flares iron plates outward like a shield over the core, unstable dark red glow.

RIGHT HALF - "WHAT IS REALLY THERE":
- One tall standing mirror shard: in the reflection, the true form - a girl in a torn magical costume with black thorns and partial iron shell, standing in the exact same pose as the monster. Mirrors show the truth.
- Small overlay diagram: monster outline drawn as a dashed line over the girl's silhouette, showing that her body sits hidden inside the monster's mass (her chest = the monster's core position).

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, restrained effects. Clarity over beauty.

AVOID: visible human face on the monster, humanoid monster, zombie, rotting flesh, gore, blood, tentacles, insect, dragon, generic fantasy beast, starfield background, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`human face on monster, humanoid monster, zombie, rotting flesh, gore, blood, tentacles, insect, dragon, wolf, generic beast, galaxy background, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：怪物完全冇人形但一睇係同一套黑鐵／星空／碎鏡物料；求救型同拒絕型靠姿態分得開；鏡中真貌同參考稿一致；疊圖令人明白「人喺入面」。
解鎖：所有屍骸怪物外觀（雜兵／精英、六個變體、兒童屍骸、屍骸潮）。

## R17g 維多利亞之淚：長身黑色、散發光芒（HYPOTHESIS）
依據：F-FB-81、F-FB-82。第一次結果（`art/ConceptArt/Environment/R17g_試1_唔過_闊身銀金.png`）唔過：仍然闊身（闊≈高）、銀灰配大量金、光由天上落。改法：**唔俾參考圖**（沿用舊圖構圖會鎖死闊身同金色），顏色同比例寫喺最前，拆走兩側外拱。

```
A TALL, NARROW, JET-BLACK tower that radiates light. Anime TV series key art, clean detailed line art with cel shading, 16:9, one single image.

PROPORTION: the tower is shaped like one elongated water drop, twice as tall as it is wide. It stands in the centre and occupies only the middle third of the frame width, but nearly the full frame height: long tapering needle tip, smooth continuous teardrop outline, modest rounded belly low down, narrow rounded base. No side wings, no outer arches or buttresses sticking out beyond the drop outline.

COLOR: the whole structure is BLACK metal, black gears, black bells, black hooded statues. Only hair-thin dull gold edges separate the layers. No silver, no golden surfaces.

DESIGN: a clockwork gothic cathedral. Its surface is layered horology: deep interlocking gears, stacked pointed arches, a long central pendulum, rows of bells, tiers of hooded guardian statues, one great rose-window clock on the belly, a tall portal at the top of a narrow ceremonial stair.

LIGHT: the tower itself is the only light source, an artificial sun. White-gold light blazes from the clock and from inside through every gap, and long straight rays burst outward from BEHIND AND WITHIN the tower in all directions into a dim grey-violet daytime sky. No sunlight or sunbeams from above or from the clouds.

SCENE: frontal symmetrical low view; hundreds of tiny people stand in silent rows with heads bowed; two rows of tall candelabra along the axis; Hong Kong 1980s-1990s tenements and violet glass canopies on both sides, hills behind. Wide open sky on both sides of the tower. Reverent and overwhelming.
```
Negative：`wide building, dome, bell shape, onion, side arches, flying buttresses, silver, golden tower, white statues, sunbeams from sky, sun rays from top, thorns, horror, night, neon, text, watermark`

評估準則：①塔高約為闊嘅兩倍，兩邊見到大片天；②第一眼係黑色；③光線由塔中心向外放射；④仲睇到機械層次；⑤仍然係水滴、仍然係香港。

## 【作廢】R17f（作者 2026-12-08：要長身、黑色、有光芒；方向大致啱）
## R17f 機械大聖堂（勿再生成；內容由 R17g 沿用）
依據：F-FB-78～81。R17e 結果：水滴輪廓、大尺度、玫瑰窗鐘面、深槍灰配金可留；唔過：表面太平滑冇機械感、底部分格令主圖唔係一張完整畫、仲未似宗教建築咁莊嚴（正面一座大門配空廣場，似紀念館）。Reference：`art/ConceptArt/Environment/R17e_維多利亞之淚_v1_太平滑.png`（**只跟上半部大圖嘅水滴輪廓、玫瑰窗鐘面位置、香港廣場**）。

```
Anime TV series key location art, clean detailed line art with cel shading, 16:9, ONE single full-frame image, no panels, no inset strip. Reference image: keep only the water-drop silhouette, the rose-window clock position and the Hong Kong plaza from the large upper picture.

THE LANDMARK: "Victoria's Tear", a colossal clockwork cathedral shaped as one water drop. The WHOLE building is in frame, pointed tip to rounded bottom, with only a little sky above the tip. Dark gunmetal with aged brass and thin gold.

MECHANICAL COMPLEXITY (essential, nothing smooth): the entire surface is built from layered horology. Gothic tracery IS the mechanism: huge interlocking gear wheels set deep inside the arches, rose windows made of concentric rotating rings, vertical shafts and piston rods running up the ribs like organ pipes, a giant pendulum visible in a tall central slit, escapements, counterweights on heavy chains, rows of small bells in open galleries, flying buttresses that are jointed mechanical arms. Several depths of structure: you see into the interior through openwork. Precise, ordered, symmetrical, like an astronomical clock the size of a mountain.

RELIGIOUS SOLEMNITY: it is a place of worship. Strict frontal one-point symmetry; a long wide ceremonial stair rising to a towering multi-layered portal; tiers of identical hooded guardian statues in niches; the great rose-window clock above the portal glows as a halo-like sun, the single strongest light; shafts of pale light fall through high haze onto the plaza; two straight rows of tall unlit-flame candelabra line the central axis; hundreds of tiny people stand in silent ordered rows facing it with heads bowed. Low camera on the central axis. Sky subdued and pale, the plaza in deep calm shadow. Reverent, silent, overwhelming.

SETTING: Hong Kong 1980s-1990s tenements and violet glass canopies small along both far edges, hills behind.

AVOID: smooth plain surfaces, simple arches only, split panels, cropped tip, cheerful tourists, flowers, banners, real-world religious symbols, crosses, rust, scrap metal, steampunk pipes and goggles clutter, factory, horror, ruins, battle, blood, night, neon, photoreal, text, watermark.
```
Negative：`smooth surface, minimalist, split panels, inset strip, cropped tower, cone, flat base, floating sun, cross, tourists, selfie, pink flowers, rust, scrap metal, factory, random pipes, goggles, ruins, battle, blood, night, neon, photoreal, text, watermark`

評估準則：①遠睇仍然係一滴水；②近睇每層都係機械，唔係貼上去嘅齒輪裝飾；③第一眼係聖堂唔係工廠；④成座塔入鏡、仍然覺得巨大；⑤人群似朝拜；⑥遮住塔仍然係香港。

## 【作廢】R17e（作者 2026-12-08：太平滑、唔夠宗教莊嚴）
## R17e 巨大莊嚴版（作廢，勿生成；輪廓同尺度方向已吸收入 R17f）
依據：F-FB-78／79／80。R17d 結果：水滴輪廓過；歌德窗花紋沿弧線行過；鐘面嵌入窗花過。唔過：好似廣場上一座小亭（尺度）、白金花巧似婚禮蛋糕（華麗）、粉紅花同合照嘅旅遊氣氛（唔莊嚴）。Reference：①城市地圖（只跟廣場位置）；②R17d 生成圖（`art/ConceptArt/Environment/R17d_維多利亞之淚_v1_太細太華麗.png`，**只跟水滴輪廓同窗花沿弧線行**，唔跟尺度、白金配色、人群氣氛）。

```
Anime TV series location concept art, clean line art with flat cel-shaded color, 16:9, a single wide establishing shot plus a bottom strip. Reference 1 is the city plan only. Reference 2: keep ONLY the water-drop silhouette and the way gothic tracery flows along its curve; do NOT keep its small scale, its white-and-gold prettiness or its cheerful tourist mood.

THE LANDMARK: "Victoria's Tear", a COLOSSAL metal gothic building in the exact silhouette of a water drop / teardrop: a slender pointed tip, widest belly about one third above the ground, fully rounded bottom touching the plaza on a small rounded footprint. It must feel IMMENSE and SOLEMN, like a cathedral, a mausoleum and a sun at once. Camera at ground level, very low, looking up: the tower is HUGE and fills most of the frame height, its upper tip cut off by the top edge of the image; surrounding tenements only reach up to its lower third. People are tiny dark figures, the size of ants, standing in a vast, empty, ordered plaza paved in strict concentric rings.
DESIGN: austere and monumental, NOT pretty. Heavy, thick, deep-set gothic tracery: tall narrow pointed arches, strong vertical ribs running up the curve like cathedral piers, deep shadows inside the carving. Very few decorative flowers or gold ornaments; gold only as thin lines. A single huge arched doorway at the foot. Strict symmetry, stillness, silence. One antique clock face high on the belly, built into the tracery as a rose-window dial, aged and restrained, no modern clock. Soft cold light seeps from the tall windows; the tower is the city's artificial sun but must look severe, not cheerful.

SKY AND MOOD: bright daytime but cool and still, thin high haze, long hard shadows across the plaza; awe and quiet pressure, the feeling of being watched kindly by something far larger than you. No tourists taking selfies, no pink flowers, no banners in the foreground.

SETTING: Hong Kong 1980s-1990s tenements, shop signs and violet glass canopies only at the far edges of the plaza, small and quiet.

BOTTOM STRIP: the SAME tower at the same huge scale as three tall silhouettes against the skyline in three colorways: (1) cool brushed pale silver with thin gold lines, (2) dark gunmetal with thin gold lines, (3) aged bronze-gold with pale tracery.

AVOID: small pavilion scale, cone, tent, pyramid, flat base, separate floating sun or ring, wedding-cake ornament, thick gold decoration, pink flowers, cheerful crowd, selfies, modern wall clock, rust, gears, exposed machinery, scrap metal, black thorns, ruins, battle, blood, night, neon, glass ball, glitch, photoreal, watermark, text artifacts, caption boxes.
```
Negative：`small scale, pavilion, cone, tent, pyramid, flat base, floating sun, halo ring, wedding cake, heavy gold ornament, pink flowers, cheerful tourists, selfie, photo taking, banner in foreground, caption box, modern wall clock, rust, gear, exposed machinery, scrap metal, thorn growth, ruins, battle, blood, night, neon, glass ball, glitch, chromatic aberration, scanlines, photoreal, watermark, text artifacts`

評估準則：①人同塔大細懸殊，一眼知道塔係壓住成個廣場；②頂尖出框；③雕紋深同重，似大教堂，唔似首飾；④冇旅遊歡樂感，但仲係美、唔係恐怖；⑤剪影仍然係水滴；⑥三個顏色睇得出邊個最莊嚴；⑦遮住細節仍然係香港。鐘面今次暫定玫瑰窗款（同窗花最一致），作者可改。

## 【作廢】R17d 水滴形（作者 2026-12-07：太細、太華麗、唔夠莊嚴；輪廓同鐘面方向保留）
## R17d 水滴形＋三款鐘面（作廢，勿生成；輪廓同鐘面方向已吸收入 R17e）
依據：F-FB-78／79（作者 2026-12-07：金屬、整體係水滴形、鐘面唔好現代、授權重新設計）；R17c 結果可保留嘅：歌德窗花紋、銀白配金嘅質感、廣場同香港背景、市民影相。Reference：①`art/ConceptArt/Environment/6edf58de-b841-4733-be42-26ccf4094c31.png`（只跟廣場位置）；②R17c 生成圖（只跟窗花紋質感同廣場氣氛，**唔跟錐形輪廓同鐘面**）。

```
Anime TV series location concept sheet, clean line art with flat cel-shaded color, 16:9, bright idealised daytime. Reference 1 is the city plan only (circular plaza at the hub of radiating boulevards, beside a lake). Reference 2: keep ONLY the gothic tracery material and the plaza mood; do NOT keep its wide cone or tent silhouette and do NOT keep its clock.

THE LANDMARK: "Victoria's Tear", a COLOSSAL METAL BUILDING whose whole body is the exact silhouette of a WATER DROP / TEARDROP standing upright: a very slender, gently curving pointed tip at the top, the widest and roundest belly about one third above the ground, and a fully ROUNDED bottom like a drop of water that has just landed, touching the plaza on a small rounded footprint. NO flat wide base, NO cone, NO tent, NO pyramid, NO stepped sides. The silhouette alone must read as a tear.
The surface is polished pale silver-white metal covered in gothic tracery: pointed-arch windows glowing softly from inside, ribbed vault lines flowing along the curve of the drop, rose-window patterns. It is a building: a tall arched entrance at the foot, slender conduits leaving the base into the ground. It glows gently from within like an artificial sun; do NOT draw a separate sun, ring or halo in the sky.
One large ANTIQUE clock face is set into the upper belly, built into the tracery, hand-crafted and old: NOT a modern wall clock, no plain Arabic numerals, no plain thin hands.

SETTING: "Imperial Plaza" in a city whose bones are 1980s-1990s Hong Kong: dense tenements and shop signs ring the plaza, wrapped with translucent violet glass canopies and white-and-gold trim. Calm smiling residents and tourists, tiny against the tower.

LAYOUT: top two thirds = wide street-level view. Bottom strip = THREE CLOSE-UPS of the clock face as THREE DIFFERENT DESIGNS, each framed by the same tracery:
(A) ASTRONOMICAL: concentric engraved rings with sun, moon and star symbols, a long ornate single hand.
(B) ROSE-WINDOW DIAL: the dial itself is a rose window, hours marked by petals, no numerals, two hands with trefoil tips.
(C) CATHEDRAL ROMAN: aged gold dial, engraved Roman numerals, sunburst hour marks, heavy ornamental gothic hands.

MOOD: magnificent, gentle, pleasant; unease only from its scale and the shadowless light.

AVOID: cone, tent, pyramid, flat base, separate floating sun or ring, modern wall clock, Arabic numerals, rust, gears, exposed machinery, scrap metal, black thorns, ruins, battle, blood, night, cyberpunk neon, glass ball, glitch, photoreal, watermark, text artifacts.
```
Negative：`cone, tent, pyramid, wide flat base, stepped sides, floating sun, halo ring, modern wall clock, arabic numerals, rust, gear, exposed machinery, scrap metal, thorn growth, ruins, battle, blood, night, cyberpunk, glass ball, crystal gem, glitch, chromatic aberration, scanlines, photoreal, watermark, text artifacts`

評估準則：①遮住所有細節淨睇剪影，一眼係水滴；②底部圓、唔係平底；③歌德窗花紋貼住弧形行，唔係貼喺錐面；④鐘面古舊、似手工、融入窗花；⑤塔自己發光似太陽，天上冇另外太陽；⑥三款鐘面分得開、作者揀得出；⑦遮住佢仍然係香港。顏色：今次暫定銀白配金，黑金屬同金銅留待造型過咗再比。

## 【作廢】R17c 金屬大鐘建築（作者 2026-12-07：畫成錐形唔係水滴形、鐘面太現代）
## R17c 金屬大鐘建築（作廢，勿生成）
依據：作者 2026-12-07「金屬眼淚形狀嘅大鐘，有鐘面，有歌德紋飾嘅大鐘建築」；07 L315–335（日區上空人造太陽、導管通地底、地底紅光、帝國廣場）；01 L142（Alpha 線停建嘅係「廢棄金屬結構」，同金屬一致）。**06 L849 嘅「磨砂玻璃」同作者描述有出入，今次跟作者，暫唔改 canon。** Reference：`art/ConceptArt/Environment/6edf58de-b841-4733-be42-26ccf4094c31.png`（只繼承廣場位置）。

```
Anime TV series location concept sheet, clean line art with flat cel-shaded color, 16:9, bright idealised daytime. Reference image is for the city plan only (circular plaza at the hub of radiating boulevards, beside a lake).

THE LANDMARK: "Victoria's Tear", a COLOSSAL METAL BUILDING in the shape of a teardrop-shaped great bell: narrow pointed spire at the top, body swelling downward into a wide rounded base. It reads at once as a teardrop, a bell and a gothic cathedral tower. The whole surface is metal, covered in gothic tracery: pointed arches, ribbed vaulting lines, rose-window patterns, buttress-like fins, openings through which a soft light glows from inside. One large CLOCK FACE is set into the front of the body, simple and graceful, the dial design secondary. It stands in the centre of the plaza, towering over the whole district like an artificial sun, with slender conduits running from its base into the ground.

SETTING: "Imperial Plaza" in a city whose bones are 1980s-1990s Hong Kong: dense tenements and shop signs ring the plaza, wrapped with translucent violet glass canopies and white-and-gold trim. Calm smiling residents and tourists taking family photos, tiny against the tower.

LAYOUT: top two thirds = wide street-level view of the tower and plaza. Bottom strip = the SAME tower in THREE COLORWAYS as small silhouettes against the skyline: (1) polished pale silver-white with gold tracery, (2) near-black dark metal with faint gold tracery, (3) warm gold-bronze with white tracery. Same form in all three.

MOOD: magnificent, gentle, pleasant; unease only from its scale and the shadowless light.

AVOID: rust, gears, exposed machinery, scrap metal, black thorns growing on it, ruins, battle, blood, night, cyberpunk neon, a plain church bell without teardrop shape, a floating crystal, glitch, photoreal, watermark, text artifacts.
```
Negative：`rust, gear, exposed machinery, scrap metal, thorn growth, ruins, battle, blood, night, cyberpunk, glass ball, crystal gem, plain church bell, glitch, chromatic aberration, scanlines, photoreal, watermark, text artifacts`

評估準則：①一眼同時讀到眼淚、大鐘、歌德建築；②鐘面存在但唔搶；③金屬但唔似廢鐵／機器；④似太陽多過似教堂；⑤三個顏色版本揀得出邊個啱帝國；⑥遮住佢仍然係香港。

## 【作廢】R17b 玻璃眼淚大鐘（作者 2026-12-07：係金屬、有鐘面、歌德紋飾嘅建築）
## R17b 玻璃眼淚大鐘（作廢，勿生成）
依據：作者 2026-12-04「眼淚形狀嘅大鐘」；07 L315–335（日區上空人造太陽、導管通地底、地底紅光、帝國廣場）；06 L849（休眠態乳白＋微藍、磨砂玻璃）。Reference：`art/ConceptArt/Environment/6edf58de-b841-4733-be42-26ccf4094c31.png`（只繼承廣場位置）。

```
Anime TV series location concept sheet, clean line art with flat cel-shaded color, 16:9, bright idealised daytime. Reference image is for the city plan only (circular plaza at the hub of radiating boulevards, beside a lake).

THE LANDMARK: "Victoria's Tear", a COLOSSAL BELL shaped like a teardrop: narrow pointed top, body swelling downward into a wide rounded lip, open mouth facing down. It is unmistakably a BELL and unmistakably a TEARDROP at the same time. Made of milky white frosted glass with a faint blue glow; soft light pours from inside it, so it also works as the city's artificial sun. It hangs high in the sky over the plaza. Long thin translucent conduits run from it down into the ground.

SETTING: "Imperial Plaza" in a city whose bones are 1980s-1990s Hong Kong: dense tenements and shop signs ring the plaza, later wrapped with translucent violet glass canopies and white-and-gold trim. Calm smiling residents and tourists taking family photos, tiny against the bell.

LAYOUT: left two thirds = wide street-level view with the bell above; right top = view from directly underneath, looking up into the glowing mouth (what hangs inside is only soft light); right bottom = cut-away of the ground with a faint red glow deep below where the conduits end. Small solid black silhouette of the bell against the skyline.

MOOD: beautiful and pleasant; unease only from its size, hanging over everyone, and the shadowless light.

AVOID: clock face, clock hands, gears, rust, bronze church bell, machinery, black gothic thorns, battle, ruins, night, cyberpunk, glitch, photoreal, watermark, text artifacts.
```
Negative：`clock face, clock hands, crystal ball, solid crystal gem, bronze bell, gear, rust, machinery, black thorns, battle, ruins, night, cyberpunk, glitch, scanlines, photoreal, watermark, text artifacts`

評估準則：①剪影同時讀到鐘同眼淚；②唔似普通教堂銅鐘；③似太陽多過似樂器；④人喺鐘口下面有壓迫感但仲笑住影相；⑤遮住佢仍然係香港。

## 【作廢】R17 三種造型（AI 當佢係水晶；作者 2026-12-04：係眼淚形大鐘）

## R16 世界強度階梯：同一間課室四級（HYPOTHESIS）
依據：continuation log §14.3 第 4 項（星空最後先出）。Reference：`art/ConceptArt/VisDev_Research_2026-09/02_World_Response_Stage/雙重曝光：同一間課室的四重世界.png`（只繼承機位、課室、香港窗景）。

```
Anime TV series background art settei sheet, clean line art with flat cel-shaded color, 16:9, four vertical panels side by side. Use the reference image ONLY for the classroom layout, camera angle and Hong Kong tenement view outside the windows.

SAME ROOM, SAME CAMERA, SAME FURNITURE POSITIONS in all four panels. NO characters, no people.

PANEL 1 - EVERYDAY: an ordinary 1990s Hong Kong classroom after school. Ceiling fan, green chalkboard, wooden desks, window grilles. Flat, slightly dull daylight. Nothing magical at all.

PANEL 2 - WISH OVERLAY: the room is physically unchanged, but light and arrangement have been sweetened as if staged for someone: warm backlight, curtain lifting at the perfect moment, flowers on one desk, one goldfish floating gently past the window. Pretty and inviting.

PANEL 3 - SPACE IS WRONG: the same objects, but distances and structure disobey: large parts of the floor are gone, desks stand on narrow concrete beams over a deep drop, one row of desks continues up the wall, the corridor outside the door is far too long, one window shows the view from a different height. No new fantasy objects. Calm, quiet, uneasy.

PANEL 4 - OTHERWORLD LEAK: panel 3 plus the surface of reality splitting along a few seams: through the cracks, and only there, a deep starfield; the classroom edges unravel into black gothic thorn tracery growing in pointed arches. About 70 percent of the frame is still readably the same classroom.

RENDERING: executable as TV anime background art, clear value separation, every panel readable at thumbnail size.

AVOID: characters, monsters, gears, metal plates, rust, machinery, iron gates, crosses, starfield in panels 1-3, glitch, chromatic aberration, scanlines, photoreal, watermark, text artifacts.
```
Negative：`person, girl, monster, gear, rust, metal plate, machinery, iron gate, cross, cathedral replacing classroom, glitch, chromatic aberration, scanlines, photoreal, watermark, text artifacts`

評估準則：①四格一眼係同一間房；②第 2 格唔改結構都覺得「有人安排過」；③第 3 格冇魔法物件都覺得唔對路；④星空只喺第 4 格裂縫入面；⑤角色放入去仍然讀得清（背景唔搶）。

## 【擱置】R15 美夜子（作者 2026-12-03：美夜子唔需要做）
依據：`miyako.md` 視覺要點（162cm 倒三角鋼條少年感；蒼白冷膚；深藍／冰藍高柏連體衣玻璃光澤、琉璃腰紗、馬尾尾部冰晶、手袖心口白羽毛、心口羽毛向上＋裙擺向上成 X 型輪廓、星（頭飾）月（耳環）；早期琉璃緞帶＋冰刀，後期雙持現代消光黑衝鋒槍、零裝飾；**龜裂＝紫黑色凍傷／壞死斑塊，唔係歌德尖刺**（刻意例外）；龜裂時髮色黯淡、焦距渙散；鏡中映出 Alpha 線冰封死相，現實外觀完整）。
AI 暫定（可推翻）：衝鋒槍係設定刻意嘅衝突，保留；「無金屬」只適用於侵蝕本身，唔刪佢支槍。
Reference：`art/ConceptArt/Characters/Miyako/ConceptArt_Miyako_MagicalGirl.png`。
```
Anime production character settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels. Same character as the reference, same face and costume design. THREE stages left to right plus one mirror panel.

CHARACTER: Miyako, 162 cm, lean boyish inverted-triangle build, very pale cool skin, tired half-lidded eyes. Magical ice-skater form: deep navy / ice-blue high-neck leotard with a glassy sheen, translucent ice-crystal waist cape like a skating skirt, ponytail with ice crystals at the tip, white frost-like feathers on sleeves and chest forming an X-shaped silhouette, star hair ornament, moon earring.

STAGE 1 (early): glass ribbon that hardens into a blade, ice skate blades, ponytail swinging sharply, narrowed hunting-cat eyes, poised mid-glide stance.
STAGE 2 (later): same costume, dual compact plain matte-black submachine guns with zero decoration (the clash with the dress is intentional), no ribbon, colder and heavier stance; first purple-black frostbite patches on the fingertips.
STAGE 3 (cracking): NO thorns at all. Large purple-black FROSTBITE and necrosis patches spreading from fingers and toes up the limbs, thin frost crystals on the skin, dull hair, unfocused cloudy eyes, waist cape cracking like thin ice, shoulders sagging.
MIRROR PANEL: Miyako stands in front of a mirror looking AWAY from it, her real body intact; the reflection shows her frozen dead: heavy purple-black frostbite, frost on skin, hollow glassy eyes, eyes closed to the world.

No gothic thorns, no blood. TV anime cel shading, cold lighting.
```
Negative：`gothic thorns, black thorns, vines, blood, gore, wounds, gears, robot, magical decorations on guns, photoreal, watermark, text artifacts`
評估（待）：同晴香黑刺語言一眼分得開；X 型輪廓同星月保留；第三階段遮住件衫都睇得出壞咗；鏡中同現實對比清楚。

## R14b 晴香侵蝕第二版：侵蝕上身（HYPOTHESIS）
> 狀態：已出圖，AI 評為基準：`art/ConceptArt/Characters/Haruka/Erosion_2026-12-03/R14b_晴香侵蝕_v2.png`。正式稿要修：第三幕仍有雙長辮（應為碎短髮）；左前臂侵蝕畀大拳套遮住（移上臂）；第二幕臉頰金線太淡。
衍生自：`R14`（`art/ConceptArt/Characters/Haruka/Erosion_2026-12-03/R14_晴香侵蝕_v1.png`）
第一版評估（AI，2026-12-03）。保留：三階段同一人、皇冠／愛心／腰帶、袖口花紋由粉紅蕾絲變黑刺蕾絲、腰側傷口透出公屋（最成功）。問題：①第二幕標籤寫金繼龜裂但圖上冇，等於原版；②身體皮膚全部乾淨，第三幕「身體局部尖刺化」冇畫出，黑刺只喺衫同膊頭；③第四幕變長髮華麗版，讀落似升級／黑化婚紗，冇空殼感同代價；④三個站姿表情一樣；⑤拳套似大荷葉袖口，唔似拳套。
Reference：`R14_晴香侵蝕_v1.png`（衫同配色照跟）、`R07b_身體侵蝕模板_v2.png`（身體侵蝕做法）。
```
Edit the reference character sheet. Keep the same character, costume design, colours, three-stage layout and the waist-wound window. Change ONLY the following:

STAGE 1: clearly visible thin glowing gold kintsugi cracks across one cheek, the collarbone, one shoulder and one thigh. Eyes flat like glass beads, no highlight. Posture still upright.
STAGE 2: the erosion is ON HER BODY, not only the clothes: the whole left forearm and hand and the right lower leg are turned into symmetric black gothic thorn tracery (pointed arches), gold cracks running into black veins up the neck. Short ragged wolf cut. One shoulder drops, weight uneven, tired strained expression.
STAGE 3: she looks like an empty shell, NOT a more glamorous upgrade: about half of her body is black gothic stone tracery; an open pointed-arch hollow in her chest showing a starry void; the dress is thinner and torn into black lace instead of bigger; long white hair hangs limp and flat; arms hang loose, head slightly tilted, blank gentle face looking past the viewer; a few of Yu's black fluid strands merging into her side.
All stages: the gloves read clearly as padded BOXING GLOVES with heart emblem.

No metal, no gears, no blood. TV anime cel shading.
```
Negative：`metal, gear, machinery, rust, blood, gore, glamorous power-up, wedding dress, clean flawless skin, identical poses, photoreal, watermark, text artifacts`
評估（待）：遮住件衫淨睇個身都分得出三階段；第四幕睇落係「冇咗嘢」唔係「升咗級」。

## R14 晴香魔法少女形態：四幕侵蝕（HYPOTHESIS）
依據：`haruka.md` L327–355（公主＋女武神＋拳擊手；愛心 motif；粉白深紫；高領長外套＋外露肩＋短裙；袖口下擺愛心放射花紋；後背大蝴蝶結＋垂落心形吊飾；視覺演變表：第二幕髮色暗淡＋玻璃珠眼＋早期龜裂紋章／第三幕碎剪短髮 Wolf Cut 帶刺＋魔法服破損＋身體局部歌德尖刺化／第四幕純白髮＋近透明瞳＋融合夕嘅黑色元素、空殼感加神性）；L344 傷口唔流血，透出集體潛意識（後巷、公屋、陌生人生活碎片）。套用基準：`R07b_身體侵蝕模板_v2.png`（金繼金線→黑刺→服裝原地變黑刺蕾絲）、`R06c`（魔法＝具現化可愛物件）。
AI 暫定（可推翻）：
- 第二幕：只有細金線裂紋喺鎖骨同臉頰（金繼），眼冇高光（玻璃珠）；服裝完整。
- 第三幕：Wolf Cut 凌亂；魔法服蕾絲邊同蝴蝶結開始變黑刺蕾絲，愛心花紋裂開；肩同前臂長出對稱建築式黑刺；一處傷口（腰側）透出後巷同公屋樓廈碎片，唔流血。第三幕眼睛設定檔標「待重新設計」，我暫畫成瞳孔仍然有，但高光變成一個細細嘅空心愛心。
- 第四幕：純白長髮；瞳孔極淡近透明；皇冠變成黑刺冠（中間星空）；愛心蝴蝶結變黑；空殼感加神性（站姿安靜、向外打開）；拳套同腰帶保留形狀但物料係布同黑石，唔係金屬。
- 全程冇金屬、冇齒輪；仍然認得出係晴香（愛心、皇冠、拳套）。
```
Anime production character settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels. One character shown in THREE stages left to right, same pose (front view, full body, confident open stance facing forward), plus close-ups below.

CHARACTER: Haruka, a teen idol turned magical girl: princess + valkyrie + boxer. Pink-and-white high-collar long coat layer with bare shoulders and short skirt, large heart-shaped radial patterns on sleeve cuffs and hem, a crown, a boxing belt, boxing gloves, a big bow on the back with a dangling heart charm. Colours pink, white, deep purple, small blue/orange heart accents.

STAGE 1 (Act II, early erosion): hair slightly dull, eyes like glass beads with no highlight, thin gold kintsugi crack lines on collarbone and cheek. Costume intact.
STAGE 2 (Act III, partial erosion): messy wolf-cut short hair, eyes still present but the highlight is a tiny hollow heart; lace edges and the back bow have begun to turn into black thorn lace; heart patterns split open; symmetric black gothic thorns on shoulders and forearms; one wound at the waist that shows NO blood but a small window onto an endless back alley and public-housing blocks.
STAGE 3 (Act IV, near-complete): long pure-white hair, very pale almost transparent grey pupils; black thorn crown with a starry void in the middle; the bow now black; gloves and belt keep their shape but are made of black stone and cloth; calm empty-shell expression with a sense of quiet divinity.
Close-ups: eyes of each stage, the waist wound window, the thorn lace turning from pink lace.
Costume mutates in place, no metal anywhere.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, bright stage light on stage 1 fading to cold pale light on stage 3.

AVOID: metal, iron, steel, gear, machinery, rust, rivets, blood, gore, fangs, claws, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal, iron, steel, gear, machinery, rust, rivets, blood, gore, fangs, claws, different character, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
Reference：`art/ConceptArt/Characters/Haruka/ConceptArt_Haruka_MagicalGirl.png`、`R07b_身體侵蝕模板_v2.png`。
評估（待）：三階段一眼認得同一人；愛心／皇冠／拳套保留；侵蝕順序同基準一致；腰側傷口唔係血。

## 【擱置】R13 心匣兩種（作者 2026-12-01：唔明有咩意思、效果一般）
AI 自評同意：圖本身做到 prompt 要求，但設計價值低——只係三款心形盒（音樂盒、貝殼、硯石）加「爛咗嘅版本」，冇鑰匙、冇胸口、冇人，睇唔出「被暴力開鎖」，同之前「易撞物料對照」同一類錯（資料表，唔係作者可以拎嚟決定嘢）。心匣喺胸口出現同施法已經包喺一次施法第三版。每個角色獨有嘅心匣歸入該角色稿。圖：`art/ConceptArt/Props/HeartCasket_2026-12-01/R13_心匣兩種_v1_擱置.png`
原稿：
## R13 心匣兩種：自然覺醒 vs 強制開鎖（HYPOTHESIS，已擱置）
依據：`07_entities_and_devices.md` L29–60（心匣＝靈魂外化介面，材質雕花反映靈魂特質：音樂盒、珠寶盒、硯台；自然＝鏡中承諾；強制＝帝國鑰匙暴力開鎖，「如用鐵鎚敲擊精密水晶盒」）、`06_visual_bible.md` L822–836（自然＝有機材料＋開片＋金繼）。**作者 2026-12-01：無金屬，包括帝國心匣** → 06 嗰欄「鑄鐵／合金／焊接」視為過時（已記依賴審計），唔用。
AI 暫定（可推翻，唔當 canon）：兩種心匣都係有機／陶瓷／貝殼類，分別唔喺物料而喺**點樣受損**：自然＝細膩開片＋金繼，裂縫發金光，修復後更靚；強制＝被暴力敲擊嘅粗裂、崩口、碎屑，裂縫闊而且喺唔均勻位置，唔修補（我冇設定任何修補物料，唔發明），漏出灰暗冷光，鎖孔邊緣擦花。冇金屬、冇焊、冇膠布。
Reference：`R07b_身體侵蝕模板_v2.png`（金繼金線語言）、`R06c_一次施法_v3.png`（心匣喺胸口位置）。
```
Anime production prop settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, scale reference (hand holding it). Two columns.

LEFT - NATURAL AWAKENING heart casket (the promise made in the mirror): a small pretty keepsake box that reflects the girl's soul, shown as three different examples: a ceramic music box, a seashell jewellery box, an ink-stone-like mineral box. Soft organic materials only: glazed clay, shell, natural stone. Hairline crackle ("kai-pian") across the glaze, repaired with warm gold kintsugi lines; the gold cracks glow softly as the light source. Beautiful, delicate, a keyhole at the front. Show closed, half-open with soft glitter spilling, and a crack close-up.

RIGHT - FORCED UNLOCK heart casket (opened by violence with an imperial key): the same kind of keepsake box in the same organic materials (clay, shell, stone) but visibly HAMMERED open: wide rough impact fractures, chipped rims, crumbs of broken glaze, the keyhole edge scratched and deformed, a dull cold grey glow leaking from the cracks. NOT repaired, nothing beautiful about it; it looks like a fragile precious box that was struck again and again. Show closed, mid-impact, and a crack close-up. Add a small comparison strip: gold crack vs raw crack.

No metal anywhere, no welding, no tape, no bandages.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, gentle warm light on the left, cold flat light on the right.

AVOID: metal, iron, cast iron, steel, welding, weld seams, rivets, gear, machinery, tape, bandage, rust, robot, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal, iron, cast iron, steel, alloy, welding, weld seams, rivets, gear, machinery, tape, bandage, rust, robot, crystal gem, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：兩邊一眼睇得出「同一種盒、唔同對待」；左邊美、右邊痛；冇金屬；金線同 R07b 同語言。

## R12b 兒童屍骸（小光）真貌第二版：屍化加深＋不安感（HYPOTHESIS）
> 狀態：已出圖，AI 評為可作基準：`art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R12b_兒童屍骸_小光_v2.png`。個別稿要修：腿太長（似高蹺，要貼近兒童比例）、刺似荊棘多過對稱建築刺、衣服似喪屍爛布（改成石化僵硬）、笑容略瘋（要更平靜）。
衍生自：`R12`（第一版 `art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R12_兒童屍骸_小光_v1.png`）
第一版評估（作者 2026-12-01）：「好普通、冇不安感、屍化程度好低」。AI 自評同意：成個係普通受傷細路，皮膚完整、只有幾條刺、表情似病童；冇 R09b 嗰種建築入侵身體、比例錯、平靜面配扭曲身。濾鏡半邊（細隻戰鬥員＋書包漏餡）合格，保留，唔重生。
AI 暫定（可推翻）：「令人心痛唔係令人驚」唔再理解成「冇屍化」，而係**令人不安嘅心痛**——細路仲喺入面嘅痕跡（書包、波板糖、笑容）＋身體已經被歌德建築佔咗大半。具體：
- 屍化約七成：皮膚變啞灰黑石質，裂縫入面見星空虛無；胸口肋骨變細尖拱黑刺籠，入面星空核心。
- 波板糖嘅螺旋長成一個發黑嘅細玫瑰窗，手同手臂由黑刺同佢長埋，手臂拉長到垂落地面（比例錯）。
- 書包同背脊熔埋，變成細小禮拜龕／鐘樓，刺穿過書包長出嚟，書包帶仍然綁住繩。
- 頸過長、頭側到差唔多九十度；面仍然係平靜缺門牙笑容（平靜面配扭曲身＝不安來源）；空洞眼窩紅色餘燼。
- 雙腳由膝以下化成黑刺根鬚，似木偶咁用腳尖企。
- 保留兒童大頭；冇牙爪、冇血肉腐爛、冇金屬。
Reference：`R12_兒童屍骸_小光_v1.png`（服裝、書包、髮型）＋`R09b_六變體真貌_v2.png`（建築入侵程度同扭曲感）。
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, height scale. TRUE FORM ONLY.

A small boy, about 1.2 m, who has become a magical corpse long ago. Design core: deeply unsettling and heartbreaking at the same time - the child is still visible, but most of his body has been taken over by black gothic architecture. Uncanny, wrong, quiet. NOT a fanged monster.
- About 70% corpse-ified: skin turned matte ash-grey-black like old cathedral stone, with cracks that show a starry void inside.
- Chest: ribs became a small cage of black pointed-arch thorns; inside it a dim starry void core pulsing faintly.
- Same messy brown hair, faded T-shirt and patched shorts as the reference, now torn and stiffened into the stone.
- His red primary-school backpack has FUSED into his back and grown into a tiny gothic shrine / bell-tower niche; black thorns pierce through the red leather; the string tying the broken zipper is still there.
- His right arm is far too long, hanging down to the floor, fingers fused with black thorns around the lollipop; the spiral lollipop has grown into a small blackened ROSE WINDOW with faint coloured glass.
- Neck slightly too long, head tilted sideways almost 90 degrees; his face is calm with a gentle gap-toothed smile, as if nothing is wrong. Hollow eye sockets with a faint red ember glow.
- Below the knees his legs dissolve into black thorn roots; he stands on the tips of them like a puppet.
- A tiny black thorn crown above his head.
- One single faint green firefly light floating near him.
- Views: front, side, back (showing the backpack shrine), close-up of the face (calm smile, tilted), close-up of the rose-window lollipop hand.
Unease comes from wrong proportions, the tilted head and the calm smile on a broken body - not from gore.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, cold pale lighting, quiet and eerie.

AVOID: metal, scrap metal, rust, iron, rivets, gear, machinery, robot, fangs, claws, scary monster, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal, scrap metal, rust, iron, rivets, gear, machinery, robot, fangs, claws, zombie, rotting flesh, gore, blood, healthy skin, cute chibi, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：一眼見到細路但即刻覺得唔妥；屍化明顯多過第一版（石質皮膚、胸口刺籠、書包變龕、腳變根）；不安感來自比例同平靜笑容，唔係血腥；冇金屬；同 R09b 屬同一家族但係兒童尺度。

## R12 兒童屍骸（小光）：真貌＋濾鏡版（HYPOTHESIS）
> 狀態：真貌 SUPERSEDED（→R12b）；濾鏡半邊保留。圖：`art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R12_兒童屍骸_小光_v1.png`
依據：`canon/03_characters/ko_hikaru.md` 視覺要點（設計核心「可憐的畸形兒而非恐怖怪獸——讓人心痛而非恐懼」；生前 130–140 cm、缺門牙、褪色 T-shirt＋補丁褲、紅色小學生書包拉鍊壞用繩綁、彩色螺旋波板糖；屍骸保留兒童比例大頭短手腳、空洞眼窩紅色微光、仲掛住爛書包、發霉發黑嘅波板糖嵌喺手度放唔低；附近偶爾單點綠色螢火蟲光）。**作者 2026-12-01：「廢鐵、生鏽金屬」係舊設定，唔要** → 改用現行歌德黑刺語言（R07b、R09b）；人形保留（作者 2026-11-03 DRAFT）。
AI 暫定：糖棍唔再「嵌入金屬手指」，改為手指同黑刺長埋一齊包住支糖；刺比成人屍骸細、少、疏，令佢似「受傷」多過「可怕」；濾鏡版＝細隻戰鬥員，漏餡位係一閃即逝嘅書包輪廓。
Reference：`art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R11…`（如已生成）或 `R09b_六變體真貌_v2.png`（黑刺樣式）；濾鏡半邊參考 `Filtered_2026-12-01/R08c_濾鏡外觀_舞台反派_v2.png`。如有小光生前稿一併畀。
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, height scale. Two halves.

LEFT HALF - TRUE FORM: a small boy, about 1.1 m, who has become a magical corpse. Design core: heartbreaking, NOT scary - a pitiful hurt child, not a monster.
- Child proportions kept: big head, short arms and legs, thin.
- Still wearing his faded T-shirt and patched trousers, now greyed and stiffened; a battered RED primary-school backpack still on his back, broken zipper tied shut with string.
- A FEW small black symmetric gothic thorns, sparse and thin, growing from his shoulders, knees and along the spine; a tiny thorn crown where a halo would be. Far fewer and smaller than on adult corpses.
- His right hand: fingers grown together with thin black thorns, wrapped around a blackened mouldy spiral lollipop that he cannot let go of.
- Hollow eye sockets with a faint red ember glow, like a fire about to go out.
- One single faint green firefly light floating near him.
- Front, side, and a close-up of the hand with the lollipop.

RIGHT HALF - FILTERED LOOK (what everyone sees): a small cartoon sludge minion in the exact style of the reference stage villain: glossy dark purple sludge suit, the same white comedy villain mask with elastic strap, magenta heart weak point, under a follow-spotlight. Small, about 1.1 m. Leak detail panel: for one frame its outline briefly shows the shape of a small backpack on its back, then melts away.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, gentle sad lighting on the left, bright stage lighting on the right.

AVOID: metal, scrap metal, rust, iron, rivets, gear, machinery, scary monster, fangs, claws, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal, scrap metal, rust, iron, rivets, gear, machinery, robot, fangs, claws, scary monster, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：一睇心痛唔係驚；冇任何金屬；書包、波板糖、紅色餘燼眼、螢火蟲齊；刺比成人少；濾鏡版同戰鬥員同一家族，漏餡書包夠細。

## R11 屍骸真貌：雜兵 vs 精英（HYPOTHESIS）
依據：`07_entities_and_devices.md` L191–197 視覺階層（雜兵＝粗糙尖刺、排列不規律、邊緣碎裂、核心暗淡閃爍；精英＝精密對稱拱廊同尖塔、大教堂建材規格、核心穩定深藍紫）。07 寫「生鏽黑鐵／精製黑鐵」＝金屬用語，作者 2026-12-01 唔要金屬 → 畫成啞光黑刺／黑石：雜兵＝崩口、粗糙、暗啞；精英＝打磨、磨砂冷光。
濾鏡版唔使新圖：雜兵→R08c 戰鬥員；精英→R08c 半溶（之後如要可加「隊長面具」）。
AI 暫定：雜兵係一大班冇名嘅人，所以要「認得係人但個個差唔多」；精英要有 R09b 嘅建築感但比六變體細一級。
Reference：`art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R09b_六變體真貌_v2.png`（建築感、平靜臉、扭曲）＋`art/ConceptArt/Characters/MagicCorpse/ConcetpArt_MagicCorpse.png`（黑刺樣式）
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, height scale. Same world and style as the references: magical girls turned into corpses, light-absorbing matte black gothic thorns, deep blue-violet starry void core, costumes mutated in place, calm faces on distorted bodies. No metal, no gears.

LEFT HALF - GRUNT (the common enemy, shown as a group of five, about 1.6 m):
- Still clearly girls, but nearly identical: anonymous, hair greyed and limp, costumes faded to grey with only a hint of different pastel colours, so you sense each was once a different person.
- Thorns are ROUGH and IRREGULAR: chipped, broken-off, growing at random angles from joints and spine, edges crumbling; matte, dull, no shine.
- Core: dim, flickering weakly through a small crack in the chest.
- Posture: slumped, heads tilted at slightly wrong angles, arms hanging too long, walking like sleepwalkers. Quietly creepy, like a crowd.
- Detail insets: a chipped thorn close-up; a dim flickering core.

RIGHT HALF - ELITE (one figure, about 2.4 m, front and side):
- One girl rebuilt into precise, perfectly symmetric gothic architecture: pointed arcades along the arms, small spires rising from the shoulders, a ribbed vault forming a hood over the head, tracery panels on the skirt; like cathedral stonework, polished with a cold frosted sheen.
- Core: steady, clearly visible deep blue-violet starry void, slowly flowing.
- Posture: upright, too still, too graceful, limbs slightly too long; calm sleeping face.
- Detail insets: a polished spire close-up; the steady core.

BOTTOM STRIP: side-by-side thorn comparison - grunt thorn (rough, chipped, random) vs elite thorn (precise, symmetric, architectural).

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, restrained effects, cruelly beautiful and unsettling, not gory.

AVOID: metal, rust, iron plate, rivets, gear, machinery, animal, beast, tentacles, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal, rust, iron plate, rivets, gear, machinery, animal, beast, tentacles, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：雜兵一班差唔多但隱約唔同；雜兵刺粗糙亂、精英刺精準對稱，一睇分；核心亮度兩級分得開；冇金屬；精英比六變體細一級。

## R10 六變體濾鏡外觀（HYPOTHESIS）
依據：R08c 濾鏡外觀基準（面具、泥漿、追光、戰鬥員／半溶／大泥獸）；R09b 真貌。
AI 暫定：
- 侵蝕深度 → 濾鏡級別：碎影（輕度）＝戰鬥員；報時者、哀牆、人偶師（深度）＝半溶；熔核、崩壁王（完全崩壞）＝大泥獸。
- **濾鏡將真貌嘅歌德建築翻譯成「舞台佈景道具」**：教堂變成紙皮／夾板佈景片、玩具道具——同一樣嘢，一邊係哀痛建築，一邊係兒童劇場景板。揭穿時兩張並排，觀眾認得出係同一個結構。
- 弱點心形位置＝真貌心之器位置。
Reference：只畀 `art/ConceptArt/Characters/MagicCorpse/Filtered_2026-12-01/R08c_濾鏡外觀_舞台反派_v2.png`。**唔好畀真貌圖**（會拉返歌德）。
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, six figures in a row with height scale. Use EXACTLY the style of the reference: glossy dark purple emotional sludge, the same white comedy villain mask with elastic strap, magenta heart weak point, cape-like shoulders, follow-spotlight pool and tape-cross on the floor. Bright, theatrical, slightly too cheerful.

SUBJECT: six named "filtered monsters" - what everyone sees in battle. Each one carries a STAGE SCENERY PROP version of its theme, like cheap painted cardboard and plywood scenery from a children's stage play (flat painted boards with wooden support struts visible at the back, toy props).

1 TIMEKEEPER (half-melted, about 3 m): humanoid sludge upper body with the mask, lower body melting; wears a big flat painted cardboard clock tower costume board around its body, a toy clock face with cartoon hands spinning wildly; a toy bell on top.
2 SHARDS (henchman, 1.7 m, shown as a group of three identical): humanoid sludge-suit henchmen covered in shiny disco sequins and small mirror-ball tiles, one holds a hand mirror prop.
3 WAILING WALL (half-melted, about 3 m): humanoid sludge with six stubby arms holding up a row of flat painted cardboard castle-wall scenery boards like a shield wall, struts visible behind.
4 MELTED CORE (big blob, about 3 m): the round sludge blob with big toy birthday-cake candles stuck on top, cartoon wax drips, a toy party-organ keyboard on its belly.
5 PUPPETEER (half-melted, about 2.5 m): humanoid sludge leaning out of a painted plywood puppet-show booth with a little curtain, hand puppets (sock-puppet style) on each sludge hand, three tiny sludge mini-henchmen dangling on strings below.
6 FALLEN-WALL KING (giant blob, 6 m): a huge sludge blob wearing an entire flat painted cardboard cathedral stage set like a costume, several masks of different sizes on its body, spotlight rig above.

Every one keeps the glowing heart weak point in the chest. No human skin, no real faces - only masks.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, bright stage lighting.

AVOID: black thorns, gothic stone, real architecture, cathedral texture, starfield, mirror shards that look real, human face, human skin, girl, gore, blood, metal, gear, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`black thorns, gothic stone, real cathedral, starfield, human face, human skin, girl, gore, blood, metal, gear, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：六隻一睇係 R08c 同一家族；每隻嘅佈景道具對得返真貌建築（鐘樓、鏡、牆、燭／琴、操偶、教堂）；冇任何真貌語言；弱點位置一致。

## R09b 屍骸真貌 v2：建築語彙＋扭曲不安（HYPOTHESIS）
v1 評估（`art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R09_六變體真貌_v1.png`）：保留人形 ✅、冇金屬 ✅、服裝配色區分 ✅、報時者玫瑰窗 ✅（作者認可）。問題（作者 2026-12-01）：六隻都只係「黑刺＋黑刺框」，歌德建築變化唔夠；身體太正常，冇扭曲感、冇不安感。
AI 暫定原則：
1. **每隻一套專屬建築語彙**，唔重複：報時者＝鐘樓＋玫瑰窗；碎影＝花窗格＋鉛條；哀牆＝飛扶壁＋肋拱；熔核＝熔燭＋管風琴；人偶師＝祭壇＋聖骨匣壁龕；崩壁王＝中殿＋人柱。黑刺只做共通底色。
2. **不安感嚟源**（唔靠血）：比例錯（頸、手腳過長）、關節反方向、身體同建築融合到分唔清邊度係人、過份完美嘅對稱、塊臉平靜安詳但身體被扭曲（表情同身體唔夾）、少咗應該有嘅部分被窗格代替。
3. 仍然認得係人；冇金屬、冇齒輪；黑刺跟屍骸設定稿對稱建築感。
Reference：R09 v1（保持六隻服裝配色、身高比例、人形可辨）
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels, six full-body figures with height scale and one detail inset each. Keep each corpse's costume colour and the readable human silhouette from the reference, but make them FAR more distorted, unsettling and architecturally varied.

SHARED RULES: each corpse is a magical girl whose body has been rebuilt into a DIFFERENT piece of gothic cathedral architecture. Black symmetric thorns are only a base texture; the main shapes must be architecture. Unease comes from wrong proportions, joints bent the wrong way, body and building fused so you cannot tell where the girl ends, perfect unnatural symmetry, and CALM, peaceful, sleeping faces on violently distorted bodies. No blood, no gore, no metal, no gears.

1 THE TIMEKEEPER - BELL TOWER: her body is stretched into a tall narrow bell tower, neck far too long, head hanging upside down inside the belfry where a bell should be; her chest is a lightless rose window clock with no hands; her legs fused into the tower base; her arms fold behind her back as stone tracery.
2 SHARDS - STAINED GLASS TRACERY: parts of her body (one shoulder, half the waist, a thigh) are missing and replaced by lancet-window tracery holding dark mirror panes you can see through; thin black lead-came lines run over her skin dividing it into glass panels; in each pane her reflection is in a slightly different pose, lagging behind.
3 THE WAILING WALL - FLYING BUTTRESSES: four extra arms; all her arms are impossibly long and bend backwards into flying buttresses that plant into the ground around her; her opened ribcage curves outward as a ribbed vault above her head; she hangs in the middle like the keystone, feet not touching the floor.
4 MELTED CORE - MELTING CANDLES AND ORGAN: her body is bent backwards into a bridge, melting like a church candle, wax-like drips of dark blue-violet void liquid; a row of black organ pipes grows out of her spine; her hair has melted into long wax drips.
5 THE PUPPETEER - ALTAR AND RELIQUARY: her lower body has fused into a gothic altar she sits on like a saint statue; behind her a tall reliquary screen with niches, each niche holding one small thorn doll; her fingers are extremely long, ending in thin void-liquid threads that control the dolls; a crossbar of tracery hangs above her head like a marionette control.
6 FALLEN-WALL KING - NAVE OF PEOPLE: a walking ruined cathedral nave where the columns are girls standing as caryatids holding up the vault with their arms and heads; their faces calm, eyes closed; pews made of folded limbs at the base; the whole thing leans and walks.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, restrained effects, cruelly beautiful and deeply unsettling, not gory.

AVOID: generic thorn-only designs, normal standing poses, metal plate, iron armor, rivets, gear, rust, machinery, animal, beast, tentacles, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal plate, iron armor, rivets, gear, rust, machinery, animal, beast, tentacles, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：六隻用六種唔同建築、剪影完全唔同；比例錯、關節反向、臉平靜身體扭曲 → 有不安感；仍然認得係人；冇金屬。

## R09 屍骸真貌：六個有名變體（HYPOTHESIS）
依據：`07_entities_and_devices.md` L200–211 六變體（報時者、碎影、哀牆、熔核、人偶師、崩壁王）＋侵蝕層級；作者 2026-11-03 DRAFT「所有屍骸保留人形，完全崩壞＝人形扭曲到認唔出但仍然係人」（`CORPSE_TRUE_FORM_HUMAN_SILHOUETTE_DRAFT.md`）；黑刺樣式跟 `ConcetpArt_MagicCorpse.png`（對稱、建築感），侵蝕語言跟 R07b（光環變黑刺冠、服裝原地變異、星空虛空核心）。冇金屬板、冇齒輪。
AI 暫定：六隻都係魔法少女變成，所以每隻保留一套被侵蝕嘅魔法少女服裝殘影（唔係特定角色，造型簡化、互相唔同色）；07 嘅「黑鐵」一律畫成啞光吸光黑刺，唔畫金屬板。
Reference：`art/ConceptArt/Characters/MagicCorpse/ConcetpArt_MagicCorpse.png`（黑刺樣式、侵蝕程度）＋`art/ConceptArt/VFX/MagicMaterials_2026-11-30/R07b_身體侵蝕模板_v2.png`（光環、服裝變異）
```
Anime production monster settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, small labels. Use the black gothic thorn style of the first reference (light-absorbing matte black, perfectly symmetric, architectural, cathedral-like) and the erosion language of the second reference (halo turned into a black thorn crown, costume mutated in place, deep blue-violet starry void core showing through cracks).

SUBJECT: the TRUE FORMS of six named magical corpses. Every one was once a magical girl and EVERY ONE STILL KEEPS A HUMAN SILHOUETTE: even the most collapsed ones are a human body distorted and overgrown, never a beast. Each wears the remains of a different simple magical-girl costume (different pastel colour per corpse, simplified, not any known character), mutated in place into black thorn lace. Faces are frozen, empty eyes, or hidden by thorns. Six full-body figures in a row with height scale, plus one small detail inset each.

1 THE TIMEKEEPER (deep erosion): a girl whose chest has opened into a gothic cathedral clock face with NO hands, perfectly still; thorn arches frame it; posture rigid like a metronome. Inset: the empty clock face.
2 SHARDS (light erosion): still clearly a girl, small thorns at the joints, her whole body and dress covered in embedded broken mirror pieces set into thorn frames; each mirror shard reflects a distorted figure. Inset: one mirror shard.
3 THE WAILING WALL (deep erosion): a girl standing with arms spread wide; from her back and arms, thorn arches grow sideways into a half-built wall of pointed gothic arches, she is the keystone in the middle. Inset: one arch joint.
4 MELTED CORE (complete collapse): a human shape barely readable, hunched and stretched; the starry void core is overloaded and dark blue-violet void liquid pours out from every crack; thorns melting at the tips. Inset: overflowing crack.
5 THE PUPPETEER (deep erosion): a girl at light-erosion level standing back, threads of dark-state liquid from her fingers controlling three small thorn-made doll figures in front of her. Inset: one small thorn doll.
6 FALLEN-WALL KING (complete collapse, giant elite, 5 m+): several girls' bodies fused together into one walking ruined cathedral silhouette; their human limbs and faces are still visible half-buried in the thorn architecture, cruel and beautiful. Inset: two fused hands.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, restrained effects, cruelly beautiful not rotten.

AVOID: animal, beast, insect, tentacles, metal plate, iron armor, rivets, gear, rust, machinery, zombie, rotting flesh, gore, blood, specific known character design, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`animal, beast, insect, tentacles, metal plate, iron armor, rivets, gear, rust, machinery, zombie, rotting flesh, gore, blood, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：六隻都仲認得係人（崩壁王係多個人）；剪影六隻互相分得開；黑刺樣式同屍骸設定稿一致；冇金屬；每隻嘅特徵一睇明（鐘、鏡、牆、溢出、操線、融合）。
解鎖：六變體嘅濾鏡外觀（套 R08c 戰鬥員／半溶／大泥獸）、Boss 戰設計。

## R07b 身體侵蝕模板 v2（HYPOTHESIS）
v1 評估（`art/ConceptArt/VFX/MagicMaterials_2026-11-30/R07_身體侵蝕模板_v1.png`）：兩種修補 ✅（金繼靚、帝國焊接醜、用完再裂）。錯：光環→生鏽齒輪、服裝→黑鐵板＝舊設定，金屬感醜（作者 2026-12-01）。
新設定來源：`06_visual_bible.md` L292–303 現行對照表——光環＝星空流體光態能量體；墮落預示＝「邊緣開始出現黑色紋路萌發，光態轉向暗態」；屍骸嘅核心符號＝宇宙星空核心（唔係齒輪）。L431 尖刺吸光、絕對對稱、係內在骨骼外顯；L443 服裝原地變異。現有 `ConcetpArt_MagicCorpse.png` 已示範光環→黑刺環。
文件矛盾（DOCUMENT_SYNC，記 Audit）：06 L341–349「光環→光環齒輪」、L1088「齒輪嵌入皮膚」、L447「黑鐵邊框／焊死嘅黑鐵板」同上面現行表撞，屬舊殘留；美術按作者 2026-12-01 跟歌德黑刺。
更正（2026-12-01）：帝國心匣一欄刪除。原因：06 L831「凜／紫音＝裝置強制＝焊接痕」源自已刪除嘅心防內化裝置（`07_entities_and_devices.md` L373–379、CDL-400：心匣熔焊從未用喺任何已命名角色，凜係自願兵器化＋黑奏經維多利亞之淚重組）→ 屬舊設定。之前 AI 自創嘅「合成瓷＋膠布」冇任何出處，撤回。第 1 行改為 CDL-412 現行設定：歌德不可退但可變質（金線、裂痕成為勳章＝金繼）。
Reference：R07 v1（保持版面同第 1 行）＋`ConcetpArt_MagicCorpse.png`（只參考光環變黑刺環、黑刺樣式）
```
Anime production settei sheet, clean line art with flat cel-shaded color, light neutral grey paper background, numbered panels with small labels. Keep the layout, the faceless mannequin and the heart-shaped vessel from the first reference image. REDRAW ROW 1 as described below (remove the imperial device panel entirely).

ROW 1 - CANNOT GO BACK, BUT CAN TRANSFORM (one wide row, left to right):
1 cracked heart vessel with fine porcelain crackle;
2 the cracks fill with glowing gold seams (kintsugi), more beautiful than before;
3 a few small black symmetric thorns already grown at the collarbone - they do NOT disappear;
4 the same thorns, still there, but thin glowing gold lines now run through them like veins, so the black thorns look like a dark ornament worn with pride, a scar turned into a medal.
Label idea: "cannot be undone - can be transformed".

ALL EROSION IS BLACK GOTHIC THORNS: light-absorbing matte black, perfectly symmetric, sharp, elegant, like the body's own skeleton pushing outward. NO metal, NO iron plates, NO rivets, NO gears, NO rust.

ROW 2 - HALO EROSION (four panels behind the head):
1 healthy: a thin glowing pastel pink-gold halo of soft liquid light, gently pulsing, sparkles.
2 tired: dimmer, thin black hairline veins start sprouting from its edge.
3 badly worn: the light turns dark and heavy, half the ring has become small black thorns, unstable.
4 corpse: no halo left - the ring has become a crown of black symmetric thorns, and through a crack at the chest a deep blue-violet starry void core is visible instead of light.

ROW 3 - COSTUME MUTATION (same spot, before -> after, mutated in place):
pink ribbon bow -> the bow stiffens into rigid black symmetric gothic thorn-lace, edges sharpened into small thorns;
heart-shaped sparkling brooch -> cracked from inside, light gone, black thorns pierce out of its center;
soft pastel frilled fabric -> colour drains to grey-black, the frills harden and their edges grow rows of small black thorns, still shaped like frills.

Cruelly beautiful, not ugly metal.

RENDERING: TV anime cel shading, flat color blocks, crisp shapes, soft glow only on healthy items, diagram clarity first.

AVOID: metal, iron plate, armor plate, rivets, weld seams on costume, gear, cog, rust, specific character design, detailed face, hair, blood, gore, zombie rot, tentacles, pixel glitch, chromatic aberration, RGB split, scanlines, photoreal, watermark.
```
Negative：`metal plate, iron armor, rivets, gear, cog, rust, machinery, character design, detailed face, hairstyle, blood, gore, zombie, tentacles, pixel glitch, chromatic aberration, rgb split, scanlines, photoreal, watermark, text artifacts`
評估：全畫面冇金屬；第 1 行黑刺冇消失但有金線變質；光環四步係「光→長黑紋→變黑刺→黑刺冠＋星空虛空核心」；服裝仍認得出原本形狀；殘酷地精緻。
## 已完成
| 輪 | 圖 | 路徑 | 結果 |
|---|---|---|---|
| R05 | 易撞物料對照 v1 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R05_易撞物料對照_v1.png` | 過：四種一睇分得開（絕望啞光吸光、暗態帶刺、虛無態玻璃面、恐懼只見扭曲）。用途＝內部參考：晴香見到嘅情緒、施法失光、屍骸漏出嘅物質唔會畫混；唔再加輪 |
| R10 | 六變體濾鏡外觀 v1（基準） | `art/ConceptArt/Characters/MagicCorpse/Filtered_2026-12-01/R10_六變體濾鏡外觀_v1.png` | 過：同 R08c 同一家族；佈景道具對得返真貌（鐘樓、鏡、牆、琴＋燭、木偶戲台、教堂佈景連玫瑰窗）；追光、膠紙、弱點一致。小註：半溶級嘅人形上身被佈景板遮咗，單隻稿要露返 |
| R09b | 六變體真貌 v2（基準） | `art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R09b_六變體真貌_v2.png` | 過：六種建築、剪影分開、臉平靜身體扭曲有不安感。留待單隻設定稿處理：六隻同一張臉同髮型（應該係六個唔同嘅人，要分髮色髮型）；碎影扭曲最弱；管風琴偏金屬灰（應該黑石／黑刺）；標題抄咗參考稿名 |
| R09 | 六變體真貌 v1 | `art/ConceptArt/Characters/MagicCorpse/TrueForm_2026-12-01/R09_六變體真貌_v1.png` | 人形、冇金屬、配色過；建築變化同不安感唔夠 → R09b |
| R07b | 身體侵蝕模板 v2（基準） | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R07b_身體侵蝕模板_v2.png` | 過：冇金屬、歌德可變質（金線勳章）、光環→黑刺冠＋星空核心、服裝原地變異。小註：第 1 行黑刺偏似玫瑰荊棘枝，套用到角色時要跟屍骸設定稿嘅對稱建築感；圖入面印咗內部編號，唔影響。**主幹四張完成** |
| R07 | 身體侵蝕模板 v1 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R07_身體侵蝕模板_v1.png` | 修補行過；光環齒輪、服裝黑鐵板係舊設定 → R07b |
| R06c | 一次施法 v3（基準） | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R06c_一次施法_v3.png` | 過：可愛夢幻表面、殘留細似糖粒、水晶只喺對照欄；額外畫咗流體退色序列（保留）。心之器變咗心形瓶，接受做基準 |
| R06b | 一次施法 v2 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R06b_一次施法_v2.png` | 結構過；水晶感太重、唔夠可愛夢幻 → R06c |
| R06 | 一次施法 v1 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R06_一次施法_v1.png` | 半過：代價、結晶、失光、尖刺過；魔法錯畫成流體光帶、冇舞台 → R06b |
| R08c | 屍骸濾鏡外觀 v2（基準） | `art/ConceptArt/Characters/MagicCorpse/Filtered_2026-12-01/R08c_濾鏡外觀_舞台反派_v2.png` | 過；作者 2026-12-01 認為可以 → 定做濾鏡外觀基準（HYPOTHESIS）。面具固定笑臉、求救型喊都仲係笑＝保留（面具唔識變表情，眼淚由下面漏出，比改表情更唔安）。變體延後：要先有六個有名變體同兒童屍骸嘅真貌，濾鏡版跟真貌體型推 |
| R08b | 屍骸濾鏡外觀 v1 | `art/ConceptArt/Characters/MagicCorpse/Filtered_2026-12-01/R08b_濾鏡外觀_泥獸_v1.png` | 大致過；舞台味唔夠 → R08c |
| R02 | 星空流體三態 v1 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R02_星空流體三態_v1.png` | 光態、暗態、轉態過；虛無態深度半過（log §14.1） |
| R04 | 五種情緒物質 v1 | `art/ConceptArt/VFX/MagicMaterials_2026-11-30/R04_五種情緒物質_v1.png` | 希望、悲傷過；絕望、恐懼重做（log §14.1） |

## 暫緩
| 輪 | 圖 | 原因 |
|---|---|---|
| R01 | 日區街道第二版 | 作者改優先；之後做做世界強度階梯嘅應用 |
| R03 | 兩種器物文化對照 | 未生成；排喺主幹圖之後 |
