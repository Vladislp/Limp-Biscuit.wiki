## Näitajad
| Näitaja | Enne optimeerimist  | Peale optimeerimist |
| ------------- | ------------- | ------------- |
| Allalaetavate elementide arv | 13  | 13  |
| PageSpeedi indeks | 64  | 96  |
| Pingdom performance grade | 87  | 93  |
| Lehe esitamiseks kulunud aeg | 659 ms  | 559 ms  |
| Lehe andmemaht | 334.8 KB  | 205.4 KB  |

## Lahendused, mida soovitati kasutada või mille kasutamist kaalutleti optimeerimise käigus

* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Enable compression (Compress components with gzip) 
* Leverage browser caching (Add Expires headers)
* Minify HTML
* Minify CSS (Minify JavaScript and CSS)
* Minify JavaScript (Minify JavaScript and CSS)
* Make fewer HTTP requests

## Lahendused, mis võeti kasutusele

* Enable compression (Compress components with gzip) 
* Minify CSS (Minify JavaScript and CSS)
* Minify JavaScript (Minify JavaScript and CSS)

## Lahendused, mida ei võetud kasutusele

* Eliminate render-blocking JavaScript and CSS in above-the-fold content (Ei võetud kasutusele, kuna kogu lehe välimus sõltub bootstrapist ja selle hilisem laadimine muudaks tunduvalt lehe kujundust)
* Leverage browser caching (Add Expires headers)
* Minify HTML 
* Make fewer HTTP requests (Ei võetud kasutusele, kuna kõik requestid olid vajalikud)






## Enne optimeerimist

![](https://i.imgur.com/Ku9C4d6.png)
![](https://i.imgur.com/pAqWGnU.jpg)

***

## Peale optimeerimist

![](https://i.imgur.com/p2ZoBc0.png)
![](https://i.imgur.com/ICuK5rk.jpg)
