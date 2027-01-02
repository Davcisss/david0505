# Fyzické projekty

3D modely, animace skládání a testy pevnosti:

- [Tři výrobky pro 3D tiskárnu](https://claude.ai/artifact/413gEQAdnXQX2gXQJ6MVZc): stojánek na krájecí desky, hodiny, hlavolam
- [Závora, vlastní hra pro dva](https://claude.ai/artifact/FJmEdyJAaArH5iMdRzn3it): ze dřeva, dá se vyrobit hned
- [Plakáty k Závoře](https://claude.ai/artifact/HupY8TSAHfzUq7jG9ocDoA): pravidla, rozměry a nákup, k tisku v `plakaty/zavora-plakaty-A3.pdf`
- [Stolní hra Prostřel to](https://claude.ai/artifact/QExcycoMK5BgUJiBsMkdNL): ze dřeva, dá se vyrobit hned

Nic z toho ještě nikdo nevyrobil. Pevnost je jen odhad z výpočtu. Než věci začneš používat, nech návrh zkontrolovat někoho zkušeného.

## Filament: PETG HF, tři cívky

Tiskárna: Bambu Lab P2S Combo (tisková plocha 256 × 256 × 256 mm). Vybrané cívky: ELEGOO PETG vesmírně šedá 1×, ELEGOO PETG bílá 1×, ELEGOO PETG HF béžová 1×. Šedá nahrazuje černou a béžová oranžovou, v názvech souborů zůstalo `cerna` a `oranzova`. Přesné gramy jsou v tabulce 3D projekty (odkaz dole).

Rozpis jen pro první věci (stojánek, staré hodiny, hlavolam, puky, zkouška):

| Barva | Spotřeba | Na co |
|---|---|---|
| černá | asi 360 g | stojánek, část hlavolamu, 5 puků, zkouška |
| bílá | asi 410 g | hodiny, část hlavolamu, 5 puků |
| oranžová | asi 300 g | paprsky hodin, detaily stojánku, část hlavolamu |

- Tryska 230–260 °C, podložka 65–75 °C. Taví se kolem 214 °C.
- Měkne kolem 70 °C, takže nepatří do myčky ani na topení.
- Vlhký filament suš 8 hodin na 65 °C.
- „Refill“ je bez cívky. První koupi ber s cívkou.

## Tisk (`3d-tisk/`)

**Tiskni ze složky `3d-tisk/podle-barvy/`**: 10 souborů v pořadí 01 až 10, každý je jedna podložka a jedna barva a jsou na ní díly z víc věcí najednou. Co je kde, ukazuje `obrazky/tisk-podle-barvy-A3.pdf` a tabulka 3D projekty, list Tisk podle barev.

- Nejdřív `01-seda`: kolík má jít do obdélníkové díry zasunout rukou. Když drhne nebo se viklá, uprav vůli dřív, než vytiskneš zbytek.
- Po `02-bezova` zkus ložisko do unašeče, než vytiskneš `07-bila` a `08-bila`.
- Podpěry nejsou potřeba. Soubory ještě nikdo neotevřel v Bambu Studiu, zkontroluj náhled vrstev.
- `3d-tisk/po-vyrobcich/` jsou stejné díly po jednotlivých věcech, když chceš něco dotisknout zvlášť. Tam `cerna` = šedá a `oranzova` = béžová.
- Vlny hodin mají číslo 1 až 9 vyryté zezadu (`obrazky/hodiny-cisla-zezadu.jpg`).
- Hodiny: složení v `obrazky/hodiny-slozeni.pdf`, zdroj modelu v `3d-tisk/zdroje-hodiny/`.

Přikoupit: strojek na hodiny 56 × 56 mm (závit pro ciferník do 3 mm, ručičky do 105 mm), epoxid, 4 protiskluzové podložky do 16 mm, vrut 4 mm s hmoždinkou.

## Závora (vlastní hra)

| Kus | Počet | Rozměr |
|---|---|---|
| Lamela | 7 | 220 mm z latě 19 × 50 |
| Čelo | 2 | 190 mm z latě 19 × 50 |
| Tyčka | 10 | 180 mm, buk 8 mm |
| Deska | 1 | 320 × 174 mm, překližka 10 mm |
| Podstava | 1 | 260 × 116 mm, překližka 10 mm |

Koupit: hoblovaná lať 19 × 50 × 2000 mm (125 Kč), 2 bukové tyčky 8 mm × 1 m (po 20 Kč). Z domova: překližka, 4 vruty 3,5 × 35 až 40, lepidlo, smirek, káva na obarvení. Vrtáky 3, 4, 9 a 10 mm.

Díry v lamelách mají 10 mm a rozteč 24 mm, prostřední je v půlce délky. `o` je díra, `-` nic:

| Lamela | Díry |
|---|---|
| A | `--oooooo-` |
| B | `oo----ooo` |
| C | `o-o---oo-` |
| D | `o---o---o` |

Pořadí na desce: A, B, C, D, C, B, A. Zadní tři jsou otočené.

Pravidla:

1. Tyčky jsou jen v čelech. Jeden rozestaví lamely, druhý vybere, kdo začne.
2. V tahu můžeš posunout jednu volnou lamelu o jeden zářez, ne přes okraj desky.
3. Pak musíš zatlačit jednu svou tyčku co nejhlouběji, aspoň o jednu lamelu.
4. Tyčka zamkne lamely, kterými prošla, a do konce hry už nejde zpátky.
5. Kdo nemůže zatlačit, prohrál.

## Stolní hra Prostřel to

| Kus | Počet | Rozměr |
|---|---|---|
| Bočnice | 2 | 540 mm z latě 19 × 50 |
| Čelo | 2 | 272 mm z latě 19 × 50 |
| Půlka přepážky | 2 | 116 mm z latě 19 × 50 |
| Hrací deska | 1 | 540 × 310 mm, překližka asi 10 mm |

Hoblovaná lať 19 × 50 × 2000 mm (125 Kč), 20 vrutů 3,5 × 40 (36 Kč), metr kulaté pruženky 3 mm (cena neověřená). Z domova: překližka, smirek, svíčka, 10 víček od PET lahví.

Guma vede 6 mm nad deskou, 45 mm od středu čela. Přesný postup je v modelu v záložce Build it.

Pravidla: každý má pět puků na své půlce. Hrajete naráz a střílíte jen gumou přes branku. Kdo první vyprázdní svou půlku, vyhrál. Puky jsou malé, nepatří dětem do 3 let.

Ceny jsou z prosince 2026.

## Vlny (čtyři tácky, jeden podtalíř)

- [Model, ukázka a postup výroby](https://claude.ai/artifact/21KEmt1NxV9BggudVNsNHD)
- Na obkreslení 1:1: `vlny/vlny-obkresleni-A4.pdf` (díl na stránku) nebo `vlny/vlny-cela-A3.pdf`
- Všechny rozměry v cm: `vlny/vlny-rozmery.pdf`
- Na nalepení, dva listy A4: `vlny/vlny-sablona.pdf`
- Díly zvlášť, dva listy A4: `vlny/vlny-2xA4-samostatne.pdf`
- Obrázky z počítače (ne fotky): `vlny/spojene.jpg`, `vlny/rozebrane.jpg`
- Celek asi 236 × 236 mm, překližka aspoň 10 mm. Zatím nevyrobeno.

## Příprava překližky

- `preklizka/preklizka-priprava.pdf`: všechny dřevěné věci na jedné desce 100 × 60 cm, hrubé řezy a kóty ke Kopcům
- Tloušťka 10 mm je předpoklad, nejdřív změř svoji.

## Kopce (stojánek na mobil, dopisy a tablet)

- [Model, skládání a postup](https://claude.ai/artifact/WbpLuYznMYXjRVGWDTbrnK), šablona 1:1 v `kopce/kopce-sablona.pdf` (list s nosníkem tiskni dvakrát)
- Šest dílů z jedné překližky 420 × 300 mm, tloušťka 10 mm je předpoklad. Složené: asi 224 × 198 × 153 mm.
- Zářezy 10,3 mm. Nejdřív změř překližku a vyzkoušej zářez na odřezku.
- Tablet dávej naležato a stojánek ke zdi. Zvedej ho zespodu, spoje jsou nasucho.

## Příboj (věšák ke dveřím)

- [Model, zkoušky a postup](https://claude.ai/artifact/KgM5DL7pBZu2T1A6uCXuV4), šablona 1:1 a rozměry v `priboj/priboj-sablona.pdf`
- Dvě vlny z překližky 10 mm (předpoklad, stačí kus asi 50 × 30 cm), mezi nimi 41 cm střešní latě 40 × 60, čtyři bukové kolíky 18 mm.
- Nákup asi 190 Kč: lať 99 Kč, kolík asi 65 Kč (odhad), vruty, hmoždinky a podložky asi 25 Kč (odhad).
- Počítáno na 5 kg na kolík natrvalo. Zeď, hmoždinky a lepené spoje se nepočítaly. Do sádrokartonu jen do profilu nebo trámku.

## Kufr, dřez (3D tisk)

[Model, zkoušky a postup](https://claude.ai/artifact/RLuKTWXjuruxi5dfhotUG5), soubory v `3d-tisk/po-vyrobcich/kufr-lampa-drez/`. PETG HF, bez podpěr, v Bambu Studiu to ještě nikdo neotevřel.

| Věc | Soubory | Filament |
|---|---|---|
| Zarážky do kufru, 2 ks | `1-zarazky-cerna-2ks` | černá asi 283 g |
| Stojánek ke dřezu, 200 × 89 mm | `3-drez-vanicka-bila`, `3-drez-rost-oranzova` | bílá asi 68 g, oranžová asi 82 g |

- Límec (brim) nastav ručně: 5 mm u zarážek.
- Zarážky drží suchým zipem za koberec, na hladké vaničce v kufru nedrží.
- Zarážky jsou na bedny do 10 kg a neslouží místo popruhů. Nejdřív vyzkoušej tahem do strany, mají udržet 8 kg.
- Kartáč ke dřezu do 100 g, s těžším se stojánek snadno převrhne.

## Otočný stojan na kosmetiku (3D tisk)

- [Model, mechanismus a postup](https://claude.ai/artifact/UN7nB7EEkR2wBTLZxveeFB), soubory v `3d-tisk/po-vyrobcich/kosmetika/`
- Průměr 24,4 cm, výška 7,5 cm. PETG HF: bílá asi 579 g, černá 37 g, oranžová 127 g.
- Koupit: ložisko 6006-2RS (30 × 55 × 13 mm), šroub M5 × 25 a pojistnou matici M5, 3 vruty M3 × 10, 12 gumových nožiček 10 × 3 mm, epoxid.
- Nejdřív vytiskni unašeč a vyzkoušej do něj ložisko. U souboru `6_oranzova_vicko_a_krouzek` nastav výplň 100 % ručně.
- Točí se na ložisku, ne na závitu, takže nestoupá ani neklesá. Řez a mezery: `obrazky/stojan-mechanismus-A3.pdf`.
- Prázdný se převrhne, když na okraj zatlačíš asi 5 kg. Hlučnost a protiskluz vroubků nikdo nezměřil.

## Tabulka

[3D projekty](https://claude.ai/artifact/VSG5rSaFy927928ajXmnvd): všechny tištěné věci, gramy podle barev a filament na nákup.

## Držák na sáčky (dárek k objednávkám z Blátníku)

- [Model, zkoušky a postup](https://claude.ai/artifact/XpcfqDaKZgmQtBeAoiCTtf), soubory v `3d-tisk/po-vyrobcich/drzak-sacky/`
- Dva díly, 4,9 × 5,1 × 7,2 cm. Na jeden kus asi 35 g PETG HF i s odpadem (tělo asi 27 g, víčko asi 8 g).
- Filament asi 10 Kč na kus při 299 Kč za kg. Elektřina navíc asi 0,8 Kč za hodinu tisku.
- Barvy: celý černý, celý bílý, černé tělo s bílým víčkem, nebo bílé tělo s černým víčkem.
- Jedna barva: `vicko-vyryte` (nápis je vyrytý, 24 na desku). Dvě barvy: `vicko-2barvy` (nápis v druhé barvě, potřebuje AMS, 20 na desku).
- Tělo je pro všechny varianty stejné: `telo-1ks`, `telo-24ks`.
- Role do průměru 34 mm a šířky 64 mm je předpoklad, nejdřív přeměř skutečnou. Vodítko ploché do 25 mm, ne lanové.
- Sponu první kus vyzkoušej tahem, špatně vytištěná by podle výpočtu praskla. Není to hračka na kousání.

## Obrázky

`obrazky/`: vizualizace všech věcí (z modelů, nejsou to fotky hotových kusů) a plakát s díly stojanu `stojan-dily-A3.pdf`.
