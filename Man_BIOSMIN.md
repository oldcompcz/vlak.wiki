```
                              R O M   B I O S
                           (c) Miroslav Němeček

 I N T    0 0 H (INT 0; 0:0000H)  - dělení nulou

 I N T    0 1 H (INT 1; 0:0004H)  - krok programu

 I N T    0 2 H (INT 2; 0:0008H)  - nemaskovatelné přerušení (NMI)

 I N T    0 3 H (INT 3; 0:000CH)  - bod přerušení laděného programu

 I N T    0 4 H (INT 4; 0:0010H)  - přetečení (INTO)

 I N T    0 5 H (INT 5; 0:0014H)  - tisk obsahu obrazovky <Print Screen>
     - nastavuje stavový kód na paměťové lokaci 0:0500H.

 I N T    0 6 H (INT 6; 0:0018H)  - rezervováno

 I N T    0 7 H (INT 7; 0:001CH)  - rezervováno

 I N T    0 8 H (INT 8; 0:0020H)  - systémové hodiny (IRQ 0 - 18.2x/sek)

 I N T    0 9 H (INT 9; 0:0024H)  - přerušení od klávesnice (IRQ 1)
    - kód klávesy do 32-bajtového bufferu na adresách 0:041EH až 0:043DH.
      ASCII  kód  klávesy a orientační kód klávesy jsou umístěny do bufferu
      na   pozici  adresovanou  ukazatelem  fronty  klávesnicového  bufferu
      0:041CH  (ASCII kód na nižší adrese, orientační kód na vyšší adrese).
    - Pokud  jsou  stisknuty  nebo  uvolněny  klávesy  <Ctrl>,  <Alt>  nebo
      <Shift>, jsou nastaveny patřičným způsobem registr přesmykačů 0:0417H
      a rozšířený registr přesmykačů 0:0418H.
+------------------------+----------+---------+---------+--------+
|       klávesa          | normálně |  SHIFT  |  CTRL   |   ALT  |
+------------------------+----------+---------+---------+--------+
|          Esc           |   011BH  |  011BH  |  011BH  |  01F0H |
|          1 !           |   0231H  |  0221H  |    -    |  7800H |
|          2 @           |   0332H  |  0340H  |  0300H  |  7900H |
|          3 #           |   0433H  |  0423H  |    -    |  7A00H |
|          4 $           |   0534H  |  0524H  |    -    |  7B00H |
|          5 %           |   0635H  |  0625H  |    -    |  7C00H |
|          6 ^           |   0736H  |  075EH  |  071EH  |  7D00H |
|          7 &           |   0837H  |  0826H  |    -    |  7E00H |
|          8 *           |   0938H  |  092AH  |    -    |  7F00H |
|          9 (           |   0A39H  |  0A28H  |    -    |  8000H |
|          0 )           |   0B30H  |  0B29H  |    -    |  8100H |
|          - _           |   0C2DH  |  0C5FH  |  0C1FH  |  8200H |
|          = +           |   0D3DH  |  0D2BH  |    -    |  8300H |
|        Back Space      |   0E08H  |  0E08H  |  0E7FH  |  0EF0H |
|          Tab           |   0F09H  |  0F00H  |  9400H  |  A500H |
|           Q            |   1071H  |  1051H  |  1011H  |  1000H |
|           W            |   1177H  |  1157H  |  1117H  |  1100H |
|           E            |   1265H  |  1245H  |  1205H  |  1200H |
|           R            |   1372H  |  1352H  |  1312H  |  1300H |
|           T            |   1474H  |  1454H  |  1414H  |  1400H |
|           Y            |   1579H  |  1559H  |  1519H  |  1500H |
|           U            |   1675H  |  1655H  |  1615H  |  1600H |
|           I            |   1769H  |  1749H  |  1709H  |  1700H |
|           O            |   186FH  |  184FH  |  180FH  |  1800H |
|           P            |   1970H  |  1950H  |  1910H  |  1900H |
|          [ {           |   1A5BH  |  1A7BH  |  1A1BH  |  1AF0H |
|          ] }           |   1B5DH  |  1B7DH  |  1B1DH  |  1BF0H |
|         Enter          |   1C0DH  |  1C0DH  |  1C0AH  |  1CF0H |
|           A            |   1E61H  |  1E41H  |  1E01H  |  1E00H |
|           S            |   1F73H  |  1F53H  |  1F13H  |  1F00H |
|           D            |   2064H  |  2044H  |  2004H  |  2000H |
|           F            |   2166H  |  2146H  |  2106H  |  2100H |
|           G            |   2267H  |  2247H  |  2207H  |  2200H |
|           H            |   2368H  |  2348H  |  2308H  |  2300H |
|           J            |   246AH  |  244AH  |  240AH  |  2400H |
|           K            |   256BH  |  254BH  |  250BH  |  2500H |
|           L            |   266CH  |  264CH  |  260CH  |  2600H |
|          ; :           |   273BH  |  273AH  |    -    |  27F0H |
|          ' "           |   2827H  |  2822H  |    -    |  28F0H |
|          ` ~           |   2960H  |  297EH  |    -    |  29F0H |
|          \ |           |   2B5CH  |  2B7CH  |  2B1CH  |  2BF0H |
|           Z            |   2C7AH  |  2C5AH  |  2C1AH  |  2C00H |
|           X            |   2D78H  |  2D58H  |  2D18H  |  2D00H |
|           C            |   2E63H  |  2E43H  |  2E03H  |  2E00H |
|           V            |   2F76H  |  2F56H  |  2F16H  |  2F00H |
|           B            |   3062H  |  3042H  |  3002H  |  3000H |
|           N            |   316EH  |  314EH  |  310EH  |  3100H |
|           M            |   326DH  |  324DH  |  320DH  |  3200H |
|          , <           |   332CH  |  333CH  |    -    |  33F0H |
|          . >           |   342EH  |  343EH  |    -    |  34F0H |
|          / ?           |   352FH  |  353FH  |    -    |  35F0H |
|      Print Screen      |     -    |    -    |  7200H  |    -   |
|          [*]           |   372AH  |  372AH  |  9600H  |  37F0H |
|        mezerník        |   3920H  |  3920H  |  3920H  |  3920H |
|          F1            |   3B00H  |  5400H  |  5E00H  |  6800H |
|          F2            |   3C00H  |  5500H  |  5F00H  |  6900H |
|          F3            |   3D00H  |  5600H  |  6000H  |  6A00H |
|          F4            |   3E00H  |  5700H  |  6100H  |  6B00H |
|          F5            |   3F00H  |  5800H  |  6200H  |  6C00H |
|          F6            |   4000H  |  5900H  |  6300H  |  6D00H |
|          F7            |   4100H  |  5A00H  |  6400H  |  6E00H |
|          F8            |   4200H  |  5B00H  |  6500H  |  6F00H |
|          F9            |   4300H  |  5C00H  |  6600H  |  7000H |
|          F10           |   4400H  |  5D00H  |  6700H  |  7100H |
|          [7]           |   4737H  |  4700H  |  7700H  |    -   |
|         Home           |   47E0H  |  47E0H  |  77E0H  |  9700H |
|          [8]           |   4838H  |  4800H  |  8D00H  |    -   |
|     kurzor nahoru      |   48E0H  |  48E0H  |  8DE0H  |  9800H |
|          [9]           |   4939H  |  4900H  |  8400H  |    -   |
|       Page Up          |   49E0H  |  49E0H  |  84E0H  |  9900H |
|          [-]           |   4A2DH  |  4A2DH  |  8E00H  |  4AF0H |
|          [4]           |   4B34H  |  4B00H  |  7300H  |    -   |
|      kurzor vlevo      |   4BE0H  |  4BE0H  |  73E0H  |  9B00H |
|          [5]           |   4C35H  |  4CF0H  |  8F00H  |    -   |
|          [6]           |   4D36H  |  4D00H  |  7400H  |    -   |
|      kurzor vpravo     |   4DE0H  |  4DE0H  |  74E0H  |  9D00H |
|          [+]           |   4E2BH  |  4E2BH  |  9000H  |  4EF0H |
|          [1]           |   4F31H  |  4F00H  |  7500H  |    -   |
|          End           |   4FE0H  |  4FE0H  |  75E0H  |  9F00H |
|          [2]           |   5032H  |  5000H  |  9100H  |    -   |
|      kurzor dolů       |   50E0H  |  50E0H  |  91E0H  |  A000H |
|          [3]           |   5133H  |  5100H  |  7600H  |    -   |
|       Page Down        |   51E0H  |  51E0H  |  76E0H  |  A100H |
|          [0]           |   5230H  |  5200H  |  9200H  |    -   |
|        Insert          |   52E0H  |  52E0H  |  92E0H  |  A200H |
|          [.]           |   532EH  |  5300H  |  9300H  |    -   |
|        Delete          |   53E0H  |  53E0H  |  93E0H  |  A300H |
|          F11           |   8500H  |  8700H  |  8900H  |  8B00H |
|          F12           |   8600H  |  8800H  |  8A00H  |  8C00H |
+------------------------+----------+---------+---------+--------+

 I N T    0 A H (INT 10; 0:0028H) - přerušení při zpětném běhu EGA (IRQ 2)

 I N T    0 B H (INT 11; 0:002CH) - přerušení od sér. portu COM2 (IRQ 3)

 I N T    0 C H (INT 12; 0:0030H) - přerušení od sér. portu COM1 (IRQ 4)

 I N T    0 D H (INT 13; 0:0034H) - přerušení od řadiče winch. XT (IRQ 5)
    Současně též přerušení od tiskárny LPT2 (IRQ 5).

 I N T    0 E H (INT 14; 0:0038H) - přerušení od řadiče floppy (IRQ 6)

 I N T    0 F H (INT 15; 0:003CH) - přerušení od tiskárny LPT1 (IRQ 7)

 I N T    1 0 H (INT 16; 0:0040H) - obsluha displeje


 I N T    1 0 H / 0 0 H (AH = 0)  - nastavení videomódu
    Vstup:    AH = 00H
              AL = videomód
+---------+----------+-------------+------------------+----------+--------+
|   Mód   |   Typ    |  Rozlišení  |  Grafická karta  |   Barvy  | Adresa |
|         |          |             |                  |          |bufferu |
+---+-----+----------+-------------+------------------+----------+--------+
| 0 | 00H |    text  |   40 x 25   |všechny kromě MDA | 16 šedé  | B8000H |
| 1 | 01H |    text  |   40 x 25   |všechny kromě MDA | 16 f/8 b | B8000H |
| 2 | 02H |    text  |   80 x 25   |všechny kromě MDA | 16 šedé  | B8000H |
| 3 | 03H |    text  |   80 x 25   |všechny kromě MDA | 16 f/8 b | B8000H |
| 4 | 04H |  grafika |  320 x 200  |všechny kromě MDA |     4    | B8000H |
| 5 | 05H |  grafika |  320 x 200  |všechny kromě MDA |  4 šedé  | B8000H |
| 6 | 06H |  grafika |  640 x 200  |všechny kromě MDA |     2    | B8000H |
| 7 | 07H |    text  |   80 x 25   |    MDA, EGA      |    č/b   | B0000H |
| 8 | 08H |  grafika |  160 x 200  |      PCjr        |    16    | B0000H |
| 9 | 09H |  grafika |  320 x 200  |      PCjr        |    16    | B0000H |
|10 | 0AH |  grafika |  640 x 200  |      PCjr        |     4    | B0000H |
|11 | 0BH |rezerováno|(interní EGA)|                  |          |        |
|12 | 0CH |rezerováno|(interní EGA)|                  |          |        |
|13 | 0DH |  grafika |  320 x 200  |      EGA         |    16    | A0000H |
|14 | 0EH |  grafika |  640 x 200  |      EGA         |    16    | A0000H |
|15 | 0FH |  grafika |  640 x 350  |      EGA         |    č/b   | A0000H |
|16 | 10H |  grafika |  640 x 350  |      EGA         |    16    | A0000H |
+---+-----+----------+-------------+------------------+----------+--------+

 I N T    1 0 H / 0 1 H (AH = 1)  - nastavení velikosti kurzoru
    Vstup:    AH = 01H
              CH = počáteční linka kurzoru (bity 4 až 0 = 0 až 31)
              CL = konečná linka kurzoru (bity 4 až 0 = 0 až 31)

 I N T    1 0 H / 0 2 H (AH = 2)  - nastavení pozice kurzoru
    Vstup:    AH = 02H
              BH = číslo stránky displeje
              DH = řádek
              DL = pozice

 I N T    1 0 H / 0 3 H (AH = 3)  - čtení pozice kurzoru a jeho velikosti
    Vstup:    AH = 03H
              BH = číslo stránky displeje
    Výstup:   CH = počáteční linka kurzoru
              CL = konečná linka kurzoru
              DH = řádek
              DL = pozice

 I N T    1 0 H / 0 4 H (AH = 4)  - čtení pozice světelného pera
    Vstup:    AH = 04H
    Výstup:   AH = stav (0=neaktivní, 1=aktivní)
              BX = číslo sloupce bodu (0 - 639)
              CH = číslo řádku bodu (0 - 199)
              CX = číslo řádku bodu pro videomódy 0FH - 10H (0 - nnn)
              DH = číslo řádku znaku (0 - 24)
              DL = číslo pozice znaku (0 - 39 nebo 0 - 79)

 I N T    1 0 H / 0 5 H (AH = 5)  - nastavení aktivní stránky displeje
    Vstup:    AH = 05H
              AL = číslo stránky displeje

 I N T    1 0 H / 0 6 H (AH = 6) - rolování okna nahoru
    Vstup:    AH = 06H
              AL = počet řádek k rolování (pokud = 0, vymaže se celé okno)
              BH = atribut barev pro nově vzniklé prázdné řádky
              CH = číslo řádku horního levého rohu okna (horní okraj)
              CL = číslo pozice levého horního rohu okna (levý okraj)
              DH = číslo řádku spodního pravého rohu okna (dolní okraj)
              DL = číslo pozice pravého spodního rohu okna (pravý okraj)


 I N T    1 0 H / 0 7 H (AH = 7)  - rolování okna dolů
    Vstup:    AH = 07H
              AL = počet řádek k rolování (pokud = 0, vymaže se celé okno)
              BH = atribut barev pro nově vzniklé prázdné řádky
              CH = číslo řádku horního levého rohu okna (horní okraj)
              CL = číslo pozice levého horního rohu okna (levý okraj)
              DH = číslo řádku spodního pravého rohu okna (dolní okraj)
              DL = číslo pozice pravého spodního rohu okna (pravý okraj)

 I N T    1 0 H / 0 8 H (AH = 8)  - čtení znaku a atributu z pozice kurzoru
    Vstup:    AH = 08H
              BH = číslo stránky displeje (pouze pro textové módy)
    Výstup:   AX = atributy znaku (pouze v textovém módu)
              AL = ASCII hodnota znaku

 I N T    1 0 H / 0 9 H (AH = 9)  - zápis znaku a atributu na poz. kurzoru
    Vstup:    AH = 09H
              AL = ASCII hodnota znaku
              BH = číslo stránky displeje (pouze v textovém módu)
              BL = atributy/barva
              CX = počet zápisů znaku (kolikrát je zapsán)

 I N T    1 0 H / 0 A H (AH = 10)  - zápis znaku na pozici kurzoru
    Vstup:    AH = 0AH
              AL = ASCII hodnota znaku
              BH = číslo stránky displeje (pouze v textovém módu)
              CX = počet zápisů znaku (kolikrát je zapsán)

 I N T    1 0 H / 0 B H (AH = 11) - nastavení palety barev
    Vstup:    AH = 0BH
              BH = identifikátor palety barev (0 nebo 1 - viz níže)
              BL = barva   nebo   hodnota   palety,   která   bude  použita
                   súidentifikátorem palety barev (0 až 31)

    Pokud je identifikátor palety barev (BH) = 0 :
    - nastavení barev pozadí pro grafický mód 320 x 200
    - nastavení barvy okolí (borderu) pro textové módy
    - nastavení barvy popředí pro grafický mód 640 x 200

    Pokud je identifikátor palety barev (BH) = 1 :
    - nastavení palety pro grafický mód 320 x 200.
    Hodnota v BL určuje, která kombinace palety bude použita:
                   Paleta 0 (BL = 0):
   +---------------------------+-----------------------------------------+
   |        Hodnota bodu       |                 barva                   |
   +---------------------------+-----------------------------------------+
   |              0            |  současně nastavená barva pozadí        |
   |              1            |  zelená                                 |
   |              2            |  červená                                |
   |              3            |  hnědá                                  |
   +---------------------------+-----------------------------------------+
                   Paleta 1 (BL = 1):
   +---------------------------+-----------------------------------------+
   |        Hodnota bodu       |                 barva                   |
   +---------------------------+-----------------------------------------+
   |              0            |  současně nastavená barva pozadí        |
   |              1            |  tyrkysová (modrozelená)                |
   |              2            |  purpurová (fialová)                    |
   |              3            |  bílá                                   |
   +---------------------------+-----------------------------------------+

 I N T    1 0 H / 0 C H (AH = 12) - zápis bodu
    Vstup:    AH = 0CH
              AL = barva bodu
              CX = horizontální pozice bodu
              DX = vertikální pozice bodu
              BH = číslo  stránky  displeje (pouze grafické módy s více než
                   1ústránkou)

 I N T    1 0 H / 0 D H (AH = 13) - čtení bodu
    Vstup:    AH = 0DH
              CX = horizontální pozice bodu
              DX = vertikální pozice bodu
              BH = číslo  stránky  displeje (pouze grafické módy s více než
                   1ústránkou)
    Výstup:   AL = barva bodu

 I N T    1 0 H / 0 E H (AH = 14) - zápis znaku v telegrafním (TTY) módu
    Vstup:    AH = 0EH
              AL = zapisovaný znak
              BL = barva popředí (pouze grafické módy)
              BH = číslo stránky displeje (pouze textové módy)

 I N T    1 0 H / 0 F H (AH = 15) - dotaz na současně nastavený videomód
    Vstup:    AH = 0FH
    Výstup:   AL = videomód
              AH = počet pozic znaků na řádek
              BH = číslo aktivně zobrazené stránky displeje

 I N T    1 0 H / 1 0 H (AH = 16) - nastavení registrů palet (PCjr, EGA)
    Vstup:    AH = 10H
              AL = podslužba:
                   00H - nastavení paletového registru
                         BL = paletový registr
                         BH = hodnota pro nové nastavení
                               bit 7 - rezervováno
                               bit 6 - rezervováno
                               bit 5 - sekundární červená
                               bit 4 - sekundární zelená
                               bit 3 - sekundární modrá
                               bit 2 - červená
                               bit 1 - zelená
                               bit 0 - modrá
                   01H - nastavení registru barvy okolí (borderu)
                         BH = nová hodnota k nastavení
                   02H - nastavení paletových registrů a registru okolí
                         ES:DX = ukazatel na tabulku barev
                                  (poslední bajt je border)
                   03H - význam bitu intenzita/blikání
                         BL = 0    - zvýšená intenzita podkladu
                         BL = 1    - blikající text

 I N T    1 0 H / 1 1 H (AH = 17) - generátor znaků (EGA)
    Vstup:    AH = 11H
              AL = podslužba
                   00H - načtení uživatelských fontů (textový mód)
                             ES:BP = ukazatel na tabulku fontů
                             CX = počet znaků
                             DX = offset tabulky znaků
                             BL = blok fontu (0-3)
                             BH = bajtů na znak
                   01H - načtení znakového fontu 8 x 14 (monochromní)
                             BL = blok fontu (0-3)
                   02H - načtení dvoubodového fontu 8 x 8 (textové módy)
                             BL = blok fontu (0-3)
                   03H - nastavení specifikovaného bloku (textové módy)
                             BL = bity 3, 2: výběr  bloku (0-3), který bude
                                             použit  při  nastavení  bitu 3
                                             atributu naú1
                                  bity 1, 0: výběr  bloku (0-3), který bude
                                             použit  při  nastavení  bitu 3
                                             atributu na 0
                   10H - načtení uživatelských textových fontů (text. módy)
                             ES:BP = ukazatel na tabulku fontů
                             CX = počet znaků
                             DX = ofset tabulky znaků
                             BL = blok fontu (0-3)
                             BH = bajtů na znak
                   11H - načtení znakového fontu 8 x 14 (monochromní,text)
                             BL = blok fontu (0-3)
                   12H - načtení dvoubodového fontu 8 x 8 (textové módy)
                             BL = blok fontu (0-3)
                   20H - načtení uživatelských fontů znaků 8 x 8 (graf. m.)
                             ES:BP = ukazatel  na  uživatelskou tabulku pro
                                     grafické  znaky  128-255.  INT  1FH je
                                     nastaven na tento ukazatel.
                   21H - načtení uživatelských fontů znaků (grafické módy)
                             ES:BP = ukazatel  na  uživatelskou tabulku pro
                                     grafické znaky 0-255.
                             CX = bajtů na znak
                             BL = počet řádků znaku
                                  00H = DL obsahuje počet řádků (1 až 32)
                                  01H = 14 (0EH) řádků
                                  02H = 25 (19H) řádků
                                  03H = 43 (2BH) řádků
                   22H - načtení znakových fontů ROM 8 x 14 (grafické módy)
                             BL = počet řádků (stejné jako podslužba 21H)
                   23H - načtení dvoubodových znakových fontů ROM 8 x 8
                             (grafické módy)
                             BL = počet řádků (stejné jako podslužba 21H)
                   30H - navrátí informace o nastavení fontů
                             BH = navrátí typ ukazatele fontů
                                  00H = současný ukazatel je INT 1FH
                                  01H = současný ukazatel je INT 44H
                                  02H = ukazatel fontu ROM 8 x 14
                                  03H = ukazatel dvoubodového fontu ROM 8x8
                                  04H = ukazatel   dvoubodového  fontu  ROM
                                        8úxú8 (vrchol)
                                  05H = ukazatel  na  alternativní ROM text
                                        9úxú14
    Výstup:   (pouze podslužba 30H - návart informací o fontech)
              ES:BP = ukazatel na tabulku specifikovanou v BH
              CX = počet linek na znak
              DL = počet řádků

 I N T    1 0 H / 1 2 H (AH = 18) - alternativní nastavení (EGA)
    Vstup:    AH = 12H
              BL = podslužba:
                   10H - navrátí informace o EGA
                   20H - zvolí alternativní rutinu pro tisk obrazovky EGA
    Výstup:   (pouze pro podslužbu 10H):
              BH = mód displeje
                   00H - barevný mód (adresový rozsah 3DxH)
                   01H - monochromatický mód (adresový rozsah 3BxH)
              BL = paměť EGA
                   00H - 64K
                   01H - 128K
                   02H - 192K
                   03H - 256K
              CH = bity adaptéru
                   +------------------------+-----------------+
                   | 7  6  5  4  3  2  1  0 |  význam         |
                   +------------------------+-----------------+
                   | *  *  *  *  .  .  .  . |  nepoužito      |
                   | .  .  .  .  *  *  .  . |  rezervováno    |
                   | .  .  .  .  .  .  *  . |  FEAT1 (pin 17) |
                   | .  .  .  .  .  .  .  * |  FEAT0 (pin 19) |
                   +------------------------+-----------------+
              CL = nastavení přepínačů

 I N T    1 0 H / 1 3 H (AH = 19) - zápis řetězce znaků (některé počítače)
    Vstup:    AH = 13H
              AL = podslužba (0-3)
                   00H: Přiřaz. atributu v BL všem znakům; neukládat kurzor
                   01H: Přiřazení atributu v BL všem znakům; uložit kurzor
                   02H: Jsou použity atributy v řetězci; kurzor není uložen
                   03H: Jsou použity atributy v řetězci; kurzor je uložen
              BH = číslo stránky displeje
              BL = atributy (podslužba 0 a 1)
              CX = délka řetězce
              DH = řádek, na který bude řetězec zapsán
              DL = pozice, na kterou bude řetězec zapsán
              ES:BP = ukazatel na řetězec k zápisu

 I N T    1 0 H / 1 4 H (AH = 20) - ovladač LCD (konvertabilní PC)
    Vstup:    AH = 14H
              AL = podslužba
                   00H - načtení uživatelem specifikovaných fontů
                        ES:DI = ukazatel na první font tabulky fontů
                        CX = počet znaků k uložení (1 - 256)
                        DX = ofset znaků v bufferu fontů RAM
                        BL = čtený blok fontů
                             00H - hlavní font (blok 0)
                             01H - alternativní font (blok 1)
                        BH = bajtů na znak (1 - 255)
                   01H - načtení systémového bloku fontů z ROM
                        BL = čtený blok fontů
                             00H - hlavní font (blok 0)
                             01H - alternativní font (blok 1)
                   02H - mapování atributu zvýšeného jasu LCD
                        BL = schéma mapování
                             00H - ignorování atributu zvýšeného jasu
                             01H - mapování atributu na inverzní video
                             02H - mapování atributu na podtržení
                             03H - mapování atributu na alternativní font

 I N T    1 0 H / 1 5 H (AH = 21) - navrácení fyzic. charakterist. displeje
    Vstup:    AH = 15H
    Výstup:   AX = typ alternativního adaptéru displeje
                   00H   - není alternativní adaptér
                   5140H - LCD
                   5153H - CGA displej
                   5151H - Monochromní typ displeje
              ES:DI = ukazatel ma 7-mi slovní tabulku adaptéru displeje
                    slovo 1 - číslo modelu displeje
                    slovo 2 - vertikální rozlišení na metr
                    slovo 3 - horizontální rozlišení na metr
                    slovo 4 - celkový počet bodů vertikálně
                    slovo 5 - celkový počet bodů horizontálně
                    slovo 6 - výška bodu v mikrometrech (vertikální směr)
                    slovo 7 - šířka bodu v mikrometrech (horizontální směr)
    +-------+-------------+-----------+-----------+-------------------+
    | slovo | monochromní |    CGA    | LCD (EGA) | LCD (monochromní) |
    +-------+-------------+-----------+-----------+-------------------+
    |   1   |   5151H     |   5153H   |   5140H   |      5140H        |
    |   2   |     0       |   0498H   |   08E1H   |        0          |
    |   3   |     0       |   0A15H   |   0987H   |        0          |
    |   4   |     0       |   00C8H   |   00C8H   |        0          |
    |   5   |     0       |   0280H   |   0280H   |        0          |
    |   6   |     0       |   0352H   |   0172H   |        0          |
    |   7   |     0       |   0184H   |   0172H   |        0          |
    +-------+-------------+-----------+-----------+-------------------+

 I N T    1 1 H (INT 17; 0:0044H) - čtení tabulky vybavení
         Kód vybavení (AX) (hodnota jako v 0:0410H):
+----------------+-----------------+--------------------------------------+
|F E D C B A 9 8 | 7 6 5 4 3 2 1 0 |                význam                |
+----------------+-----------------+--------------------------------------+
|* * . . . . . . | . . . . . . . . | počet nainstalovaných tiskáren       |
|. . * . . . . . | . . . . . . . . | instalován vnitřní modem             |
|. . . * . . . . | . . . . . . . . | instalován herní adaptér (pro PCjr=1)|
|. . . . * * * . | . . . . . . . . | počet sériových portů RS-232         |
|. . . . . . . * | . . . . . . . . | rezervováno                          |
|. . . . . . . . | * * . . . . . . | počet disketových mechanik - 1       |
|. . . . . . . . | . . * * . . . . | inicializační videomód               |
|. . . . . . . . | . . . . * . . . | rezervováno                          |
|. . . . . . . . | . . . . . * . . | rezervováno                          |
|. . . . . . . . | . . . . . . * . | instalován matematický koprocesor    |
|. . . . . . . . | . . . . . . . * | 1=diskety přítomny; 0=není žádný disk|
+----------------+-----------------+--------------------------------------+
                  Inicializační videomód (bity 4,5):
              +-------------+-------------------------+
              |   hodnota   |         význam          |
              +-------------+-------------------------+
              |     00      |  rezervováno            |
              |     01      |  40 x 25 barevný        |
              |     10      |  80 x 25 barevný        |
              |     11      |  80 x 25 monochromní    |
              +-------------+-------------------------+

 I N T    1 2 H (INT 18; 0:0048H) - hlášení o velikosti paměti
    - AX = počet 1K bloků paměti v systému (až po 640K) - jako 0:0413H.



 I N T    1 3 H (INT 19; 0:004CH) - diskové vstupně/výstupní operace

 I N T    1 3 H / 0 0 H (AH = 0)  - reset pevného disku/disketového systému
    Vstup:    AH = 00H
              DL = číslo disku (mechaniky)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě, nulován v opačném případě

 I N T    1 3 H / 0 1 H (AH = 1)  - získání systémového stavu disku
    Vstup:    AH = 01H
              DL = číslo disku
    Výstup:   AH = statut operace
              CF = nastaven při chybě, v ostatních případech nulován
      +------+---------------------------------------------------------+
      | AH   |      Význam                                             |
      +------+---------------------------------------------------------+
      | FFH  |   smysl operace chybný                                  |
      | E0H  |   chyba stavu                                           |
      | CCH  |   chyba zápisu                                          |
      | BBH  |   nedefinovatelná chyba                                 |
      | AAH  |   disk není připraven                                   |
      | 80H  |   time-out                                              |
      | 40H  |   chyba vystavení                                       |
      | 20H  |   chyba řadiče                                          |
      | 11H  |   korekce chybných dat pomocí ECC                       |
      | 10H  |   chyba dat ECC (CRC)                                   |
      | 0FH  |   úroveň rozlišení DMA mimo rozsah                      |
      | 0EH  |   detekována adresová značka řídících dat               |
      | 0DH  |   neplatný počet sektorů ve formátu                     |
      | 0CH  |   typ média nenalezen                                   |
      | 0BH  |   nalezena vadná stopa                                  |
      | 0AH  |   detekováno vadné návěští sektoru                      |
      | 09H  |   přístup k DMA překročil hranici 64K                   |
      | 08H  |   přetečení DMA                                         |
      | 07H  |   chyba aktivity diskových parametrů                    |
      | 06H  |   vedení pro výměnu diskety aktivní                     |
      | 05H  |   chyba resetování disku                                |
      | 04H  |   sektor nenalezen                                      |
      | 03H  |   pokus o zápis na disk chránění proti zápisu           |
      | 02H  |   adresová značka nenalezena                            |
      | 01H  |   neplatný povel                                        |
      | 00H  |   žádná chyba                                           |
      +------+---------------------------------------------------------+
       Statut   nejposlednější  disketové  operace  lze  nalést  na  adrese
       0:0441H.  Statut  nejposlednější  operace pevného disku je na adrese
       0:0474H.




 I N T    1 3 H / 0 2 H (AH = 2)  - čtení sektorů do paměti
    Vstup:    AH = 02H
              AL = počet sektorů ke čtení
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku
              ES:BX = adresa bufferu paměti
    Výstup:   AH = statut operace (viz služba 01H)
              AL = počet přečtených sektorů
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 3 H (AH = 3)  - zápis sektorů z paměti na disk
    Vstup:    AH = 03H
              AL = počet sektorů k zápisu
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku
              ES:BX = adresa bufferu paměti
    Výstup:   AH = statut operace (viz služba 01H)
              AL = počet zapsaných sektorů
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 4 H (AH = 4)  - verifikace sektorů
    Vstup:    AH = 04H
              AL = počet sektorů k verifikaci
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku
              ES:BX = adresa bufferu paměti
    Výstup:   AH = statut operace (viz služba 01H)
              AL = počet verifikovaných sektorů
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 5 H (AH = 5)  - formátování stopy
    Vstup:    AH = 05H
              AL = počet sektorů k formátování (disketa) nebo vkládání (XT)
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku
              ES:BX = ukazatel na tabulku adresového pole
              Diskety:  ES:BX - výpis adresových značek pro každý sektor na
                        stopě,  která  má  být  formátována. Každá adresová
                        značka  se  skládá  ze 4 bajtů.
                           bajt 1 - číslo válce (C)
                           bajt 2 - číslo hlavy (H)
                           bajt 3 - číslo sektoru nebo záznamu (R)
                           bajt 4 - velikost sektoru (N)
                                     0 - 128 bajtů na sektor
                                     1 - 256 bajtů na sektor
                                     2 - 512 bajtů na sektor
                                     3 - 1024 bajtů na sektor
              Pevný disk: ES:BX - tabulka adres. Buffer musí být dlouhý 512
                          bajtů.  Prvních  2*(počet sektorů na stopu) bajtů
                          obsahuje informace pro každý sektor na stopě. Pro
                          každý  sektor  jsou  v tabulce přiděleny 2 bajty.
                          Tyto 2 bajty jsou definovány následujícně:
                           bajt 1 - stav formátovaného sektoru (F)
                                     00H - dobrý sektor
                                     80H - vadný sektor
                           bajt 2 - číslo sektoru (N)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě, jinak vynulován



 I N T    1 3 H / 0 6 H (AH = 6)  - formát. stopy, označení vadných sektorů
    Vstup:    AH = 06H
              AL = hodnota faktoru vkládání (viz služba 05H)
              CH = číslo válce (10-bitová hodnota; vyšší 2 bity jsou v CL)
              DH = číslo hlavy
              DL = číslo mechaniky (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 7 H (AH = 7)  - formátování disku od zadané stopy
    Vstup:    AH = 07H
              AL = hodnota faktoru vkládání (viz služba 05H)
              CH = číslo válce (10-bitová hodnota; vyšší 2 bity jsou v CL)
              DL = číslo mechaniky (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 8 H (AH = 8)  - získání aktuálních diskových parametrů
    Vstup:    AH = 08H
              DL = číslo disku
    Výstup:   CH = maximální  hodnota pro válce (10-bitová hodnota; vyšší 2
                   bity jsou v CL)
              CL = maximální hodnota pro sektor
              DH = maximální hodnota pro hlavy
    Pro pevné disky:
              AH = statut operace (viz služba 01H)
              DL = počet pevných disků
              CF = nastaven při chybě; jinak nulován
    Pro diskety:
              AX = 0
              BL = bity 7 až 4 = 0
                   bity 3 až 0 - platný typ disku v CMOS (viz níže)
              BH = 0
              DL = počet disket
              ES:DI = ukazatel  na  11-bitovou  tabulku parametrů disketové
                      mechaniky
           Platné typy disketových mechanik v CMOS:
           +-----------------+--------------------------------+
           |  BL (bity 3-0)  |             Význam             |
           +-----------------+--------------------------------+
           |       00H       |    neznámý typ mechaniky       |
           |       01H       |    360K, 5.25 palců, 40 stop   |
           |       02H       |    1.2M, 5.25 palců, 80 stop   |
           |       03H       |    720K, 3.5 palců, 80 stop    |
           +-----------------+--------------------------------+

 I N T    1 3 H / 0 9 H (AH = 9)  - inicializace tabulky pevného disku
    Vstup:    AH = 09H
              DL = číslo disku (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě; jinak nulován

 I N T    1 3 H / 0 A H (AH = 10) - dlouhé čtení
    Vstup:    AH = 0AH
              AL = počet sektorů ke čtení (1-127)
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku (bit 7 musí být nastaven)
              ES:BX = adresa bufferu paměti
    Výstup:   AH = statut operace (viz služba 01H)
              AL = počet přečtených sektorů
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 B H (AH = 11) - dlouhý zápis
    Vstup:    AH = 0BH
              AL = počet sektorů k zápisu (1-127)
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              CL = počáteční číslo sektoru
              DH = číslo hlavy
              DL = číslo disku (bit 7 musí být nastaven)
              ES:BX = adresa bufferu paměti
    Výstup:   AH = statut operace (viz služba 01H)
              AL = počet zapsaných sektorů
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 C H (AH = 12) - nastavení na válec
    Vstup:    AH = 0CH
              CH = číslo válce (10 bitová hodnota; horní 2 bity jsou v CL)
              DH = číslo hlavy
              DL = číslo disku (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz služba 01H)
              CF = nastaven při chybě, jinak vynulován

 I N T    1 3 H / 0 D H (AH = 13) - alternativní reset disku
    Vstup:    AH = 0DH
              DL = číslo disku (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz službu 01H)
              CF = nastaven při chybě, jinak nulován

 I N T    1 3 H / 0 E H (AH = 14) - rezervováno pro diagnost. (pevný disk)

 I N T    1 3 H / 0 F H (AH = 15) - rezervováno pro diagnost. (pevný disk)

 I N T    1 3 H / 1 0 H (AH = 16) - test na připravenost disku
    Vstup:    AH = 10H
              DL = číslo disku (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz službu 01H)
              CF = nastaven při chybě, jinak nulován

 I N T    1 3 H / 1 1 H (AH = 17) - překalibrování diskového driveru
    Vstup:    AH = 11H
              DL = číslo disku (bit 7 musí být nastaven)
    Výstup:   AH = statut operace (viz službu 01H)
              CF = nastaven při chybě, jinak nulován

 I N T    1 3 H / 1 2 H (AH = 18) - rezervováno pro diagnostiku

 I N T    1 3 H / 1 3 H (AH = 19) - rezervováno pro diagnostiku

 I N T    1 3 H / 1 4 H (AH = 20) - rezervováno pro diagnostiku

 I N T    1 3 H / 1 5 H (AH = 21) - čtení typu DASD
    Vstup:    AH = 15H
              DL = číslo disku
    Výstup:   CF = nastaven při chybě, jinak vynulován
              AH = typ disku
        +-----------+------------------------------------------------+
        |     AH    |                     Význam                     |
        +-----------+------------------------------------------------+
        |     00H   |        disk nepřítomen                         |
        |     01H   |        disketa, není možná indikace výměny     |
        |     02H   |        disketa, možná indikace výměny          |
        |     03H   |        pevný disk                              |
        +-----------+------------------------------------------------+
                   statut operace při chybě (viz služba 01H)
              CX:DX = pokud  není chyba a AH <> 0, pak 4-bajtové celé číslo
                      udávající počet sektorů.

 I N T    1 3 H / 1 6 H (AH = 22) - stav indikace výměny diskety
    Vstup:    AH = 16H
              DL = číslo disku (bit 7 musí být vynulován)
    Výstup:   AH = stav indikace výměny diskety
              CF = nastaven pokud AH není roven 0; jinak vynulován




         +--------+---------------------------------------------+
         |   AH   |              význam                         |
         +--------+---------------------------------------------+
         |   00H  |  signál "Disketa vyměněna" není aktivní     |
         |   01H  |  CHYBA - neplatné parametry diskety         |
         |   06H  |  signál "Disketa vyměněna" je aktivní       |
         |   80H  |  CHYBA - disketová mechanika nepřipravena   |
         +--------+---------------------------------------------+

 I N T    1 3 H / 1 7 H (AH = 23) - nastavení typu DASD pro formátování
    Vstup:    AH = 17H
              AL = kombinace disketa/mechanika
                  +------------+------------------------------------------+
                  |     AL     |               význam                     |
                  +------------+------------------------------------------+
                  |     01H    |     disketa 320/360K v mechanice 360K    |
                  |     02H    |     disketa 360K v mechanice 1.2M        |
                  |     03H    |     disketa 1.2M v mechanice 1.2M        |
                  |     04H    |     disketa 720K v mechanice 720K        |
                  +------------+------------------------------------------+
              DL = číslo disku (bit 7 musí být vynulován)
    Výstup:   CF = nastaven při chybě, jinak vynulován
              AH = statut operace (viz služba 01H)

 I N T    1 3 H / 1 8 H (AH = 24) - nastavení typu média pro formátování
    Vstup:    AH = 18H
              CH = počet stop (10-bitová hodnota; vyšší 2 bity jsou v CL)
              CL = sektorů na stopu
              DL = číslo disku (bit 7 musí být vynulován)
    Výstup:   CF = nastaven při chybě, jinak vynulován
              AH = statut operace (viz služba 01H)
              ES:DI = ukazatel  na  11-bitovou  tabulku parametrů disketové
                      mechaniky



 I N T    1 4 H (INT 20; 0:0050H) - servis sériových komunikačních portů

 I N T   1 4 H / 0 0 H (AH = 00H) - inicializace sériového portu
    vstup:    AH = 00H
              AL = komunikační parametry
+-------------------------+---------------+------------+----------------+
| přenos. rychlost (Baud) |    parita     |  stop-bit  |  délka slova   |
+---+---+---+             +---+---+       +---+        +---+---+        +
| 7 | 6 | 5 |             | 4 | 3 |       | 2 |        | 1 | 0 |        |
+---+---+---+-------------+---+---+-------+---+--------+---+---+--------+
| 0 | 0 | 0 |   110       | 0 | 0 | žádná | 0 | jeden  | 1 | 0 | 7 bitů |
| 0 | 0 | 1 |   150       | 0 | 1 | lichá | 1 | dva    | 1 | 1 | 8 bitů |
| 0 | 1 | 0 |   300       | 1 | 0 | žádná |   |        |   |   |        |
| 0 | 1 | 1 |   600       | 1 | 1 | sudá  |   |        |   |   |        |
| 1 | 0 | 0 | 1 200       |   |   |       |   |        |   |   |        |
| 1 | 0 | 1 | 2 400       |   |   |       |   |        |   |   |        |
| 1 | 1 | 0 | 4 800       |   |   |       |   |        |   |   |        |
| 1 | 1 | 1 | 9 600       |   |   |       |   |        |   |   |        |
+---+---+---+-------------+---+---+-------+---+--------+---+---+--------+
              DX = číslo sériového portu (0 = COM1, 1 = COM2 atd.)
    výstup:   AX = stav vedení a modemu (viz služba 03H)

 I N T   1 4 H / 0 1 H (AH = 01H) - vyslání jednoho znaku
    vstup:    AH = 01H
              AL = znak k vyslání
              DX = číslo sériového portu (0 = COM1, 1 = COM2 atd.)
    výstup:   AX = stav vedení a modemu (viz služba 03H)

 I N T   1 4 H / 0 2 H (AH = 02H) - příjem jednoho znaku
    vstup:    AH = 02H
              DX = číslo sériového portu (0 = COM1, 1 = COM2 atd.)
    výstup:   AH = stav vedení a modemu (viz služba 03H)
              AL = přijatý znak

 I N T   1 4 H / 0 3 H (AH = 03H) - dotaz na stav sériového portu
    vstup:    AH = 03H
              DX = číslo sériového portu (0 = COM1, 1 = COM2 atd.)
    výstup:   AH = stav vedení
 +---+---+---+---+---+---+---+---+---------------------------------------+
 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |           význam                      |
 +---+---+---+---+---+---+---+---+---------------------------------------+
 | 1 | . | . | . | . | . | . | . | chyba time-out                        |
 | . | 1 | . | . | . | . | . | . | posuvný přenosový registr prázdný     |
 | . | . | 1 | . | . | . | . | . | přídržný přenosový registr prázdný    |
 | . | . | . | 1 | . | . | . | . | chyba - detekováno přerušení          |
 | . | . | . | . | 1 | . | . | . | chyba rámu dat                        |
 | . | . | . | . | . | 1 | . | . | chyba parity                          |
 | . | . | . | . | . | . | 1 | . | chyba překročení                      |
 | . | . | . | . | . | . | . | 1 | data připravena                       |
 +---+---+---+---+---+---+---+---+---------------------------------------+
              AL = stav modemu
 +---+---+---+---+---+---+---+---+---------------------------------------+
 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |           význam                      |
 +---+---+---+---+---+---+---+---+---------------------------------------+
 | 1 | . | . | . | . | . | . | . | detekován signál přijímacího vedení   |
 | . | 1 | . | . | . | . | . | . | indikátor zvonku (zvuková signalizace)|
 | . | . | 1 | . | . | . | . | . | nastavení dat připraveno              |
 | . | . | . | 1 | . | . | . | . | vynulován k vysílání                  |
 | . | . | . | . | 1 | . | . | . | detekována změna signálu přij. vedení |
 | . | . | . | . | . | 1 | . | . | detektor hrany zvukové signalizace    |
 | . | . | . | . | . | . | 1 | . | změna v nastavení dat                 |
 | . | . | . | . | . | . | . | 1 | změna vynulování k vysílání           |
 +---+---+---+---+---+---+---+---+---------------------------------------+

 I N T    1 5 H (INT 21; 0:0054H) - rozšiřující a kazetové služby

 I N T    1 5 H / 4 0 H (AH =  64) - čtení/modifikace profilů
    vstup:    AH = 40H
              AL = podslužba
                   0 - čtení systémového profilu
                   1 - modifikace systémového profilu
                        CX = systémový profil
                        BX = systémový profil
                   2 - čtení profilu vnitřního modemu
                   3 - modifikace profilu vnitřního modemu
                        BX = profil vnitřního modemu
    výstup:   CF = nastaven při chybě, jinak vynulován
              AL = 0 při úspěšné operaci, jinak nenulový
              BX = modifikováno   pro  podslužby  0  (systémový  profil)  a
                   2ú(profil modemu)
              CX = modifikováno pro podslužbu 0 (systémový profil)

    formát BX - systémový profil:
  +--------------+--------------------------------------------------------+
  | bit 15       | 0  - nastaven mód studeného startu systému             |
  |              | 1* - nastaven mód horkého staru systému                |
  +--------------+--------------------------------------------------------+
  | bit 14       | 0  - nemožné varovné hlášení nízkého napětí baterií    |
  |              | 1* - možné varovné hlášení nízkého napětí baterií      |
  +--------------+--------------------------------------------------------+
  | bity 13,12   | počáteční videomód                                     |
  |              |      00  - rezervováno                                 |
  |              |      01  - 40 x 25 monochromní s použitím CGA/LCD      |
  |              |      10* - 80 x 25 monochromní s použitím CGA/LCD      |
  |              |      11  - 80 x 25 monochromní s použitím MONO/LCD     |
  +--------------+--------------------------------------------------------+
  | bity 11,10   | jasové atributy LCD                                    |
  |              |      00* - ignorovány jasové atributy LCD              |
  |              |      01  - jasový atribut mapován jako podtržení       |
  |              |      10  - jasový atribut mapován jako inverze         |
  |              |      11  - jasový atribut mapován jako alternat. font  |
  +--------------+--------------------------------------------------------+
  | bit 9        | 0* - vnitřní modem není závislý na bateriovém napájení |
  |              | 1  - vnitřní modem závislý na bateriovém napájení      |
  +--------------+--------------------------------------------------------+
  | bit 8        | 0* - RS-232/paralelní interface nezávislý na bater. n. |
  |              | 1  - RS-232/paralelní interface závislý na bater. nap. |
  +--------------+--------------------------------------------------------+
  | bity 7-0 (BL)| rezervováno                                            |
  +--------------+--------------------------------------------------------+

    formát CX - systémový profil:
  +----------------+------------------------------------------------------+
  | bity 15-8 (CH) |    čas než bude LCD vymazán při nepoužívání klávesn. |
  |                |    Čas je v minutách. 0 znemožňuje tuto funkci.      |
  +----------------+------------------------------------------------------+
  | bity 7-0 (CL)  |    čas před vypnutím systémového napájení při nepou- |
  |                |    žívání klávesnice. Čas je v minutách.             |
  |                |    0 znemožňuje tuto funkci.                         |
  +----------------+------------------------------------------------------+

    formát BX - profil modemu:
  +--------------+--------------------------------------------------------+
  | bity 15,14   | rezervováno                                            |
  +--------------+--------------------------------------------------------+
  | bit 13       | 0* - manuální odpovídač                                |
  |              | 1  - automatický odpovídač                             |
  +--------------+--------------------------------------------------------+
  | bity 12-10   | parita a rám                                           |
  |              |      000  - značka, data 7 bitů                        |
  |              |      001  - mezera, data 7 bitů                        |
  |              |      010  - lichá, data 7 bitů                         |
  |              |      011* - sudá, data 7 bitů                          |
  |              |      100  - žádná, data 8 bitů                         |
  |              |      101  - rezervováno                                |
  |              |      110  - rezervováno                                |
  |              |      111  - rezervováno                                |
  +--------------+--------------------------------------------------------+
  | bity 9,8     | přenosová rychlost dat modemu                          |
  |              |      00  - 110 bitů za sekundu                         |
  |              |      01  - 300 bitů za sekundu                         |
  |              |      10* - 1200 bitů za sekundu                        |
  |              |      11  - 2400 bitů za sekundu                        |
  +--------------+--------------------------------------------------------+
  | bity 7-0     | rezervováno                                            |
  +--------------+--------------------------------------------------------+

 I N T    1 5 H / 4 1 H (AH =  65) - čekání na vnější událost
    vstup:    AH = 41H
              AL = kód typu události
 +--------+------------------------------------------------------+
 |  00H   |   návrat, pokud nastane nějaká událost               |
 |  01H   |   porovnání hodnoty; návrat pokud nastane shoda      |
 |  02H   |   porovnání hodnoty; návrat pokud nenastane shoda    |
 |  03H   |   test bitu; návrat pokud není 0                     |
 |  04H   |   test bitu; návrat pokud je 0                       |
 +--------+------------------------------------------------------+
              BH = podmínka porovnání nebo maskovací hodnota
              BL = time-out (v jednotkách 55 ms); 0 znamená žádný time-out
              ES:DI = ukazatel na uživatelské bajty pro určení událostí
                      (pokud je AL = 01H až 04H)
              DX = adresa  I/O portu pro určení události (pokud je AL = 11H
                   až 14H)
    výstup:   CF = nastaven  - nastala vnější událost
                   vynulován - time-out

 I N T    1 5 H / 4 2 H (AH =  66) - požadavek vypnutí napájení systému
    vstup:    AH = 42H
              AL = kód typu události
                   0 - použít profil pro mód opětného nastavení
                   1 - opětovné nastavení nezávisí na profilu
    výstup:   CF = nastaven při chybě, jinak nulován
              AH = modifikován

 I N T    1 5 H / 4 3 H (AH =  67) - čtení stavu systému
    vstup:    AH = 43H
    výstup:   CF = nastaven při chybě, jinak vymazán
              AH = modifikován
              AL = statut
    Statut (AL):
  +-----------------+---------------------------------------------------+
  | 7 6 5 4 3 2 1 0 |                   význam                          |
  +-----------------+---------------------------------------------------+
  | 1 . . . . . . . |   nízké napětí baterií                            |
  | . 1 . . . . . . |   provoz na externí zdroj napětí                  |
  | . . 1 . . . . . |   nastal výpadek záložního napájecího napětí      |
  | . . . 1 . . . . |   napájení aktivováno alarmem hodin reálného času |
  | . . . . 1 . . . |   vnitřní modem zapnut                            |
  | . . . . . 1 . . |   sériový/paralelní interface zapnut              |
  | . . . . . . 1 . |   rezervováno                                     |
  | . . . . . . . 1 |   LCD nepřipojen                                  |
  +-----------------+---------------------------------------------------+

 I N T    1 5 H / 4 4 H (AH =  68) - aktivace/deaktivace napájení modemu
    vstup:    AH = 44H
              AL = statut napájení modemu
                   00H - vypnutí napájecího napětí vnitřního modemu
                   01H - zapnutí napájecího napětí vnitřního modemu
    výstup:   CF = nastaven při chybě, jinak vynulován
              AL = 0 při úspěšné operaci, jinak není nula

 I N T    1 5 H / 4 F H (AH =  79) - podchycení klávesnice
    vstup:    AH = 4FH
              AL = rozšiřující kód klávesy
    výstup:   CF = vynulován pokud byl kód klávesy vymazán, jinak nastaven
              AL = nový  rozšiřující  kód  klávesy  pokud byl změněn, jinak
                   původní kód klávesy.

 I N T    1 5 H / 8 0 H (AH = 128) - otevření zařízení
    vstup:    AH = 80H
              BX = identifikátor zařízení
              CX = identifikátor procesu
    výstup:   CF = nastaven, pokud služba není podporována, jinak vynulován

 I N T    1 5 H / 8 1 H (AH = 129) - uzavření zařízení
    vstup:    AH = 81H
              BX = identifikátor zařízení
              CX = identifikátor procesu
    výstup:   CF = nastaven, pokud služba není podporována, jinak vynulován

 I N T    1 5 H / 8 2 H (AH = 130) - ukončení programu zařízení
    vstup:    AH = 82H
              BX = identifikátor zařízení
    výstup:   CF = nastaven, pokud služba není podporována, jinak vynulován

 I N T    1 5 H / 8 3 H (AH = 131) - událost čekání
    vstup:    AH = 83H
              AL = podslužba
                   00H = nastavení intervalu
                   01H = zrušení nastaveného intervalu
              ES:BX = ukazatel na bajt který bude sloužit jako indikátor
              CX:DX = mikrosekundy do indikace (dlouhé celé číslo)
    výstup:   CF = nastaven pokud služba není podporována, jinak vynulován

 I N T    1 5 H / 8 4 H (AH = 132) - podpora joysticku
    vstup:    AH = 84H
              DX = podslužba
                   00H - čtení nastavení běžných přepínačů
                   01H - čtení odporových vstupů
    výstup:   CF = nastaven při chybě, jinak vynulován
              pokud DX = 00H (čtení nastavení běžných přepínačů)
                        AL = bity 7 až 4 obsahují nastavení přepínačů
              pokud DX = 01H (čtení odporových vstupů)
                        AX = hodnota A(x)
                        BX = hodnota A(y)
                        CX = hodnota B(x)
                        DX = hodnota B(y)

 I N T    1 5 H / 8 5 H (AH = 133) - stisknuta klávesa <Sys Rq>
    vstup:    AH = 85H
              AL = podslužba
                   00H = klávesa systémového požadavku <Sys Rq> stlačena
                   01H = klávesa systémového požadavku <Sys Rq> uvolněna
    výstup:   CF = nastaven pokud služba není podporována, jinak vynulován

 I N T    1 5 H / 8 6 H (AH = 134) - čekání
    vstup:    AH = 86H
              CX:DX = počet mikrosekund prodlevy
    výstup:   CF = nastaven při chybě nebo pokud je čekání prováděno, jinak
                   vynulován

 I N T    1 5 H / 8 7 H (AH = 135) - přesun bloku
    vstup:    AH = 87H
              CX = velikost bloku k přesunu ve slovech (max. 8000H = 32K)
              ES:SI = ukazatel na tabulku 6 globálních popisovačů (GDT)
          +-----------+-------+---------------------------------------+
          |   offset  | bajtů |                popis                  |
          +-----------+-------+---------------------------------------+
          |    00H    |   2   |    slovo obsahující omezení segmentu  |
          |    02H    |   2   |    nižší slovo 24-bitové adresy       |
          |    04H    |   1   |    vyšší bajt 24-bitové adresy        |
          |    05H    |   1   |    bajt přístupových práv             |
          |    06H    |   2   |    rezervováno (musí být 0)           |
          +-----------+-------+---------------------------------------+
    výstup:   CF = nastaven při chybě, jinak vynulován
              ZF = vynulován při chybě, jinak nastaven
              AH = statut operace
                   00H = úspěšná operace
                   01H = chyba pariy paměti
                   02H = vyskytla se chyba vyjímečného přerušení
                   03H = chyba hradlovací adresové linky 20H

       Jednotlivé  popisovače  jsou  definovány  podle  následující tabulky
          +-----------+-------+---------------------------------------+
          |   offset  | bajtů |             popis                     |
          +-----------+-------+---------------------------------------+
          |    00H    |   8   | prázdný popisovač - inicializován     |
          |           |       |   uživatelem na 0                     |
          |    08H    |   8   | popisovač tabulky GDT - inicializován |
          |           |       |   uživatelem na 0, modifikován BIOSem |
          |    10H    |   8   | popisovač zdrojového bloku -          |
          |           |       |   - inicializován uživatelem          |
          |    18H    |   8   | popisovač příjmového bloku -          |
          |           |       |   - inicializován uživatelem          |
          |    20H    |   8   | popisovač programového segmentu       |
          |           |       |   chráněného módu - inicializován     |
          |           |       |   uživatelem na 0, modifikován BIOSem |
          |    28H    |   8   | popisovač zásobníkového segmentu      |
          |           |       |   chráněného módu - inicializován     |
          |           |       |   uživatelem na 0, modifikován BIOSem |
          +-----------+-------+---------------------------------------+

 I N T    1 5 H / 8 8 H (AH = 136) - dotaz na velikost rozšiřující paměti
    vstup:    AH = 88H
    výstup:   CF = nastaven při chybě, jinak vynulován
              AX = počet 1KB bloků nad 1024KB.

 I N T    1 5 H / 8 9 H (AH = 137) - přepnutí do ochranného módu
    vstup:    AH = 89H
              BH = index  v  tabulce  popisovačů  přerušení (IDT) - počátek
                   první osmice hardwarových přerušení (úroveň přerušení 1)
              BL = index  v  tabulce  popisovačů  přerušení (IDT) - počátek
                   druhé osmice hardwarových přerušení (úroveň přerušení 1)
              ES:SI = ukazatel na tabulku 8 globálních popisovačů (GDT)
          +-----------+-------+---------------------------------------+
          |   offset  | bajtů |                popis                  |
          +-----------+-------+---------------------------------------+
          |    00H    |   2   |    slovo obsahující omezení segmentu  |
          |    02H    |   2   |    nižší slovo 24-bitové adresy       |
          |    04H    |   1   |    vyšší bajt 24-bitové adresy        |
          |    05H    |   1   |    bajt přístupových práv             |
          |    06H    |   2   |    rezervováno (musí být 0)           |
          +-----------+-------+---------------------------------------+
    výstup:   AH = 0 při úspěchu operace, jinak nenulový obsah

       Jednotlivé  popisovače  jsou  definovány  podle  následující tabulky
          +-----------+-------+---------------------------------------+
          |   offset  | bajtů |             popis                     |
          +-----------+-------+---------------------------------------+
          |    00H    |   8   | prázdný popisovač - inicializován     |
          |           |       |   uživatelem na 0                     |
          |    08H    |   8   | popisovač tabulky GDT - inicializován |
          |           |       |   uživatelem                          |
          |    10H    |   8   | popisovač tabulky popisovačů přerušení|
          |           |       |   - inicializován uživatelem          |
          |    18H    |   8   | popisovač datového segmentu           |
          |           |       |   - inicializován uživatelem          |
          |    20H    |   8   | popisovač zvláštního segmentu         |
          |           |       |   - inicializován uživatelem          |
          |    28H    |   8   | popisovač zásobníkového segmentu      |
          |           |       |   - inicializován uživatelem          |
          |    30H    |   8   | popisovač segmentu programu           |
          |           |       |   - inicializován uživatelem          |
          |    38H    |   8   | popisovač program. segm. podpůr.BIOS  |
          |           |       |   - inicializován uživatelem na 0     |
          +-----------+-------+---------------------------------------+

 I N T    1 5 H / 9 0 H (AH = 144) - zařízení zaneprázdněno
    vstup:    AH = 90H
              AL = typ zařízení
                   00H-7FH sériově opakovaně použitelné zařízení
                   80H-BFH opakovaně vyvolatelné zařízení. ES:BX je použito
                           pro odlišná volání
                   C0H-FFH zařízení   mající   time-out  pouze  pokud  není
                           adresováno
 +---------------------+--------------------------------------+----------+
 |  typ zařízení (AL)  |              zařízení                | time-out |
 +---------------------+--------------------------------------+----------+
 |       00H           |   pevný disk                         |   ano    |
 |       01H           |   disketa                            |   ano    |
 |       02H           |   klávesnice                         |   ne     |
 |       03H           |   zařízení adresované ukazatelem     |   ano    |
 |       80H           |   síťové zařízení                    |   ne     |
 |                     |     (ES:BX ukazatel na řídící blok   |          |
 |                     |      pro práci v síti)               |          |
 |       FDH           |   start motoru disketové mechaniky   |   ano    |
 |       FEH           |   tiskárna                           |   ano    |
 +---------------------+--------------------------------------+----------+
    výstup:   CF = 0 - čekání není vyhověno
                   1 - bylo vyhověno minimálnímu času čekání

 I N T    1 5 H / 9 1 H (AH = 145) - přerušení dokončeno
    vstup:    AH = 91H
              AL = typ zařízení (viz službu 90H)
    výstup:   CF = nastaven při chybě, jinak vynulován



 I N T    1 5 H / C 0 H (AH = 192) - návrat systémové konfigurace
    vstup:    AH = C0H
    výstup:   CF = nastaven při chybě, jinak vynulován
              AH = 0
              ES:BX = ukazatel na tabulku systémových popisovačů
       +-------------------------------+-----------------+-----------+
       |          popisovač            |  délka (bajtů)  | hodnota   |
       +-------------------------------+-----------------+-----------+
       |   délka tabulky               |        1        |    8      |
       |   číslo systémového modelu    |        1        |    ?      |
       |   číslo sub-modelu            |        1        |    ?      |
       |   revizní úroveň BIOS         |        1        |    ?      |
       |   rozšiřující informace       |        1        |    ?      |
       |   rezervováno                 |        4        |    0      |
       +-------------------------------+-----------------+-----------+
              Rozšiřující informace:
      +------------------+-------------------------------------------+
      |  7 6 5 4 3 2 1 0 |           význam bitu                     |
      +------------------+-------------------------------------------+
      |  x . . . . . . . |  pevný disk BIOS používá kanál 3 DMA      |
      |  . x . . . . . . |  přítomen druhý čip přerušení             |
      |  . . x . . . . . |  přítomny hodiny reálného času            |
      |  . . . x . . . . |  v INT 09H je voláno zachycení klávesnice |
      |  . . . . x . . . |  podporován WAIT pro externí události     |
      |  . . . . . x . . |  rezervováno                              |
      |  . . . . . . x . |  rezervováno                              |
      |  . . . . . . . x |  rezervováno                              |
      +------------------+-------------------------------------------+


 I N T    1 6 H (INT 22; 0:0058H) - obsluha vstupu z klávesnice

 I N T    1 6 H / 0 0 H (AH =  0) - čtení z klávesnice
    vstup:    AH = 00H
    výstup:   AL = ASCII kód znaku
              AH = rozšiřující kód znaku

 I N T    1 6 H / 0 1 H (AH =  1) - stav klávesnice
    vstup:    AH = 01H
    výstup:   ZF = 0 pokud je znak připraven
                   1 pokud znak není připraven
              AL = kód ASCII znaku (pokud je znak připraven)
              AH = rozšiřující kód znaku (pokud je znak připraven)

 I N T    1 6 H / 0 2 H (AH =  2) - dotaz na stav přesmykačů
    vstup:    AH = 02H
    výstup:   AL = stav přesmykačů (jako 0:0417h)
    +-------------------+-------------------------------+
    |  7 6 5 4 3 2 1 0  |         význam                |
    +-------------------+-------------------------------+
    |  1 . . . . . . .  | <Insert> zapnut               |
    |  . 1 . . . . . .  | <Casp Lock> zapnut            |
    |  . . 1 . . . . .  | <Num Lock> zapnut             |
    |  . . . 1 . . . .  | <Scroll Lock> zapnut          |
    |  . . . . 1 . . .  | klávesa <Alt> stisknuta       |
    |  . . . . . 1 . .  | klávesa <Ctrl> stisknuta      |
    |  . . . . . . 1 .  | levý <Shift> stisknut         |
    |  . . . . . . . 1  | pravý <Shift> stisknut        |
    +-------------------+-------------------------------+

 I N T    1 6 H / 0 3 H (AH =  3) - nastavení rychlosti generování znaku
    vstup:    AH = 03H
              AL = podslužba
                        0 - uvedení klávesnice do normálního stavu
                        1 - zvýšení inicializační prodlevy
                        2 - zpomalení rychlosti generování znaku o 1/2
                        3 - provedení podslužeb 1 a 2
                        4 - vypnutí generovaných znaků
                        5 - nastavení rychlosti a prodlevy generování znaků
                             BL - rychlost generování znaků (0 až 1fh)
                             BH - hodnota prodlevy (0 až 3)

 I N T    1 6 H / 0 4 H (AH =  4) - přizpůsobení signalizace klávesnice
    vstup:    AH = 04H
              AL = 0 - vypnutí akustické signalizace stisku klávesy
                   1 - zapnutí akustické signalizace stisku klávesy

 I N T    1 6 H / 0 5 H (AH =  5) - zápis znaku do bufferu klávesnice
    vstup:    AH = 05H
              CH = rozšiřující kód klávesy
              CL = ASCII kód znaku
    výstup:   AL = 00H - operace proběhla úspěšně
                   01H - buffer klávesnice je plný

 I N T    1 6 H / 1 0 H (AH = 16) - čtení rozšířeného kódu klávesnice
    vstup:    AH = 10H
    výstup:   AL = ASCII kód znaku
              AH = rozšiřující kód znaku

 I N T    1 6 H / 1 1 H (AH = 17) - rozšiřující statut klávesnice
    vstup:    AH = 11H
    výstup:   ZF = 0 pokud je znak připraven
                   1 pokud znak není připraven
              AL = kód ASCII znaku (pokud je znak připraven)
              AH = rozšiřující kód znaku (pokud je znak připraven)

 I N T    1 6 H / 1 2 H (AH = 18) - dotaz na rozšiřující stav přesmykačů
    vstup:    AH = 12H
    výstup:   AL = stav přesmykačů
              AH = rozšiřující stav přesmykačů
         stav přesmykačů (AL):
    +-------------------+-------------------------------+
    |  7 6 5 4 3 2 1 0  |         význam                |
    +-------------------+-------------------------------+
    |  1 . . . . . . .  | <Insert> zapnut               |
    |  . 1 . . . . . .  | <Casp Lock> zapnut            |
    |  . . 1 . . . . .  | <Num Lock> zapnut             |
    |  . . . 1 . . . .  | <Scroll Lock> zapnut          |
    |  . . . . 1 . . .  | klávesa <Alt> stisknuta       |
    |  . . . . . 1 . .  | klávesa <Ctrl> stisknuta      |
    |  . . . . . . 1 .  | levý <Shift> stisknut         |
    |  . . . . . . . 1  | pravý <Shift> stisknut        |
    +-------------------+-------------------------------+
         rozšiřující stav přesmykačů (AH):
    +-------------------+-------------------------------+
    |  7 6 5 4 3 2 1 0  |         význam                |
    +-------------------+-------------------------------+
    |  1 . . . . . . .  | klávesa <Sys Rq> stisknuta    |
    |  . 1 . . . . . .  | klávesa <Caps Lock> stisknuta |
    |  . . 1 . . . . .  | klávesa <Num Lock> stisknuta  |
    |  . . . 1 . . . .  | kláv. <Scroll Lock> stisknuta |
    |  . . . . 1 . . .  | pravá klávesa <Alt> stisknuta |
    |  . . . . . 1 . .  | pravá klávesa <Ctrl> stisknuta|
    |  . . . . . . 1 .  | levá klávesa <Alt> stisknuta  |
    |  . . . . . . . 1  | levá klávesa <Ctrl> stisknuta |
    +-------------------+-------------------------------+


 I N T    1 7 H (INT 23; 0:005CH) - obsluha výstupu na tiskárnu

 I N T    1 7 H / 0 0 H (AH = 0)  - vyslání jednoho bajtu na tiskárnu
    vstup:    AH = 00H
              AL = znak k vytištění
              DX = číslo paralelního portu tiskárny (0=LPT1, 1=LPT2 atd.)
    výstup:   AH = stav tiskárny (viz služba 02H)



 I N T    1 7 H / 0 1 H (AH = 1)  - inizializace tiskárny
    vstup:    AH = 01H
              DX = číslo paralelního portu tiskárny (0=LPT1, 1=LPT2, atd.)
    výstup:   AH = stav tiskárny (viz služba 02H)

 I N T    1 7 H / 0 2 H (AH = 2)  - dotaz na stav tiskárny
    vstup:    AH = 02H
              DX = číslo paralelního portu tiskárny (0=LPT1, 1=LPT2 atd.)
    výstup:   AH = stav tiskárny
      +-------------------+--------------------------------------+
      |  7 6 5 4 3 2 1 0  |       význam                         |
      +-------------------+--------------------------------------+
      |  x . . . . . . .  |  tiskárna není zaneprázdněna (0=je)  |
      |  . x . . . . . .  |  potvrzení od tiskárny               |
      |  . . x . . . . .  |  v tiskárně není papír               |
      |  . . . x . . . .  |  tiskárna vybrána                    |
      |  . . . . x . . .  |  I/O chyba                           |
      |  . . . . . 0 0 .  |  nepoužito                           |
      |  . . . . . . . x  |  chyba time-out                      |
      +-------------------+--------------------------------------+

 I N T    1 8 H (INT 24; 0:0060H) - služba zavaděče BASIC (na adr.0f600:0)

 I N T    1 9 H (INT 25; 0:0064H) - služba zavaděče operačního systému

 I N T    1 A H (INT 26; 0:0068H) - služby systémového časovače a hodin

 I N T    1 A H / 0 0 H (AH =  0) - čtení čítače času systémového časovače
    vstup:    AH = 00H
    výstup:   CX = vyšší část čítače času (jako 0:046eh)
              DX = nižší část čítače času (jako 0:046ch)
              AL = 0 pokud ještě neuplynulo 24 hodin; jinak 1 (0:0470h)
              hodina    = stav_čítače_času / 65543 (1007H)
              zbytek1   = stav_čítače_času MOD 65543 (1007H)
              minuta    = zbytek1 / 1092 (0444H)
              zbytek2   = zbytek1 MOD 1092 (0444H)
              sekunda   = zbytek2 / 18.21
              zbytek3   = zbytek2 MOD 18.21
              setiny    = CINT (zbytek3 * 100)

 I N T    1 A H / 0 1 H (AH =  1) - nastavení čítače času systém. časovače
    vstup:    AH = 01H
              CX = vyšší část čítače času
              DX = nižší část čítače času
         stav_čítače_času = (hodina * 65543.33) + (minuta * 1092.38) +
                            + (sekunda * 18.21) + (setina * .182)

 I N T    1 A H / 0 2 H (AH =  2) - čtení času hodin reálného času
    vstup:    AH = 02H
    výstup:   CF = nastaven pokud hodiny nepracují; jinak vynulován
              CH = hodiny (BCD)
              CL = minuty (BCD)
              DH = sekundy (BCD)
              DL = 1 pokud je časová volba denního ukládání; jinak je 0

 I N T    1 A H / 0 3 H (AH =  3) - nastavení hodin reálného času
    vstup:    AH = 03H
              CH = hodiny (BCD)
              CL = minuty (BCD)
              DH = sekundy (BCD)
              DL = 1 pokud je časová volba denního ukládání; jinak je 0

 I N T    1 A H / 0 4 H (AH =  4) - čtení data hodin reálného času
    vstup:    AH = 04H
    výstup:   CF = nastaven pokud hodiny nepracují; jinak vynulován
              CH = století (19 nebo 20) (BCD)
              CL = rok (BCD)
              DH = měsíc (BCD)
              DL = den

 I N T    1 A H / 0 5 H (AH =  5) - nastavení data hodin reálného času
    vstup:    AH = 05H
              CH = století (19 nebo 20) (BCD)
              CL = rok (BCD)
              DH = měsíc (BCD)
              DL = den
    výstup:   žádný

 I N T    1 A H / 0 6 H (AH =  6) - nastavení alarmu hodin reálného času
    vstup:    AH = 06H
              CH = hodiny (BCD)
              CL = minuty (BCD)
              DH = sekundy (BCD)
    výstup:   CF = nastaven,  pokud  hodiny  nepracují  nebo  je  alarm již
                   nastaven; jinak je vynulován

 I N T    1 A H / 0 7 H (AH =  7) - reset alarmu hodin reálného času
    vstup:    AH = 07H
    výstup:   žádný

 I N T    1 A H / 0 8 H (AH =  8) - nastav. módu zapnutí počítače hodinami
    vstup:    AH = 08H
              CH = hodiny (BCD)
              CL = minuty (BCD)
              DH = sekundy (BCD)
    výstup:   CF = nastaven,  pokud  hodiny  nepracují  nebo  je  alarm již
                   nastaven; jinak je vynulován

 I N T    1 A H / 0 9 H (AH =  9) - čtení času alarmu hodin a stavu
    vstup:    AH = 09H
    výstup:   CF = nastaven, pokud hodiny pracují; jinak je vynulován
              CH = hodiny (BCD)
              CL = minuty (BCD)
              DH = sekundy (BCD)
              DL = stav alarmu
                   00H - alarm není možný
                   01H - alarm možný, avšak nebude zapínat systém
                   02h - alarm možný a zapne též napájení počítače

 I N T    1 A H / 0 A H (AH = 10) - čtení čítače dnů systémového času
    vstup:    AH = 0AH
    výstup:   CF = nastaven při chybě; jinak vynulován
              CX = počet dnů od 1.ledna 1980

 I N T    1 A H / 0 B H (AH = 11) - nastavení čítače dnů systémového času
    vstup:    AH = 0AH
              CX = počet dnů od 1.ledna 1980
    výstup:   CF = nastaven při chybě; jinak vynulován

 I N T    1 A H / 8 0 H (AH =120) - nastavení multiplexeru zdroje zvuku
    vstup:    AH = 80H
              AL = zdroj zvuku
                   00H - 8253 kanál 2
                   01H - kazetový vstup
                   02H - audio vstup (vstupně/výstupní kanál)
                   03H - čip komplexního zvukového generátoru (TI 76496)
    výstup:   CF = nastaven při chybě; jinak vynulován


 I N T    1 B H (INT 27; 0:006CH) - přerušení klávesnicí (<Ctrl>-<Break>)

 I N T    1 C H (INT 28; 0:0070H) - uživatelské časovací impulsy

 I N T    1 D H (INT 29; 0:0074H) - ukazatel na tabulku videoparametrů

 I N T    1 E H (INT 30; 0:0078H) - ukazatel tabulky disketových parametrů
- viz přerušení INT 13H/služba 05H.

 I N T    1 F H (INT 31; 0:007CH) - ukazatel tabulky grafických znaků
- viz přerušení INT 10H/funkce 12H

 I N T    2 0 H (INT 32; 0:0080H) - přerušení programu (DOS)
 I N T    2 1 H (INT 33; 0:0084H) - volání služeb DOS (DOS)
 I N T    2 2 H (INT 34; 0:0088H) - adresa ukončení programu (DOS)
 I N T    2 3 H (INT 35; 0:008CH) - adresa obsluhy klávesy <Break> (DOS)
 I N T    2 4 H (INT 36; 0:0090H) - adresa obsluhy kritických chyb (DOS)
 I N T    2 5 H (INT 37; 0:0094H) - absolutní čtení z disku (DOS)
 I N T    2 6 H (INT 38; 0:0098H) - absolutní zápis na disk (DOS)
 I N T    2 7 H (INT 39; 0:009CH) - přerušení a ponechání rezidentním (DOS)
 I N T    2 8 H (INT 40; 0:00A0H) - seznam (DOS)
 I N T    2 9 H (INT 41; 0:00A4H) - uložení obrazovky (DOS)
 I N T    2 A H (INT 42; 0:00A8H) - síťové zařízení (DOS)
 I N T    2 B H (INT 43; 0:00ACH) - rezervováno (DOS)
 I N T    2 C H (INT 44; 0:00B0H) - rezervováno (DOS)
 I N T    2 D H (INT 45; 0:00B4H) - rezervováno (DOS)
 I N T    2 E H (INT 46; 0:00B8H) - rezervováno (DOS)
 I N T    2 F H (INT 47; 0:00BCH) - multiplexované přerušení (DOS)
 I N T    3 0 H (INT 48; 0:00C0H) - rezervováno - skok (DOS)
 I N T    3 1 H (INT 49; 0:00C4H) - rezervováno - skok (DOS)
 I N T    3 2 H (INT 50; 0:00C8H) - rezervováno (DOS)
 I N T    3 3 H (INT 51; 0:00CCH) - rezervováno (DOS)
 I N T    3 4 H (INT 52; 0:00D0H) - rezervováno (DOS)
 I N T    3 5 H (INT 53; 0:00D4H) - rezervováno (DOS)
 I N T    3 6 H (INT 54; 0:00D8H) - rezervováno (DOS)
 I N T    3 7 H (INT 55; 0:00DCH) - rezervováno (DOS)
 I N T    3 8 H (INT 56; 0:00E0H) - rezervováno (DOS)
 I N T    3 9 H (INT 57; 0:00E4H) - rezervováno (DOS)
 I N T    3 A H (INT 58; 0:00E8H) - rezervováno (DOS)
 I N T    3 B H (INT 59; 0:00ECH) - rezervováno (DOS)
 I N T    3 C H (INT 60; 0:00F0H) - rezervováno (DOS)
 I N T    3 D H (INT 61; 0:00F4H) - rezervováno (DOS)
 I N T    3 E H (INT 62; 0:00F8H) - rezervováno (DOS)
 I N T    3 F H (INT 63; 0:00FCH) - rezervováno (DOS)

 I N T    4 0 H (INT 64; 0:0100H) - přerušení od řadiče floppy disků
 I N T    4 1 H (INT 65; 0:0104H) - ukazatel na parametry pevného disku 0
 I N T    4 2 H (INT 66; 0:0108H) - vstupní bod EGA
 I N T    4 3 H (INT 67; 0:010CH) - ukazatel na inicializaci EGA
 I N T    4 4 H (INT 68; 0:0110H) - ukazatel na grafické znaky EGA
 I N T    4 5 H (INT 69; 0:0114H) - rezervováno (BIOS)
 I N T    4 6 H (INT 70; 0:0118H)  - uzatale na parametry pevného disku 1
 I N T    4 7 H (INT 71; 0:011CH) - rezervováno (BIOS)
 I N T    4 8 H (INT 72; 0:0120H) - klávesnice PC Jr
 I N T    4 9 H (INT 73; 0:0124H) - orientační kód klávesy PC Jr
 I N T    4 A H (INT 74; 0:0128H) - uživatelský časový alarm
 I N T    4 B H (INT 75; 0:012CH) - rezervováno (BIOS)
 I N T    4 C H (INT 76; 0:0130H) - rezervováno (BIOS)
 I N T    4 D H (INT 77; 0:0134H) - rezervováno (BIOS)
 I N T    4 E H (INT 78; 0:0138H) - rezervováno (BIOS)
 I N T    4 F H (INT 79; 0:013CH) - rezervováno (BIOS)
 I N T    5 0 H (INT 80; 0:0140H) - přerušení časovačem CMOS
 I N T    5 1 H (INT 81; 0:0144H) - rezervováno (BIOS)
 I N T    5 2 H (INT 82; 0:0148H) - rezervováno (BIOS)
 I N T    5 3 H (INT 83; 0:014CH) - rezervováno (BIOS)
 I N T    5 4 H (INT 84; 0:0150H) - rezervováno (BIOS)
 I N T    5 5 H (INT 85; 0:0154H) - rezervováno (BIOS)
 I N T    5 6 H (INT 86; 0:0158H) - rezervováno (BIOS)
 I N T    5 7 H (INT 87; 0:015CH) - rezervováno (BIOS)
 I N T    5 8 H (INT 88; 0:0160H) - rezervováno (BIOS)
 I N T    5 9 H (INT 89; 0:0164H) - rezervováno (BIOS)
 I N T    5 A H (INT 90; 0:0168H) - adaptér bloků (cluster) BIOS
 I N T    5 B H (INT 91; 0:016CH) - rezervováno (BIOS)
 I N T    5 C H (INT 92; 0:0170H) - síťový adaptér - BIOS
 I N T    5 D H (INT 93; 0:0174H) - rezervováno (BIOS)
 I N T    5 E H (INT 94; 0:0178H) - rezervováno (BIOS)
 I N T    5 F H (INT 95; 0:017CH) - rezervováno (BIOS)
 I N T    6 0 H (INT 96; 0:0180H) - uživatelské přerušení
 I N T    6 1 H (INT 97; 0:0184H) - uživatelské přerušení
 I N T    6 2 H (INT 98; 0:0188H) - uživatelské přerušení
 I N T    6 3 H (INT 99; 0:018CH) - uživatelské přerušení
 I N T    6 4 H (INT 100; 0:0190H) - uživatelské přerušení
 I N T    6 5 H (INT 101; 0:0194H) - uživatelské přerušení
 I N T    6 6 H (INT 102; 0:0198H) - uživatelské přerušení
 I N T    6 7 H (INT 103; 0:019CH) - driver rozšířené paměti EMM
 I N T    6 8 H (INT 104; 0:01A0H) - nepoužito
 I N T    6 9 H (INT 105; 0:01A4H) - nepoužito
 I N T    6 A H (INT 106; 0:01A8H) - nepoužito
 I N T    6 B H (INT 107; 0:01ACH) - nepoužito
 I N T    6 C H (INT 108; 0:01B0H) - pokračování systému
 I N T    6 D H (INT 109; 0:01B4H) - nepoužito
 I N T    6 E H (INT 110; 0:01B8H) - nepoužito
 I N T    6 F H (INT 111; 0:01BCH) - nepoužito
 I N T    7 0 H (INT 112; 0:01C0H) - hodiny reálného času (IRQ 8)
 I N T    7 1 H (INT 113; 0:01C4H) - řadič přerušení - IRQ 9/2
 I N T    7 2 H (INT 114; 0:01C8H) - řadič přerušení - IRQ 10
 I N T    7 3 H (INT 115; 0:01CCH) - řadič přerušení - IRQ 11
 I N T    7 4 H (INT 116; 0:01D0H) - řadič přerušení - IRQ 12
 I N T    7 5 H (INT 117; 0:01D4H) - koprocesor - IRQ 13
 I N T    7 6 H (INT 118; 0:01D8H) - přerušení od řadiče winch. AT - IRQ 14
 I N T    7 7 H (INT 119; 0:01DCH) - řadič přerušení - IRQ 15
 I N T    7 8 H (INT 120; 0:01E0H) - nepoužito
 I N T    7 9 H (INT 121; 0:01E4H) - nepoužito
 I N T    7 A H (INT 122; 0:01E8H) - nepoužito
 I N T    7 B H (INT 123; 0:01ECH) - nepoužito
 I N T    7 C H (INT 124; 0:01F0H) - nepoužito
 I N T    7 D H (INT 125; 0:01F4H) - nepoužito
 I N T    7 E H (INT 126; 0:01F8H) - nepoužito
 I N T    7 F H (INT 127; 0:01FCH) - nepoužito

 I N T    8 0 H (INT 128; 0:0200H)
  až
 I N T    F 0 H (INT 240; 0:03C0H) - rezervováno BASIC

 I N T    F 1 H (INT 241; 0:03C4H)
  až
 I N T    F F H (INT 255; 0:03FCH) - nepoužito
```
