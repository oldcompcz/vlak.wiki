```
                    Základy programování v ASSEMBLERU IBM PC
                    ----------------------------------------

Obsah:
         1.- instrukce procesoru 8086
               1.1. Registry procesoru 8086/8088
               1.2. Registr příznaků
               1.3. Adresace paměti, operandy
               1.4. Aritmetické operace
               1.5. Logické operace, rotace
               1.6. Řetězcové operace
               1.7. Větvení programu
               1.8. Přesuny dat
               1.9. Řídicí instrukce procesoru
         2.- základní služby BIOS
         3.- základní služby DOS
         3.- rezidentní programy
         4.-






                       1.1. Registry procesoru 8086/8088
                       ---------------------------------
  +----> 15 ............... 0
  |       7 ..... 0 7 ..... 0
+-+-----------^---------^---+
| AX    =    AH    +   AL   | akumulátor          --+ hlavní registry
| BX    =    BH    +   BL   | bázový registr        |
| CX    =    CH    +   CL   | čítací registr        |
| DX    =    DH    +   DL   | datový registr      --+
+---------------------------+
|            SP             | ukazatel zásobníku  --+ ukazatele
|            BP             | bázový ukazatel     --+
+---------------------------+
|            SI             | zdrojový index      --+ indexy
|            DI             | cílový index        --+
+---------------------------+
|            IP             | ukazatel instrukcí  --+ řízení programu
|          FLAGS            | registr příznaků    --+
+---------------------------+
|            CS             | kódový segment      --+ segmentové registry
|            DS             | datový segment        |
|            SS             | segment zásobníku     |
|            ES             | zvláštní segment    --+
+---------------------------+

                             1.2. Registr příznaků
                             ---------------------

 bit  0: CF přenos ........ nastaví se při přetečení aritmetické operace

 bit  2: PF parita ........ nastaví se při sudém počtu bitů 1 po aritm. operaci

 bit  4: AF pomocný přenos  nastaví se při přenosu z nižší poloviny operandu

 bit  6: ZF příznak nuly .. nastaví se, je-li výsledkem operace nula (shoda)

 bit  7: SF znaménko ...... odpovídá nejvyššímu bitu výsledku (1=záporný)

 bit  8: TF krokování ..... při nastavení každá instrukce vyvolá přerušení INT3

 bit  9: IF přerušení ..... při nastavení je povoleno přerušení (kromě NMI)

 bit 10: DF směr .......... při nastavení se ukazatele snižují, při 0 zvyšují

 bit 11: OF přeplnění ..... nastaví se při přetečení operace se znaménkem





                         1.3. Adresace paměti, operandy
                         ------------------------------
Paměť  se  adresuje  pomocí  20 bitů - tj. lze adresovat 1 MB paměti. Absolutní
adresa vznikne součtem segmentového registru * 16 s offsetovým registrem:

      segmentový registr (např. DS):  xxxx xxxx xxxx xxxx .... (16 bitů)
      offset        (např. SI + BX):  .... yyyy yyyy yyyy yyyy (16 bitů)
                                      ------------------------
      absolutní adresa                xxxx zzzz zzzz zzzz yyyy (20 bitů)

- konstanta (číslo 8 nebo 16 bitů)
- registr Al,BL,CL,DL, AH,BH,CH,DH, AX,BX,CX,DX, SP,BP, SI,DI, CS,DS,SS,ES
- index        [SI],    [SI+offset],    [SI+návěští],    implicitní segm. DS
- index        [DI],    [DI+offset],    [DI+návěští],    implicitní segm. DS
- báze         [BX],    [BX+offset],    [BX+návěští],    implicitní segm. DS
- báze         [BP],    [BP+offset],    [BP+návěští],    implicitní segm. SS !
- báze + index [BX+SI], [BX+SI+offset], [BX+SI+návěští], implicitní segm. DS
- báze + index [BX+DI], [BX+SI+offset], [BX+SI+návěští], implicitní segm. DS
- báze + index [BP+SI], [BP+SI+offset], [BP+SI+návěští], implicitní segm. SS !
- báze + index [BP+DI], [BP+SI+offset], [BP+SI+návěští], implicitní segm. SS !
- řetězová instrukce     zdroj DS:SI,  příjemce ES:DI

Varování: U  procesoru  80286  a  vyšší  se  nesmí  adresovat  slovo na přelomu
          segmentů (tj. nesmí být offset adresy slova = 0FFFFh) !

                            1.4. Aritmetické operace
                            ------------------------
AAA      - ASCII korekce po součtu BCD (AH <- 1. číslice, AL <- 2. číslice)
AAS      - ASCII korekce po odečítání (AH <- 1. číslice, AL <- 2. číslice)
DAA      - dekadická korekce po součtu (AL_H <- 1. číslice, AL_L <- 2. číslice)
DAS      - dekadická korekce po odečítání (AL_H <-1.číslice, AL_L <-2.číslice)

AAD      - ASCII korekce před dělením BCD (AL <- AH*10+AL, AH <- 0)
AAM      - ASCII korekce po násobení BCD (AH <- AL/10, AL <- AL MOD 10)

ADD      - aritmetický součet
ADC      - aritmetický součet s přičtením příznaku přenosu CF
SUB      - aritmetický rozdíl
SBB      - aritmetický rozdíl s odečtením příznaku přenosu CF

INC      - inkrementace (zvýšení o 1) - pozor, neovlivní příznak CF !
DEC      - dekrementace (snížení o 1) - pozor, neovlivní příznak CF !

DIV      - dělení bez znaménka (AX/op->AL,AH=zbytek) (DX:AX/op->AX,DX=zbytek)
IDIV     - dělení se znaménkem (AX/op->AL,AH=zbytek) (DX:AX/op->AX,DX=zbytek)
MUL      - násobení bez znaménka (AL*op->AX) (AX*op->DX:AX) (neplatí příznaky!)
IMUL     - násobení se znaménkem (AL*op->AX) (AX*op->DX:AX) (neplatí příznaky!)

CMP      - porovnání dvou operandů (příznaky přenosu jako při operaci SUB)

                          1.5. Logické operace, rotace
                          ----------------------------
AND      - logické AND
OR       - logické OR
XOR      - logické XOR (používá se pro nulování registrů - XOR BX,BX)
NEG      - negace operandu
NOT      - logická inverze operandu
TEST     - test operandu 1 operandem 2 (nastaví příznaky jako AND)


První  operand  pro  rotace může být libovolný kromě segmentů, druhý operand je
číslo 1 nebo registr CL a udává počet rotací.

RCL      - rotace vlevo, přes příznak CF (mění jen příznaky OF a CF)
RCR      - rotace vpravo přes příznak CF (mění jen příznaky OF a CF)
ROL      - rotace vlevo, kopie bitu 7 do příznaku CF (mění jen přízn. OF a CF)
ROR      - rotace vpravo, kopie bitu 7 do příznaku CF (mění jen přízn. OF a CF)
SAL      - aritm. posun vlevo, CF <- bit 7, bit 0 <- 0 (nastaví příznaky)
SAR      - aritm. posun vpravo, SF -> bit 7, bit 0 -> CF (nastaví příznaky)
SHL      - logický posun vlevo, CF <- bit 7, bit 0 <- 0 (nastaví příznaky)
SHR      - logický posun vpravo, 0 -> bit 7, bit 0 -> CF (nastaví příznaky)




                             1.6. Řetězcové operace
                             ----------------------
Po  provedení  každé  řetězcové  instrukce  se ukazatele posunou podle příznaku
směru  DF  nahoru  nebo  dolů.  Při  použití prefixu REP se řetězcová instrukce
opakuje CX krát (po provedení je v CX 0). Je-li CX=0, neprovede se ani jednou).
Prefix REPE se po provedení jednoho kroku opakuje pouze v případě shody operace
porovnání  (použití  při porovnání řetězců na shodu). Při použití prefixu REPNE
se operace opakuje jen při neshodě (použití při vyhledání znaku v řetězci).

CMPSB    - porovnání řetězců s velikostí bajt (význam  CMP DS:[SI],ES:[DI])
CMPSW    - porovnání řetězců s velikostí slovo (význam  CMP DS:[SI],ES:[DI])
LODSB    - načtení bajtu AL z řetězce DS:SI (význam MOV AL,DS:[SI])
LODSW    - načtení slova AX z řetězce DS:SI (význam MOV AX,DS:[SI])
MOVSB    - přesun bajtu z adresy DS:SI do adresy ES:DI
MOVSW    - přesun slova z adresy DS:SI do adresy ES:DI
SCASB    - porovnání AL s řetězcem ES:DI (význam CMP AL,ES:[DI])
SCASW    - porovnání AX s řetězcem ES:DI (význam CMP AX,ES:[DI])
STOSB    - uložení AL do adresy ES:DI (význam MOV ES:[DI],AL)
STOSW    - uložení AX do adresy ES:DI (význam MOV ES:[DI],AX)






                             1.7. Větvení programu
                             ---------------------
CALL     - vyvolání podprogramu (NEAR - uloží se IP, FAR - uloží se CS a IP)
RET      - návrat z podprogramu (NEAR - návrat IP, FAR - návrat IP a CS)
INT      - vyvolání přerušení číslo 0 až 255 (uloží se FLAGS, CS a IP)
INTO     - vyvolání přerušení INT 4 v případě, že je příznak přetečení OF
IRET     - návrat z obsluhy přerušení (navrátí IP, CS a FLAGS)
JMP      - nepodmíněný skok (typ SHORT, NEAR nebo FAR)
JA,JNBE  - skok, je-li nad = není pod ani shoda (je CF=0 a ZF=0)
JAE,JNB,JNC - skok, je-li nad nebo shoda = není pod = není přenos CF (je CF=0)
JB,JNAE,JC  - skok, je-li pod = není nad ani shoda = je přenos CF (je CF=1)
JBE,JNA  - skok, je-li pod nebo shoda = není nad (je CF=1 nebo CF=1)
JE,JZ    - skok, je-li shoda = je nula (je ZF=1)
JNE,JNZ  - skok, není-li shoda = není nula (je ZF=0)
JG,JNLE  - skok, je-li větší = není menší ani shoda (je ZF=0 a SF=OF)
JGE,JNL  - skok, je-li větší nebo shoda = není menší (je SF=OF)
JL,JNGE  - skok, je-li menší = není větší ani shoda (je SF<>OF)
JLE,JNG  - skok, je-li menší nebo shoda = není větší (je SF<>OF nebo ZF=1)
JO       - skok, je-li přetečení (je OF=1)
JNO      - skok, není-li přetečení (je OF=0)
JP,JPE   - skok, je-li parita = parita je sudá (PF=1)
JNP,JPO  - skok, není-li parita = parita je lichá (PF=0)
JS       - skok, je-li znaménko = je záporné (SF=1)
JNS      - skok, není-li znaménko = je kladné (SF=0)
JCXZ     - skok, je-li registr CX=0 (neovlivní příznaky)
LOOP     - snížení CX o 1 a skok, je-li CX<>0
LOOPE,LOOPZ - snížení CX o 1 a skok, je-li CX<>0 a zároveň je shoda/nula
LOOPNE,LOOPNZ - snížení CX o 1 a skok, je-li CX<>0 a zároveň není shoda/nula



                                1.8. Přesuny dat
                                ----------------
MOV      - přesun obsahu operandu 2 do operandu 1
LEA      - naplnění efektivní adresou (např. LEA AX,[BP+offset])
LDS      - naplnění registru i segmentu DS dvojslovem (např. LDS SI,[ukazatel])
LES      - naplnění registru i segmentu ES dvojslovem (např. LES DI,[ukazatel])
LAHF     - naplnění registru AH obsahem příznak. registru FLAGS - LOW
SAHF     - uložení registru AH do příznak. registru FLAGS - LOW
PUSH     - uložení slova do zásobníku (registr nebo adresa)
POP      - návrat slova ze zásobníku (registr nebo adresa, nesmí být CS)
PUSHF    - uložení registru příznaků do zásobníku
POPF     - návrat registru příznaků ze zásobníku
XCHG     - záměna dat
XLAT     - tabulkový převod (význam MOV AL,DS:[BX+AL])





                        1.9. Řídicí instrukce procesoru
                        -------------------------------
CBW      - konverze bajtu v AL na slovo v AX (s dodržením znaménka)
CWD      - konverze slova v AX na dvojslovo DX:AX (s dodržením znaménka)

CLC      - nulování příznaku přenosu CF
CMC      - doplněk příznaku přenosu CF (inverze)
STC      - nastavení příznaku přenosu CF

CLD      - nulování příznaku směru DF (bude směr nahoru)
STD      - nastavení příznaku směru DF (bude směr dolů)

CLI      - nulování příznaku přerušení (přerušení bude zakázáno)
STI      - nastavení příznaku přerušení (přerušení bude povoleno)

IN       - vstup z portu (povoleno IN AL,DX; IN AX,DX; IN AL,[n8]; IN AX,[n8])
OUT      - výstup na port (OUT DX,AL; OUT DX,AX; OUT [n8],AL; OUT [n8],AX)

ESC      - předání řízení koprocesoru
HLT,HALT - zastavení procesoru (pokračování po přerušení)
LOCK     - uzamčení sběrnice pro následující instrukci (proti přerušení a DMA)
NOP      - prázdná instrukce, nic se neprovede (jednobajtový kód 90h)
WAIT     - čekání (je-li vstup procesoru TEST aktivní)
```
