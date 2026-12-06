<!-- 1. Planiranje Medallion arhitekture
U folderu databricks kreirati fajl README.md i u njemu opisati
plan Medallion toka obrade podataka za sistem dostave
BrzaKorpa.

Dokument treba da sadrži:
Bronze sloj: navesti odakle se preuzimaju izvorni podaci i
koje dodatne kolone treba dodati prilikom njihovog
učitavanja.
Silver sloj: definisati pravila za čišćenje i transformaciju
podataka koja će se primenjivati.
Gold sloj: predložiti dve Gold tabele, navesti koje podatke bi
sadržale i formulisati poslovno pitanje na koje svaka od njih
treba da pruži odgovor.
Granularnost Gold tabela: za svaku predloženu Gold tabelu
jasno navesti šta predstavlja jedan red (npr. jedna dostava,
jedan dan u jednom gradu ili jedna vremenska kategorija).
Objasniti zašto je izabrana baš ta granularnost i kako ona
utiče na mogućnost agregiranja i povezivanja podataka sa
drugim tabelama.

Sačuvati README.md u odgovarajućem folderu i poslati izmene
na repozitorijum. -->

U ovom README.md fajlu je opisan proces Medallion toka obrade podataka za sistem dostave BrzaKorpa.

# 1. Bronze sloj

Izvorni podaci se preuzimaju iz zip-ovanog foldera BrzaKorpa_podaci_januar_2024. 
Nakon raspakivanja foldera, podaci su učitani u odgovarajuće tabele, sa 31 tabelom koja potiče iz podataka za dnevne porudžbine i još šest tabela koje su šifarnici za kurirske službe (dve verzije), zone dostave (dve verzije), ocene kupaca i vreme u januaru.

Prilikom učitavanja tabela u bronze sloj, dodavane su dve kolone: _izvorni_fajl_ i _ucitano_u_, koje redom predstavljaju poreklo tabele i vreme u koje je učitana. 

# 2. Silver sloj
Za primarnu obradu podataka korišćena su sledeća pravila:
1. Izbačeni su duplikati 
2. U koloni _delivery_fee_ nema NULL vrednosti, i sve vrednosti su nenegativne.
3. Predaja paketa nije pre preuzimanja (kolone _dropoff_datetime , pickup_datetime_)  

Tokom transformacije podataka za silver sloj, dodata je kolona _trajanje_min_, koja predstavlja trajanje dostave u minutima, što će omogućiti dalju lakšu analizu tabele. 

# Gold sloj
Predlozi analiza podataka za gold sloj:
1. Koji su dani sa navećim prometom (sa najvećom vrednošću porudžbina)?
Kolone u tabeli bi bile: 
-Datum
-Broj dostava 
-Ukupna vrednost porudžbina
Dakle, jedan red ovakve tabele bi predstavljao sve informacije o dnevnom prometu.
Ovakva granularnost omogućava analize više parametara istovremeno (i ukupnog broja dostava, vrednosti porudžbina...). Grupisanje po datumu omogućava da uporedimo kretanje numeričkih parametara tokom meseca (godine, u periodu praznika, itd.)

2. Koje kurirske službe procentualno najviše kasne po regionima?/Koja kurirska služba ima najviše dostavljenih paketa? Koja prednjači u kom regiou?
Kolone u tabeli bi bile: 
-Region
-Naziv kurirske službe
-Ukupan broj dostava
-Prosečno vreme isporuke
-Procenat zakasnelih isporuka

Jedan red tabele bi predstavljao region, kurirsku službu, broj dostava u tom regionu, prosečno vreme isporuke te kurirske službe u tom regionu i procenat zakasnelih isporuka. 
Ovakva granularnost omogućava između ostalog, poređenje kurirskih službi, poređenje trajanje isporuke po regionima, itd.







