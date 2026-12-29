# Fyzické projekty

3D modely, animace skládání a testy pevnosti:

- [Tři výrobky pro 3D tiskárnu](https://claude.ai/artifact/413gEQAdnXQX2gXQJ6MVZc): stojánek na krájecí desky, hodiny, hlavolam
- [Stolní hra Prostřel to](https://claude.ai/artifact/QExcycoMK5BgUJiBsMkdNL): ze dřeva, dá se vyrobit hned

Nic z toho ještě nikdo nevyrobil. Pevnost je jen odhad z výpočtu. Než věci začneš používat, nech návrh zkontrolovat někoho zkušeného.

## Filament: PETG HF, tři cívky

| Barva | Spotřeba na všechno | Na co |
|---|---|---|
| černá | asi 360 g | stojánek, část hlavolamu, 5 puků, zkouška |
| bílá | asi 410 g | hodiny, část hlavolamu, 5 puků |
| oranžová | asi 300 g | paprsky hodin, detaily stojánku, část hlavolamu |

- Tryska 230–260 °C, podložka 65–75 °C. Taví se kolem 214 °C.
- Měkne kolem 70 °C, takže nepatří do myčky ani na topení.
- Vlhký filament suš 8 hodin na 65 °C.
- „Refill“ je bez cívky. První koupi ber s cívkou.

## Tisk (`3d-tisk/`)

Každý soubor je jedna podložka a jedna barva. Podpěry nejsou potřeba. Soubory ještě nikdo neotevřel v Bambu Studiu, takže před tiskem zkontroluj náhled vrstev.

1. `0-zkouska`: kolík má jít do obdélníkové díry zasunout rukou. Rybinová díra je na zámek paprsku. Když něco drhne nebo se viklá, uprav vůli dřív, než vytiskneš zbytek.
2. `1-stojanek`: mezery jsou na desky do 30 mm. Změř svoje desky, mezera jde v modelu změnit.
3. `2-hodiny`
4. `3-hlavolam`: rozkládání je v modelu v záložce Try it, skládá se pozpátku.
5. `4-puky`: ke stolní hře

Přikoupit: strojek na hodiny 56 × 56 mm (závit pro ciferník do 3 mm, ručičky do 105 mm), epoxid, 4 protiskluzové podložky do 16 mm, vrut 4 mm s hmoždinkou.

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
