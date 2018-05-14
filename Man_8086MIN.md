```
      +-------------------------------------------------------------+
      |  I n s t r u k c e   p r o c e s o r u   8 0 8 6 / 8 0 8 8  |
      +-------------------------------------------------------------+
                           (c) Miroslav Němeček

                             Registr příznaků
 
       15 14 13 12 11 10 09 08   07 06 05 04 03 02 01 00
      +--+--+--+--+--+--+--+--+ +--+--+--+--+--+--+--+--+
      |--|--|--|--|OF|DF|IF|TF| |SF|ZF|--|AF|--|PF|--|CF|
      +--+--+--+--+--+--+--+--+ +--+--+--+--+--+--+--+--+
                    |  |  |  |    |  |     |     |     +- přenos
                    |  |  |  |    |  |     |     +------- sudá parita
                    |  |  |  |    |  |     +------------- pomocný přenos
                    |  |  |  |    |  +------------------- nula
                    |  |  |  |    +---------------------- záporné znaménko
                    |  |  |  +--------------------------- krokový režim
                    |  |  +------------------------------ povol. přerušení
                    |  +--------------------------------- směr přenosu dolů
                    +------------------------------------ přeplnění

     P ř e h l e d   i n s t r u k c í   m i k r o p r o c e s o r u

 A A A        - ASCII korekce po součtu                    Příznaky:
Význam:       if (AL & 0Fh) > 9 or (AF = 1) then      O D I T S Z A P C
                   AL <-- AL + 6                      ? - - - ? ? * ? *
                   AH <-- AH + 1
                   AF <-- 1; CF <-- 1
              else
                   AF <-- 0; CF <-- 0
              AL <-- AL & 0Fh

 A A D        - ASCII korekce před dělením                 Příznaky:
Význam:       AL <-- AH * 10 + AL                     O D I T S Z A P C
              AH <-- 0                                ? - - - * * ? * ?

 A A M        - ASCII korekce po násobení                  Příznaky:
Význam:       AH <-- AL / 10                          O D I T S Z A P C
              AL <-- AL MOD 10                        ? - - - * * ? * ?

 A A S        - ASCII korekce po odečítání                 Příznaky:
Význam:       if (AL & 0Fh) > 9 or (AF = 1) then      O D I T S Z A P C
                   AL <-- AL - 6                      ? - - - ? ? * ? *
                   AH <-- AH - 1
                   AF <-- 1; CF <-- 1
              else
                   AF <-- 0; CF <-- 0
              AL <-- AL & 0Fh

 A D C        - aritmetický součet s příznakem přenosu     Příznaky:
Význam:       [op1] <-- [op1] + [op2] + CF            O D I T S Z A P C
                                                      * - - - * * * * *

 A D D        - aritmetický součet                         Příznaky:
Význam:       [op1] <-- [op1] + [op2]                 O D I T S Z A P C
                                                      * - - - * * * * *

 A N D        - logické AND                                Příznaky:
Význam:       [op1] <-- [op1] AND [op2]               O D I T S Z A P C
                                                      0 - - - * * ? * 0

 C A L L      - volání procedury                           Příznaky:
Význam:       if FAR CALL (mezisegmentové volání)         neovlivněny
                   PUSH CS
                   CS <-- cílový_segment
              PUSH IP
              IP <-- cílový_offset

 C B W        - konverze bajtu na slovo                    Příznaky:
Význam:       if (AL < 80h) then                          neovlivněny
                   AH <-- 0
              else
                   AH <-- 0FFh

 C L C        - nulování příznaku přenosu CF               Příznaky:
Význam:       CF <-- 0                                O D I T S Z A P C
                                                      - - - - - - - - 0

 C L D        - nulování příznaku směru DF                 Příznaky:
Význam:       DF <-- 0                                O D I T S Z A P C
                                                      - 0 - - - - - - -

 C L I        - nulování příznaku povolení přeruš.IF       Příznaky:
Význam:       IF <-- 0                                O D I T S Z A P C
                                                      - - 0 - - - - - -

 C M C        - doplněk příznaku přenosu CF                Příznaky:
Význam:       CF <--  - CF                            O D I T S Z A P C
                                                      - - - - - - - - *

 C M P        - porovnání dvou operandů                    Příznaky:
Význam:       nastavení příznaků podle výsledku       O D I T S Z A P C
              operace [op1] - [op2]                   * - - - * * * * *

 C M P S      - porovnání řetězců (bajtů nebo slov)        Příznaky:
Význam:       CMP [DS:SI], [ES:DI] (nastaví příznaky) O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   SI <-- SI + n   (n = 1 pro bajt,
                   DI <-- DI + n     2 pro slovo)
              else
                   SI <-- SI - n
                   DI <-- DI - n

 C M P S B    - porovnání řetězců bajtů                    Příznaky:
Význam:       CMP [DS:SI], [ES:DI] (nastaví příznaky) O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   SI <-- SI + 1
                   DI <-- DI + 1
              else
                   SI <-- SI - 1
                   DI <-- DI - 1

 C M P S W    - porovnání řetězců slov                     Příznaky:
Význam:       CMP [DS:SI], [ES:DI] (nastaví příznaky) O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   SI <-- SI + 2
                   DI <-- DI + 2
              else
                   SI <-- SI - 2
                   DI <-- DI - 2

 C W D        - konverze slova na dvojité slovo            Příznaky:
Význam:       if (AX < 8000H)                             neovlivněny
                   DX <-- 0
              else
                   DX <-- FFFFH

 D A A        - dekadická korekce po součtu                Příznaky:
Význam:       if (AL & 0FH) > 9 or (AF = 1)           O D I T S Z A P C
                   AL <-- AL + 6                      ? - - - * * * * *
                   AF <-- 1
              else AF <-- 0
              if (AL > 9FH) or (CF = 1)
                   AL <-- AL + 60H
                   CF <-- 1
              else CF <-- 0



 D A S        - dekadická korekce pro odečítání            Příznaky:
Význam:       if (AL & 0FH) > 9 or (AF = 1)           O D I T S Z A P C
                   AL <-- AL - 6                      ? - - - * * * * *
                   AF <-- 1
              else AF <-- 0
              if (AL > 9FH) or (CF = 1)
                   AL <-- AL - 60H
                   CF <-- 1
              else CF <-- 0

 D E C        - dekrementace operandu                      Příznaky:
Význam:       [op1] <-- [op1] - 1                     O D I T S Z A P C
                                                      * - - - * * * * -

 D I V        - dělení bez znaménka                        Příznaky:
Význam:       AL <-- AX / [op1]     ; op1 je bajt     O D I T S Z A P C
              AH <-- zbytek                           ? - - - ? ? ? ? ?

         nebo AX <-- DX:AX / [op1]  ; op1 je slovo
              DX <-- zbytek

 E S C        - předání řízení koprocesoru

 H L T        - zastavení procesoru

 I D I V      - celočíselné dělení (se znaménkem)          Příznaky:
Význam:       AL <-- AX / [op1]     ; op1 je bajt     O D I T S Z A P C
              AH <-- zbytek                           ? - - - ? ? ? ? ?

         nebo AX <-- DX:AX / [op1]  ; op1 je slovo
              DX <-- zbytek

 I M U L      - celočíselné dělení (se znaménkem)           Příznaky:
Význam:       AX <-- AL * [op1]    ; operandem bajt     O D I T S Z A P C
                                                        * - - - ? ? ? ? *
         nebo DX:AX <-- AX * [op1] ; operandem slovo

 I N          - vstup bajtu nebo slova z I/O portu         Příznaky:
Význam:       akumulátor <-- [port]                       neovlivněny

 I N C        - inkrementace operandu                      Příznaky:
Význam:       [op1] <-- [op1] + 1                     O D I T S Z A P C
                                                      * - - - * * * * -

 I N T        - přerušení                                  Příznaky:
Význam:       PUSHF                                   O D I T S Z A P C
              TF <-- 0                                0 0 - - - - - - -
              IF <-- 0
              CALL FAR (číslo_přerušení * 4)

 I N T O      - přerušení při přetečení                   Příznaky:
Význam:       if (OF = 1)                             O D I T S Z A P C
                 PUSHF                                0 0 - - - - - - -
                 TF <-- 0
                 IF <-- 0
                 CALL FAR (10H)

 I R E T      - návrat z přerušení                         Příznaky:
Význam:       POP IP                                  O D I T S Z A P C
              POP CS                                  r r r r r r r r r
              POPF

 J A          - skok, je-li nad                            Příznaky:
Význam:       skok, je-li CF = 0 a ZF = 0                 neovlivněny

 J A E        - skok, je-li nad nebo shoda                 Příznaky:
Význam:       skok, je-li CF = 0                          neovlivněny


 J B          - skok, je-li pod                            Příznaky:
Význam:       skok, je-li CF = 1                          neovlivněny

 J B E        - skok, je-li pod nebo shodný                Příznaky:
Význam:       skok, je-li CF = 1 nebo ZF = 1              neovlivněny

 J C          - skok, je-li příznak přenosu CF             Příznaky:
Význam:       skok, je-li CF = 1                          neovlivněny

 J C X Z      - skok, je-li registr CX = 0
Význam:       skok, je-li registr CX = 0

 J E          - skok, je-li rovnost                        Příznaky:
Význam:       skok, je-li ZF = 1                          neovlivněny

 J G          - skok, je-li větší                          Příznaky:
Význam:       skok, je-li ZF = 0 a SF = OF                neovlivněny

 J G E        - skok, je-li větší nebo shodný              Příznaky:
Význam:       skok, je-li SF = OF                         neovlivněny

 J L          - skok, je-li menší                          Příznaky:
Význam:       skok, je-li SF <> OF                        neovlivněny

 J L E        - skok, je-li menší nebo shodný              Příznaky:
Význam:       skok, je-li SF <> OF nebo ZF = 1            neovlivněny

 J M P        - nepodmíněný skok                           Příznaky:
Význam:       skok vždy                                   neovlivněny

 J N A        - skok, není-li nad
    Instrukce JNA je synonymum pro JBE. Viz popis instrukce JBE.

 J N A E      - skok, není-li nad ani shodný
    Instrukce JNAE je synonymum pro JB. Viz popis instrukce JB.

 J N B        - skok, není-li pod
    Instrukce JNB je synonymum pro JAE. Viz popis instrukce JAE.

 J N B E      - skok, není-li pod ani shodný
    Instrukce JNBE je synonymum pro JA. Viz popis instrukce JA.

 J N C        - skok, není-li příznak přenosu CF           Příznaky:
Význam:       skok, je-li CF = 0                          neovlivněny

 J N E        - skok, není-li shodný                       Příznaky:
Význam:       skok, je-li ZF = 0                          neovlivněny

 J N G        - skok, není-li větší
    Instrukce JNG je synonymum pro JLE. Viz popis instrukce JLE.

 J N G E      - skok, není-li větší ani shodný
    Instrukce JNGE je synonymum pro JL. Viz popis instrukce JL.

 J N L        - skok, není-li menší
    Instrukce JNL je synonymum pro JGE. Viz popis instrukce JGE.

 J N L E      - skok, není-li menší ani shodný
    Instrukce JNLE je synonymum pro JG. Viz popis instrukce JG.

 J N O        - skok, není-li příznak přetečení OF         Příznaky:
Význam:       skok, je-li OF = 0                          neovlivněny

 J N P        - skok, není-li příznak parity PF (tj. je parita lichá)
Význam:       skok, je-li PF = 0                           Příznaky:
                                                          neovlivněny

 J N S        - skok, není-li příznak znaménka SF          Příznaky:
Význam:       skok, je-li SF = 0                          neovlivněny
 J N Z        - skok, není-li příznak nuly ZF
    Instrukce JNZ je synonymum pro JNE. Viz popis instrukce JNE.

 J O          - skok, je-li příznak přetečení OF           Příznaky:
Význam:       skok, je-li OF = 1                          neovlivněny

 J P          - skok, je-li příznak parity PF (tj. je parita sudá)
Význam:       skok, je-li PF = 1                           Příznaky:
                                                          neovlivněny
 J P E        - skok, je-li parita sudá
    Instrukce JPE je synonymum pro JP. Viz popis instrukce JP.

 J P O        - skok, je-li parita lichá
    Instrukce JPO je synonymum pro JNP. Viz popis instrukce JNP.

 J S          - skok, je-li příznak znaménka SF            Příznaky:
Význam:       skok, je-li SF = 1                          neovlivněny

 J Z          - skok, je-li příznak nuly ZF
    Instrukce JZ je synonymum pro JE. Viz popis instrukce JE.

 L A H F      - naplnění registru AH obsahem příznakového registru
Význam:       bity AH:         příznakové bity:            Příznaky:
              7 6 4 2 0   <--     S Z A P C               neovlivněny

 L D S        - naplnění registru ukazatelem s použitím DS
Význam:       DS <-- [op2 + 2]                             Příznaky:
              [op1] <-- [op2]                             neovlivněny

 L E A        - naplnění efektivní adresou                 Příznaky:
Význam:       [op1] <-- adresa [op2]                      neovlivněny

 L E S        - naplnění registru ukazatelem s použitím ES
Význam:       DS <-- [op2 + 2]                             Příznaky:
              [op1] <-- [op2]                             neovlivněny

 L O C K      - uzamčení sběrnice                          Příznaky:
Význam:       uzamkne sběrnici                            neovlivněny

 L O D S      - načtení řetězce (bajt nebo slovo)         Příznaky:
Význam:       Akumulátor <-- [DS:SI]                     neovlivněny
              if DF = 0
                   SI <-- SI + n   (n = 1 pro bajt, 2 pro slovo)
              else
                   SI <-- SI - n

 L O D S B    - naplnění akumulátoru bajtovým řetězcem    Příznaky:
Význam:       AL <-- [DS:SI]                             neovlivněny
              if DF = 0
                   SI <-- SI + 1
              else
                   SI <-- SI - 1

 L O D S W    - naplnění akumulátoru řetězcem slov        Příznaky:
Význam:       AX <-- [DS:SI]                             neovlivněny
              if DF = 0
                   SI <-- SI + 2
              else
                   SI <-- SI - 2

 L O O P      - čítací smyčka                             Příznaky:
Význam:       CX <-- CX - 1                              neovlivněny
              if (CX <> 0)
                   JMP  krátké_návěští

 L O O P E    - čítací smyčka, je-li shoda                Příznaky:
Význam:       CX <-- CX - 1                              neovlivněny
              if (CX <> 0) and ZF = 1
                   JMP  krátké_návěští

 L O O P N E  - čítací smyčka, není-li shoda              Příznaky:
Význam:       CX <-- CX - 1                              neovlivněny
              if (CX <> 0) and ZF = 0
                   JMP  krátké_návěští

 L O O P N Z  - čítací smyčka, pokud není nula
    LOOPNZ je synonymum pro instrukci LOOPNE. Viz popis instrukce LOOPNE.

 L O O P Z    - čítací smyčka, je-li nula
    LOOPZ je synonymum pro instrukci LOOPE. Viz popis instrukce LOOPE.

 M O V        - přesun dat (bajt nebo slovo)              Příznaky:
Význam:       příjemce <-- zdroj                         neovlivněny

 M O V S      - přesun řetězce (bajt nebo slovo)          Příznaky:
Význam:       [ES:DI] <-- [DS:SI]                        neovlivněny
              if DF = 0
                   SI <-- SI + n   (n = 1 pro bajt,
                   DI <-- DI + n     2 pro slovo)
              else
                   SI <-- SI - n
                   DI <-- DI - n

 M O V S B    - přesun bajtového řetězce                  Příznaky:
Význam:       [ES:DI] <-- [DS:SI]                        neovlivněny
              if DF = 0
                   SI <-- SI + 1
                   DI <-- DI + 1
              else
                   SI <-- SI - 1
                   DI <-- DI - 1

 M O V S W    - přesun řetězce slov                       Příznaky:
Význam:       [ES:DI] <-- [DS:SI]                        neovlivněny
              if DF = 0
                   SI <-- SI + 2
                   DI <-- DI + 2
              else
                   SI <-- SI - 2
                   DI <-- DI - 2

 M U L        - násobení bez znaménka                       Příznaky:
Význam:       AX <-- AL * [op1]    ; operandem bajt     O D I T S Z A P C
                                                        * - - - ? ? ? ? *
         nebo DX:AX <-- AX * [op1] ; operandem slovo

 N E G        - negace                                    Příznaky:
Význam:       [op1] <--  - [op1] (dvojkový doplněk)   O D I T S Z A P C
                                                      * - - - * * * * *

 N O P        - prázdná operace                            Příznaky:
Význam:       žádná funkce                                neovlivněny

 N O T        - logická negace                             Příznaky:
Význam:       NOT    [op1] <--  NOT[op1]                  neovlivněny

 O R          - logické OR                                Příznaky:
Význam:       [op1] <-- [op1] OR [op2]                O D I T S Z A P C
                                                      0 - - - * * ? * 0

 O U T        - výstup bajtu nebo slova na I/O port        Příznaky:
Význam:       [port] <-- akumulátor                       neovlivněny

 P O P        - vyjmutí slova ze zásobníku                 Příznaky:
Význam:       [op1] <-- (SP)                              neovlivněny
              SP <-- SP + 2


 P O P F      - vyjmutí registru příznaků ze zásobníku     Příznaky:
Význam:       příznakový_registr <-- (SP)             O D I T S Z A P C
              SP <-- SP + 2                           r r r r r r r r r

 P U S H      - uložení slova do zásobníku                 Příznaky:
Význam:       SP <-- SP - 2                               neovlivněny
              (SP) <-- [op1]

 P U S H F    - uložení registru příznaků do zásobníku     Příznaky:
Význam:       SP <-- SP - 2                               neovlivněny
              (SP) <-- registr_příznaků

 R C L        - rotace vlevo přes příznakový bit přenosu CF
Význam:       +----->--------------------+                 Příznaky:
            +-+--+   +-----------------+ |            O D I T S Z A P C
            | CF +-<-+  operand [op1]  +<+            * - - - - - - - *
            +----+   +-----------------+

 R C R        - rotace vpravo přes příznakový bit přenosu CF
Význam:      +---------------------<----+                  Příznaky:
             | +-----------------+   +--+-+           O D I T S Z A P C
             +>+  operand [op1]  +->-+ CF |           * - - - - - - - *
               +-----------------+   +----+

 R E P        - opakování instrukce
Význam:       while CX <> 0       ; pro MOVS, LODS, STOS   Příznaky:
                   provedení instrukce                    neovlivněny
                   CX <-- CX - 1
              ------------------------
              while CX <> 0       ; pro CMPS, SCAS
                   provedení instrukce
                   CX <-- CX - 1
                   if ZF = 0 přerušení smyčky

 R E P E      - opakování instrukce, pokud je shoda
    Instrukce REPE je synonymum pro instrukci REP. Viz popis instrukce REP.

 R E P N E    - opakování instrukce, pokud není shoda
Význam:       while CX <> 0       ; pro MOVS, LODS, STOS   Příznaky:
                   provedení instrukce                    neovlivněny
                   CX <-- CX - 1
              ------------------------
              while CX <> 0       ; pro CMPS, SCAS
                   provedení instrukce
                   CX <-- CX - 1
                   if ZF = 1 přerušení smyčky  ; toto je jediný rozdíl
                                               ; mezi REP a REPNE

 R E P N Z    - opakování instrukce, pokud není nula
    Instrukce  REPNZ  je synonymum pro instrukci REPNE. Viz popis instrukce
REPNE.

 R E P Z      - opakování instrukce, pokud je nula
    Instrukce REPZ je synonymum pro instrukci REP. Viz popis instrukce REP.

 R E T        - návrat z procedury
Význam:       POP  IP
              if FAR RETURN (vnitrosegmentová instrukce)
                   POP CS
              SP <-- SP + volitelná hodnota (pokud je specifikována)

 R O L        - rotace vlevo                               Příznaky:
Význam:            +------->-------------+            O D I T S Z A P C
            +----+ | +-----------------+ |            * - - - - - - - *
            | CF +<+<+  operand [op1]  +<+
            +----+   +-----------------+



 R O R        - rotace vpravo                              Příznaky:
Význam:     +------------<--------+                   O D I T S Z A P C
            | +-----------------+ | +----+            * - - - - - - - *
            +>+  operand [op1]  +>+>+ CF |
              +-----------------+   +----+

 S A H F      - uložení registru AH do příznakového registru
Význam:       bity příznak. reg.     bity AH              Příznaky:
                  S Z A P C     <-- 7 6 4 2 0         O D I T S Z A P C
                                                      - - - - * * * * *

 S A L        - aritmetický posun vlevo                    Příznaky:
Význam:     +----+   +-----------------+              O D I T S Z A P C
            | CF +-<-+  operand [op1]  +-<- 0         * - - - * * ? * *
            +----+   +-----------------+

 S A R        - aritmetický posun vpravo                   Příznaky:
Význam:     +----+   +-----------------+   +----+     O D I T S Z A P C
            | SF +->-+  operand [op1]  +->-+ CF |     * - - - * * ? * *
            +----+   +-----------------+   +----+

 S B B        - odečtení s příznakem přenosu CF            Příznaky:
Význam:       [op1] <-- [op1] - [op2] - CF            O D I T S Z A P C
                                                      * - - - * * * * *

 S C A S      - porovnání řetězce (bajt nebo slovo)        Příznaky:
Význam:       CMP akumulátor,[ES:DI]                  O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   DI <-- DI + n   (n = 1 pro bajt,
                                     2 pro slovo)
              else
                   DI <-- DI - n

 S C A S B    - porovnání bajtového řetězce                Příznaky:
Význam:       CMP akumulátor,[ES:DI]                  O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   DI <-- DI + 1
              else
                   DI <-- DI - 1

 S C A S W    - porovnání řetězce slov                     Příznaky:
Význam:       CMP akumulátor,[ES:DI]                  O D I T S Z A P C
              if DF = 0                               * - - - * * * * *
                   DI <-- DI + 2
              else
                   DI <-- DI - 2

 S H L        - logický posun vlevo                        Příznaky:
Význam:     +----+   +-----------------+              O D I T S Z A P C
            | CF +-<-+  operand [op1]  +-<- 0         * - - - * * ? * *
            +----+   +-----------------+

 S H R        - logický posun vpravo                       Příznaky:
Význam:           +-----------------+   +----+        O D I T S Z A P C
             0 ->-+  operand [op1]  +->-+ CF |        * - - - * * ? * *
                  +-----------------+   +----+

 S T C        - nastavení příznaku přenosu CF              Příznaky:
Význam:       CF <-- 1                                O D I T S Z A P C
                                                      - - - - - - - - 1

 S T D        - nastavení příznaku směru DF                Příznaky:
Význam:       DF <-- 1                                O D I T S Z A P C
                                                      - 1 - - - - - - -

 S T I        - nastavení příznaku povolení přer.IF        Příznaky:
Význam:       IF <-- 1                                O D I T S Z A P C
                                                      - - 1 - - - - - -

 S T O S      - uložení řetězce (bajtů nebo slov)         Příznaky:
Význam:       [ES:DI] <-- Akumulátor                     neovlivněny
              if DF = 0
                   DI <-- DI + n   (n = 1 pro bajt,
                                     2 pro slovo)
              else
                   DI <-- DI - n

 S T O S B    - uložení řetězce bajtů                     Příznaky:
Význam:       [ES:DI] <-- AL                             neovlivněny
              if DF = 0
                   DI <-- DI + 1
              else
                   DI <-- DI - 1

 S T O S W    - uložení řetězce slov                      Příznaky:
Význam:       [ES:DI] <-- AX                             neovlivněny
              if DF = 0
                   DI <-- DI + 2
              else
                   DI <-- DI - 2

 S U B        - odečítání                                 Příznaky:
Význam:       [op1] <-- [op1] - [op2]                 O D I T S Z A P C
                                                      * - - - * * * * *

 T E S T      - test                                      Příznaky:
Význam:       [op1] AND [op2]  ; nastavení příznaků   O D I T S Z A P C
              CF <-- 0                                0 - - - * * ? * 0
              OF <-- 0

 W A I T      - čekání                                     Příznaky:
Význam:       žádná funkce                                neovlivněny

 X C H G      - záměna registrů                            Příznaky:
Význam:       [op1] <--> [op2]                            neovlivněny

 X L A T      - tabulkový převod                           Příznaky:
Význam:       AL <-- (BX + AL)                            neovlivněny

 X O R        - logické XOR (výhradní nebo)                Příznaky:
Význam:       [op1] <-- [op1] XOR [op2]               O D I T S Z A P C
                                                      0 - - - * * * * 0

```
