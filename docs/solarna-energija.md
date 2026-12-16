# Solarna energija

Za voćnjak bez mreže koji treba samo da podigne vodu, kreni od **solarne pumpe sa regulatorom koja radi danju i puni rezervoar**. Ako potrošač može da radi samo kad ima dovoljno sunca, možeš izostaviti i bateriju i skladištenje vode. Na priključenom objektu računaj koliko dnevne potrošnje možeš da pokriješ malim mrežnim sistemom.

## Pasivno i toplotno korišćenje

- **Kućica i plastenik.** Pristup zimskom suncu i spoljna letnja zasena planiraju se zajedno. Plasteniku obezbedi provetravanje tokom toplih dana. [Toplotna zaštita kućice](kucica.md)
- **Solarna sušara.** Kolektor greje vazduh koji prolazi oko plodova. Pogledaj [put vazduha kroz sušaru i proveru uslova kod tacni](susare-i-susenje.md#put-vazduha-kroz-solarnu-sušaru).
- **Topla voda.** Termosifonski kolektor radi prirodnom cirkulacijom kada je rezervoar iznad kolektora. Pri izboru proveri zaštitu od mraza, pregrevanja i previsokog pritiska, kao i nosivost podloge.

## Procena proizvodnje

U PVGIS-u Evropske komisije unesi lokaciju, orijentaciju, nagib i snagu panela pa pogledaj **mesečnu** proizvodnju. Za navodnjavanje je bitan protok pumpe tokom sušnog perioda. Za električne potrošače proveri i kada rade tokom dana. Sati sa senkom od okolnog drveća i objekata i startni zahtevi motora utiču na ostvarivu proizvodnju i rad.

## Dnevne varijante bez baterije

Za dnevno zalivanje uporedi gotov komplet sa panelom i pumpom i sklop iz pojedinačnih međusobno kompatibilnih komponenti. U drugoj varijanti sam možeš izvesti razvod vode, odabrati položaj panela i izmeriti protok i visinu dobave. Panel, pumpu, kontroler i zaštitu upari prema električnim specifikacijama. Za priključak na mrežu planiraj opremu i izvođenje prema uslovima distributera. Za potpuno pasivnu namenu pogledaj [samogradnu solarnu sušaru](susare-i-susenje.md#put-vazduha-kroz-solarnu-sušaru).

| Potreba | Najjednostavniji sklop za poređenje | Šta proveriti pre kupovine |
|---|---|---|
| Podizanje vode | PV paneli → regulator solarne pumpe → pumpa | krivu pumpe, ulazni napon regulatora, zaštitu od rada na suvo i zaustavljanje pri punom rezervoaru |
| Provetravanje sušare ili plastenika | PV panel i ventilator predviđen za direktno solarno napajanje ili usklađeni regulator | start i dozvoljeni raspon napona, zasenu i rezervno pasivno provetravanje |
| Topla voda | termosifonski kolektor ili namenski fotonaponski sistem za grejanje vode | kompletnu cenu, termostat, sigurnosne elemente i zimsku zaštitu |
| Dnevna potrošnja priključenog objekta | paneli i mrežni invertor ili mali sistem sa mikroinvertorom | dnevni profil potrošnje, cenu montaže i uslove priključenja |

### Primer za pumpu

Za prebacivanje **600 l dnevno** u rezervoar, ako pumpa u praksi radi četiri sata, prosečan potreban protok je **150 l/h**. Ako je visinska razlika 8 m između najnižeg radnog nivoa izvora i uliva u rezervoar, na tih 8 m dodaj gubitke u crevu, filteru i spojevima. Traži krivu i podatke o dnevnoj isporuci vode pri takvoj visini i očekivanom suncu. Maksimalni protok i maksimalna visina na etiketi opisuju različite radne tačke. · [Izbor sistema za navodnjavanje](navodnjavanje/SISTEMI.md)

### Kada postoji mreža

Standardni mrežni invertor se isključuje kad mreža nestane. I mali sistem sa mikroinvertorom planiraj prema postupku EDS-a za dato merno mesto. Pre kupovine traži od izvođača da potvrdi prihvatljiv način priključenja i opremu. U računici odvoj direktno potrošene kilovat-sate od viška predatog mreži i proveri stavke koje ostaju na računu.

## Mali sistem sa akumulatorom za punjače

Kada uređaje punjiš uveče ili kada su na objektu bez mreže, potreban je sklop **panel → solarni regulator punjenja → akumulator → potrošači**. Regulator štiti akumulator od prepunjavanja, a na izlazu za potrošače i od dubokog pražnjenja.

1. **Potrošnja.** Za svaki punjač zapiši snagu u vatima i koliko sati dnevno radi. Zbir daje dnevne vatčasove (Wh). Za punjače alata i telefona pročitaj snagu na adapteru, ne na bateriji uređaja.
2. **Akumulator.** Kapacitet u Wh dobijaš kao napon × Ah. Uzmi akumulator koji pokriva dnevnu potrošnju i dane bez sunca, uz dozvoljenu dubinu pražnjenja iz tehničkog lista. Olovni akumulator obično koristi manji deo nominalnog kapaciteta od litijum-gvožđe-fosfatnog.
3. **Regulator.** Regulator mora podržati napon i hemiju akumulatora. Proveri da najveći napon praznog hoda panela, i na hladnoći, ostaje ispod ulaznog maksimuma regulatora, a da struja punjenja ostaje ispod njegove nazivne struje, sa rezervom za dodatni panel. MPPT regulator bolje koristi panel višeg napona, a PWM je prihvatljiv za mali sklop sa panelom za 12 V.
4. **Potrošači.** Uređaje za 12 V priključi na izlaz regulatora ili preko osigurača na akumulator. Za punjače od 230 V dodaj invertor odgovarajuće snage, uz isključivanje pri niskom naponu akumulatora.
5. **Povezivanje.** Redosled priključenja akumulatora i panela uzmi iz uputstva regulatora. Na plus provodnik uz akumulator postavi osigurač, a presek kablova odredi prema struji i dužini.

Akumulator drži na suvom, provetrenom mestu, zaštićen od mraza i vrućine. Litijumske akumulatore ne puni ispod temperature koju dozvoljava proizvođač. Za stalnu instalaciju na objektu proveri izvođenje sa električarem.

Izvor: [Morningstar, izbor veličine solarnog regulatora](https://www.morningstarcorp.com/what-size-solar-charge-controller-do-you-need)

## Kako uporediti ponude

- Poredi cenu **celog ugrađenog sistema**: potrošač, paneli, regulator ili invertor, konstrukcija, kablovi, zaštita, eventualni rezervoar i montaža. Za pumpu uporedi litre po danu na stvarnoj visini dizanja. Za objekat uporedi koliko kWh godišnje trošiš dok ih paneli proizvode.
- Polovne panele uporedi po ceni po izmerenoj snazi, stanju konektora i stakla, kompatibilnosti i garanciji. Samo merenje napona praznog hoda ne pokazuje snagu pod opterećenjem.
- Neka električar dimenzioniše DC zaštitu, kablove, odvajanje i uzemljenje prema opremi. Kod montaže računaj opterećenje vetrom i snegom. Trošak baterije razmatraj kada je zaista potreban rad van sunčanih sati.
