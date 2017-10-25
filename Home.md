## Návrh riešenia


# 1. Analýza

## **1.1. SDN - softvérovo definované siete**

SDN využíva princíp fyzickej separácie sieťovej vrstvy riadenia od smerovacej vrstvy. Bežné sieťové zariadenia, tu vystriedali kontrolér a forwarder._Kontrolérovláda forwardery a určuje kam majú smerovať správy. Následne si forwarder plní svoju tabuľku tokov, aby podľa nej mohol smerovať pakety, na ktoré sa už predtým pýtal kontroléra.

Táto architektúra je dynamická, škálovateľnejšia, lacnejšia, rýchlejšia a vhodná pre vysokú záťaž siete. Rozdeľuje sieťové a smerovacie funkcie, a tak nám umožňuje priamo naprogramovať kontrolu nad sieťou. Takže pri zmenách už nie je potrebné, konfigurovať niekoľko smerovačov v topológii, ale stačí naprogramovať jeden kontrolér.

## **1.2. Firewall**

Dá sa preložiť ako &quot;ochrana pred neoprávneným prístupom&quot;. Je to sieťové zariadenie, alebo v iných prípadoch softvér, ktorého úlohou je na základe pravidiel, filtrovať premávku a odfiltrovať tak nechcenú komunikáciu, alebo najlepšie útok. V sieti by sa mal nachádzať najbližšie k pripojeniu do verejnej siete, dokonca by mal oddeľovať privátnu od verejnej, pretože tam najlepšie odchytí hneď podozrivú komunikáciu. **       **

## **1.3. ACL**

Prístupové zoznamy sú základnou štruktúrou pre obmedzenie premávky v sieti. Pozostávajú z pravidiel, ktoré majú dve akcie - povoliť a zamietnuť. Tie sa vykonajú, ak sa premávka zhoduje s pravidlami, ktoré sú definované v rámci záznamu. Z hľadiska použiteľnosti poznáme dva typy zoznamov - štandardné a rozšírené. Štandardné sú jednoduchým filtrom, kde je možné definovať pre akciu iba zdrojovú IP adresu, či už samostatného koncového zariadenia, alebo aj siete. Naproti tomu rozšírené ponúkajú ďalšie porovnávacie metriky pre väčšiu špecifikáciu a kontrolu - cieľovú IP adresu, protokol, a aj samotné aplikačné porty. Na konci každého zoznamu sa nachádza implicitné zakázanie každej ďalšej premávky. Po vytvorení takéto zoznamu je potrebné ho aplikovať na rozhranie a to buď vo vstupnom alebo výstupnom smere.

## 1.4. Existujúce riešenie

Vychádzame z implementácie aplikácie L2-L4 Firewall pre SDN kontrolér z článku _Building L2-L4 Firewall Using SDN_. Táto aplikácia posiela kontroléru, v tomto prípade je použitý kontrolér POX, nové pravidlá, na základe ktorých plní tabuľku tokov prepínača (_forwarder_). Všetky pravidlá spolu tvoria prístupový zoznam (Access list - ACL).Aplikácia je ovládaná pomocou grafického rozhrania, pre zjednodušenie ovládania a prevenciu chýb. Používateľ týmto môže v aplikácií pridávať alebo mazať pravidlá pre sieťový firewall. Komunikácia, ktorá splní všetky kritéria jedného z pravidiel bude zablokovaná - využívanie princípu tzv. čiernej listiny (_BlackListing_). Kritéria, ktoré podliehajú kontrole zahŕňajú zdrojovú a cieľová MAC a IP adresu, protokol štvrtej vrstvy a čísla portov. Premávka, ktorá nesplní ani jedno z pravidiel, nie je zablokovaná.

Naše riešenie pre aplikovanie pravidiel firewallu využíva proaktívny prístup, čiže pravidlá sa pridajú a aplikujú do tabuliek tokov hneď po pridaní. Taktiež uvažujeme nie jeden, ale viacero forwarderov v zapojenej topológii, pričom používateľ bude mať možnosť si v aplikácií zvoliť, na ktorom prepínači chce sieťovú komunikáciu blokovať. Samozrejme bude k dispozícii aj možnosť zvoliť všetky súčasne. Používateľovi sa zobrazí aj informácia o aktuálnej sieťovej topológii, podľa ktorej môže ľahšie uvažovať aplikovanie pravidiel.

# 2. Návrh

##  2.1. Funkcia firewallu v SDN

Na nasledujúcom obrázku môžeme vidieť, tabuľku _forwarderu_ a _Distributed Firewall (DFW)._ Ten budeme napĺňať pravidlami z nášho GUI, a to z niekoľkých dôvodov. Kvôli prehľadnosti a vyhnutiu sa zahlteniu tabuľky 0, a lepšej kontroly vykonávania a aplikovania pravidiel, budú pravidlá firewallu uložené práve v druhej tabuľke - DFW.

Na začiatku prehľadávania tabuľky tokov (_flow table_), sa najprv prejde do tabuľky 1, kde budú uložené naše pravidlá, zadané cez grafické rozhranie aplikácie. Pri smerovaní sa _forwarder_ najprv pozrie do tejto tabuľky, vďaka návestiu &quot;_GoTO Table 1_&quot;, na začiatku tabuľky 0. V prípade zhody pravidla s práve analyzovaným paketom, sa pozrie na akciu. Akcia sa nachádza na konci pravidla v DFW, tabuľke 1. Keď sa tam nachádza _continue,_ tak sa vráti do tabuľky 0, a pokračuje v klasickom L2 smerovaní. V prípade prítomnosti akcie _drop_, sa nevracia do tabuľky 0, a rovno sa paket zahadzuje. Keď sa prejde celá tabuľka 1, a nenájde sa pravidlo, ktoré by sa zhodovalo s práve analyzovaným paketom, prejde sa plynulo pomocou pravidla _continue_ bez ďalších parametrov, späť do tabuľky 0.

Aplikácia bude spravovať Firewall ACL (DFW Table1) tabuľky pre všetky _forwardery_ spravované kontrolérom. Informácie o obsahu FirewalALC na _forwarderoch_, si bude aplikácia vedieť stiahnuť a skontrolovať so svojou lokálnou verziou (napr. Aby mala aplikácia po reštartovaní aktuálne informácie). V aplikácií budú zobrazené informácie o sieťovej topológií.

### Obrázok 1: Tabuľka tokov forwarderu
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-74148-74196-65786/blob/master/docs/pics/tables_internal.jpg)

## 2.2. Návrh grafického rozhrania

Grafické rozhranie ponúka používateľovi jednoduchý prístup ku topológii a prístupovým zoznamom. Vybraním _forwareru_ z ponuky si vie pozrieť aktuálne aplikované ACL, vybrane zmazať a/alebo pridať nové.

### Obrázok 2: Mockup grafického rozhrania
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-74148-74196-65786/blob/master/docs/pics/mockup.jpg)

##   2.3. Logický dátový model

Logický dátový model odráža vnútornú štruktúru medzi jednotlivými prvkami aplikácie. V našom návrhu uvažujeme štyri objekty:

**Controller -** Obsahuje informácie o kontroléry (IP adresa, číslo portu...) a zoznam forwarderov, ktoré spravuje.

**Forwarder -** Obsahuje informácie o forwardery (názov, tabuľka tokov...) a prístupové zoznamy pre firewall spravovaný aplikáciou.

**Firewall ACL** - Obsahuje informácie o pravidlách firewallu (ACL Rule), podľa ktorých sa rozhoduje, či paket prepošle ďalej, alebo ho zahodí.

**ACL Rule** – samotné pravidlo prístupového zoznamu, podľa ktorého prebieha porovnávanie premávky a následná akcia.

### Obrázok 3: Logický dátový model
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-74148-74196-65786/blob/master/docs/pics/data_model.jpg)

# 3. Overenie riešenia
##   3.1. Testovacia topológia

Nasledujúci obrázok odzrkadľuje vzorovú topológiu, pre ktorú je možné použiť testovacie scenáre uvedené v časti 3.2 – testovacie scenáre.

![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-74148-74196-65786/blob/master/docs/pics/testing_topo.jpg)

##   3.2. Testovacie scenáre

Predpokladáme nasledujúce pridelenie IP adries pre koncové uzly:

| Zariadenie | IP adresa |
| --- | --- |
| Host 1 | 10.0.0.1 |
| Host 2 | 10.0.0.2 |
| Host 3 | 10.0.0.3 |

Aplikácia pravidiel prístupových zoznamov pre jednotlivé forwardery je nasledovná:

| Poradie v FW ACL | Forwarder | Pravidlo |
| --- | --- | --- |
| 1 | FW1 | deny tcp host 10.0.0.2 any eq ssh |
| 2 | FW1 | permit tcp 10.0.0.0 0.0.0.255 any eq ssh |
| 3 | FW1 | permit ip any any (implicitne na konci) |
| 1 | FW2 | deny udp any any eq tftp |
| 2 | FW2 | deny icmp 10.0.0.0 0.0.0.255 host 10.0.0.2 |
| 3 | FW2 | permit ip any any (implicitne na konci) |
| 1 | FW3 | deny tcp any host 10.0.0.2 eq telnet |
| 2 | FW3 | permit tcp any any eq telnet |
| 3 | FW3 | deny tcp 10.0.0.0 0.0.0.255 host 10.0.0.3 eq 80 |
| 4 | FW3 | permit ip any any (implicitne na konci) |

Všetky pravidlá v tomto scenári sú aplikované na všetkých portoch forwaderov vo vstupnom smere.