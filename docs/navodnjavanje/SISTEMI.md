# Sistemi za navodnjavanje

Osmisliti različite automatizovane sisteme za navodnjavanje, koji najbolje pristaju različitim uslovima. 

## Gotov komplet i ručno sastavljen gravitacioni razvod

Za jednu leju izaberi komplet kap po kap deklarisan za mali pritisak ili sastavi isti sklop od čiste posude sa poklopcem, priključka sa zaptivkom, ručnog ventila, filtera i kratkog voda sa kapaljkama predviđenim za gravitaciju. Posudu postavi na stabilan oslonac odgovarajuće nosivosti, a na kraju voda ostavi ispust za ispiranje. Za prvu probu otvori ventil ručno. Pri punoj i skoro praznoj posudi sakupi vodu iz prve i poslednje kapaljke tokom istog vremena. Ako je razlika velika, skrati vod, podeli ga na zone ili izaberi kapaljke za niži radni pritisak. · [Provera pritiska, protoka i ujednačenosti](navodnjavanje.md#provera-pritiska-protoka-i-ujednačenosti)

## Scenario 1: bez struje, rezervoar za kišnicu

Voćnjak bez struje i gradske vode, ima rezervoar za kišnicu od 1000L. rezervoar nije na visini i nema previše jak pritiska. voda normalno teče iz česme. na česmu se može prikačiti crevo.

### Zalivanje slobodnim padom

Voda iz rezervoara gravitaciono ide kroz crevo do voćaka.

Na izlaz rezervoara postaviti baterijski tajmer sa ventilom ili Arduino koji otvara motorni kuglasti ventil. 

Ventil treba da radi bez minimalnog pritiska.

Bonus: Rezervoar postaviti na platformu, pa koristiti gravitaciju radi većeg pritiska.

### Zalivanje pumpom

Solarni panel i baterija napajaju pumpu koja potiskuje vodu iz rezervoara u sistem kap po kap. Arduino ili gotov tajmer uključuje pumpu po rasporedu ili prema vlažnosti tla.

### Solarni komplet

Postaviti gotov komplet sa solarnim panelom, pumpom i programatorom za zalivanje iz rezervoara, bez Arduina. Mali kompleti namenjeni saksijama odgovaraju samo malom delu voćnjaka.

## Scenario 2: struja, bunar i bazen 

Voćnjak sa dostupnom strujom, bez gradske vode. Ima bunar koji radi na pumpu sa crevom. Takođe ima kolektorski bazen koji se ne koristi, za koji je verovatno potrebna pumpa za izvlačenje vode.

### Bunarska pumpa

Postojeću bunarsku pumpu povezati na sistem kap po kap i uključivati programatorom preko sklopke za motor (Arduino ili kupovni kontroler).

Takođe se može uključivati preko pametne utičnice (ili tajmera za utičnicu). 

### Kolektorski bazen

U bazen postaviti odgovarajuću potopnu pumpu ili pored njega površinsku pumpu, uz filter, pa vodu slati do voćaka. Kontroler uključuje pumpu po rasporedu, a plovak je isključuje kada nema dovoljno vode.

## Scenario 3: bez struja, voda u burićima

Voćnjak bez struje. Vode ima u metalnim burićima (od 100 ili 200L) raspoređenim duž voćnjaka.

### Male solarne pumpe za buriće

Svako bure dobija malu pumpu sa solarnim panelom, baterijom i tajmerom. Pumpa zaliva okolne voćke, a senzor nivoa je zaustavlja kada se bure isprazni.

Za obližnje voćke moguće koristiti i gravitacione kapljače ili keramičke dozatore povezane sa buretom.

## Scenario 4: bez struje i vode

Voćnjak bez struje i vode. I bez hladovine. Voćke su spržene, zakržljale i redovno se suše.

### Sakupljanje kišnice

Napraviti neku površinu za sakupljanje kiše u rezervoar ili bazen, pa zalivati gravitaciono ili solarnom pumpom.

### Ole

Ola je neglaziran glinen ćup zakopan do grla između biljaka. Voda kroz zidove polako ulazi u okolno tlo, pa je dovoljno da je dopunjavaš iz kante ili bureta. [Bainbridge (2001)](https://ideas.repec.org/a/eee/agiwat/v48y2001i2p79-88.html) u preglednom radu u *Agricultural Water Management* opisuje zakopane ćupove kao jedan od najefikasnijih tradicionalnih načina navodnjavanja za male proizvođače. [University of Arizona Extension](https://extension.arizona.edu/sites/extension.arizona.edu/files/pubs/az1911-2021.pdf) procenjuje uštedu od 60–70% u odnosu na uobičajeno zalivanje. Navodi i da za razmak između ola nema dovoljno istraživanja, i da mladu biljku treba zalivati i spolja dok koren ne dođe do ole. Pokrij grlo poklopcem i pred mraz izvadi ili isprazni olu. Za probu ukopaj jednu olu između nekoliko biljaka i beleži koliko vode dosipaš.

## Zajednički proračun za sve scenarije

- **Potreba zone.** Zbir protoka svih istovremeno aktivnih kapljača daje potreban protok. Na primer, 20 stabala × 2 kapljača × 2 l/h = **80 l/h** pri propisanom radnom pritisku. Za 10 l po stablu u tom primeru potrebno je **2,5 sata i 200 l**. Proveri stvarni protok i količinu u probnoj zoni.
- **Izbor pumpe.** Na krivoj pumpe nađi radnu tačku za protok zone i ukupnu visinu dizanja. Na visinsku razliku dodaj gubitke u cevima, filteru i spojnicama i pritisak potreban na ulazu u zonu, izražen kao visina vodenog stuba. Za pumpu koja samo puni otvoren rezervoar, krajnja tačka je uliv u rezervoar.
- **Filtriranje i podela na zone.** Filter biraj prema vodi i zahtevu proizvođača kapljača. Predvidi pristup filteru i ispust za pranje krajeva vodova. Odvoj zone koje imaju različite visine, dužine ili potrebe za vodom.
- **Automatika.** Kontroler treba da zaustavi pumpu pri niskom nivou vode i da spreči rad protiv zatvorenog razvoda. Pre izbora tajmera ili pametne utičnice za motor proveri dozvoljeno induktivno opterećenje i startnu struju. Za stalnu instalaciju kod vode električar bira upravljanje motorom i zaštitu prema pumpi i uslovima montaže.
- **Proba.** Pusti prvo jednu zonu. Proveri protok na kraju reda, signal niskog nivoa, zatvaranje i ponovno pokretanje posle prekida napajanja. Za rezervoar dodatno proveri zaustavljanje punjenja i putanju preliva. [Merenje na razvodu](navodnjavanje.md#merenje-pre-izbora-razvoda) · [Solarna pumpa bez baterije](../solarna-energija.md#dnevne-varijante-bez-baterije)
