```
+-------------------------------------------------------------------------+
|                                                                         |
|                                                                         |
|                              Videokarty                                 |
|                                                                         |
|                                                                         |
+-------------------------------------------------------------------------+

                            Grafické módy videokaret
                            ------------------------
+---+---------+------+-------+-----+-------+------+---+----+---+---+
|Mód|Text/Graf|Horiz.|Vertik.|Barev| Paměť |Adresa|CGA|Herc|EGA|VGA|
+---+---------+------+-------+-----+-------+------+---+----+---+---+
|0,1|  Text   |  40  |  25   |  16 |  2 KB | B800 | X | -  | X | X |
|2,3|  Text   |  80  |  25   |  16 |  4 KB | B800 | X | -  | X | X |
|4,5|  Graf   | 320  | 200   |   4 | 16 KB | B800 | X | -  | X | X |
| 6 |  Graf   | 640  | 200   |   2 | 16 KB | B800 | X | -  | X | X |
| 7 |  Text   |  80  |  25   |   2 |  4 KB | B000 | - | X  | X | X |
|13 |  Graf   | 320  | 200   |  16 | 32 KB | A000 | - | -  | X | X |
|14 |  Graf   | 640  | 200   |  16 | 64 KB | A000 | - | -  | X | X |
|15 |  Graf   | 640  | 350   |   2 | 28 KB | A000 | - | -  | X | X |
|16 |  Graf   | 640  | 350   |  16 |112 KB | A000 | - | -  | X | X |
|17 |  Graf   | 640  | 480   |   2 | 38 KB | A000 | - | -  | - | X |
|18 |  Graf   | 640  | 480   |  16 |153 KB | A000 | - | -  | - | X |
|19 |  Graf   | 320  | 200   | 256 | 64 KB | A000 | - | -  | - | X |
+---+---------+------+-------+-----+-------+------+---+----+---+---+





CGA:       320 horiz. x 200 vert. / 4 barvy (16 KB paměti)
           640 horiz. x 200 vert. / 2 barvy (16 KB paměti)

Hercules:  720 horiz. x 348 vert. / 2 barvy (32 KB paměti)

EGA:       320 horiz. x 200 vert. / 16 barev (
           640 horiz. x 200 vert. / 16 barev
           640 horiz. x 350 vert. / 16 barev
           ........ a všechny módy CGA

VGA:       640 horiz. x 480 vert. / 16 barev
           320 horiz. x 200 vert. / 256 barev (64 KB paměti)
           ........ a všechny módy EGA




                       CGA (Color-Graphics Adapter)

Frekvence 7 MHz pro nižší rozlišení, 14 MHz pro vyšší rozlišení. Grafický
adaptér  CGA  je  založen na obvodu Motorola MC6845. Umožňuje rozlišení v
textovém  videomódu  80 nebo 40 znaků krát 25 řádků, v grafickém módu 640
nebo  320  bodů horizontálně krát 200 bodů vertikálně. Snímková frekvence
je  50  Hz,  řádková  frekvence  je  18.4 kHz. Znaky v textovém režimu se
zobrazují v matici 8x8 bodů.

Videopaměť grafické karty CGA je adresována od adresy A000h.

V grafickém módu s vyšším rozlišením reprezentuje každý bajt osmici bodů.
V  módu  s nižším rozlišením reprezentuje každá dvojice bitů jeden bod na
obrazovce (tj. 4 barvy).

3D4h - indexový registr (zápis - zapíše se číslo řídicího registru CRT)
3D5h - datový registr (číslo registru se nastaví portem 3D4h)

+-----+-------------------------------------------------------------------+
| reg.|                        význam                                     |
+-----+-------------------------------------------------------------------+
| 00H | celková délka horizontálního řádku (ve znacích - včetně SYNCHRO)  |
| 01H | počet zobrazených znaků na řádek                                  |
| 02H | počátek horizontálního zatemnění (počet znaků)                    |
| 03H | šířka horizontálního zatemnění                                    |
| 04H | počátek horizontálního zpětného běhu (znaková pozice)             |
| 05H | šířka horizontálního zpětného běhu (bity 0-4:šířka horizontálního |
|     |    zpětného běhu; bity 5-6:prodleva zpětného běhu 0-3 znakových   |
|     |    taktů; bit 7: 1=počáteční plocha na liché adrese; 0=sudé       |
| 06H | počet zobrazených vertikálních linek celkem                       |
| 07H | bit 8 pro jisté registry CRT (jejichž adresy se udávají 9-bitově):|
|     |       +-+-+-+-+-+-+-+-+                                           |
|     |       |7 6 5 4 3 2 1 0|                                           |
|     |       +++++++++++++++++ bit                                       |
|     |            | | | | | +-> 0: vertikálních linek celkem (CRTC reg.6)|
|     |            | | | | +---> 1: konec vertikál. zobraz. (CRTC reg.12H)|
|     |            | | | +-----> 2: začát. vertik. zpětného běhu (reg.10H)|
|     |            | | +-------> 3: začátek vertik. zatemnění (reg. 15H)  |
|     |            | +---------> 4: porovnání řádky (reg.18H)             |
|     |            +-----------> 5: pozice kurzoru (reg.0AH)              |
| 08H | přednastavení první linky řádku po vertikálním zpětném běhu       |
| 09H | adresa maximální pomocné linky (počet linek na znak)              |
| 0AH | počáteční linka kurzoru                                           |
| 0BH | konečná linka kurzoru                                             |
| 0CH | počáteční adresa videopaměti-začátek zobraz. stránky (vyšší bajt) |
| 0DH |               -  "  -   (nižší bajt)                              |
| 0EH | adresa kurzoru (vyšší bajt)                                       |
| 0FH | adresa kurzoru (nižší bajt)                                       |
| 10H | zápis:začátek vertikálního zpětného běhu                          |
| 11H | zápis:konec vertikálního zpětného běhu (bity 0-3: šířka zpětného  |
|     |       běhu v linkách; bit 4: 0=nulování vertik.přerušení;         |
|     |       bit 5: 0=možné vertikální přerušení IRQ 2                   |
| 12H | konec zobrazení ve vertikálním směru (linka)                      |
| 13H | vystředění obrazu ve vertikálním změru                            |
| 14H | poloha podtržení (bity 0-5 jsou čísla linek)                      |
| 15H | začátek vertikálního zatemnění (linek)                            |
| 16H | konec vertikálního zatemnění (linek)                              |
+-----+-------------------------------------------------------------------+

3D8h - řídicí registr módu (pouze zápis)
             bit 0: 0=textový mód 40x25, 1=textový mód 80x25
             bit 1: 1=grafický mód 320x200, 0=textový mód
             bit 2: 1=černobílý mód, 0=barevný mód
             bit 3: 1=povoleno zobrazení, 0=blokování videosignálu
             bit 4: 1=grafický mód 640x200
             bit 5: 1=blikání znaků, 0=zvýšený jas pozadí

3D9h - registr volby barvy
          Textový mód          bit 0: 1=modrá složka okolí
                               bit 1: 1=zelená složka okolí
                               bit 2: 1=červená složka okolí
                               bit 3: 1=jasová složka okolí
                               bit 4: 1=barvy pozadí
                               bit 5: žádná funkce
          Grafický mód 320x200 bit 0: 1=modrá složka pozadí
                               bit 1: 1=zelená složka pozadí
                               bit 2: 1=červená složka pozadí
                               bit 3: 1=jasová složka pozadí
                               bit 4: 1=alternat. zintenzívnění barev
                               bit 5: výběr palet
          Grafický mód 640x200 bit 0: 1=modrá složka pozadí
                               bit 1: 1=zelená složka pozadí
                               bit 2: 1=červená složka pozadí
                               bit 3: 1=jasová složka pozadí

3DAh - stavový registr monitoru (čtení):
             bit 0: 1=probíhá horizontální synchronizace (je přístupná
                      videopaměť)
             bit 1: 1=objevila se hrana světelného pera (tento bit
                      lze nulovat libovolným zápisem na port 3DBh)
             bit 2: 1=spínač světelného pera vypnut, 0=spínač zapnut
             bit 3: 1=probíhá vertikální spětný běh

3DBh - nulování registru světelného pera - libovolný zápis na port
       (bit 1 stavového portu 3DAh)

3DCh - nastavení registru světelného pera

 Konektor CGA (pohled na zadní panel videokarty)
+------------------------------------------+
|               +----\                     |
| zem video     |1 o   \                   |
|               |    o 6| intenzita        |
| zem synchron. |2 o    |                  |
|               |    o 7|                  |
| červená složka|3 o    |                  |
|               |    o 8| horizontální SYN |
| zelená složka |4 o    |                  |
|               |    o 9|  vertikální SYN  |
| modrá složka  |5 o   /                   |
|               +----/                     |
+------------------------------------------+

Konektor modulátoru CGA RF
 1  +12 V
 3  složené video
 4  logická zem

Konektor světelného pera:
   +----+
   | o 1|  signál světelného pera
   |   2|
   | o 3|  spínač světelného pera
   | o 4|  zem
   | o 5|  +5 V
   | o 6|  +12 V
   +----+

                                 HERCULES

Grafický  adaptér Hercules je založen na obvodu Motorola MC6845. Umožňuje
rozlišení  v  textovém videomódu 80 znaků krát 25 řádků, v grafickém módu
720  bodů horizontálně krát 348 bodů vertikálně. Snímková frekvence je 50
Hz, řádková frekvence je 18.4 kHz. Znaky v textovém režimu se zobrazují v
matici 9x14 bodů (9. bod na lince je použit jako meziznaková mezera).

Videopaměť grafické karty Hercules je adresována od adresy B000h.

Atributy:     bit 7: 1=blikání nebo intenzivní pozadí
                     0=nebliká nebo pozadí s normální intenzitou
              bit 3: 1=intenzivní popředí, 0=normální popředí
              +---------------------+---------------+
              | bit 7 6 5 4 3 2 1 0 |               |
              +---------------------+---------------+
              |     X 0 0 0 X 0 0 0 | mezera        |
              |     X 0 0 0 X 0 0 1 | podtrženo     |
              |     X 0 0 0 X 1 1 1 | normální znak |
              |     X 1 1 1 X 0 0 0 | inverzní znak |
              +---------------------+---------------+

Registry  Hercules  jsou adresovány na adresách 3b0h až 3BFh (adresy 3BCh
až  3BFh  jsou  použity  pro  paralelní  port  tiskány  umístěný na desce
Hercules).

3B4h - indexový registr (zápis - zapíše se číslo řídicího registru CRT)
3B5h - datový registr (číslo registru se nastaví portem 3B4h)

+-----+-------------------------------------------------------------------+
| reg.|                        význam                                     |
+-----+-------------------------------------------------------------------+
| 00H | celková délka horizontálního řádku (ve znacích - včetně SYNCHRO)  |
| 01H | počet zobrazených znaků na řádek                                  |
| 02H | počátek horizontálního zatemnění (počet znaků)                    |
| 03H | šířka horizontálního zatemnění                                    |
| 04H | počátek horizontálního zpětného běhu (znaková pozice)             |
| 05H | šířka horizontálního zpětného běhu (bity 0-4:šířka horizontálního |
|     |    zpětného běhu; bity 5-6:prodleva zpětného běhu 0-3 znakových   |
|     |    taktů; bit 7: 1=počáteční plocha na liché adrese; 0=sudé       |
| 06H | počet zobrazených vertikálních linek celkem                       |
| 07H | bit 8 pro jisté registry CRT (jejichž adresy se udávají 9-bitově):|
|     |       +-+-+-+-+-+-+-+-+                                           |
|     |       |7 6 5 4 3 2 1 0|                                           |
|     |       +++++++++++++++++ bit                                       |
|     |            | | | | | +-> 0: vertikálních linek celkem (CRTC reg.6)|
|     |            | | | | +---> 1: konec vertikál. zobraz. (CRTC reg.12H)|
|     |            | | | +-----> 2: začát. vertik. zpětného běhu (reg.10H)|
|     |            | | +-------> 3: začátek vertik. zatemnění (reg. 15H)  |
|     |            | +---------> 4: porovnání řádky (reg.18H)             |
|     |            +-----------> 5: pozice kurzoru (reg.0AH)              |
| 08H | přednastavení první linky řádku po vertikálním zpětném běhu       |
| 09H | adresa maximální pomocné linky (počet linek na znak)              |
| 0AH | počáteční linka kurzoru                                           |
| 0BH | konečná linka kurzoru                                             |
| 0CH | počáteční adresa videopaměti-začátek zobraz. stránky (vyšší bajt) |
| 0DH |               -  "  -   (nižší bajt)                              |
| 0EH | adresa kurzoru (vyšší bajt)                                       |
| 0FH | adresa kurzoru (nižší bajt)                                       |
| 10H | zápis:začátek vertikálního zpětného běhu                          |
| 11H | zápis:konec vertikálního zpětného běhu (bity 0-3: šířka zpětného  |
|     |       běhu v linkách; bit 4: 0=nulování vertik.přerušení;         |
|     |       bit 5: 0=možné vertikální přerušení IRQ 2                   |
| 12H | konec zobrazení ve vertikálním směru (linka)                      |
| 13H | vystředění obrazu ve vertikálním změru                            |
| 14H | poloha podtržení (bity 0-5 jsou čísla linek)                      |
| 15H | začátek vertikálního zatemnění (linek)                            |
| 16H | konec vertikálního zatemnění (linek)                              |
+-----+-------------------------------------------------------------------+

3B8h - grafický řídicí registr (pouze zápis)
             bit 0: 1=uvolnění řadiče
             bit 1: 1=grafický mód, 0=textový mód
             bit 3: 1=povoleno zobrazení
             bit 5: 1=blikání znaků, 0=zvýšený jas pozadí

3BAh - stavový registr monitoru (čtení):
             bit 0: 1=probíhá horizontální synchronizace

 Konektor Hercules (pohled na zadní panel videokarty)
+------------------------------------------+
|          monochromat. monitor            |
+------------------------------------------+
|               +----\                     |
| zem video     |1 o   \                   |
|               |    o 6| intenzita        |
| zem synchron. |2 o    |                  |
|               |    o 7|  video           |
|               |3 o    |                  |
|               |    o 8| horizontální SYN |
|               |4 o    |                  |
|               |    o 9|  vertikální SYN  |
|               |5 o   /                   |
|               +----/                     |
+------------------------------------------+


                     MCGA (Multicolor Graphics Array)

MCGA  je  rozšířením  funkcí  displeje  CGA.  Řídicí  registry  MCGA jsou
identické 16 nižším řídicím registrům CGA (časování videosignálu), jejich
funkce  je  však mírně odlišná. Z tohoto důvodu je používán ochranný bit,
který chrání prvních 7 řídicích registrů řadiče proti zápisu (stejně jako
u karty VGA). Karta MCGA umožňuje mnoho doplňujících funkcí jako grafická
karta  VGA - downloadování znaků, doplňující videomódy (640x480/16 barev,
320x200/256 barev, každá barva může být definována 18 bity palet - 6 bitů
pro modrou barvu, 6 pro zelenou a 6 pro červenou).


                    PGA (Profesional Graphics Adapter)

Karta  PGA  je  vyšším vývojovým stupněm grafické karty EGA. PGA umožňuje
grafické  rozlišení 640x480 bodů a 256 barev. Základem grafické karty PGA
je  videořadič  6845  s  procesorem  8088  na  jedné  desce.  To umožňuje
provádění   vysokoúrovňových   grafických   funkcí  (3-rozměrná  grafika,
modelování).  Každá  z 256 barev může být definována 12-bitovým číslem (4
bity  pro modrou barvu, 4 pro červenou a 4 pro zelenou). Na rozdíl od EGA
karta PGA neumožňuje downloadování znaků.


                                  8514/A

Karta  8514/A  byla  určena do počítačů PS/2 jako rozšiřující karta k VGA
přes  Mikro  kanál.  Umožňuje  rozlišení 1024x768 bodů a 4 nebo 8 bitů na
barvu.



                                  +---------+
                                  | EGA/VGA |
                                  +---------+

                             Zápisové a čtecí módy
                             ---------------------

Zápisový mód 0
--------------
Program  může  zapisovat  přímo do videopaměti přes 8-bitovou datovou sběrnici.
Zapisovaný  bajt  může  být  před zápisem rotován a maskován. Operace maskování
vyžaduje  sekvenci operací čtení/modifikace/zápis (řadič čte nejdříve všechny 4
barevné  roviny,  provede operaci maskování mezi původními a novými daty a opět
zapíše všechny 4 roviny).

Se  zapisovanými  daty  mohou být prováděny logické operace AND, OR a XOR (opět
vyžaduje sekvenci operací čtení/modifikace/zápis).

Data  mohou být zapisována do více barevných rovin současně (max. 4) s použitím
registrů pro nastavení/nulování bitů a to jedinou instrukcí přesunu MOV.


Zápisový mód 1
--------------
Všechny  4  roviny mohou být modifikovány interním 32-bitovým registrem jedinou
instrukcí  přesunu  MOV.  Tento  videomód  umožňuje velmi rychlé přesuny uvnitř
videopaměti.  Data  mohou  být snadno přesouvána mezi aktivní a neaktivní částí
videopaměti.


Zápisový mód 2
--------------
Všechny  4  barevné  roviny  mohou  být  modifikovány čtyřmi datovými bity. Při
zápisu  zaplní  bit  0  zapisovaného bajtu 8 bitů roviny 0, bit 1 zaplní 8 bitů
roviny  1  atd.  Tato  procedura  je používána ve spolupráci s registrem bitové
masky  k modifikaci vybraných bitů bez nutnosti provádět rotaci bajtu. Může být
efektivní též k zápisu bloku 8 stejných hodnot na displej.


Zápisový mód 3
--------------
Tento  zápisový  mód  je  možný  pouze  pro  karty VGA. Data jsou zapisována do
videopaměti z registru pro nastavení/nulování. Každý bit registru (bity 0 až 3)
je  zapisován  8x  do  barevných  rovin  0 až 3. Tyto bity jsou zapisovány přes
bitovou  masku.  Bitová  maska  je  logickým AND zapisovaného bajtu po rotaci a
hodnotou  v  registru bitové masky. Tento mód je vhodný pro zápis dat pro výplň
do všech 4 barevných rovin, pokud mají všechny body stejnou barvu.


Čtecí mód 0
-----------
Čtecí  mód  0  čte  bajt dat přímo z videopaměti. Může být čtena najednou pouze
jedna barevná rovina.


Čtecí mód 1
-----------
Čtecí  mód  1  navrací výsledek porovnání. Do registru porovnání barev může být
uložena 4-bitová hodnota udávající barvu. Čtený bajt obsahuje nastavené bity na
1 pouze na pozicích požadované barvy, ostatní bity jsou vynulované.


                                  Konektor EGA
                                  ------------
                       (pohled na zadní panel videokarty)

+---------------------+-------------------------+-----------------------------+
|monochromat. monitor |  RGBI barevný monitor   |      ENHANCED monitor       |
+---------------------+-------------------------+-----------------------------+
|   +----\            |       +----\            |           +----\            |
|zem|1 o   \          |  zem  |1 o   \          |     zem   |1 o   \          |
|   |    o 6|intenzita|       |    o 6|intenzita|           |    o 6|sk.zelená|
|   |2 o    |         |       |2 o    |         |sek.červená|2 o    |         |
|   |    o 7|video    |       |    o 7|         |   (/zem)  |    o 7|sek.modrá|
|   |3 o    |         |červená|3 o    |         | prim.červ.|3 o    |         |
|   |    o 8|horiz.SYN|       |    o 8|horiz.SYN|           |    o 8|horiz.SYN|
|   |4 o    |         | zelená|4 o    |         |prim.zelená|4 o    |         |
|   |    o 9|vert.SYN |       |    o 9|vert.SYN |           |    o 9|vert. SYN|
|   |5 o   /          | modrá |5 o   /          |prim.modrá |5 o   /          |
|   +----/            |       +----/            |           +----/            |
+---------------------+-------------------------+-----------------------------+

Konektor světelného pera:
   +----+
   | o 1|  signál světelného pera
   |   2|
   | o 3|  Spínač světelného pera
   | o 4|  zem
   | o 5|  +5 V
   | o 6|  +12 V
   +----+

                            EGA rozšiřující konektor

                              +--------+
            zem             1 | o    o |  2           -12 V
           +12 V            3 | o    o |  4    J1 rozšírující Jack 1
   J2 rozšírující Jack 2    5 | o    o |  6     výstup sek. zelená
   výstup sek. červená      7 | o    o |  8     výstup sek. modrá
      změna atributu        9 | o    o | 10        výstup modrá
       výstup zelená       11 | o    o | 12        vstup zelená
       sek. červená        13 | o    o | 14        vstup modrá
       vstup červená       15 | o    o | 16       výstup červená
vstup FEAT1 (registr #0)   17 | o    o | 18   složené horiz. a vertik. zatemnění
vstup FEAT0 (registr #0)   19 | o    o | 20   výstup FC1 (rozšiřující registr)
výstup FC1 (rozšiř. reg.)  21 | o    o | 22      sek. zelená/intenzita
    sek. modrá/video       23 | o    o | 24   vstup horizontální synchonizace
 vstup vertik. synchron.   25 | o    o | 26       výstup hodin 14 MHz
blokování vnitřního řadiče 27 | o    o | 28   výstup externích hodin bodů
  výstup vertik. synchro.  29 | o    o | 30     výstup horizont. synchro.
           zem             31 | o    o | 32             +5 V
                              +--------+

--------------------------- řídicí registry atributů ---------------------------

03C0H  - zápis: port adresy a dat řadiče (ATC)
           Při zápisu na port 3C0h se střídá číslo registru s daty registru. Pro
           zajištění  správné  následnosti  registru  a  dat  je  nutno nejdříve
           provést operaci čtení z adresy 3DAh (3BAh). Při zápisu čísla registru
           se  uplatní  bity  0 až 4 jako číslo registru, bit 5 přepíná paletové
           registry  přístupné  pro  procesor  (=0) nebo pro řadič EGA/VGA (=1).
           Tzn.  při nastavování paletových registrů je potřeba nastavovat čísla
           registrů  s  bitem  5  nastaveným  na  0 (tj. přístupné pro CPU) a po
           ukončení  všech  operací  zapsat jako poslední bajt např. hodnotu 20h
           (nastaven bit 5), která opět předá řízení řadiči EGA/VGA. U karty VGA
           lze hodnoty registrů číst z porty 3C1h.

              proveďte IN  al,3DAH             ; nastavení módu adresy ATC
                       OUT 3C0H,číslo_registru ; volba registru ATC
                       OUT 3C0H,hodnota        ; uložení hodnoty do reg.
              pozn.: bity 0-4: nastavení čísla registru ATC
                     bit 5: 1=možné zobrazení; 0=nastavení registru

         Po výběru registru proveďte výstup dat na port 03C0H:

    reg.00h-0Fh  registry palet: nastavení barev podle atributů
                bit 0: modrá (intenzita 2/3)
                bit 1: zelená (intenzita 2/3)
                bit 2: červená (intenzita 2/2)
                bit 3: sekundární modrá (intenzita 1/3)
                          (bit 3 slouží též pro emulaci podtržení MDA)
                bit 4: sekundární zelená (intenzita 1/3)
                          (bit 4 slouží též pro emulaci intenzity CGA)
                bit 5: sekundární červená (intenzita 1/3)

                U  karty  EGA jsou palety paměť o 16 bajtech, obsahující barevné
                složky  pro  každou  z  16  barev. U karty VGA obsahují registry
                palet  adresy  do  druhé  sady  registrů palet (registry barev),
                obsahující konečné nastavení barev.

    reg.10H   řízení módu
                bit 0: 0=textový mód, 1=grafický mód
                bit 1: 0=barevné atributy, 1=monochrom. atributy (emulace MDA)
                bit 2: 0=9.bod  znaků  C0h-DFh  zobrazen  jako  pozadí; 1=9.bod
                       znaků C0h-DFh shodný jako 8.bod (spojité čáry)
                bit 3: význam bitu 7 atributu: 1=blikání, 0=zvýšený jas pozadí
                bit 5: kompatibilita   posunu   bodů   (pouze   VGA):  0=chrání
                       porovnávání   linek   před   registrem  posunu  PANNING,
                       1=povoluje posun PANNING při porovnávání linek
                bit 6: hodiny bodů (pouze VGA): 0=data bodu jsou zaváděna každý
                       takt   bodů,  1=data  jsou  zaváděna  každý  druhý  takt
                       (videomód 13h)
                bit 7: velikost  interních  palet  (pouze  VGA):  0=bity  4 a 5
                       paletových  registrů  slouží  jako  bity  4 a 5 adresy v
                       registrech barev (pomocí registru výběru barev lze volit
                       4  skupiny  po  64 barvách registrů barev); 1=bity 4 a 5
                       adresy  registrů barev jsou definovány v registru výběru
                       palet (lze volit 16 skupin po 16 registrech barev)

    reg.11H   nastavení barvy okolí (podobně jako registry palet 00h - 0Fh)

    reg.12H   registr povolení rovin barev
                bit 0 až 3: 1=povoleno zobrazení roviny 0 až 3, 0=zákaz
                bit 4,5: volba páru výstupních signálů ke čtení pomocí bitů 4 a
                         5 portu 3DAh/3BAh - viz (pouze EGA)
                Povolení  zobrazení rovin lze využít např. k animacím - zobrazí
                se  např.  jen  jedna  rovina,  přepínáním  zobrazené roviny se
                vytvoří  animační  pohyb.  Nezobrazené  roviny  se zobrazí tak,
                jakoby  neobsahovaly  žádná  data  (podle toho jsou též použity
                příslušné palety).

    reg.13H   horizontální posun bodů PANNING
                bit 0 až 3: počet  bodů,  o  které jsou zobrazená data posunuta
                            vlevo (celý obraz se posouvá vlevo).

    reg.14h   registr výběru barev (pouze VGA)
                bit 0,1: výběr  bitů  4  a 5 adresy palet registrů barev (pouze
                         je-li bit 7 registru řízení módu 10h nastaven na 1)
                bit 2,3: výběr bitů 6 a 7 adresy palet registrů barev


3C1h - čtení hodnot registrů z portu 3C0h
--------------------------------------------------------------------------------

3C2h - zápis: různé řídící funkce (pro VGA lze tento registr číst z adr. 3CCh)

        +-+-+-+-+-+-+-+-+
        |7 6 5 4 3 2 1 0|
        +++++++++++++++++  bit
         | | | | | | | +->  0:  1=volba adres 3BxH (MDA); 0=volba 3DxH (CGA)
         | | | | | | +--->  1:  1=možná RAM; 0=blokov. přístupu CPU k videoRAM
         | | | | +-+-----> 2-3: takt bodů (horizontální frekvence)
         | | | |                  EGA: 00=14MHz; 01=16MHz; 10=ext.; 11=rez.
         | | | |                  VGA: 00=25MHz; 01=28MHz; 10=rez.; 11=rez.
         | | | +--------->  4:  1=externí videořadič, 0=interní videořadič
         | | |                   (pouze EGA) volba externího videořadiče
         | | |                    připojeného na rozšiřující konektor
         | | +----------->  5:  stránkový bit pro lichý/sudý mód
         | |                     - volí 64K stránku paměti textových módů
         | |                       0=nižší/1=vyšší 64K stránka paměti
         | +------------->  6:  polarita horizontálního zpětného běhu
         |                       1=negativní polarita, 0=pozitivní polarita
         +--------------->  7:  polarita vertikálního zpětného běhu
                                 1=negativní polarita, 0=pozitivní polarita

Monitory  připojené k VGA kartě jsou autosynchronizační - rozeznají správně
polaritu  synchronizace  a  nastaví  se  na  ni. Proto mohou být bity 6 a 7
použity u karet VGA k nastavení vertikálního rozlišení:
         +--------+--------+---------------------+-----------------+
         | bit 7  | bit 6  | vertikální velikost | aktivních linek |
         +--------+--------+---------------------+-----------------+
         |   0    |   0    |      rezervováno    |    rezervováno  |
         |   0    |   1    |      400 linek      |     414 linek   |
         |   1    |   0    |      350 linek      |     362 linek   |
         |   1    |   1    |      480 linek      |     496 linek   |
         +--------+--------+---------------------+-----------------+

Takt  horizontálních  hodin  je  nutno  volit  podle  typu monitoru. Standardní
barevný  displej  vyžaduje takt 14 MHz. Pro displej EGA se používá frekvence 16
MHz.   Při   použití  vyšší  frekvence  lze  dosáhnout  vyššího  horizontálního
rozlišení.  Rozšiřující konektor EGA umožňuje připojit vnější zdroj hodin, čímž
je  možné  dosáhnout  např. horizontální rozlišení 132 znaků na řádek. Bity pro
volbu  horizontálních  hodin  slouží též k volbě přepínače DIL při čtení jejich
stavu (čtení portu 3C2h).

     - čtení: vstupní stavový registr #0
          bit 4: stav přepínačů DIL - čte se stav jednoho ze čtyř přepínačů
                  DIL: 0=spínač je ve stavu 0 (OFF), 1=spínač je 1 (ON)
                  Čtený přepínač DIL se volí bity 2 a 3 registru 3C2h (=takt)
          bit 5: rozšiřující stav signálu FEAT0 (pouze EGA) - stav pinu 19 na
                  rozšiřujícím konektoru: 0=LOW, 1=HIGH
          bit 6: rozšiřující stav signálu FEAT1 (pouze EGA) - stav pinu 17 na
                  rozšiřujícím konektoru: 0=LOW, 1=HIGH
          bit 7: stav přerušení od vertikálního zpětného běhu (pouze EGA)
                  0=nastal vertikální zpětný běh (nulování bitem 4 reg. 11h.)
                  1=nebyl vertikální zpětný běh, video se zobrazuje

--------------------------------------------------------------------------------

3C4h - zápis: index registru následnosti (tj. zapisuje se číslo registru 0 až 4)
                (u karty VGA lze též číst)
3C5h - zápis: data registru následnosti (po volbě registru portem 3C4h)
                (u karty VGA lze též číst)
              (proveďte OUT 3C4h,číslo_registru; potom OUT 3C5h,data)

    reg.00H   reset následnosti registrů
               bit 1: 0=synchronní reset (uchová obsah paměti - musí být
                        použito před změnou registru módu taktování 01h)
                      1=uvolnění stavu reset (je-li též bit 0 ve stavu 1)
               bit 0: EGA 0=asynchronní reset (může způsobit ztrátu dat paměti)
                          1=uvolnění stavu reset (je-li též bit 1 ve stavu 1)
                      VGA 0=synchronní reset (VGA neumožňuje asynchronní reset)
                             (stejný význam jako bit 1)
                          1=uvolnění stavu reset (je-li též bit 1 ve stavu 1)

    reg.01H   mód taktování
               bit 5: 1=vypnutí displeje, 0=zapnutí displeje (pouze VGA)
                      (umožňuje vypnutí displeje během generování obrázku;
                       protože se nespotřebovává čas k obsluze obrazovky,
                       má videoprocesor plný přístup k videopaměti, což
                       umožňuje rychlý přístup k paměti).
               bit 4: posun dat ve video sériovém posuvném registru (pouze VGA)
                       1=každý 4. znakový hodinový takt
                       0=každý znakový hodinový takt (nebo každý 2.-podle bitu 2)
               bit 3: takt bodů: 1=půlený (nižší rozlišení), 0=normální (vyšší)
               bit 2: posun dat ve video sériovém posuvném registru:
                       0=každý  znakový hodinový  takt  (horizontální  rozlišení
                         640/EGA nebo 720/VGA bodů)
                       1=každý druhý znakový hodinový takt (horizont. rozlišení
                         320/EGA nebo 360/VGA bodů)
                       Posuvný   sériový   registr   převádí   paralelní  data  z
                       videopaměti na sériový signál.
               bit 1: šířka přístupu řadiče displeje k videopaměti (pouze EGA)
                      0=řadič  displeje  přistupuje  ke sběrnici videopaměti ve 4
                        paměťových  cyklech  z  5  (používá se v módech s vysokým
                        horizontálním rozlišením )
                      1=řadič  displeje  přistupuje  ke sběrnici videopaměti ve 2
                        paměťových  cyklech  z  5  (používá  se v módech s nižším
                        horizontálním rozlišením)
               bit 0: počet bodů na znak: 1=8 bodů na znak, 0=9 bodů na znak
                      (v  módu  9  bodů  na  znak  se zdvojuje u znaků C0h až DFh
                      poslední sloupec); EGA používá 9 bodů pouze u videomódu 7

    reg.02H   maskovací mapa: bity 0-3 povolují zápis do rovin 0-3 (1=povoleno)

    reg.03H   volba mapy znaků (v textovém režimu):
              EGA:  bit 0,1: volba generátoru znaků B (atributový bit 3 = 0)
                    bit 2,3: volba generátoru znaků A (atributový bit 3 = 1)
                       (znakové sady se mapují po 16 KB - vždy prvních 8 KB)
              VGA:  bit 4,0,1: volba generátoru znaků B (atributový bit 3 = 0)
                    bit 5,2,3: volba generátoru znaků A (atributový bit 3 = 1)
                       (znakové sady se mapují po 8 KB)

              Každý znak má vyhražen prostor 32 bajtů (8 bodů na linku, maximálně
              32 linek). Jedna znaková sada zabírá 8 KB. U karty EGA je zbylých 8
              KB v paměťovém bloku 16 KB nevyužito. Pokud jsou znakové sady A a B
              zvoleny  shodné,  použije  se atributový bit 3 ke zvýšení intenzity
              popředí znaku. Jsou-li znakové sady rozdílné, volí atributový bit 3
              znakovou sadu A (=1) nebo B (=0).

    reg.04H   mód paměti:
               bit 3: 4-násobné zřetězení paměti (pouze VGA)
                      0=roviny displeje jsou vybrány registrem maskovací mapy pro
                        zápis  (reg. 02h portu 3C5h) a registrem volby čtecí mapy
                        (reg. 04h portu 3CFh).
                      1=roviny displeje jsou vybrány adresovými bity A0 a A1 (tj.
                        bajty jednotlivých barevných rovin se střídají)
               bit 2: 0=adresovací  mód  sudá/lichá  (sudá adresa - roviny 0 a 2,
                        lichá adresa - roviny 1 a 3)
                      1=sekvenční adresový mód
               bit 1: 0=není rozšířená paměť nad 64 KB (videopaměť je 64 KB)
                      1=je rozšířená paměť nad 64 KB
               bit 0: volba grafického/textového módu (pouze EGA)
                      0=grafický mód, 1=textový mód

---------------------------- registry barev (pouze VGA) -----------------------
3C6h - čtení,zápis: registr masky
              - je modifikován BIOSem na FFh a není přístupný

3C7h - čtení: stavový registr barev
               bit 0,1: 0=probíhá  operace  čtení (naposledy byl použit registr
                          volby adresy pro čtení)
                        3=probíhá  operace zápisu (naposledy byl použit registr
                          volby adresy pro zápis)

3C7h - zápis: adresa pro mód čtení registrů
         - nastavuje počáteční číslo registru barev, ze kterého bude čteno

3C8h - čtení,zápis: adresa pro mód zápisu registrů
         - nastavuje počáteční číslo registru barev, do kterého bude zapisováno

3C9h - čtení,zápis: data registrů barev
         - čtení i zápis probíhá po skupinách 3 bajtů:
              1.- červená složka (6 bitů)
              2.- zelená složka (6 bitů)
              3.- modrá složka (6 bitů)

         Po  čtení/zápisu  všech  3  bajtů  jednoho barevného registru se číslo
         registru  automaticky  inkrementuje  na  další  registr.  Volbou  nové
         čtecí/zápisové adresy se přednastaví jako první červená složka.
--------------------------------------------------------------------------------
3CAh - zápis: registr grafické pozice #2 - inicializace čipu #2 (pouze EGA)
                bit 0 až 1: Původní  implementace  IBM EGA obsahovala 2 grafické
                            řidicí čipy. Na tuto adresu musí být zapsáno 1 (bity
                            2 a 3 budou použity jako roviny 2 a 3).

3CAh - čtení: čtení portu zapsaného na adresu 3BAh,3DAh (pouze VGA)

3CCh - zápis: registr grafické pozice #1 - inicializace čipu #1 (pouze EGA)
                bit 0 až 1: Původní  implementace  IBM EGA obsahovala 2 grafické
                            řidicí čipy. Na tuto adresu musí být zapsáno 0 (bity
                            0 a 1 budou použity jako roviny 0 a 1).

3CCh - čtení: čtení portu zapsaného na adresu 3C2h (pouze VGA)
--------------------------------------------------------------------------------
3CEh - zápis: volba čísla grafického registru (pro zápis na port 3CFh)
3CFh - zápis: registr dat řadiče grafiky (na adrese 3CEh se volí číslo registru)
              (proveďte OUT 3CEh,číslo_registru; potom OUT 3CFh,data)

    reg.00H   nastavení/resetování bitů rovin (bit 0 až 3 = rovina 0 až 3)
                bit 0,1,2,3: všechny  bity  bajtu  příslušné  roviny  budou  při
                             zápisu  v  zápisovém  módu  0  nastaveny  na  danou
                             hodnotu bitu podle registru 00h, bude-li bit roviny
                             0 až 3 registru 01h nastaven na 01h.

    reg.01H   povolení nastavení/resetování bitů (bit 0 až 3 = rovina 0 až 3)
                bit 0,1,2,3: 0 = příslušná  barevná rovina 0 až 3 bude nastavena
                                 při zápisu na hodnotu zapisovaného bajtu
                             1 = příslušná  barevná rovina 0 až 3 bude nastavena
                                 při  zápisu  na hodnotu podle registru 00h (tj.
                                 všech 8 bitů se nastaví na příslušný bit roviny
                                 registru 00h).

    reg.02H   porovnání barev. Bity 0-3 volí barvu pro čtecí mód 01h
                Při  čtení  dat ve čtecím módu 01h body s barvou zadanou v tomto
                registru  budou  nastaveny na hodnotu 1, ostatní barvy budou mít
                hodnotu  0.  Porovnávají  se  pouze roviny nevyjmuté z porovnání
                pomocí  registru  07h.  Tento  způsob  čtení je vhodný např. při
                vyplnění uzavřeného mnohoúhelníku danou barvou. Lze takto snadno
                zjistit hranice obrazce tvořené zadanou barvou.

    reg.03h   rotace dat a volba funkce pro zápisový mód 00h
                bit 0 až 3: nastavení počtu rotací pro zápisový mód 00H; Bajt je
                            před zápisem rotován o daný počet bitů vpravo (bit 0
                            se  přesune do bitu 7). Používá se např. k zápisu do
                            požadovaného  bitu  v  bajtu  bez  nutnosti provádět
                            rotace  dat  programově (operace maskování registrem
                            08h a jiné operace se provádějí až po rotaci bajtu).
                bit 4,5: funkce  při  zápisu  0=beze  změny, 1=AND, 2=OR, 3=XOR.
                         Logické  funkce  AND,  OR  a  XOR vyžadují před zápisem
                         čtení dat z paměti, aby byly interní registry naplněny.

    reg.04H   volba  čtecí  mapy. Bity 0,1 volí číslo roviny pro čtecí mód 00h 0
              až 3 (v módu 01h nemá nastavení žádný efekt).

    reg.05H   registr módu
                bit 0,1: zápisový mód 0 až 2;
                         0 = lze zapisova do všech barevných rovin odděleně nebo
                             s  využitím registrů pro nastavení/nulování do více
                             rovin současně
                         1 = jedinou  operací  přesunu MOV lze přesouvat interně
                             data  všech  4  barevných rovin najednou - slouží k
                             rychlým přesunům dat uvnitř videopaměti.
                         2 = všech  8  sousedních  bodů  je  nastaveno  na barvu
                             odpovídající   hodnotě   zapisovaného   bajtu;  tj.
                             hodnota  bitu  0 se zapíše do všech 8 botů v rovině
                             0,  hodnota  bitu 1 do všech 8 bitů v rovině 1 atd.
                             Hlavní přednost tohoto módu spočívá ve spolupráci s
                             registrem  bitové  masky  -  lze zapisovat bod dané
                             barvy bez nutnosti rotovat data.
                         3 = pouze pro VGA:
                bit 2: testovací  podmínky  (jen EGA): 0=norm. provoz, 1=všechny
                       výstupy EGA ve stavu vysoké impedance pro testování
                bit 3: mód čtení: 0=čtení z určených rovin, 1=porovnáním barev
                bit 4: liché/sudé  adresování RAM: 0=normální EGA mód, 1=na sudé
                       adrese je sudá rovina (0,2), na liché lichá rovina (1,3).
                bit 5: rozlišení  CGA  (pouze  EGA):  0=1  bit/bod, 1=2 bity/bod
                       (videomódy 4 a 5)
                bit 5,6: registr  posuvu  (pouze VGA): 0=1 bit/bod, 1=2 bity/bod
                         (videomódy 4 a 5), 2=8 bitů/bod (videomód 13h)

    reg.06H   různé grafické řídicí příkazy
                bit 0: 1=grafický mód, 0=textový mód
                bit 1: zřetězení  liché  a  sudé  paměti:  0=standardní  EGA/VGA
                       adresování;  1=emulace  MDA  - adresový bit 0 se zamění s
                       nejvyšším  adresovým  bitem - lichá adresa adresuje liché
                       roviny, sudá sudé.
                bit 2,3: mapování paměti pro CPU: 0=A000h (128K), 1=A000h (64K),
                         2=B000h  (32K  -  MDA),  3=B800h  (32K  -  CGA).  Kromě
                         mapování 0 je možná spolupráce více adaptérů v paměti.

    reg.07H   zákaz maskování barev
                Bity  0  až  3  vyjímají nastavením na hodnotu 1 roviny 0 až 3 z
                porovnávací logiky ve čtecím módu 01h (viz registr 02h).

    reg.08H   bitová  maska.  Bity 0-7 volí bity, které budou maskovány ve všech
              rovinách (0=bit neovlivní paměť, 1=bit se zapíše).
--------------------------------------------------------------------------------
03B4H nebo 03D4H  - zápis: výběr řídícího registru CRT. Použijte tento port
                           k  nastavení některého z 18 registrů řadiče CRT.
                           Proveďte  instrukci  výstupu  čísla  registru na
                           port    03B4H    nebo   03D4H   (OUT   03B4H,AL)
                           následovanou  čtením  dat nebo zápis dat na port
                           03B5H nebo 03D5H.

03B5H nebo 03D5H  - řídící  registr  řadiče  CRT. Po výběru registru pomocí
                    portu  03B4H  nebo  03D4H lze přes tento port číst nebo
                    přes   něj  zapisovat  data  do  nastaveného  vnitřního
                    registru řadiče CRT.

    Pozn.: Bit  0 portu 03C0H nastavuje, který pár adres portů bude použit.
           (normálně je pro MDA adresa 03BxH a pro CGA adresa 03DxH).

--------------------------------------------------------------------------------
3B4h,3D4h - zápis: výběr  řídícího  registru CRT. Použijte tento port k nastavení
                   některého  z  registrů  řadiče CRT. Proveďte instrukci výstupu
                   čísla  registru  na  port 3B4h/3D4h (OUT 3B4h,AL) následovanou
                   čtením dat nebo zápis dat na port 3B5h nebo 3D5h.

3B5h,3D5h - řídící  registr řadiče CRT. Po výběru registru pomocí portu 3B4h/3D4h
            lze  přes tento port číst nebo přes něj zapisovat data do nastaveného
            vnitřního registru řadiče CRT.

  Pozn.: Bit 0 portu 3C0H nastavuje, který pár adres portů bude použit.
           (normálně je pro MDA adresa 03BxH a pro CGA adresa 03DxH).

    reg.00h   celková horizontální délka (včetně okolí a synchronizace)
               EGA: celková horizontální délka - 2 (např. 90 znaků -> číslo 88)
               VGA: celková horizontální délka - 5 (např. 90 znaků -> číslo 85)

    reg.01h   konec horizontálního zobrazení (tj. počet zobrazených znaků)
               EGA: počet zobrazených znaků na řádku - 1
               VGA: počet zobrazených znaků na řádku

    reg.02h   začátek horizontálního zatemnění (znaková pozice pro začátek zat.)

    reg.03h   konec horizontálního zatemnění (určuje délku zatemnění)
                bit 0 až 4: konec horizontálního zatemnění - reprezentuje nižších
                            5  bitů  znakového  čítače, při kterých nastane konec
                            horizontálního   zatemnění  (šířka  impulsu  je  tedy
                            rozdílem  této  hodnoty  a  nižších  5  bitů  začátku
                            horizontálního  zatemnění).  U  karty  VGA  je 6. bit
                            konce horiz. zatemnění uložen v registru 5 - bit 7.
                bit 5,6: korekce horizontálního časování (počet znakových taktů k
                         dosažení správné synchronizace - přídavná prodleva)
                bit 7: kompatibilní čtení (pouze VGA)
                        0=zákaz přístupu k registrům 10h a 11h (vert. SYN)
                        1=povolen přístup k registrům 10h a 11h (vert. SYN)

    reg.04h   začátek horizontálního zpětného běhu (znaková pozice pro začátek)

    reg.05h   konec horizontálního zpětného běhu
                bit 0 až 4: konec  horizontálního zpětného běhu (5-bitová hodnota
                            reprezentující   stav  nejnižších  5  bitů  znakového
                            čítače,   při  kterém  nastane  konec  horizontálního
                            zpětného běhu)
                bit 5,6: prodleva horizontálního zpětného běhu (pro synchronizaci
                         monitoru) - počet znakových taktů k přídavné prodlevě
                EGA:  bit 7: začátek adresace paměti pro zobrazení (pouze EGA)
                             0=začátek na sudé adrese, 1=začátek na liché adrese
                VGA:  bit 7: šestý bit konce horizontálního zatemnění

    reg.06h   počet vertikálních linek celkem (nejnižších 8 bitů)
                EGA vertik. linek = vertikální zpětný běh + platné linky
                VGA vertik. linek = vertikální zpětný běh + platné linky - 2

    reg.07h   doplňující bity registrů
                bit 0: bit 8 vertikálních linek celkem (registr 06h)
                bit 1: bit 8 konce vertikálního zobrazení (registr 12h)
                bit 2: bit 8 začátku vertikálního zpětného běhu (registr 10h)
                bit 3: bit 8 začátku vertikálního zatemnění (registr 15h)
                bit 4: bit 8 řádkového porovnání (registr 18h)
                bit 5: bit 9 vertikálních linek celkem (registr 06h) (jen VGA)
                       bit 8 pozice kurzoru (registr 0Ah) (jen EGA)
                bit 6: bit 9 konce vertikálního zobrazení (registr 12h) (jen VGA)
                bit 7: bit 9 začátku vertik. zpět. běhu (registr 10h) (jen VGA)

    reg.08h   počáteční videolinka po vertikálním zpětném běhu
                bit 0 až 4: počáteční zobrazená videolinka textového řádku
                            - používá   se  k  jemnémo  rolování  obrazovky  po
                              videolinkách;  první řádek obrazovky se nezobrazí
                              celý,  zobrazí  se  až od zadané videolinky. Tuto
                              funkci  lze  použít též v grafickém videomódu - v
                              registru   09h   je   udána   maximální  velikost
                              znakového řádku.

                bit 5,6: počet bajtů během operace PANNING (pouze VGA)

    reg.09h   registr maximální videolinky řádku
                bit 0 až 4: maximální videolinka = počet linek na znak - 1
                bit 5: bit 9 počátku vertikálního zatemnění (pouze VGA)
                bit 6: bit 9 řádkového porovnávání (pouze VGA)
                bit 7: konverze 200 linek na 400 (zdvojení videolinek;pouze VGA)
                       0=normální operace, 1=zobr. se 200 linek na celou obraz.

    reg.0Ah   počáteční linka kurzoru
                bit 0 až 4: počáteční videolinka kurzoru na textovém řádku
                bit 5: vypnutí kurzoru (pouze VGA): 0=vypnut, 1=zapnut

    reg.0Bh   koncová linka kurzoru
                bit 0 až 4: koncová videolinka kurzoru na textovém řádku
                bit 5,6: zpoždění kurzoru (počet znaků) k zajištění správné
                         synchronizace v módu vysokého rozlišení

    reg.0Ch   počáteční adresa zobrazené videopaměti - vyšší bajt

    reg.0Dh   počáteční adresa zobrazené videopaměti - nižší bajt
                Při sériovém řazení bajtů z rovin je nutno zadat adresu v rovině,
                ne  fyzickou adresu v přístupné paměti - např. v textovém módu se
                zadá fyzická adresa/2 (střídají roviny znaků a atributů)

    reg.0Eh   adresa kurzoru - vyšší bajt

    reg.0Fh   adresa kurzoru - nižší bajt
                Nastavením kurzoru mimo zobrazenou část lze kurzor vypnout.

    reg.10h   počátek vertikálního zpětného běhu - nižších 8 b. čísla videolinky
        Registr  10h  je  přístupný  (modifikovatelný)  pouze  při povolení módu
        kompatibilního  čtení  (bit  7 registru 03h nastaven na 1). U videokarty
        EGA  může  začátek  vertikálního  zpětného běhu vyvolat přerušení IRQ 2.
        Příznak přerušení musí být nulován bitem 4 reg. 11h.

    reg.10h   čtení (pouze EGA) - vyšší bajt adresy světelného pera (HIGH)

    reg.11h   konec vertikálního zpětného běhu
                bit 0 až 3: konec vertikálního zpětného běhu
                            - nejnižších  5 bitů hodnoty čísla videolinky, která
                              způsobí ukončení vertikálního zpětného běhu
                bit 4: nulování vertikálního přerušení (pouze EGA)
                       0=nulování vertikálního přerušení; 1=žádná funkce
                bit 5: zákaz vertikálního přerušení IRQ 2 (pouze EGA)
                       0=povolení vertikálního přerušení; 1=zákaz vert.přerušení
                bit 6: volba počtu občerstvovacích cyklů DRAM (pouze VGA)
                       0=volba 3 refresh cyklů; 1=volba 5 refresh cyklů DRAM
                bit 7: ochrana registrů 0 až 7 (pouze VGA)
                       0=ochrana není aktivní; 1=zápis do reg. 0 až 7 blokován
          Registr  11h  je  přístupný  (modifikovatelný) pouze při povolení módu
          kompatibilního čtení (bit 7 registru 03h nastaven na 1).

    reg.11h   čtení (pouze EGA) - nižší bajt adresy světelného pera (LOW)

    reg.12h   konec zobrazení ve vertikálním směru (poslední zobrazená linka)

    reg.13h   přírustek adres videolinek (řádků)/2
              (přírustek v text.módu=rozdíl adres/4, v graf.módu=rozdíl/2)

    reg.14h   poloha podtržení pro MDA mód
                bit 0 až 4: rel. číslo videolinky s podtržením + 1
                bit 5: dělení znak.hodin čítače adres paměti/4 (pro mód 13h VGA)
                       0=normální hodiny, 1=dělení znak. hodin/4 (je-li bit 6=1)
                bit 6: 0=slovní adresování, 1=dvouslovní adresování (pouze VGA)

    reg.15h   začátek vertikálního zatemnění (číslo videolinky)
                Linky od konce zobrazení po začátek zatemnění = okolí BORDER.

    reg.16h   konec vertikálního zatemnění
                bit 0 až 4 (EGA) nejnižších 5 bitů čísla videolinky konce zatem.
                bit 0 až 6 (VGA) nejnižších 7 bitů čísla videolinky konce zatem.

    reg.17h   řídicí registr módu
                bit 0: 0= adresování videolinek kompatibilní s CGA (adresový bit
                          0  je nahrazen jako adresový bit 13 - sudých 100 linek
                          je umístěno ve spodních 8 KB paměti, lichých 100 linek
                          je umístěno v horních 8 KB paměti - celkem 16 KB)
                       1= není substituce bitu 0, sekvenční adresování paměti
                bit 1: 0= adresování    videolinek   kompatibilní   s   Hercules
                          (adresový  bit  1  je  nahrazen jako adresový bit 14 -
                          dělení paměti na kvadráty po 16 KB)
                       1= není substituce bitu 1, sekvenční adresování paměti
                bit 2: 0=zvýšení čítače videolinek každý horizont. zpětný běh
                       1=zvýšení čítače videolinek každý 2. horizont. zpětný běh
                         (každá videolinka se opakuje 2x)
                bit 3: 0=zvýšení adresy paměti každý znakový takt
                       1=zvýšení adresy paměti každý druhý znakový takt
                bit 4: 0=povolení/1=blokování výstupu EGA (pouze IBM EGA)
                bit 5: 0=adres. 13 bity (64 K paměti); 1=adres. 15 bity (>64 KB)
                bit 6: 1=bajtové adresování paměti; 0=slovní adresování
                bit 7: 0=zastavení všech říd.signálů (reset); 1=normální provoz

    reg.18h   registr porovnávání linek pro dělenou obrazovku
                - Po  dosažení čísla videolinky zadané v registru porovnávání se
                  nastaví  adresa  ve  videopaměti  na  0. To lze využít např. k
                  rolování jen horní části obrazovky.
--------------------------------------------------------------------------------
3BAh,3DAh - zápis: rozšiřující řídicí registr (pro VGA lze tento registr číst
                   z adresy 3CAh)

            bit 0: rozšiřující řídicí bit FC0 (pouze EGA) 0=LOW, 1=HIGH
            bit 1: rozšiřující řídicí bit FC1 (pouze EGA) 0=LOW, 1=HIGH
            bit 3: volba vertikální synchronizace (pouze VGA)
                        0=normální výstup vertikální synchronizace na monitor
                        1=výstup vert. synchr. na monitor je logickým OR mezi
                          vertikální synchronizací a vertik. uvolněním displeje

          - čtení: stavový registr #1
        +-+-+-+-+-+-+-+-+
        |7 6 5 4 3 2 1 0|
        +++++++++++++++++ bit
             | | | | | +-> 0: zpětný běh (horizontální nebo vertikální)
             | | | | |        0=je mód zobrazení
             | | | | |        1=displej ve zpětném běhu (vert. nebo horiz.)
             | | | | +---> 1: impuls od světelného pera (pouze EGA)
             | | | |          1=přišel impuls od světelného pera (lze přečíst
             | | | |            registry LOW a HIGH polohy světelného pera)
             | | | +-----> 2: tlačítko světelného pera (pouze EGA)
             | | |             1=spínač světelného pera uvolněn (= otevřen)
             | | |             0=spínač světelného pera stisknut (= uzavřen)
             | | +-------> 3: 1=probíhá vertikální zpětný běh, 0=je zobrazení
             | |               (stav 1 může generovat přerušení IRQ 2)
             +-+---------> 4,5: diagnostika (pouze EGA) - čtení stavu dvou
                                z šesti barvových výstupů. Dvojice výstupů
                                se volí bity 4 a 5 registru 12h portu 3C0h.

                      zápis: bit 5   bit 4       stav: bit 5       bit 4
                              0       0              červená       modrá
                              0       1             sek.modrá      zelená
                              1       0            sek. červená  sek. zelená

           Bit  0  je  používán  u  starších typů videoadaptérů k synchronizaci
           operací  čtení  a zápisu do videopaměti (přístup k videopaměti pouze
           během zpětného běhu, aby nevznikalo sněžení obrazovky). Tento bit je
           možné  používat  také  k  synchronizaci na horizontální zpětný běh u
           programů,   používající   přepínání   palet   barev   během  jednoho
           videosnímku.


                  VGA (pohled na zadní panel videokarty)
+-----------------------------------------------------------------------+
|                ENHANCED monochromatický monitor                       |
+-----------------------------------------------------------------------+
|                         +------------\                                |
|                         |      6 o     \                              |
|                         | 1 o      11 o |                             |
|                         |      7 o------+-- návrat analog. monochrom. |
| analog. monochrom. -----+-2 o      12 o-+-- číslicová zem             |
|                         |      8 o      |                             |
|                         | 3 o      13 o-+-- horizontální synchronizace|
|                         |      9 o      |                             |
|                         | 4 o      14 o-+-- vertikální synchronizace  |
|                         |     10 o------+-- číslicová zem             |
|                         | 5 o      15 o |                             |
|                         |              /                              |
|                         +------------/                                |
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
|                     ENHANCED barevný monitor                          |
+-----------------------------------------------------------------------+
|                         +------------\                                |
|                         |      6 o--------- návrat analogové červené  |
|  analogová červená -----+-1 o      11 o |                             |
|                         |      7 o------+-- návrat analogové zelené   |
|  analogová zelená ------+-2 o      12 o |                             |
|                         |      8 o------+-- návrat analogové modré    |
|  analogová modrá -------+-3 o      13 o-+-- horizontální synchronizace|
|                         |      9 o      |                             |
|                         | 4 o      14 o-+-- vertikální synchronizace  |
|                         |     10 o------+-- číslicová zem             |
|                         | 5 o      15 o |                             |
|                         |              /                              |
|                         +------------/                                |
+-----------------------------------------------------------------------+
Piny 11, 12 a 14 jsou použity jako identifikační bity 0 až 2 monitoru.


                   Rozšiřující konektor Mikro Kanál VGA
+------------------------------------+----------------------------------+
|výstup uvolnění video sběrnice A-V1 |B-V1  zem                         |
|datová sběrnice 7              A-V2 |B-V2  datová sběrnice 0           |
|                                    |B-V3  datová sběrnice 1           |
|hodiny DAC                     A-V4 |B-V4  datová sběrnice 2           |
|uvolnění hodin DAC             A-V5 |B-V5  zem                         |
|datová sběrnice 6              A-V6 |B-V6  datová sběrnice 3           |
|zem                            A-V7 |B-V7  datová sběrnice 4           |
|složené zatemnění              A-V8 |B-V8  datová sběrnice 5           |
|horizontální synchronizace     A-V9 |B-V9  zem                         |
|vertikální synchronizace       A-V10|B-V10 výstup uvolnění videosignálu|
+------------------------------------+----------------------------------+

Nastavení počáteční adresy videopaměti se uplatní až po dokončení jednoho
snímku.   Proto   pro   zamezení   blikání  obrazu  při  častém  střídání
videostránek   je  potřeba  po  změně  videostránky  vyčkat  na  snímkový
synchronizační impuls.


--------------------------------------------------------------------------------
                      Videokarta Trident Super VGA
--------------------------------------------------------------------------------

Typy videokaret Trident Super VGA: TVGA 8800, TVGA 8900 a TVGA 9000.

Rozdíly:
--------
TVGA  8800  implicitně  mapuje videopaměť do prostoru A000-BFFF (banka 128 KB).
Může  používat  512 KB videopaměti. Lze dosáhnout rozlišení 1024x768/16 barev a
640x480/256  barev.  Podporuje super fonty - dovolují uložení do videopaměti až
16 KB kódů znaků, každý znak může mít max. 32 bajtů, s podporou matice 16x16.

TVGA  8900  implicitně  mapuje  videopaměť do prostoru A000-AFFF (banka 64 KB).
Může  používat  1  MB  videopaměti. Lze dosáhnout rozlišení 1024x768/16 barev a
1024x768/256 barev. Podporuje emulaci standardů MDA, CGA a Hercules.


Karty  TVGA  mohou  používat 8- nebo 16-bitovou sběrnici a mikrokanál PS/2. Pro
mód  1024x768  je  prokládání  nastaveno spínačem DIP SW3. Propojka J2 povoluje
možnost  automatické  detekce  šířky sběrnice videokartou. Spínač SW5 povoluje,
aby  karta  byla  konfigurována pro rychlé nebo pomalé dekódování adres paměti.
Spínač  SW6  umožňuje  konfigurovat  kartu  pro  8-  nebo  16-bitový  přístup k
videopaměti.  Autodetekce  detekuje  8-  nebo  16-bitovou  sběrnici a nastavuje
příznak v inicializačním registru módu 2 (index 0fh).

Registr hardwarové verze:
    - index 0Bh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 0 až 3: verze čipu (< 3 = 8800, 3 = 8900, 23h = 9000)
      Po  jakémkoliv  zápisu do tohoto registru se nastaví registry řízení módu
      do  režimu staré definice. Čtením se změní příznak registrů mezi starou a
      novou definicí.

Registr řízení módu 2 - stará definice (po zápisu do reg. hardw. verze 0Bh):
    - index 0Dh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 0 až 2: volba emulace 0=VGA, 3=EGA, 5=CGA, MDA, Hercules
          bit 4: 0=zákaz  rozšířené paměti nad 256 KB (paměť je kompatibilní se
                 standardní  VGA,  při  adresování  se  zalamuje  přes 256 KB),
                 1=povolení rozšířené paměti (je stránkování)

Registr řízení módu 2 obsahuje řídicí informace pro hodiny.

Registr řízení módu 1 - stará definice (po zápisu do reg. hardw. verze 0Bh):
    - index 0Eh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 0: adresový bit 17 řadiče displeje (volba 512 KB pro zobrazení)
                 V režimu 1024x768/256 se zobrazí obě části po 512 KB.
          bit 1 až 2: volba banky 256 KB (0 až 3) (pro stránkování 128 KB)
          bit 3: 0=volba 8-bitové datové sběrnice, 1=16-bitová datová sběrnice
    V režimu staré definice je stránkování paměti po 128 KB.

Registr řízení módu 1 - nová definice (po zápisu a čtení z rg.hardw.verze 0Bh):
    - index 0Eh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 0: volba segmentu 64 KB (pro stránkování 64 KB)
          bit 1: volba stránky 128 KB (pro stránkování 64 KB i 128 KB)
          bit 2 až 3: volba banky 256 KB (0 až 3) (pro stránkování 64 KB)
    V  režimu  nové  definice je stránkování paměti po 64 KB. Tento registr lze
    použít  přímo  jako  nejvyšší  4  bity adresy pro volbu paměti 64 KB. Bit 1
    (volba  stránky 128 KB) je pro operace zápisu do paměti invertován. Zápis 0
    do  bitu  1  zvolí  pro  operace  zápisu  do paměti horní stránku 128 KB, 1
    zpřístupní  dolní stránku 128 KB. Pro operace čtení z paměti není tento bit
    invertován.  Při  čtení  z  registru se přečte nastavení pro operace čtení,
    oproti zápisu do registru bude tedy bit 1 invertován.

Inicializační registr módu 2:
    - index 0Fh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 7: 0=volba 16-bitové ROM, 1=volba 8-bitové ROM
          bit 6: 0=zákaz ROM na kartě, 1=povolení ROM na kartě
          bit 5: volba adresování 3xx nebo 2xx
          bit 4: definice sběrnice PS/2
          bit 0 až 3: nastavení přepínačů

Registr testování modulu CRTC:
    - index 1Eh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 7: ovládání bitu 16 adresování videopaměti (pouze 8900)
                 0=zákaz adresování bitem 16 (=standard VGA, způsobí zalamování
                 adresy při zobrazování přes 64 KB), 1=možná adresace bitem 16
          bit 5: bit 16 počáteční adresy zobrazení displeje
          bit 2: 0=není vertikální prokládání, 1=je vertikální prokládání

Registr softwarového programování (pouze 8900):
    - index 1Fh na portu 3C4h, registr lze číst i zapisovat na portu 3C5h
          bit 0 až 1: velikost paměti (lze číst velikost paměti)

Registr povolení adaptéru displeje (PC/AT):
    - port 46E8h, pouze čtení
         bit 3: 0=adaptér VGA je povolen, 1=adaptér VGA je blokován

Registr povolení video podsystému (PS/2):
    - port 3C3h, čtení i zápis
         bit 0: 0=povolena základní deska VGA, 1=zakázána základní deska VGA

Identifikace karty Trident TVGA
-------------------------------
Karta Trident TVGA může být identifikována výskytem invertování bitu 1 registru
módu  1 (index 0Eh portu 3C4h/3C5h - bit volby stránky). Po zápisu hodnoty 1 do
tohoto bitu bude čtena hodnota 0 a opačně.

Verzi  karty Trident TVGA lze určit čtením registru hardwarové verze (index 0Bh
portu  3C4h/3C5h).  Zápisem  do  tohoto  registru  se  nastaví  systém do staré
definice. Je-li údaj zjištěný následujícím čtení registru menší než 3, jedná se
o 8800.

Velikost  paměti  lze  zjistit čtením registru softwarového programování (index
1Fh portu 3C4h/3C5h).


Videomódy karty Trident TVGA
----------------------------
+---------+---------+-----+-----+----+------+-------+-----+----+----+----+
|   Mód   |Graf/Text|Pozic|Řádků|Font|Horiz.|Vertik.|Barev|8800|8900|9000|
+---------+---------+-----+-----+----+------+-------+-----+----+----+----+
| 80 (50h)| textový |  80 |  30 |8x16|  640 |  480  |  16 |  x |  x |    |
| 81 (51h)| textový |  80 |  43 |8x11|  640 |  480  |  16 |  x |  x |    |
| 82 (52h)| textový |  80 |  60 |8x8 |  640 |  480  |  16 |  x |  x |    |
| 83 (53h)| textový | 132 |  25 |8x14| 1056 |  350  |  16 |  x |  x |    |
| 84 (54h)| textový | 132 |  30 |8x16| 1056 |  480  |  16 |  x |  x |    |
| 85 (55h)| textový | 132 |  43 |8x11| 1056 |  473  |  16 |  x |  x |    |
| 86 (56h)| textový | 132 |  60 |8x8 | 1056 |  480  |  16 |  x |  x |    |
| 87 (57h)| textový | 132 |  25 |9x14| 1188 |  350  |  16 |  x |  x |    |
| 88 (58h)| textový | 132 |  30 |9x16| 1188 |  480  |  16 |  x |  x |    |
| 89 (59h)| textový | 132 |  43 |9x11| 1188 |  473  |  16 |  x |  x |    |
| 90 (5Ah)| textový | 132 |  60 |9x8 | 1188 |  480  |  16 |  x |  x |    |
| 91 (5Bh)|grafický | 100 |  75 |8x8 |  800 |  600  |  16 |  x |  x |    |
| 92 (5Ch)|grafický |  80 |  25 |8x16|  640 |  400  | 256 |  x |  x |    |
| 93 (5Dh)|grafický |  80 |  30 |8x16|  640 |  480  | 256 |  x |  x |    |
| 94 (5Eh)|grafický | 100 |  75 |8x8 |  800 |  600  | 256 |  - |  x |    |
| 95 (5Fh)|grafický | 128 |  43 |8x16| 1024 |  768  |  16 |  x |  x |    |
| 97 (61h)|grafický |  96 |  64 |8x16|  768 | 1024  |  16 |  x |  x |    |
| 98 (62h)|grafický | 128 |  48 |8x16| 1024 |  768  | 256 |  - |  x |    |
+---------+---------+-----+-----+----+------+-------+-----+----+----+----+

Adresování paměti
-----------------
Přístup  k  paměti  lze  volit  buď  pomocí  mapování bank 64 KB (nová definice
registrů  řízení  módu) nebo 128 KB (stará definice registrů řízení módu). TVGA
8800 může adresovat 512 KB paměti, TVGA 8900 1 MB paměti.


Nastavení počáteční adresy k zobrazení
--------------------------------------
K zobrazení 1 MB paměti je nutné použít registr řízení módu 1 ve staré definici
a registr testování modulu CRTC.


Návratový kód funkce nastavení módu
-----------------------------------
Po povelu nastavení videomódu (funkce AH=0) se navrací v AH návratový kód:
0 ......... nastavení módu bylo úspěšné
80h ....... chyba - špatné nastavení přepínačů
81h ....... nedostatečná videopaměť
82h ....... krystal 36 MHz nepodporuje mód 8800
    ....... mód nepodporován 8900
83h ....... krystal 40 MHz nepodporuje mód 8800
    ....... mód nepodporován 8900
84h ....... krystal 44.9 MHz nepodporuje mód 8800
    ....... mód nepodporován 8900
85h ....... vadný nebo žádný krystal 8800
86h ....... špatná základna CRTC pro dvojitou obrazovku 8900
87h ....... textový mód nepodporován 8900
```
