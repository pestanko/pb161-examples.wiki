Program vytvoří jednoduchou objektovou hierarchii vozidel tak, aby bylo možné vytvořit frontu vozidel čekajících u benzínové pumpy na dočerpání paliva. Pumpa neví, s jakým typem vozidla právě pracuje, stačí ji rozhraní pro dočerpání paliva. Pumpa má nádrž s definovaným počátečním množstvím paliva, které může autům dočerpat, poté již není dále dočerpáváno. Jednotlivá vozidla mají při příjezdu k pumpě různou úroveň zbývajícího paliva v nádrži. Jednotlivé vozidla jsou postupně popořadě obsluhována a je jim doplněna jejich nádrž na maximální objem. Program umožní výpis stavu nádrží před a po ukončení tankování.

## Funkční požadavky
* Program zavede vhodně rozhranní definující vozidlo s metodami vhodnými pro provedení dočerpání paliva (včetně zjištění, kolik paliva se reálně použilo na dočerpání) a zjištění jeho aktuálního stavu.
* Program deklaruje alespoň dva konkrétní typy vozidel s různým maximálním objemem nádrže
* Program vytváří instanci pumpy s uživatelsky definovatelným množstvím paliva pro dočerpávání
* Program vytvoří dynamicky alespoň 10 objektů vozidel do vhodného STL kontejneru a stanoví náhodně jejich počáteční zaplnění nádrže (celková velikost nádrže je dána typem vozidla).
* Před začátkem čerpání se vypíše aktuální stav naplnění nádrží jednotlivých vozidel
* Provede se postupné dočerpávání vozidel, končí se při vyčerpání dostupného paliva pumpy
* Po uzavření čerpací stanice z důvodu vyčerpání dostupného paliva se již další doplňování nádrží neprovádí
* Po vyčerpání dostupného paliva v pumpě se provede výpis aktuálního stavu naplnění nádrží jednotlivých vozidel
## Formální požadavky:
* Použijte vhodně virtuální metody a dědičnost
* Použijte vhodně konstantní metody
* Použijte vhodně konstruktory
* Použijte vhodný STL kontejner na uchování objektů vozidel
* Objekty jednotlivých vozidel jsou alokovány dynamicky. Pumpa pracuje s objekty prostřednitvím jejich společného rozhranní.
* Vytvořte main, který demonstruje použití navržené hierarchie
* Budou dodržovány zásady zapouzdření a dobrých programovacích postupů

Při vypracování příkladu můžete používat své vlastní kódy a dokumentaci nalezenou na internetu. Není povoleno spolupracovat s někým dalším
Zadání je záměrně volnější (při nejasnostech se ptejte cvičího). Na rozdíl od domácích úkolů nemusíte splnit přesně definované rozhraní a chování, naopak máte prostor si řešení navrhnout dle vlastního rozmyslu. Zápočtový příklad bude zadán přesněji, ale ne o mnoho - schopnost analyzovat zadání je klíčová.