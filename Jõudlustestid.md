###  Jõudlustestid
Kõik jõudlustestid olid tehtud meie leheküljel "https://routinestarter.herokuapp.com" ja oli valitud kasutuseks "Load Impact" veebirakendus.
Esimesena mida võiks teha, on "StressTest". Kui veebirakendust hakkavad kasutama palju inimesi, on vaja teada, kas hakkavad inimesed ootama oma "Response" rakendusest.

Siin on näidetud "StressTest" algseadistus.
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/vb.JPG]]

Esimesed tulemused olid väga huvitavad.
## "StressTest" tulemused
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/vb1.JPG]]
## "StressTest" tulemuste kirjeldus
Leheküljel on 50 kasutajad. See test oli tehtud juba pärast optimeerimist. Teoreetiliselt, kui tulevad kasutajad juurde, siis oote aeg peak olema rohkem (Ilma optimiseerimist). Siin võib näha, et kasutajad tulevad juurde, aga ootemis aeg ei lähe suurem, kui 128ms. Lehekülg töötab väga hästi.

Keskmine ooteaeg on: 108.1 ms.

Suurim ooteaeg on: 128ms.

### Test 2 ( Soak )
Algseadistus
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Soakk.JPG]]
## "Soak" test tulemused
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Sokk1.JPG]]
## "Soak" test kirjeldus
Laseme leheküljele 50 kasutajad. Test tehtud pärast optimeerimist. See test näitas parimaid tulemusi, kui eelmine... keskmine ooteaeg on vähem, mis tähendab et rakendus töötas kiiremini. Huvitav olukord siin tekitas, et kui kasutajad hakkasid lahkuma leheküljest, siis millegi pärast ootamisaeg kiiresti suurenes. Pärast ka hakkas sama moodi langema.

Keskmine ooteaeg on: 43.8ms.

Suurim ooteaeg on: 71ms.

### Test 3 ( Spike )
Algseadistus
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Spike.JPG]]
## "Spike" test tulemused
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Spike1.JPG]]
## "Spike" test kirjeldus
Leheküljel on 50 kasutajad. Test oli tehtud pärast optimeerimist. "Spike" test simuleerib järsku kasutajate arvu suurenemist. Selle testi puhul, võib näha et kui kasutajaid ei ole veel nii palju, siis ooteaeg on juba suht stabiilne. Kui kasutajaid sai 50 kokku, siis juhtus ühel korral, et ootamis aeg sai 73ms. Pärast suure ootamisaeg, kõik sai jälle stabiilsem.

Keskmine ooteaeg on: 47 ms.

Suurim ooteaeg on: 73ms.

### Optimeerimine
Optimeerimiseks, kasutasime sellist veebirakendust nagu "On-Demand load testing and perfomance testing | Load Impact"
See tulemust näitab veebirakenduse tööd arvutidel. Selleks, et saada sellist tulemust, võiks kustutada "paar" rida meie CSS failis. 
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Opt.JPG]]
See tulemust näitab veebirakenduse tööd telefoni peal.
[[https://github.com/Vladislp/Limp-Biscuit/blob/master/design_pildid/Opt1.JPG]]

