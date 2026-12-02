# Overlays ledger: /ten-series/ (G9)

Red washes are drawn as an inline SVG over each untouched engraving (`viewBox` = the image's pixel
size). This file records, for every washed structure, its origin and insertion, the landmark each
end is anchored to *in that engraving*, Albinus's own key letter, and the reference.

**Status: all ten sessions drawn, washes only** (Luke, 2 Dec: no lines, no text under the images). Quotes in "…" are Gray's own words; text without quotes is Gray paraphrased. Where a page could not be confirmed from the book's own contents or index, the section is named instead of a page.

## How the shapes were made

Each shape is Albinus's own outline, not a tracing by eye.

1. **Identify.** Every figure plate in the *Tabulae* has an outline "key" plate on which each muscle
   is lettered, and a Latin *explanatio* that names the letters. These were read for each structure
   (letters and Latin quoted below).
2. **Register.** The key plate was aligned onto the engraved figure plate (a global affine fit, then a
   local patch-by-patch refinement). The fit was checked by eye at full resolution: the key's lines
   sit on the engraved contours.
3. **Fill.** Each structure is the region Albinus encloses around his letter, filled from a seed
   placed beside the letter. Where his boundary is a **dotted** line, which a fill would leak
   through, a "cut" was drawn along the dots. Every cut is listed below. Where two regions claim the
   same pixels, the muscle's own outline wins over a neighbouring sheet.
4. **Reference.** Origins and insertions are checked against Gray, *Anatomy of the Human Body*,
   20th ed., rev. W. H. Lewis (Philadelphia: Lea & Febiger, 1918). It is public domain; the full
   text was read from the Internet Archive item `anatomyofhumanbo00grayrich`. Page numbers are
   taken from the book's own contents and index.

**Reading the "landmark" columns.** "As drawn" means the wash ends on the line or letter Albinus
uses for that attachment. **Not visible** means the bony attachment is hidden in this view (under
another muscle, or on the far side of the body), so the wash stops where the engraving shows the
structure and no position is claimed for the bone. **Unsure** marks an end that was placed by
judgement rather than read off the plate.

## Session 3 · The sides

Image `assets/ten-series/03-side.jpg`: Albinus, *Tabulae*, Tab. IX of the muscles (the first,
outermost layer, side view), KU Leuven folio 043r.
Key plate: [folio 044r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_044r_plate_24.jpg)
(CC0). *Explanatio*:
[folio 042r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_042r.jpg)
(CC0). The near side is the figure's left; the near leg is the one stepping back.

The *explanatio* opens: "primus Musculorum ordo post remota integumenta communia, vaginasque
tendinosas". That is, the plate shows the muscles **with the tendinous sheaths removed**. The fascia
lata and the iliotibial band are therefore not drawn, and the band is shown only as a line of pull.

| Structure | Origin (Gray 1918) | Insertion (Gray 1918) | Origin landmark in the engraving | Insertion landmark in the engraving | Albinus key | Reference |
|---|---|---|---|---|---|---|
| **Serratus anterior** (*Serratus magnus*) | "fleshy digitations from the outer surfaces and superior borders of the upper eight or nine ribs" | "the vertebral border of the scapula … its ventral surface" | As drawn: the tips of slips L–Q on ribs 4–9. Albinus marks each rib origin "R" ("ipsa capitum à costis origo"); per the *explanatio*, L = rib 4, M = 5, N = 6, O = 7, P = 8, Q = 9. K (rib 3) is under the arm and not washed. | **Not visible**: under the shoulder blade. The wash stops at the edge of latissimus dorsi, as drawn. | K L M N O P Q R | Gray p. 438–9 |
| **External oblique** (*Obliquus externus abdominis*) | Lower eight ribs. The OCR loses the first sentence at a page break; the surviving text: "the five superior serrations … are received between corresponding processes of the Serratus anterior; the three lower ones … receive between them corresponding processes from the Latissimus dorsi" | "inserted into the anterior half of the outer lip of the iliac crest"; the upper fibres end in the aponeurosis | As drawn: the toothed upper and back edge where its slips (Albinus T–Z, "T oritur à costa quinta … Z ab undecima", ribs 5–11) interlock with serratus and latissimus | As drawn: the dotted line c c, "carneae partis insertio cristae ilium" (insertion of the fleshy part on the iliac crest). Cut along it. The front edge is where Albinus ends the fleshy part, before the aponeurosis. | S T–Z, c c | Gray p. 409–10 |
| **Tensor fasciae latae** (*Tensor vaginae femoris*) | "anterior part of the outer lip of the iliac crest; … the outer surface of the anterior superior iliac spine" | "between the two layers of the iliotibial band … about the junction of the middle and upper thirds of the thigh" | As drawn: r, "ortus à crista ilium", the top of the shape | As drawn: s, "extremum, unde resecta pars tendinea, quam adjungit vaginae femoris" (where Albinus cut away the tendinous part that joins the fascia). This matches Gray's upper-third junction. | q r s | Gray p. 476 |
| **Gluteus medius** (*Gluteus medius*) | "outer surface of the ilium between the iliac crest and posterior gluteal line above, and the anterior gluteal line below" | "the oblique ridge … on the lateral surface of the greater trochanter" | As drawn: u u, "ortus ab osse ilium", the dotted iliac-crest line (cut along it) | As drawn: v, "tendo". The wash narrows to the tendon Albinus draws. The trochanter itself is covered and not shown, so no point on the bone is claimed. | t u u v | Gray p. 474 |
| **Peroneus longus** (*Peroneus longus*) | "the head and upper two-thirds of the lateral surface of the body of the fibula" | "the lateral side of the base of the first metatarsal bone and the lateral side of the first cuneiform" | As drawn: Φ, "ortus à capite fibulae", the top of the shape | **Not visible**: on the sole of the foot. The wash covers the fleshy belly Σ only and ends where its tendon Ψ begins. The tendon's course behind the outer ankle is not shaded. | Σ Φ Ψ Ω | Gray p. 486–7 |
| **Iliotibial band** (wash, **placed by course**, not by Albinus's outline) | Receives tensor fasciae latae (Gray p. 476) and the upper part of gluteus maximus ("inserted into the iliotibial band", p. 474) | "an eminence … at the junction of [the] anterior and lateral surfaces [of the lateral condyle of the tibia], for the attachment of the iliotibial band" | By course: from s (the lower end of tensor) and the gluteal edge, down the outer thigh. Tab. IX shows the thigh "post remota … vaginas tendinosas", so the band is not engraved and its edges are not Albinus's. | **Unsure**: placed in front of the fibular head (Albinus Φ), where Gerdy's tubercle would be | (not drawn; s, Φ used as anchors) | Gray p. 468 (band), p. 256 ff. (tibia) |
| **Sternocleidomastoid** (*Sternomastoideus cum Cleidomastoideo*) | Sternal head from the manubrium, clavicular head from the medial clavicle (Gray, paraphrased) | Mastoid process and the superior nuchal line (Gray, paraphrased) | **Not visible**: the sternal and clavicular heads are hidden behind the shoulder in this view. The wash starts where ρ shows, as drawn. | As drawn: σ, "extremum tendineum", behind the ear | ρ σ | Gray p. 390 |
| **Splenius capitis** (*Splenius capitis*) | Lower ligamentum nuchae and upper thoracic spines (Gray, paraphrased) | Mastoid process and occipital bone (Gray, paraphrased) | **Not visible** (behind trapezius) | As drawn: the top of the narrow strip υ under the ear. Only a thin strip shows. | υ | Gray p. 397 |
| **Splenius colli** (*Splenius colli*) | Spines of the third to sixth thoracic vertebrae (Gray, paraphrased) | Transverse processes of the upper cervical vertebrae (Gray, paraphrased) | **Not visible** | The thin strip φ, as drawn | φ | Gray p. 397 |
| **Levator scapulae** (*Levator scapulae*) | Transverse processes of the upper four cervical vertebrae (Gray, paraphrased) | Vertebral border of the scapula above the spine (Gray, paraphrased) | The thin strip ψ, as drawn | **Not visible** (under trapezius) | ψ | Gray, "Levator scapulae" (muscles connecting the upper extremity to the vertebral column) |
| *Not washed*: scalenus medius (χ) | | | Its strip is too thin to seal, and the fill leaked into the front of the neck. Dropped rather than guessed. | | χ | |
| **Temporalis**, shown through the scalp's aponeurosis | The temporal fossa and the temporal fascia (Gray, paraphrased) | Coronoid process of the mandible (Gray, paraphrased) | Albinus d, "per quam Temporalis hic apparet" (through which the temporalis shows here): the wash follows his **dotted** outline of the fan above the ear, traced by hand. **Unsure** on the front edge, where the dots fade into g h (the ear-raising muscle over it). | **Not visible**: the coronoid process is under the zygomatic arch. The wash ends at the arch. | d | Gray p. 386 |

**Cuts in session 3** (full-resolution pixels of folio 043r, 2518 × 3500):

- oblique-lower-edge (c c, dotted): (1296, 1582) → (1340, 1580) → (1360, 1572) → (1380, 1563) → (1400, 1560) → (1420, 1557) → (1440, 1550) → (1460, 1544) → (1480, 1546) → (1500, 1557) → (1530, 1586)
- iliac-crest (dotted): (1356, 1588) → (1380, 1578) → (1400, 1573) → (1440, 1566) → (1480, 1558) → (1500, 1561)

## Session 6 · The back

Image `assets/ten-series/06-back.jpg`: Albinus, *Tabulae*, Tab. V of the muscles (the first layer
seen from behind), KU Leuven folio 031r.
Key plate: [folio 032r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_032r_plate_16.jpg)
(CC0). *Explanatio*:
[folio 030r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_030r.jpg)
(CC0). Both sides are washed; Albinus letters both. Per Luke (2 Dec), session 6 is **the whole back**, from the base of the skull to the heels.

| Structure | Origin (Gray 1918) | Insertion (Gray 1918) | Origin landmark in the engraving | Insertion landmark in the engraving | Albinus key | Reference |
|---|---|---|---|---|---|---|
| **Trapezius** (*Cucullares*), all three parts | "the external occipital protuberance and the medial third of the superior nuchal line of the occipital bone, … the ligamentum nuchae, the spinous process of the seventh cervical, and the spinous processes of all the thoracic vertebrae" | "superior fibers … into the posterior border of the lateral third of the clavicle; the middle fibers into the medial margin of the acromion, and into the superior lip of the posterior border of the spine of the scapula; the inferior fibers … into a tubercle at the apex of [the] smooth triangular surface" on the spine | As drawn: C D, "C pars ejus ab osse occipitis oriens", the top of the shape at the occiput (Albinus's dotted line, below the occipital belly b); the midline of spines E E down to F F, "principium tendineum … à spinis dorsi omnium", at the lower thoracic spine | As drawn: H H, "extremi pars tendinosa, inserta spinae scapulae & processui superiori" (spine of the scapula and acromion), and G, "pars tendinea, quâ spinae scapulae non longe à basi insertum" (the tubercle near its root). Cut along the dotted H line on each side. **Not visible**: the clavicular fibres, which are on the far side of the shoulder from this view. | B C D E F G H H | Gray p. 432 |
| **Latissimus dorsi** (*Latissimus dorsi*), fleshy part | (as next row: spines of the lower six thoracic vertebrae and, through the lumbodorsal fascia, the lumbar and sacral spines and the back of the iliac crest) | "the bottom of the intertubercular groove of the humerus" | As drawn: the fleshy part P begins at the dotted edge of its tendon Q (cut along it, shared with the next row) | **Not visible**: the humerus. The wash stops where P passes under the arm, at the edge of teres major O, as drawn. | P Q | Gray p. 432 |
| **Infraspinatus** (*Infraspinatus*) | "the medial two-thirds of [the infraspinatous fossa]" | "the middle impression on the greater tubercle of the humerus" | As drawn: I, the field below the spine of the scapula, with its origin edge K, "ortus à basi scapulae" | **Not visible**: the greater tubercle, under the deltoid. The wash stops at the deltoid's edge, as drawn. | I K | Gray p. 441 |
| **Teres major** (*Teres major*) | "the oval area on the dorsal surface of the inferior angle of the scapula" | "the crest of the lesser tubercle of the humerus" | As drawn: the small field O at the lower outer border of the shoulder blade. Only a sliver shows in this first layer, because latissimus covers the rest. | **Not visible**: the humerus | O | Gray p. 442 |
| *Not washed*: rhomboid major (L) and teres minor (N) | | | Albinus letters them, but in this first layer they show only as slivers: L as a thin strip between trapezius and infraspinatus, N as a narrow wedge. Washing them would add noise without showing anything. | | L, N | |
| **Broad tendon of latissimus dorsi over the low back and sacrum** (posterior layer of the lumbodorsal, i.e. thoracolumbar, fascia) | Latissimus "arises by tendinous fibers … from the posterior layer of the lumbodorsal fascia (see page 397), by which it is attached to the spines of the lumbar and sacral vertebrae … and to the posterior part of the crest of the ilium". The fascia's posterior layer "is attached to the spinous processes of the lumbar and sacral vertebrae". | Latissimus continues to the humerus; not part of this wash | As drawn: R R, "ortus ejus à spinis vertebrarum lumborum, & ossis sacri", the midline of spines as drawn | Its outer edges are Albinus's dotted lines where the tendon (Q, "latus tendo, quo incipit") becomes the fleshy muscle P, and T, "cohaesio cum Gluteo magno". Cut along both. | P Q R R S T V | Gray p. 432 (latissimus), p. 397 (lumbodorsal fascia) |
| **Gluteus maximus** (*Gluteus magnus*) | "the posterior gluteal line of the ilium, and … the crest …; the posterior surface of the lower part of the sacrum and the side of the coccyx; … the aponeurosis of the Sacrospinalis, the sacrotuberous ligament" | "inserted into the iliotibial band of the fascia lata; the deeper fibers … into the gluteal tuberosity" | As drawn: δ δ, "hac parte oritur à crista ilium & à sacro", the upper inner edge along the sacrum and crest (dotted; cut along it) | The lower outer edge of the wash, where the muscle passes onto the thigh as drawn. **Not visible**: the gluteal tuberosity (bone) is covered, and the iliotibial band is not drawn. No bony point is claimed. | γ δ δ | Gray p. 474 |
| **Biceps femoris, long head** (*Biceps cruris*) | Long head: "the lower and inner impression on the back part of the tuberosity of the ischium, by a tendon common to it and the Semitendinosus" | "the lateral side of the head of the fibula" | **Not visible**: the ischial tuberosity is under gluteus maximus. The wash starts at the glute's lower edge, as drawn. | As drawn: χ, "extremo insertus capiti superiori fibulae", at the outside of the knee | σ τ τ υ φ χ | Gray p. 478–9 |
| **Semitendinosus** (*Semitendinosus*) | "the lower and medial impression on the tuberosity of the ischium, by a tendon common to it and the long head of the Biceps" | "the upper part of the medial surface of the body of the tibia, nearly as far forward as its anterior crest" | **Not visible**: under gluteus maximus, as above | As drawn: the wash covers the fleshy belly π and ends where Albinus starts its tendon ρ. The tendon's run to the inner tibia is not shaded. | π ρ | Gray p. 479 |
| **Gastrocnemius with the Achilles tendon** (*Gemelli*; *Tendo Achillis*) | Medial head "from a depression at the upper and back part of the medial condyle"; lateral head "from an impression on the side of the lateral condyle" | Tendo calcaneus "inserted into the middle part of the posterior surface of the calcaneus" | As drawn: the tops of the two heads, Λ (outer) and Π (inner), at the back of the knee. The femoral condyles are under the heads. | As drawn: Ω, "Ω inserti calcaneis", at the heel. Soleus (a a b) is left unshaded, although Gray notes the tendon is shared. | Λ Ξ Ξ Π Σ Σ Φ; Ψ Ω | Gray p. 482–3 |

**Cuts in session 6** (full-resolution pixels of folio 031r, 2518 × 3500):

- L glut-max upper inner edge (δ T S, dotted): (1348, 1560) → (1358, 1600) → (1372, 1640) → (1385, 1670) → (1398, 1702)
- R glut-max upper inner edge (δ T S, dotted): (1497, 1555) → (1480, 1600) → (1462, 1640) → (1445, 1670) → (1428, 1702)
- L edge of latissimus broad tendon Q (dotted): (1300, 1545) → (1315, 1510) → (1335, 1470) → (1360, 1440) → (1385, 1410) → (1402, 1388)
- R edge of latissimus broad tendon Q (dotted): (1540, 1535) → (1520, 1500) → (1495, 1460) → (1470, 1430) → (1440, 1405) → (1412, 1388)
- L divide vastus externus | biceps (solid line, gap where lines cross): (1260, 1915) → (1240, 1960) → (1225, 2010) → (1213, 2045) → (1205, 2075) → (1198, 2110)

## Changes Luke has made to anatomy wording

- Session 5: the pleural space lies **upwards from the lower ribs and enveloped by them**. Luke
  corrected this relationship himself (PM-009). Session 5's washes, when drawn, follow his wording.

## Session 1 · Breath (bone plate)

Image `01-ribcage.jpg`: Albinus's ribcage, side view. **Attachment sites as small washes on the bone**
(PM-017). The wash is the space between each pair of drawn ribs: everything that has a drawn rib above
and below it within 45 px, inside a hull around the ribcage. Every edge that touches a rib is
Albinus's contour.

| Structure | Origin | Insertion | Landmark in the engraving | Reference |
|---|---|---|---|---|
| **Intercostal muscles** (external and internal) | Lower border of each rib (Gray, paraphrased) | Upper border of the rib below (Gray, paraphrased) | As drawn: each space is bounded above and below by the drawn ribs. The front ends, toward the costal cartilages (not drawn on this plate), are **not visible**. | Gray p. 403 |

## Session 2 · Ground

**No shading (Luke, 2 Dec, PM-028).** The rows below were **removed, Luke 2 Dec**.

Image `02-foot.jpg`: the foot, inner and outer views. Each site is the drawn heel bone, clipped to a
small area around the landmark, so its edge on the bone is Albinus's contour.

| Structure | Attachment | Landmark in the engraving (both views) | Reference |
|---|---|---|---|
~~| **Achilles tendon** (tendo calcaneus) | "inserted into the middle part of the posterior surface of the calcaneus" | The back of the heel bone, as drawn. Its height on the back of the heel is **unsure**; it is placed over the middle of the posterior surface. | Gray p. 483 |~~
~~| **Plantar fascia** (plantar aponeurosis) | Origin from the medial process of the tuberosity of the calcaneus (Gray, paraphrased) | The underside of the heel bone, as drawn. Front edge **unsure**. | Gray p. 490 |~~
## Session 4 · The inner leg

### Tab. XXII rows: superseded, Luke 2 Dec (session 4 now uses Tab. IV)

Image `04-adductors.jpg`: Albinus, Tab. XXII. The plate draws each muscle alone on its bones and names it,
so every wash is the engraved muscle body itself: its dense hatching, separated from the
outline-only bones by ink density. Each muscle's ends sit on the bones as Albinus drew them.

| Structure (plate label) | Origin (Gray) | Insertion (Gray) | Landmarks as drawn | Reference |
|---|---|---|---|---|
~~| **Adductor longus** (*Adductor longus femoris*, figs I–II) | Front of the pubis (Gray, paraphrased) | Middle third of the linea aspera | Ends on the pubis and on the back of the femur, as drawn | Gray, medial femoral muscles (p. 472 ff.) |~~
~~| **Adductor brevis** (*Adductor brevis femoris*, figs III–IV) | Inferior ramus of the pubis (Gray, paraphrased) | The line from the lesser trochanter to the linea aspera | As drawn | Gray p. 473 |~~
~~| **Pectineus** (*Pectineus*, figs V–VI) | The pectineal line of the pubis (Gray, paraphrased) | The line from the lesser trochanter to the linea aspera | As drawn | Gray p. 472 |~~
~~| **Obturator externus** (*Obturator externus*, figs VII–VIII) | Outer surface of the obturator membrane and the surrounding bone (Gray, paraphrased) | Trochanteric fossa of the femur | As drawn, on the bones of figs VII–VIII | Gray p. 477 |~~
~~| **Semimembranosus** (fig IX, and in X) | Upper and outer impression on the ischial tuberosity (Gray, paraphrased) | The back of the medial condyle of the tibia (Gray, paraphrased) | Ischial tuberosity and medial tibia, as drawn | Gray p. 479 |~~
~~| **Semitendinosus** (figs XI–XII) | "the lower and medial impression on the tuberosity of the ischium" | "the upper part of the medial surface of the body of the tibia" | As drawn | Gray p. 479 |~~
~~| **Biceps femoris** (*Biceps cruris*, figs X–XII) | Long head from the ischial tuberosity; short head from the linea aspera | "the lateral side of the head of the fibula" | Ischial tuberosity and fibular head, as drawn | Gray p. 478–9 |~~

Where two muscles share one figure (X, XI and XII), their washes merge into one field. The plate's own
labels name each muscle.

### Current: Tab. IV, shared with session 5

Image `05-front-deep.jpg` (Tab. IV, folio 028r), with its own wash layer. Session 5's layer keeps psoas,
diaphragm and ribs; together the two read as the deep front line. From Albinus's key (029r) and
*explanatio* (027r).

| Structure | Origin (Gray) | Insertion (Gray) | Landmark in the engraving | Albinus key | Reference |
|---|---|---|---|---|---|
| **Adductor magnus** (*Adductores magni femorum*) | Inferior ramus of the pubis and ischium to the ischial tuberosity (Gray, paraphrased); Albinus "κ origo ab osse pubis" | The linea aspera and the adductor tubercle of the femur (Gray, paraphrased); Albinus "femoris lineae posteriori per longitudinem insertum" | As drawn: κ at the pubis, λ μ ν ξ ο down the thigh | κ λ μ ν ξ ο | Gray, medial femoral muscles (p. 472 ff.) |
| **Scalenus medius** (*Scaleni medii*) | Transverse processes of the cervical vertebrae (Gray, paraphrased); Albinus slips to vertebrae 1–5 | The first rib (Gray, paraphrased); Albinus "γ origo à costa prima" | As drawn: the belly β on each side. The thin upper slips are not washed (too thin to seal). | β (γ–ν) | Gray, the scaleni (p. 396) |
| *Not shown on this plate*: adductor longus, pectineus | | | Neither is lettered in Tab. IV's key or listed in its *explanatio*; every lettered inner-thigh field (κ–ο) is adductor magnus. Adductor brevis, gracilis and scalenus anterior are listed by Albinus as removed. | | |

## Session 5 · Belly, breath and psoas (Tab. IV)

Image `05-front-deep.jpg`: Albinus, *Tabulae*, Tab. IV (folio 028r). Key
[folio 029r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_029r_plate_14.jpg),
explanatio folio 027r (both CC0; the key was registered onto the figure the same way as sessions 3 and 6).
Luke corrected the anatomy wording himself (PM-009): the pleural space lies **upwards from the lower
ribs and enveloped by them**, and the washes follow that. The rib field is above the diaphragm and inside
the ribcage; it is not drawn below the diaphragm or into the belly.

| Structure | Origin (Gray) | Insertion (Gray) | Landmark in the engraving | Albinus key | Reference |
|---|---|---|---|---|---|
| **Diaphragm** (*Diaphragma*) | The xiphoid process, the inner surfaces of the lower six ribs, and the lumbar vertebrae by the crura (Gray, paraphrased) | Its own central tendon | As drawn: d, the central tendon ("tendo medius"); e and f, the right and left fleshy parts; the edge "quae se peritonaeo innectunt". The crura are U U ("Diaphragmatis carneae partes primae"). | d e f g h i k U | Gray p. 404 |
| **Spaces between the ribs above the diaphragm** (intercostal fields over the pleural space) | (see Gray, intercostals) | | As drawn: Albinus's intercostal fields B C D (internal intercostals), from the clavicle down to the edge of the diaphragm. The diaphragm is subtracted, so the field stops at its dome. | B C D | Gray p. 403 |
| **Psoas major** (*Psoas magnus*) | Bodies, discs and transverse processes of the lumbar vertebrae (Gray, paraphrased; Albinus: "u … ab inferiore parte corporis vertebrae lumborum quartae") | The lesser trochanter of the femur (Gray, paraphrased) | As drawn: t u v w, from the lumbar bodies down through the pelvis. Iliacus (y) is left unshaded. | t u v w x | Gray, "The Iliopsoas" (p. 466 ff.) |

## Session 6 · The back

The Tab. V rows in the first "Session 6" section above are **superseded, Luke 2 Dec** (images 6 and 10 swapped, PM-028); they now describe what lies inside session 10's whole-figure wash. Current session 6: see "Session 6 (current)" below.

## Session 7 · The neck and head (bone plate)

Image `07-head.jpg`: the skull, side view. Per Luke (2 Dec), every structure is shaded **on the skull
itself**, **placed by course** on the bone (the drawn skull clipped to the region), with the teeth left
unshaded. Per Luke (PM-028) every shape is **rounded**: each region was opened with a 15 px round element and re-traced, and the layer has a 1.5 px edge blur, so there are no hard corners.

| Structure | Origin / insertion (Gray, paraphrased) | Landmark in the engraving | Reference |
|---|---|---|---|
| **Temporalis** (placed by course) | Temporal fossa → coronoid process | The fan over the temporal fossa, converging under the zygomatic arch. Upper and back edges **unsure** (the temporal lines are not engraved). The coronoid end is **not visible** under the arch. | Gray p. 386 |
| **Masseter** (placed by course) | Zygomatic arch → angle and outer ramus of the mandible | From the arch down the outer ramus to the angle | Gray p. 385 |
| **Buccinator** (placed by course) | Outer alveolar processes of maxilla and mandible at the molars, and the pterygomandibular raphe → the corner of the mouth | The alveolar bone above the upper molars and below the lower molars. Its forward course to the lips is off the bone and not shaded. | Gray, muscles of the mouth |
| **Pterygoids, lateral and medial** (placed by course; **deep, not visible on this view**) | Lateral: lateral pterygoid plate → neck of the condyle; medial: → inner surface of the angle | One lighter wash behind the ramus, on the skull | Gray, muscles of mastication |
| **Maxilla around the teeth** (region, Luke 2 Dec) | (no origin or insertion) | The alveolar bone of the upper jaw above the front teeth, as engraved; the teeth unshaded | |
| **Nose** (region, Luke 2 Dec) | (no origin or insertion) | The nasal bones and the edge of the nasal aperture, as engraved. Lower edge **unsure**. | |

## Session 8 · The lower body, as one (shoulder girdle and pelvis, one merged sheet, Luke 2 Dec)

Image `08-girdles.jpg`: two of Albinus's bone plates set side by side as one sheet (PM-025). On the
left is the shoulder blade and collarbone ([folio 124r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_124r_plate_72.jpg)); on the right are the hip bones,
four views ([folio 138r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_138r_plate_86.jpg)). Each half is scaled with its plate and has its paper tone matched,
and the join is feathered across 60 px of blank paper. All washes are **placed by course** on the
engraved bone: the drawn bone, clipped to the region around the landmark.

| Structure | Attachment (Gray, paraphrased) | Landmark in the engraving | Reference |
|---|---|---|---|
| **Rhomboids, levator scapulae, serratus anterior** | The vertebral (inner) border of the scapula | Inner border, front and back views (left half) | Gray p. 434, p. 438 |
| **Trapezius and deltoid** | The acromion | The acromion, views from above and from the side | Gray p. 432, p. 439 |
| **Pectoralis minor, coracobrachialis, short head of biceps** | The coracoid process | The coracoid, views from above and from the side | Gray p. 443 |
| **Wing of the ilium**: gluteus medius and minimus | Outer surface of the ilium between the gluteal lines (p. 474) | The outer face of the wing, lateral view (right half, top left) | Gray p. 474 |
| **Iliac crest**: quadratus lumborum, the obliques, latissimus | The crest (QL and latissimus at the back; the obliques along the lip) | A strip along the top of the wing in the same view. Its width is **unsure** (a band about 15 px in, not a drawn line). | Gray p. 409–10, p. 432 |
| **Pubis**: the adductors | The body and inferior ramus of the pubis | The pubic bone at the front of the same view, stopping at the edge of the obturator foramen | Gray, medial femoral muscles (p. 472 ff.) |

### Former session 8 rows (skeleton, ilium only): superseded, Luke 2 Dec (images 8 and 9 swapped)

Image `08-skeleton-side.jpg`: Tab. III of the skeleton (folio 016r), key [folio 017r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_017r_plate_6.jpg), explanatio [folio 015r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_015r.jpg).

| Structure | What it is | Landmark in the engraving | Reference |
|---|---|---|---|
~~| **Wing of the ilium** (Albinus Σ) | Where gluteus medius and minimus arise; the bone the legs and trunk both work from | Albinus's own outline of the ilium, filled from Σ | Gray, "The Os Coxae" |~~
~~| *Not washed*: the thigh bones | | The key's femur outlines are open, and on this plate the shaded side of each femur matches the hatched wall behind it, so no exact edge could be found. Left unshaded rather than guessed. | |~~

## Session 9 · The upper body, as one (skeleton, moved from session 8, Luke 2 Dec)

Image `09-skeleton-side.jpg`: Albinus, Tab. III of the skeleton (folio 016r), key [folio 017r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_017r_plate_6.jpg).
Per Luke: **diagonal planes of red shading from the heel to the elbow**, through the peroneals, ITB,
glutes, quadratus lumborum and latissimus; PM-026's widening and neck and head planes were **reverted, Luke 2 Dec** (PM-028). The planes on the page are the narrower ef12911 version, so the "Plane axis" coordinates in the rows below (from PM-026) are superseded. Edges are softened with a 1.5 px blur. **Reshaped (PM-031):** every plane is now an anatomical region (a curved ellipse or polygon around the structure's course) **clipped to the skeleton's silhouette** from key 017r (plus the femur shafts, whose key outlines are open), then smoothed (Gaussian edge and a round opening). The shading follows the drawn bones, never the background. The glutes follow the ilium's curve (trimmed off the hanging forearm behind it); QL sits on the lumbar spine between crest and twelfth rib, since a skeleton shows no waist muscle; the lats widen over the lower ribs, kept off the hanging arm; the peroneals follow the lower leg to the outer ankle and heel and stop before the toes. The plate is a skeleton, so every plane is **placed by course
on the bones**: broad, overlapping, angled translucent planes, each as wide as the structure it stands for on this side view, with darker overlaps where one hands on to the next. Washes only. The figure walks to
the left, so its back is on the right of the image. The line runs from the heel of the trailing
(right-hand) foot, up that leg, over the back of the pelvis and lower ribs, and out along the forward
arm to its elbow, so on this side view it reads as one long diagonal. Coordinates are in the page
image's pixels (720 × 997).

| Plane | Origin / insertion (Gray, paraphrased) | Course on this plate | Reference |
|---|---|---|---|
| **Peroneals** (longus and brevis) | Fibula → base of the first metatarsal and medial cuneiform (longus) / base of the fifth metatarsal (brevis), passing behind the lateral malleolus | Along the fibula of the trailing leg, from the heel and outer ankle (652, 882) to below the knee (476, 720) Plane axis (652, 884) → (474, 718). | Gray p. 486–7 |
| **Iliotibial band** | Receives tensor fasciae latae and gluteus maximus → lateral condyle of the tibia | From the outer knee (482, 722) up the trailing femur to the hip (432, 500). Lower end **unsure** (not drawn on a skeleton). Plane axis (486, 726) → (430, 496). | Gray p. 468, 474, 476 |
| **Gluteus maximus and medius** | Ilium, sacrum, coccyx → iliotibial band and gluteal tuberosity (maximus); outer ilium → greater trochanter (medius) | Over the back of the ilium and sacrum, (462, 500) to the iliac crest (455, 425) Plane axis (466, 512) → (450, 412). | Gray p. 474 |
| **Quadratus lumborum** | Iliac crest and iliolumbar ligament → twelfth rib and lumbar transverse processes | Beside the lumbar spine, from the iliac crest (440, 428) to the twelfth rib (438, 372) Plane axis (446, 436) → (440, 366). | Gray, the posterior abdominal muscles |
| **Latissimus dorsi** | Lower six thoracic spines, lumbodorsal fascia, iliac crest, lower ribs → "the bottom of the intertubercular groove of the humerus" | Up the back of the lower ribs from (455, 418) to the armpit (420, 252), narrowing Plane axis (460, 424) → (424, 246). | Gray p. 432 |
| **Line of pull to the elbow** (extension, not a muscle) | Latissimus inserts on the humerus, not at the elbow | Tapers along the forward humerus from the shoulder (422, 250) to the elbow (268, 282), as Luke asked. **Recorded as a line-of-pull extension.** | |
~~| **Lateral neck**: sternocleidomastoid, scalenes, splenius (placed by course) | SCM: manubrium and medial clavicle → mastoid process (p. 390); scalenes: cervical transverse processes → first and second ribs (p. 396); splenius: lower ligamentum nuchae and upper thoracic spines → mastoid and occiput (p. 397) | Up the side of the cervical spine from the top of the shoulder to behind the ear, axis (446, 226) → (436, 138). One plane stands for the group; the individual muscles are not separated on a skeleton. | Gray p. 390, 396, 397 |~~ (reverted, Luke 2 Dec)
~~| **Side of the head**: temporalis region (placed by course) | Temporal fossa → coronoid process | Over the side of the cranium above the ear, axis (432, 146) → (424, 94). Upper edge **unsure**. | Gray p. 386 |~~ (reverted, Luke 2 Dec)
| **Ribcage** (Luke, 2 Dec, PM-028) | The ribs | **As drawn**: the ribcage silhouette enclosed by the rib outlines on the skeleton key (017r), registered onto the engraving, clipped away from the humerus, shoulder blade and spine. The right-hand edge is a clip, softened by the blur. | Gray, "The Ribs" |


## Session 6 (current) · The back (Tab. VIII, moved from session 10, Luke 2 Dec)

Image `06-back-rhinoceros.jpg`: Tab. VIII (folio 040r), key 041r. **Back structures only** (PM-028): the deep
spinal fields (row below, carried over) and one even wash over the back as Albinus outlines it, from the base of
the skull down the spine, the back of the ribcage and the shoulder blades to the sacrum and the back of the pelvis.

| Structure | Landmark in the engraving | Reference |
|---|---|---|
| **The back** (occipital region, back of the ribcage, shoulder blades, sacrum, back of the pelvis) | **As drawn**: the whole-figure outline from the key, clipped by a trunk polygon that excludes the arms and legs. The polygon was placed by judgement at the shoulders and hips; exactly where the shoulder ends is **unsure**. | Albinus key 041r |
| **Deep spinal muscles** | As drawn, Albinus fields 14 to 62 (row below) | Gray p. 400, p. 397 |
| **Hamstrings**: biceps femoris, semitendinosus, semimembranosus (Luke, 2 Dec, PM-029; **placed by course**) | **Not drawn on Tab. VIII**: Albinus's *explanatio* (039r) gives the thigh fields to adductor magnus only (ς–ω, A–D); the hamstrings are removed on this deepest plate. The wash covers each thigh's silhouette from just below the ischial tuberosity to the knee. Origin ischial tuberosity; insertions the fibular head (biceps) and the medial tibia (semitendinosus, semimembranosus). Top edge **unsure** (a clip at the tuberosity's level, softened). | Gray p. 478–9 |
| **Gastrocnemius and soleus**, into the Achilles tendon (Luke, 2 Dec, PM-029; **placed by course**) | **Not drawn on Tab. VIII**: the calf fields here are tibialis posterior (E–L) and peroneus brevis (M–R) per the *explanatio* (039v). The wash covers each calf's silhouette from the knee to the heel. Gastrocnemius from the femoral condyles; soleus from the upper fibula and the soleal line of the tibia; both into the calcaneus via the tendo calcaneus. The heel end is **unsure** where the foot turns. | Gray p. 482–3 |

## Session 10 (current) · The whole (Tab. V, moved from session 6, Luke 2 Dec)

Image `10-back.jpg`: Tab. V (folio 031r), key 032r. One even, low wash over the **whole figure**, head to heels,
from Albinus's outline on the key (registered onto the engraving; background flooded from the plate's corners),
with the landscape left clear. This is the PM's reading; Luke did not specify session 10's shading.

### Former session 10 (Tab. VIII): superseded as session 10, Luke 2 Dec. The deep-spine row is current for session 6; the whole-body row is struck.

Image `10-back-rhinoceros.jpg`: Albinus, *Tabulae*, Tab. VIII (folio 040r). Key [folio 041r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_041r_plate_22.jpg), explanatio
[folio 039r](https://commons.wikimedia.org/wiki/File:Tabulae_sceleti_et_musculorum_corporis_humani,_Albinus,_1747,_KU_Leuven_Libraries,_Maurits_Sabbe_Library,_P_Plano_155,_Folio_039r.jpg) (both CC0).

| Structure | Origin / insertion (Gray) | Landmark in the engraving | Albinus key | Reference |
|---|---|---|---|---|
| **The deepest muscles of the spine** (semispinalis, multifidus and the deep spinal group) | From the sacrum and the transverse processes, to the spines above, up to the base of the skull (Gray, paraphrased) | As drawn: the numbered fields 14 to 62 either side of the spines, from the sacrum (14, 36–38) up the whole column. Filled from Albinus's numbers, with thin interior lines bridged into one field. | p–z, 2–13, 14–62 | Gray p. 400 (multifidus), p. 397 (sacrospinalis) |
~~| **The whole body**, head to foot (Luke, 2 Dec, PM-027): skull, back, shoulders and shoulder blades, arms and hands, latissimus, pelvis and sacrum, quadratus lumborum, both upper and lower legs to the heels and feet | (the whole figure; no single origin or insertion) | **As drawn**: the entire outline of Albinus's figure on the key plate (041r), registered onto the engraving. The fill is everything the key's outline encloses, with the background flooded away from the plate's corners, so Clara and the landscape stay unshaded. It is one even, low wash; the deep spinal wash above sits on top of it, so the spine reads slightly stronger. The key does not separate quadratus lumborum, latissimus or the limb muscles on this deep plate, so they are not shaded individually; they are inside the whole-body wash. | whole outline | |~~
