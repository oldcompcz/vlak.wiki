```
                                    D O S
                            (c) Miroslav Němeček

                  T a b u l k a   o d d í l ů   d i s k u
    Struktura hlavního zaváděcího sektoru:
+------------+------------+-----------------------------------------------+
|   offset   |  velikost  |                     obsah                     |
+------------+------------+-----------------------------------------------+
| 000H (  0) | 1BEH (446) | kód programu, který zavede a spustí zaváděcí  |
|            |            | sektor z aktivního oddílu disku               |
| 1BEH (446) |  10H ( 16) | položka oddílu 1                              |
| 1CEH (462) |  10H ( 16) | položka oddílu 2                              |
| 1DEH (478) |  10H ( 16) | položka oddílu 3                              |
| 1EEH (494) |  10H ( 16) | položka oddílu 4                              |
| 1FEH (510) |  02H (  2) | označení tabulky oddílů disku (AA55H)         |
+------------+------------+-----------------------------------------------+

    Struktura položky jednoho oddílu:
+------------+------------+-----------------------------------------------+
|   offset   |  velikost  |                     obsah                     |
+------------+------------+-----------------------------------------------+
|  00H ( 0)  |     1      | zaváděcí příznak: 0=neaktivní, 80H=aktivní    |
|  01H ( 1)  |     1      | začátek oddílu - číslo hlavy                  |
|  02H ( 2)  |     2      | začátek oddílu - sektor a válec zavád. sektoru|
|  04H ( 4)  |     1      | kód systému: 0=neznámý, 1=FAT 12b, 4=FAT 16b  |
|  05H ( 5)  |     1      | konec oddílu - číslo hlavy                    |
|  06H ( 6)  |     2      | konec oddílu - sektor a válec posledního sekt.|
|  08H ( 8)  |     4      | číslo počátečního relativního sektoru         |
|  0CH (12)  |     4      | velikost (celkový počet sektorů)              |
+------------+------------+-----------------------------------------------+
        ( číslo_válce * počet_sektorů_na_stopu * počet_hlav )
     +  ( číslo_hlavy * počet_sektorů_na_stopu )
     +  ( číslo_sektoru - 1 )
     --------------------------------------------------------
     =  číslo_relativního_sektoru

    Jednotlivé  oddíly  začínají  vždy  na  sudém čísle válce kromě prvního
oddílu,  který  může  začínat  na  válci 0, hlavě 0, sektoru 2 (sektor 1 je
obsazen hlavním zaváděcím sektorem).

    Když  zaváděcí  sektor  oddílu  přejímá  řízení, ukazuje registrový pár
DS:SI na položku tohoto oddílu v tabulce oddílů disku.


                 Z a v á d ě c í   s e k t o r   d i s k u
 Struktura:
+----------+----------+---------------------------------------------------+
|  offset  | velikost |                     obsah                         |
+----------+----------+---------------------------------------------------+
| 00H ( 0) |    3     | instrukce skoku na začátek programu zavaděče      |
| 03H ( 3) |    8     | identifikační jméno a verze (např. "IBM  3.2")    |
| 0BH (11) |    2     | počet bajtů na sektor                             |
| 0DH (13) |    1     | počet sektorů na alokační blok                    |
| 0EH (14) |    2     | počet rezervovaných sektorů (sektory před FAT)    |
| 10H (16) |    1     | počet tabulek FAT                                 |
| 11H (17) |    2     | počet položek základního (kořenného) adresáře     |
| 13H (19) |    2     | celkový počet sektorů na médiu (resp. oddílu DOS) |
| 15H (21) |    1     | popisovač média (stejná hodnota jako 1. bajt FAT) |
| 16H (22) |    2     | počet sektorů jedné tabulky FAT                   |
| 18H (24) |    2     | počet sektorů na stopu                            |
| 1AH (26) |    2     | počet čtecích/zápisových hlav (= povrchů disku)   |
| 1CH (28) |    2     | počet skrytých sektorů                            |
+----------+----------+---------------------------------------------------+
Popisovač média:
+----------+--------------------------------------------------------------+
|  hodnota |         typ média - definováno jako v DOS 3.2                |
+----------+--------------------------------------------------------------+
|   F8H    |  pevný disk                                                  |
|   F9H    |  disketa 5 1/4" HD, 2 strany, 15 sektorů na stopu            |
|   FCH    |  disketa 5 1/4" DD, 1 strana, 9 sektorů na stopu             |
|   FDH    |  disketa 5 1/4" DD, 2 strany, 9 sektorů na stopu             |
|          |  disketa 8" (formát IBM 3740) SD, 2 strany, 26 sekt./stopu   |
|   FEH    |  disketa 5 1/4" DD, 1 strana, 8 sektorů na stopu             |
|          |  disketa 8" (formát IBM 3740) SD, 1 strana, 26 sekt./stopu   |
|          |  disketa 8" DD, 2 strany, 26 sekt./stopu                     |
|   FFH    |  disketa 5 1/4" DD, 2 strany, 8 sektorů na stopu             |
+----------+--------------------------------------------------------------+
        +-+-+-+-+-+-+-+-+
        |7 6 5 4 3 2 1 0|
        +++++++++++++++++ bit
         | | | | | | | +-> 0: 1=2 strany; 0=nejsou 2 strany
                   | +---> 1: 1=8 sektorů; 0=není 8 sektorů
         1 1 1 1 1 +-----> 2: 1=vyjímatelný; 0=není vyjímatelný


                          T a b u l k a   F A T
         - (0)000H .................. volný alokační blok
         - (F)FF0H až (F)FF7H ....... rezervované alokační bloky
         - (F)FF7H .................. vadný blok (obsahuje vadný sektor)
         - (F)FF8H až (F)FFFH ....... konec alokačního řetězce souboru
         - (0)002H až (F)FEFH ....... číslo bloku následující v řetězci

                    A d r e s á ř o v á   p o l o ž k a
      +----------+-------+-------------------------------------------+
      |  offset  | délka |         název                             |
      +----------+-------+-------------------------------------------+
      | 00H ( 0) |   8   | jméno souboru                             |
      | 08H ( 8) |   3   | rozšíření jména souboru                   |
      | 0BH (11) |   1   | atributy souboru                          |
      | 0CH (12) |  10   | rezervováno                               |
      | 16H (22) |   2   | čas posledního zápisu                     |
      | 18H (24) |   2   | datum posledního zápisu                   |
      | 1AH (26) |   2   | počáteční alokační blok dat souboru       |
      | 1CH (28) |   4   | velikost souboru                          |
      +----------+-------+-------------------------------------------+
    - Atributy souboru udávají bližší údaje o souboru:
        +-+-+-+-+-+-+-+-+
        |7 6 5 4 3 2 1 0|
        +++++++++++++++++ bit
         | | | | | | | +-> 0 (  1): pouze čtení souboru (Read-only "R/O")
         | | | | | | +---> 1 (  2): skrytý soubor (Hidden "HID")
         | | | | | +-----> 2 (  4): systémový soubor (System "SYS")
         | | | | +-------> 3 (  8): návěští disku (Volume Label "VOL")
         | | | +---------> 4 ( 16): podadresář (Directory "DIR")
         | | +-----------> 5 ( 32): archivní soubor (Archive "ARC")
         | +-------------> 6 ( 64): rezervováno (musí být nastaven na 0)
         +---------------> 7 (128): rezervováno (musí být nastaven na 0)
    - Čas  posledního  záznamu:
       vyšší bajt (relat. adresa 17H):     nižší bajt (relat. adresa 16H):
       15  14  13  12  11  10   9   8       7   6   5   4   3   2   1   0
      +---+---+---+---+---+---+---+---+   +---+---+---+---+---+---+---+---+
      | H | H | H | H | H | M | M | M |   | M | M | M | S | S | S | S | S |
      +---+---+---+---+---+---+---+---+   +---+---+---+---+---+---+---+---+
       +- hodina (0-23) -+ +----- minuta (0-59) -----+ +- sekunda (0-29) +
                                                      (údaj se vynásobí 2*)
    - Datum posledního záznamu:
       vyšší bajt (relat. adresa 15H):     nižší bajt (relat. adresa 14H):
       15  14  13  12  11  10   9   8       7   6   5   4   3   2   1   0
      +---+---+---+---+---+---+---+---+   +---+---+---+---+---+---+---+---+
      | R | R | R | R | R | R | R | M |   | M | M | M | D | D | D | D | D |
      +---+---+---+---+---+---+---+---+   +---+---+---+---+---+---+---+---+
       +------ rok (0-119) ------+ +-- měsíc (1-12) -+ +--- den (1-31) --+
    (k údaji se přičte 1980, tj. 1980 až 2099)






    P r e f i x   p r o g r a m o v é h o   s e g m e n t u   ( P S P )
    Prefix programového segmentu má následující strukturu:
+--------+-------+--------------------------------------------------------+
| offset | délka |             popis                                      |
+--------+-------+--------------------------------------------------------+
|   00H  |   2   | instrukce INT 20H - ukončení programu (viz popis)      |
+--------+-------+--------------------------------------------------------+
|   02H  |   2   | vrchol  paměti  (adresa  segmentu  vrcholu  alokčaního |
|        |       | bloku paměti programu)                                 |
+--------+-------+--------------------------------------------------------+
|   04H  |   1   | rezervováno                                            |
+--------+-------+--------------------------------------------------------+
|   05H  |   1   | instrukce INT 21H - vyvolání funkce DOS (viz popis)    |
+--------+-------+--------------------------------------------------------+
|   06H  |   2   | volná paměť - počet volných bajtů v segmentu (pro COM) |
+--------+-------+--------------------------------------------------------+
|   08H  |   2   | rezervováno                                            |
+--------+-------+--------------------------------------------------------+
|   0AH  |   4   | adresa  ukončení  programu  (IP,CS).  Obsahuje původní |
|        |       | adresu   obsluhy   přerušení   pro  ukončení  programu |
|        |       | (INTú22H).  Adresa  INTú22H  může  být  změněna  podle |
|        |       | požadavků   uživatelského   programu.   Při   ukončení |
|        |       | programu DOS navrátí pomocí této položky původní obsah |
|        |       | vektoru INTú22H.                                       |
+--------+-------+--------------------------------------------------------+
|   0EH  |   4   | adresa  obsluhy uživatelského přerušení <Ctrl>-<Break> |
|        |       | (<Ctrl>-C)  (IP,CS).  Uživatelský program může obsluhu |
|        |       | uživatelského   přerušení   <Ctrl>-<Break>  (<Ctrl>-C) |
|        |       | (INTú23H)   změnit  podle  svých  požadavků.  DOS  při |
|        |       | ukončení   programu   navrátí  původní  obsah  vektoru |
|        |       | INTú23H z této položky.                                |
+--------+-------+--------------------------------------------------------+
|   12H  |   4   | adresa   obsluhy  kritických  chyb  (IP,CS).  Obsahuje |
|        |       | původní  adresu  obsluhy  kritických  chyb  (INTú24H). |
|        |       | Adresa   INTú24H  může  být  změněna  podle  požadavků |
|        |       | uživatelského  programu.  Při  ukončení  programu  DOS |
|        |       | navrátí  pomocí  této  položky  původní  obsah vektoru |
|        |       | INTú24H.                                               |
+--------+-------+--------------------------------------------------------+
|   16H  |   22  | rezervováno                                            |
+--------+-------+--------------------------------------------------------+
|   2CH  |    2  | prostředí - adresa segmentu prostředí DOS              |
+--------+-------+--------------------------------------------------------+
|   2EH  |   46  | rezervováno                                            |
+--------+-------+--------------------------------------------------------+
|   5CH  |   16  | neotevřený  standardní řídící blok souboru FCB1 (první |
|        |       | parametr příkazového řádku - nastaveno po startu)      |
+--------+-------+--------------------------------------------------------+
|   6CH  |   20  | neotevřený  standardní řídící blok souboru FCB2 (druhý |
|        |       | parametr příkazového řádku - nastaveno po startu)      |
+--------+-------+--------------------------------------------------------+
|   80H  |    1  | délka parametru - počet bajtů parametru příkaz. řádku; |
|        |       | současně též implicitní adresa diskových přenosů DTA   |
+--------+-------+--------------------------------------------------------+
|   81H  |  127  | parametr   příkazového  řádku  (zbytek  za  příkazem). |
|        |       | Používá se též jako standardní DTA (adresa 80H)        |
+--------+-------+--------------------------------------------------------+


             Ř í d í c í   b l o k   s o u b o r u   ( F C B )
    Struktura rozšířeného řídícího bloku souboru FCBE:
+----------+-----+------------------------+-------------------+----------+
|  offset  |délka|         název          |    inic. na       | nastaví  |
+----------+-----+------------------------+-------------------+----------+
|-07H (-7) |  1  | identifikátor FCBE     | FFH (255)         | uživatel |
|-06H (-6) |  5  | rezervováno            | musí být nuly     | uživatel |
|-01H (-1) |  1  | bajt atributů          | atribut souboru   | uživatel |
| 00H ( 0) |  1  | kód diskové jednotky   | specifikace disku | uživatel |
| 01H ( 1) |  8  | jméno souboru          | jméno souboru     | uživatel |
| 09H ( 9) |  3  | rozšíření jména souboru| typ souboru       | uživatel |
| 0CH (12) |  2  | aktuální blok          | 00H (0)           | DOS      |
| 0EH (14) |  2  | délka jednoho záznamu  | 80H (128)         | DOS      |
| 10H (16) |  4  | velikost souboru       | hodn. z adresáře  | DOS      |
| 14H (20) |  2  | datum posledního zápisu| hodn. z adresáře  | DOS      |
| 16H (22) |  2  | čas posledního zápisu  | hodn. z adresáře  | DOS      |
| 18H (24) |  8  | rezervováno            |                   |          |
| 20H (32) |  1  | aktuální záznam        | podle funkce      | uživatel |
| 21H (33) |  4  | relativní záznam       | podle funkce      | uživatel |
+----------+-----+------------------------+-------------------+----------+


     S t a n d a r d n í   i d e n t i f i k á t o r y   s o u b o r ů
 +-----------------+-------------------------------------+---------------+
 |   standardní    |                                     |               |
 |  identifikátor  |               název                 |   označení    |
 |     souboru     |                                     |               |
 +-----------------+-------------------------------------+---------------+
 |        0        |   standardní vstupní zařízení       |    Stdin      |
 |        1        |   standardní výstupní zařízení      |    Stdout     |
 |        2        |   standardní chybové zařízení       |    Stderr     |
 |        3        |   standardní doplňkové zařízení     |    Stdaux     |
 |        4        |   standardní tiskové zařízení       |    Stdprn     |
 +-----------------+-------------------------------------+---------------+


                         P r o s t ř e d í   D O S
  +-----------------------+----------------------------------------------+
  | tvar zápisu:          |    příklad použití v mnemotechnice ASM:      |
  +-----------------------+----------------------------------------------+
  | jméno_1=hodnota_1(0)  |  db   'COMSPEC=c:\command.com',0             |
  | jméno_2=hodnota_2(0)  |  db   'PROMPT=$P$G',0                        |
  |        :              |  db   'WP=c:\wordproc',0                     |
  | jméno_N=hodnota_N(0)  |  db   'PATH=d:\;c:\dos;c:\utility',0         |
  | (0)                   |  db   0                                      |
  +------------- Pro DOS 3.0 a vyšší: -----------------------------------+
  | (xxxx)                |  dw   1                                      |
  | řetězec_EXEC_1(0)     |  db   'C:\ACCTNG\AR001.EXE',0                |
  |      :                |  db   0                                      |
  | řetězec_EXEC_NN(0)    |                                              |
  | (0)                   |                                              |
  +-----------------------+----------------------------------------------+
Umístění zaváděcí cesty:
    Následujícím   za  posledním  řetězcem  ASCIIZ  prostředí  je  bajt  0,
indikující  konec  formálního  prostředí. Následující dva bajty představují
16-bitový  čítač  přídavných  řetězců  (tato hodnota je normálně 0001H). Za
touto  binární  hodnotou  můžete nalézt řetězec ASCIIZ specifikace souboru,
který byl použit funkcí DOS 4BH (EXEC) k načtení a odstartování programu.


       I n s t a l o v a t e l n é   d r i v e r y   z a ř í z e n í
Záhlaví zařízení:
+----------+-----------+----------------------------------------------+
|  offset: | velikost: |                   popis:                     |
+----------+-----------+----------------------------------------------+
| 00H ( 0) |    4      | adresa FAR následujícího zařízení v řetězci  |
| 04H ( 4) |    2      | atributy zařízení                            |
| 06H ( 6) |    2      | offsetová adresa rutiny strategie            |
| 08H ( 8) |    2      | offsetová adresa rutiny přerušení            |
| 0AH (10) |    8      | jméno zařízení                               |
+----------+-----------+----------------------------------------------+
- Atributy zařízení: Slovo atributů zařízení indikuje vlastnosti zařízení.
 +------+----------------------------------------------------------------+
 |  bit |                        význam                                  |
 +------+----------------------------------------------------------------+
 |   0  | 1 = standardní vstupní zařízení (stdin)                        |
 |   1  | 1 = standardní výstupní zařízení (stdout)                      |
 |   2  | 1 = standardní nulové zařízení (NUL:)                          |
 |   3  | 1 = hodinové zařízení (CLOCK)                                  |
 |  4,5 |   rezervováno (musí být 0)                                     |
 |   6  | 1 = podporuje logická zařízení                                 |
 | 7-10 |   rezervováno (musí být 0)                                     |
 |  11  | 1 = podporuje otevření/uzavření/výměnu média                   |
 |  12  |   rezervováno (musí být 0)                                     |
 |  13  | 1 = je zařízení s formátem NON-IBM (tj. nemá formát disku IBM) |
 |  14  | 1 = podporuje řízení zařízení přes kanál IOCTL (funkce 44H)    |
 |  15  | 1 = je znakové zařízení; 0 = je blokové zařízení               |
 +------+----------------------------------------------------------------+
Záhlaví požadavku:
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |    1     | délka tohoto požadavku (záhlaví a data)      |
  | 01H ( 1) |    1     | číslo jednotky (použito pouze pro blok. zař.)|
  | 02H ( 2) |    1     | kód povelu (00H-18H) specifikující požad.akci|
  | 03H ( 3) |    2     | stavové slovo zařízení (nastavuje driver)    |
  | 05H ( 5) |    8     | rezervováno                                  |
  +----------+----------+----------------------------------------------+
- Kód povelu:
  +------------+-----------------------------------------------+---------+
  | kód povelu | význam                                        | použití |
  +------------+-----------------------------------------------+---------+
  |  00H ( 0)  | inicializace zařízení                         |   Z,B   |
  |  01H ( 1)  | kontrola média                                |    B    |
  |  02H ( 2)  | vystavění bloku parametrů BIOS (BPB)          |    B    |
  |  03H ( 3)  | vstup kanálu pro ovládání zařízení (IOCTL)    |  Z,B,I  |
  |  04H ( 4)  | vstup (čtení ze zařízení)                     |   Z,B   |
  |  05H ( 5)  | nedestruktivní vstup                          |    Z    |
  |  06H ( 6)  | statut vstupu                                 |    Z    |
  |  07H ( 7)  | vyprázdnění vstupu                            |    Z    |
  |  08H ( 8)  | výstup (zápis na zařízení)                    |   Z,B   |
  |  09H ( 9)  | výstup s verifikací                           |   Z,B   |
  |  0AH (10)  | statut výstupu                                |    Z    |
  |  0BH (11)  | vyprázdnění výstupu                           |    Z    |
  |  0CH (12)  | výstup z kanálu pro ovládání zařízení (IOCTL) |  Z,B,I  |
  |  0DH (13)  | otevření zařízení               (DOS › 3.0)   |  Z,B,R  |
  |  0EH (14)  | uzavření zařízení               (DOS › 3.0)   |  Z,B,R  |
  |  0FH (15)  | výměna média                    (DOS › 3.0)   |   B,R   |
  |  13H (19)  | generování požadavku IOCTL      (DOS › 3.2)   |    I    |
  |  17H (23)  | poskytnutí logického zařízení   (DOS › 3.2)   |   Z,B   |
  |  18H (24)  | nastavení logického zařízení    (DOS › 3.2)   |   Z,B   |
  +------------+-----------------------------------------------+---------+
    Kódy použití: Z = driver znakového zařízení
                  B = blokové zařízení (především diskové drivery)
                  I = musí podporovat řídící kanál zařízení IOCTL
                  R = musí podporovat otevření/uzavření/výměnu média

- Stavové slovo zařízení:
 +------+----------------------------------------------------------------+
 |  bit |                        význam                                  |
 +------+----------------------------------------------------------------+
 |  0-7 | chybový kód (viz následující tabulka)                          |
 |   8  | 1 = akce provedena (po návratu z driveru vždy nastaven)        |
 |   9  | 1 = zaneprázdněn (pouze povely 06H a 0AH)                      |
 | 10-14| rezervováno                                                    |
 |  15  | 1 = nastala chyba                                              |
 +------+----------------------------------------------------------------+
     - Chybový  kód
          +-------------+-------------------------------------------+
          | chybový kód |                  význam                   |
          +-------------+-------------------------------------------+
          |  00H ( 0)   |    porušení ochrany zápisu                |
          |  01H ( 1)   |    neznámá jednotka                       |
          |  02H ( 2)   |    zařízení není připraveno               |
          |  03H ( 3)   |    neznámý povel                          |
          |  04H ( 4)   |    chyba kontrolního součtu (CRC)         |
          |  05H ( 5)   |    špatná délka struktury požadavku       |
          |  06H ( 6)   |    chyba vystavení                        |
          |  07H ( 7)   |    neznámé médium                         |
          |  08H ( 8)   |    sektor nenalezen                       |
          |  09H ( 9)   |    v tiskárně není papír                  |
          |  0AH (10)   |    chyba zápisu                           |
          |  0BH (11)   |    chyba čtení                            |
          |  0CH (12)   |    všeobecná chyba                        |
          |  0DH (13)   |    (rezervováno)                          |
          |  0EH (14)   |    (rezervováno)                          |
          |  0FH (15)   |    neplatná výměna disku (DOS › 3.0)      |
          +-------------+-------------------------------------------+
- Inicializace zařízení (kód povelu 0):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | výstup: počet jednotek definovaných tímto    |
  |          |          |         driverem (bloková zařízení)          |
  | 0EH (14) |    4     | výstup: konečná adresa rezidentního kódu     |
  | 12H (18) |    4     | vstup:  adresa řetězce ASCIIZ z CONFIG.SYS   |
  |          |          | výstup: adresa bloku parametrů BIOS (BPB)    |
  |          |          |         pro zařízení (bloková zařízení)      |
  | 16H (22) |    1     | číslo disku (0=A, 1=B atd.) (DOS › 3.0)      |
  +----------+----------+----------------------------------------------+
- Kontrola média (kód povelu 1): Driver určí, zda bylo médium vyměněno.
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | vstup:  bajt popisovače média (DOS testuje,  |
  |          |          |         zda byl změněn)                      |
  | 0EH (14) |    1     | výstup: FFH = médium bylo vyměněno           |
  |          |          |         01H = médium je nezměněné            |
  |          |          |         00H = není známé, zda bylo vyměněno  |
  | 0FH (15) |    4     | výstup: adresa řetězce ASCIIZ předchozího    |
  | 16H (22) |    1     |         identifikačního návěští (pokud bylo  |
  |          |          |         médium vyměněno a je podporováno     |
  |          |          |         rozpoznání výměny média              |
  +----------+----------+----------------------------------------------+
- Vystavění bloku parametrů BIOS (kód povelu 02H):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | vstup:  bajt popisovače média                |
  | 0EH (14) |    4     | vstup:  adresa bufferu (FAT sektor 0)        |
  | 12H (18) |    4     | výstup: adresa bloku parametrů BIOS (BPB)    |
  |          |          |         pro zařízení (bloková zařízení-disk) |
  +----------+----------+----------------------------------------------+
    Blok parametrů BIOS (BPB - délka 13 bajtů):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |    2     | bajtů na sektor                              |
  | 02H ( 2) |    1     | sektorů na alokační blok (cluster)           |
  | 03H ( 3) |    2     | zaváděcí a rezervované sektory               |
  | 05H ( 5) |    1     | počet alokačních tabulek souborů (FAT)       |
  | 06H ( 6) |    2     | maximální počet položek adresáře v zákl. adr.|
  | 08H ( 8) |    2     | celkový počet sektorů na médiu (v odděl.DOS) |
  | 0AH (10) |    1     | popisovač média (=1.bajt FAT)                |
  | 0BH (11) |    2     | počet sektorů v jedné alokační tab.soub.(FAT)|
  +----------+----------+----------------------------------------------+
- Vstup, výstup (povely 03H, 04H, 08H, 09H, 0CH):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | vstup:  bajt popisovače média                |
  | 0EH (14) |    4     | vstup:  adresa bufferu pro přenos dat (DTA)  |
  | 12H (18) |    2     | vstup:  počet bajtů (pro blokové zařízení    |
  |          |          |         počet sektorů)                       |
  | 14H (20) |    2     | vstup:  číslo počátečního sektoru (pouze pro |
  |          |          |         bloková zařízení)                    |
  | 16H (22) |    4     | výstup: adresa řetězce ASCIIZ identifikačního|
  |          |          |         návěští disku (pokud navrátí chybu   |
  |          |          |         zařízení 0FH - neplatná výměna)      |
  +----------+----------+----------------------------------------------+
- Nedestruktivní čtení (kód povelu 05H):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | výstup: hodnota bajtu, který je připraven    |
  |          |          |         v řetězci jako příští                |
  +----------+----------+----------------------------------------------+
- Generování požadavku IOCTL (kód 13H):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | vstup:  číslo funkce                         |
  | 0EH (14) |    1     | vstup:  číslo podfunkce                      |
  | 0FH (15) |    2     | vstup:  hodnota v SI ve funkci DOS 44H       |
  | 11H (17) |    4     | vstup:  hodnota předávaná v DI               |
  | 15H (21) |    4     | vstup:  adresa balíku dat IOCTL              |
  +----------+----------+----------------------------------------------+
- Poskytnutí/nastavení logického zařízení (kódy povelů 17H a 18H):
  +----------+----------+----------------------------------------------+
  |  offset  | velikost |                  popis                       |
  +----------+----------+----------------------------------------------+
  | 00H ( 0) |   13     | záhlaví požadavku                            |
  | 0DH (13) |    1     | vstup:  kód jednotky                         |
  |          |          | výstup: poslední vztažné zařízení            |
  | 0EH (14) |    1     | vstup:  kód povelu                           |
  | 0FH (15) |    2     | statut (nedokumentováno)                     |
  | 11H (17) |    4     | adresa (rezervováno)                         |
  +----------+----------+----------------------------------------------+

     D r i v e r   ř í z e n í   k o n z o l y   A N S I . S Y S
+---------------------------+---------------------------------------------+
|            syntaxe        |              funkce                         |
+---------------------------+---------------------------------------------+
| <ESC>[(řádek);(pozice)H   | nastavení pozice kurzoru (standardně        |
|                           | je 1;1 - levý horní roh)                    |
+---------------------------+---------------------------------------------+
| <ESC>[(řádek);(pozice)f   | stejná funkce jako předešlá                 |
+---------------------------+---------------------------------------------+
| <ESC>[(řádků)A            | přesun kurzoru nahoru (standardní počet     |
|                           | řádků je 1; nejde přes horní okraj)         |
+---------------------------+---------------------------------------------+
| <ESC>[(řádků)B            | přesun kurzoru dolů (standardní počet       |
|                           | řádků je 1; nejde přes spodní okraj)        |
+---------------------------+---------------------------------------------+
| <ESC>[(pozic)C            | přesun kurzoru vpravo; stand.=1             |
+---------------------------+---------------------------------------------+
| <ESC>[(pozic)D            | přesun kurzrou vlevo; stand.=1              |
+---------------------------+---------------------------------------------+
| <ESC>[2J                  | zrušení obrazovky, kurzor do počát.rohu     |
+---------------------------+---------------------------------------------+
| <ESC>[K                   | zrušení zbytku řádku                        |
+---------------------------+---------------------------------------------+
| <ESC>[6n                  | výstup akt.řádku a pozice ve formě:         |
|                           |      <ESC>[(řádek);(pozice)R                |
+---------------------------+---------------------------------------------+
| <ESC>[s                   | uložení akt. pozice kurzoru (viz <ESC>[u)   |
+---------------------------+---------------------------------------------+
| <ESC>[u                   | návrat kurzoru na posledně uloženou pozici  |
+---------------------------+---------------------------------------------+
| <ESC>[(atr.);...;(atr.)m  | nastavení atributů displeje. (atr.) jsou:   |
|                           |     0 normální (bílá na černé)              |
|                           |     1 zvýrazněné (zvýšená intenzita znaků)  |
|                           |     4 podtržené (pouze monochrom. displej)  |
|                           |     5 blikající                             |
|                           |     7 reverze (černá na bílé)               |
|                           |     8 nezobrazuje (pozadí=popředí)          |
|                           |    30 černé popředí                         |
|                           |    31 červené popředí                       |
|                           |    32 zelené popředí                        |
|                           |    33 žluté popředí                         |
|                           |    34 modré popředí                         |
|                           |    35 fialové popředí                       |
|                           |    36 modrozelené popředí                   |
|                           |    37 bílé popředí                          |
|                           |    40 černé pozadí                          |
|                           |    41 červené pozadí                        |
|                           |    42 zelené pozadí                         |
|                           |    43 žluté (hnědé) pozadí                  |
|                           |    44 modré pozadí                          |
|                           |    45 fialové pozadí                        |
|                           |    46 modrozelené pozadí                    |
|                           |    47 bílé pozadí                           |
+---------------------------+---------------------------------------------+
| <ESC>[=(mód)h             | nastavení šířky řádku obrazovky a videomódu |
|                           |     0 40x25 textový mód černá a bílá        |
|                           |     1 40x25 textový mód barevný             |
|                           |     2 80x25 textový mód černá a bílá        |
|                           |     3 80x25 textový mód barevný             |
|                           |     4 grafický mód 320x200 barevný          |
|                           |     5 grafický mód 320x200 černobílý        |
|                           |     6 grafický mód 640x200 černobílý        |
|                           |     7 přesun kurzoru na konci řádku na nový |
+---------------------------+---------------------------------------------+
| <ESC>[=7l                 | kurzor se z konce řádku nepřesune na nový ř.|
+---------------------------+---------------------------------------------+
| <ESC>[(číslo);...(číslo)p | předefinuje klávesu na jinou hodnotu; první |
|       nebo                | číslo (nebo první znak v řetězci) udává kód |
| <ESC>["(řetězec)"p        | klávesy, která má být předefinována, násle- |
|       nebo                | dující hodnoty jsou nové hodnoty klávesy    |
| <ESC>[(číslo);"řetězec"p  |   Následující příklad předefinuje klávesu   |
|       nebo                |   F10 tak, aby vypsala DIR<Enter>:          |
| různé kombinace           |      <ESC>[0;68;"DIR";13p                   |
|                           |   (viz rozšířené kódy kláves)               |
|                           | K navrácení kódů káves na jejich původní    |
|                           | hodnoty nastavte tyto klávesy na jejich     |
|                           | původní kódy; např. návrat hodnoty F10:     |
|                           |      <ESC>[0;68;0;68p                       |
+---------------------------+---------------------------------------------+


           D r i v e r   r o z š í ř e n é   p a m ě t i   E M S
    K  přístupu na obsluhu rozšířené paměti (EMS) použijte vektor přerušení
INT 67H s kódem funkce nastaveným v registru AH:
 
+----------------+--------------------------------------------------------+
|kód funkce (AH) |    význam                                              |
+----------------+--------------------------------------------------------+
|   40H (64)     | poskytnutí statutu EMM                                 |
|                | (použijte po ujištění se, že je EMM nainstalován)      |
|                |   výstup: AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   41H (65)     | poskytnutí fyzické adresy segmentu rámečku EMS         |
|                | (64K ve čtyřech 16K jednotkách)                        |
|                |   výstup: BX=adresa segmentu (pokud je AH=0)           |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   42H (66)     | poskytnutí celkové/volné paměti                        |
|                |   výstup: DX=celkový počet stránek EMS (16K každá)     |
|                |           BX=počet volných stránek EMS                 |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   43H (67)     | otevření identifikátoru EMM a přidělení stránky        |
|                |   vstup:  BX=počet požadovaných stránek                |
|                |   výstup: DX=identifikátor EMM (další operace)         |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   44H (68)     | mapování paměti                                        |
|                | (stránkování jedné ze čtyř přidělených stránek paměti  |
|                | do fyzického adresového prostoru)                      |
|                |   vstup:  AL=číslo fyzické stránky (0 až 3)            |
|                |           BX=logická stránka (0 až [n-1], kde          |
|                |               n je celkový počet stránek na ident.     |
|                |           DX=identifikátor EMM                         |
|                |   výstup: AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   45H (69)     | uzavření identifikátoru/uvolnění stránek               |
|                | (uvolní paměť přidělenou funkcí EMM 43H)               |
|                |   vstup:  DX=identifikátor EMM                         |
|                |   výstup: AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   46H (70)     | poskytnutí čísla verze EMM                             |
|                |   výstup: AL=číslo verze EMM v kódu BCD (0302H=3.2)    |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   47H (71)     | uložení mapovacího kontextu                            |
|                | (EMM uloží aktuální mapování fyzických na logické      |
|                | stránky EMM, takže programy nebo drivery zařízení      |
|                | mohou použít své vlastní mapování při svém běhu)       |
|                |   vstup:  DX=identifikátor EMM požadovaného procesu    |
|                |   výstup: AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   48H (72)     | navrácení mapovacího kontextu                          |
|                | (EMM navrátí stránkové mapování, které bylo uloženo    |
|                | předcházejícím volání funkce 47H se stejným identifi-  |
|                | kátorem. Diskové drivery a programy by měly toto       |
|                | použít přes návratem do aplikačního programu.)         |
|                |   vstup:  DX=ovladač EMM požadovaného procesu          |
|                |   výstup: AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   49H (73)     | rezervováno - pro EMM verze 3.2 nedefinováno           |
+----------------+--------------------------------------------------------+
|   4AH (74)     | rezervováno - pro EMM verze 3.2 nedefinováno           |
+----------------+--------------------------------------------------------+
|   4BH (75)     | počet stránek ovladače                                 |
|                | (navrací počet stránek EMS vlastněné identifikátorem)  |
|                |   vstup:  DX=identifikátor EMM (proces může mít více   |
|                |                                 než 1 identifikátor)   |
|                |   výstup: BX=počet logických 16-K stránek vlastněné    |
|                |              identifikátorem (1-512)                   |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   4CH (76)     | počet aktivních ovladačů                               |
|                | (používá se před voláním funkce EMM 4DH)               |
|                |   vstup:  BX=číslo aktivního identifikátoru            |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   4DH (77)     | poskytnutí informace o stránkách (všechny identif.)    |
|                | (navrací pole informací popisující kolik paměti EMS je |
|                | přiděleno aktivnímu identifikátoru)                    |
|                |   vstup:  ES:DI=adresa vyrovnávací paměti              |
|                |   výstup: BX=počet aktivních identifikátorů EMM        |
|                |           ES:DI=vyrovnávací paměť je zaplněna          |
|                |                 2-slovními položkami (počet je v BX).  |
|                |                 První slovo je číslo identifikátoru    |
|                |                 a druhé je celkový počet stránek       |
|                |                 vlastněných tímto identifikátorem      |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
|   4EH (78)     | poskytnutí/nastavení mapy zadané stránky               |
|                | (Tato funkce je navrhována k podpoře víceúlohového     |
|                | operačního systému pro umožnění plného ovládání EMS.   |
|                | Mapovací pole může obsahovat různé hardwarově závislé  |
|                | informace.)                                            |
|                |   vstup:  AL=číslo podfunkce                           |
|                |              AL=0 - poskytnutí mapovacích registrů     |
|                |                     do pole na adrese ES:DI            |
|                |              AL=1 - nastavení mapovacích registrů      |
|                |                     z pole na adrese DS:SI             |
|                |              AL=2 - poskytnutí a nastavení mapovacích  |
|                |                     registrů (kombinace funkcí 1 a 2)  |
|                |              AL=3 - dotaz na velikost vyrovnávací      |
|                |                     paměti potřebné pro funkce 0 až 2  |
|                |   výstup: AL=velikost bufferu mapovacích registrů (fn3)|
|                |           ES:DI=buffer obsahuje pole informací EMS     |
|                |                 (podfunkce 0 až 2)                     |
|                |           AH=statut EMM                                |
+----------------+--------------------------------------------------------+
Chyby (AH):
   +--------+----------------------------------------------------------+
   | statut |      význam                                              |
   +--------+----------------------------------------------------------+
   |  00H   |      žádná chyba; funkce byla úspěšná                    |
   |  80H   |      vnitřní chyba driveru EMM                           |
   |  81H   |      hardwarová chyba funkce paměťové desky EMS          |
   |  82H   |      EMM je zaneprázdněn                                 |
   |  83H   |      neplatný identifikátor                              |
   |  84H   |      požadovaná nedefinovaná funkce                      |
   |  85H   |      není volný žádný další identifikátor EMM            |
   |  86H   |      chyba v uložení nebo navrácení mapovacího kontextu  |
   |  87H   |      alokační požadavek byl delší než celková paměť EMS  |
   |  88H   |      alokační požadavek byl delší než volné stránky      |
   |  89H   |      nemůžete otevřít identifikátor s počtem stránek 0   |
   |  8AH   |      váš identifikátor nevlastní tak mnoho stránek       |
   |  8BH   |      nepovolené mapování - jsou definovány pouze fyzické |
   |        |      stránky 0 až 3                                      |
   |  8CH   |      prostor pro ukládání mapovacích kontextů je plný    |
   |  8DH   |      můžete uložit kontext pouze jednou na identifikátor |
   |  8EH   |      nemůžete navrátit kontext bez předchozího uložení   |
   |  8FH   |      parametr podfunkce není definovaný                  |
   +--------+----------------------------------------------------------+


                          P ř e r u š e n í   D O S

 I N T    2 0 H (INT 32; 0:0080H) - ukončení programu
    vstup:    CS = adresa segmentu prefixu programového segmentu
           +------------------------------+--------------------+
           | výstupní adresa              |  relativní adresa  |
           +------------------------------+--------------------+
           | ukončení programu (INT 22H)  |         0AH        |
           | <Ctrl>-<Break> (INT 23H)     |         0EH        |
           | kritická chyba (INT 24H)     |         12H        |
           +------------------------------+--------------------+

 I N T    2 1 H (INT 33; 0:0084H) - volání funkce DOS
    vstup:    AH = číslo funkce
              ostatní registry = obsah podle požadavků funkcí
    výstup:   podle specifikací jednotlivých funkcí

 I N T    2 2 H (INT 34; 0:0088H) - adresa ukončení programu

 I N T    2 3 H (INT 35; 0:008CH) - adresa obsluhy přerušení Ctrl-Break





 I N T    2 4 H (INT 36; 0:0090H) - adresa obsluhy kritických chyb
    vstup:    AX = doplňující informace o chybě
+---+---+---+---+---+---+---+---+-----------------------------------------+
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |                význam                   |
+---+---+---+---+---+---+---+---+-----------------------------------------+
| 0 | 0 | . | . | . | . | . | 0 | chyba čtení                             |
| 0 | 0 | . | . | . | . | . | 1 | chyba zápisu                            |
| 0 | 0 | . | . | . | 0 | 0 | . | chyba zahrnující systémové soubory DOS  |
| 0 | 0 | . | . | . | 0 | 1 | . | chyba zahrnující FAT disku              |
| 0 | 0 | . | . | . | 1 | 0 | . | chyba zahrnující adresář disku          |
| 0 | 0 | . | . | . | 1 | 1 | . | chyba zahrnující datový prostor disku   |
| 0 | 0 | . | . | 1 | . | . | . | možné opuštění operace s FAIL-chyba     |
| 0 | 0 | . | 1 | . | . | . | . | možné opuštění operace s RETRY-opakování|
| 0 | 0 | 1 | . | . | . | . | . | možné opuštění operace s IGNORE-ignorov.|
+---+---+---+---+---+---+---+---+-----------------------------------------+
              DI = kód chyby
 +--------------+-------------------------------------------------------+
 | chybový kód  |                      popis                            |
 +--------------+-------------------------------------------------------+
 |  00H ( 0)    |       pokus o zápis na disk chráněný proti zápisu     |
 |  01H ( 1)    |       neznámé číslo jednotky (diskové)                |
 |  02H ( 2)    |       disková jednotka není připravena                |
 |  03H ( 3)    |       neplatný příkaz                                 |
 |  04H ( 4)    |       chyba dat (chyba kontrolního součtu CRC)        |
 |  05H ( 5)    |       špatná délka struktury požadavku                |
 |  06H ( 6)    |       chyba při vystavení                             |
 |  07H ( 7)    |       neznámý typ média                               |
 |  08H ( 8)    |       sektor nenalezen                                |
 |  09H ( 9)    |       v tiskárně není papír                           |
 |  0AH (10)    |       chyba při zápisu                                |
 |  0BH (11)    |       chyba čtení                                     |
 |  0CH (12)    |       všeobecná, nespecifikovatelná chyba             |
 +--------------+-------------------------------------------------------+
              BP:SI = záhlaví zařízení
    Obsah  dat  v uživatelském zásobníku od vrcholu na dno zásobníku (první
položka dále popsaná je na vrcholu zásobníku, tedy naposledy uložená) je:
 
+----------+-------------------------------------------------------------+
|  SP      | hodnota BP, která byla uložena pomocnou instrukcí PUSH BP   |
|  SP +  2 | CS:IP ukazatel služby DOS, která vyvolala přerušení INT 24H |
|  SP +  6 | registr příznaků při přerušení ze služby DOS                |
|  SP +  8 | AX (uživatelský registr v okamžiku původní žádosti INT 21H) |
|  SP + 10 | BX                        -  "  -                           |
|  SP + 12 | CX                        -  "  -                           |
|  SP + 14 | DX                        -  "  -                           |
|  SP + 16 | SI                        -  "  -                           |
|  SP + 18 | DI                        -  "  -                           |
|  SP + 20 | BP                        -  "  -                           |
|  SP + 22 | DS                        -  "  -                           |
|  SP + 24 | ES                        -  "  -                           |
|  SP + 26 | CS:IP z programu, který původě vyvolal službu INT 21H       |
|  SP + 30 | registr příznaků z programu, který původně vyvolal službu   |
+----------+-------------------------------------------------------------+
    Při  návratu z přerušení instrukcí IRET (po obsluze chyby nebo pokusu o
její odstranění) bude DOS pokračovat v činnosti podle obsahu AL takto:

AL = 0 - ignorování chyby
   = 1 - opakování operace
   = 2 - ukončení programu prostřednictvím INT 23H (abortování)
   = 3 - návrat do aplikačního programu s ohlášením chyby DOS (› DOS 3.00)


 I N T    2 5 H (INT 37; 0:0094H) - absolutní čtení z disku
    vstup:    AL = číslo diskové jednotky (0=A, 1=B, atd.)
              DS:BX = adresa vyrovnávací paměti (kam se provede čtení)
              CX = počet sektorů, které se mají číst
              DX = počáteční relativní sektor (od začátku disku)
    výstup:   AX = chybový kód (je-li CF=1)
              příznaky = DOS ponechá registr příznaků v zásobníku !
AH:
 +--------------+-------------------------------------------------------+
 | chybový kód  |                      popis                            |
 +--------------+-------------------------------------------------------+
 |  01H (  1)   |       neplatný povel                                  |
 |  02H (  2)   |       adresová značka nenalezena                      |
 |  03H (  3)   |       pokud o zápis na disk chráněný proti zápisu     |
 |  04H (  4)   |       sektor nenalezen                                |
 |  05H (  5)   |       chyba funkce reset                              |
 |  07H (  7)   |       chyba aktivity diskových parametrů              |
 |  08H (  8)   |       přetečení DMA                                   |
 |  09H (  9)   |       chyba překročení okraje DMA                     |
 |  10H ( 16)   |       chyba dat CRC nebo ECC                          |
 |  11H ( 17)   |       možná chyba opravena pomocí ECC (AL = délka)    |
 |  20H ( 32)   |       chyba řadiče                                    |
 |  40H ( 64)   |       chybné vystavení                                |
 |  80H (128)   |       time-out diskové mechaniky                      |
 |  BBH (187)   |       nedefinovatelná chyba                           |
 |  FFH (255)   |       chyba rozpoznání operace                        |
 +--------------+-------------------------------------------------------+
    Chybové kódy navrácené v registru AL:
 +--------------+-------------------------------------------------------+
 | chybový kód  |                      popis                            |
 +--------------+-------------------------------------------------------+
 |  00H ( 0)    |       pokus o zápis na disk chráněný proti zápisu     |
 |  01H ( 1)    |       neznámé číslo jednotky (diskové)                |
 |  02H ( 2)    |       disková jednotka není připravena                |
 |  03H ( 3)    |       neplatný příkaz                                 |
 |  04H ( 4)    |       chyba dat (chyba kontrolního součtu CRC)        |
 |  05H ( 5)    |       špatná délka struktury požadavku                |
 |  06H ( 6)    |       chyba při vystavení                             |
 |  07H ( 7)    |       neznámý typ média                               |
 |  08H ( 8)    |       sektor nenalezen                                |
 |  09H ( 9)    |       v tiskárně není papír                           |
 |  0AH (10)    |       chyba při zápisu                                |
 |  0BH (11)    |       chyba čtení                                     |
 |  0CH (12)    |       všeobecná, nespecifikovatelná chyba             |
 +--------------+-------------------------------------------------------+


 I N T    2 6 H (INT 38; 0:0098H) - absolutní zápis na disk
    vstup:    AL = číslo diskové jednotky (0=A, 1=B, atd.)
              DS:BX = adresa vyrovnávací paměti (odkud se provede zápis)
              CX = počet sektorů, které se mají zapsat
              DX = počáteční relativní sektor (od začátku disku)
    výstup:   AX = chybový kód (je-li CF=1)
              příznaky = DOS ponechá registr příznaků v zásobníku !


 I N T    2 7 H (INT 39; 0:009CH) - ukončení s uchováním programu v paměti
    vstup:    CS:DX = první bajt následující po posledním bajtu programu
    výstup:   není návrat

 I N T    2 8 H (INT 40; 0:0080H) - časování úseků DOS

 I N T    2 E H (INT 46; 0:00B8H) - provedení povelu DOS
    vstup:    DS:SI = relativní  adresa  řetězce  obsahujícího  povel DOS k
                      provedení (musí být volná paměť k načtení programu)
    výstup:   není zřejmé, jak obdržet statut operace

 I N T    2 F H (INT 47; 0:00BCH) - přepínatelné přerušení (DOS)
    vstup:    AH = přepínací číslo
                   01H - rezidentní část povelu DOS 'PRINT'
                   02H - rezidentní část povelu DOS 'ASSIGN'
                   10H - rezidentní část povelu DOS 'SHARE'
                   03H až 7FH - rezervováno pro DOS
                   0B7H - rezidentní část povelu DOS 'APPEN'D
                   80H až 0FFH - možné použít jinými procesy
              AL = funkce, která bude vykonána přepínanou obsluhou
    výstup:   AX = chybový kód (pokud je CF = 1)
              AL = stav instalace (procesy DOS) (pokud je CF = 0)
                   00H - není instalován, instalace proběhla v pořádku
                   01H - není instalován, instalace neproběhla v pořádku
                   FFH - je již nainstalován

 I N T    2 F H / 0 1  ( A H = 1 ) - přepínatelné přerušení (PRINT)
    vstup:    AH = 01H
              AL = funkce, která bude vykonána přepínanou obsluhou
                 = 00H (0) - poskytnutí stavu instalace
                   01H (1) - předložení souboru k tisku
                   02H (2) - zrušení souboru z tiskové fronty
                   03H (3) - zrušení všech souborů z tiskové fronty
                   04H (4) - statut
                   05H (5) - konec statutu
                   0F8H až 0FFH - rezervováno pro DOS
    výstup:   AL = chybový kód (kromě funkce 00H a 04H)
                 = 01H ( 1) - neplatné číslo funkce
                   02H ( 2) - soubor nenalezen
                   03H ( 3) - cesta nenalezena
                   04H ( 4) - příliš mnoho otevřených souborů
                   05H ( 5) - požadavek odmítnut
                   06H ( 6) - neplatný identifikátor souboru
                   08H ( 8) - fronta plná
                   09H ( 9) - zaneprázdněn
                   0CH (12) - jméno příliš dlouhé (větší než 64 bajtů)
                   0FH (15) - neplatný disk

Funkce 00H (0) - poskytnutí stavu instalace
    vstup:    AH = 01H
              AL = 00H
    výstup:   AL = 00H - neinstalován, instalace proběhla v pořádku
                   01H - neinstalován, instalace neproběhla v pořádku
                   FFH - je již nainstalován

Funkce 01H (1) - předložení souboru k tisku
    vstup:    AH = 01H
              AL = 01H
              DS:DX = ukazatel na předkládaný balík
    výstup:   AX = chybový kód (viz výše)

Funkce 02H (2) - zrušení souboru z tiskové fronty
    vstup:    AH = 01H
              AL = 02H
              DS:DX = ukazatel na řetězec ASCIIZ specifikující rušený soub.
    výstup:   AX = chybový kód (viz výše)

Funkce 03H (3) - zrušení všech souborů z tiskové fronty (vyčištění fronty)
    vstup:    AH = 01H
              AL = 03H
    výstup:   žádný

Funkce 04H (4) - začátek statutu (prohlédnutí fronty)
    vstup:    AH = 01H
              AL = 04H
    výstup:   DX = čítač chyb
              DS:SI = ukazatel na tiskovou frontu

Funkce 05H (5) - konec statutu (uvolnění souborů k tisku)
    vstup:    AH = 01H
              AL = 05H
    výstup:   AX = chybový kód (viz výše)

 I N T    2 F H / 0 2  ( A H = 2 ) - přepínatelné přerušení (ASSIGN)
    vstup:    AH = 02H
              AL = 00H (0) - poskytnutí stavu instalace
    výstup:   AL = 00H - neinstalován, instalace proběhla v pořádku
                   01H - neinstalován, instalace neproběhla v pořádku
                   FFH - je již nainstalován

 I N T    2 F H / 1 0  ( A H = 1 6 ) - přepínatelné přerušení (SHARE)
    vstup:    AH = 10H
              AL = 00H (0) - poskytnutí stavu instalace
    výstup:   AL = 00H - neinstalován, instalace proběhla v pořádku
                   01H - neinstalován, instalace neproběhla v pořádku
                   FFH - je již nainstalován

 I N T    2 F H / B 7  ( A H = 1 8 3 ) - přepínatelné přerušení (APPEND)
    vstup:    AH = B7H
              AL = 00H (0) - poskytnutí stavu instalace
    výstup:   AL = 00H - neinstalován, instalace proběhla v pořádku
                   01H - neinstalován, instalace neproběhla v pořádku
                   FFH - je již nainstalován
```
