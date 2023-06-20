# Pridobivanje in razčlenjevanje podatkov
Namen implementacije je pridobitev podatkov za prikaz na čelnem delu spletne aplikacije

Pridobivanje podatkov je izvedeno v programskem jeziku Kotlin z uporabo knjižnice Skrape{it}. Podatki so pridobljeni iz drevesne strukture DOM-a strani različnih kripto menjalnic:
* https://www.coinbase.com/explore
* https://coinmarketcap.com/exchanges/bithumb/
* https://coinmarketcap.com/exchanges/pexpay/

Ustvarimo instanco Scraper razreda in kličemo funkcijo scrapeAll().

# Integracija "Scraperja" s podatkovno bazo
Namen implementacije je pošiljanje pridobljenih podatkov v podatkovno bazo MongoDB.

Za doseg cilja je uporabljena knjižnica OkHttp, ki izvede klic API na spletno storitev, bolj natančneje Express router. Tam se podatki shranijo v objekte in pošljejo v podatkovno bazo.

Uporabimo ga lahko v vmesniku, ki je opisan v naslednjem delu dokumentacije.

# Vmesnik za podatke
Namen implementacije je upravljanje pridobivanja podatkov, pregledovanje podatkov, generiranje podatkov, urejanje podatkov in pošiljanje podatkov.

Vmesnik je zgrajen na osnovi Kotlin Compose Multiplatform. Ob zagonu aplikacije se nam odpre okno in na sredini gumb "Get data", s katerim zaženemo funkcijo scrapeAll() in pridobimo podatke iz kripto borz. Ko se pridobijo podatki se pogled spremeni v seznam, kjer lahko podatke urejamo, zbrišemo ali pa jih pošljemo v bazo. V navigacijski vrstici lahko izberemo možnost generiranja podatkov. V generacijskem pogledu lahko določimo omejitve števila generiranih valut in cene.

# Spletni vmesnik in spletna storitev
## Avtentikacija s pomočjo žetonov JWT
Namen te implementacije je spodbudit uporabnika k prijavi, saj z tem dobi dodatne možnosti upravljanja aplikacije.

Na spletnem vmesniku sta v zgornjem desnem kotu vidna dva gumba, "Log in" in "Register". Z klikom na te gumbe se lahko uporabnik prijavi ali registrira. Po prijavi se v brskalnikov "Local storage" shrani JSON Web Token, ki je zgeneriran v Express delu aplikacije z API klicem ter uporabnikovim imenom in geslom. Tako bo uporabnik ostal prijavljen v aplikacijo tudi po tem ko zapre stran.

## Grafi s podatki vrednosti kriptovalut
Namen te implementacije je na eleganten način prikazati podatke in omogočiti navigacijo do grafov kriptovalut.

Ob obisku aplikacije se v Reactu izvede useEffect, ki kliče API in pridobi vse podatke iz podatkvne baze. Ker so podatki shranjeni v seznamu jih lahko enostavno prikažemo v tabeli.

Ob kliku na vrstico tabele nas aplikacija navigira v nov pogled, kjer vidimo graf zgodovine vrednosti kriptovalute.

## Zemljevid lokacij kripto bankomatov
Namen te implementacije je prikazati lokacije kripto bankomatov po Sloveniji

Podatki za lokacije bankomatov so pridobljeni iz spleta in shranjeni v bazo. Ob obisku strani "Map" v naši aplikaciji, se ti podatki pridobijo. Ker podatki vsebujejo geolokacijo bankomatov jih lahko z pomočjo knjižnice leaflet prikažemo na zemljevidu.

## Prenašanje podatkov preko spletnih vtičev
Namen prenašanja podatkov preko spletnih vtičev je hitrejše pošiljanje podatkov iz zalednega dela na čelni del, saj se uporablja TCP protokol.

Uporabljena je knjižica socket.io na zalednem delu in socket.io-client na čelnem delu. Vtiči delujejo v "ozadju", zato uporabnik nima vpliva nad njimi.