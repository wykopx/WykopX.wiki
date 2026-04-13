# Blokowanie reklam na Wykopie oraz Twitterze / 𝕏

## 🚯 Blokowanie reklam na Wykopie
Każdy z dodatków Wykop X domyślnie blokuje **wszystkie reklamy na wykopie**

### Rozszerzenie do przeglądarek
https://chromewebstore.google.com/detail/WykopX/beklflicdekggpdfmpcliimhekdhjpkb   
Więcej informacji o rozszerzeniu [tutaj](https://github.com/wykopx/WykopX/wiki/Wykop-X)
   
### Style CSS z serii [Wykop X Style](https://github.com/wykopx/WykopX/wiki/Wykop-X-Style)
https://github.com/wykopx/WykopX/wiki/Wykop-X-Style   
   
### Skrypty z serii [Wykop XS](https://greasyfork.org/pl/users/1016629-wykop-x) 
https://greasyfork.org/pl/users/1016629-wykop-x   
Więcej informacji o skryptach [tutaj](https://github.com/wykopx/WykopX/wiki/Wykop-XS)


Aby całkowicie zablokować wszystkie reklamy na Wykopie możesz skorzystać więc z dowolnego dodatku. 

Jeśli interesuje Cię **wyłącznie blokowanie reklam**, skorzystaj ze specjalnego stylu CSS, który posiada tylko opcje blokowania reklam na wykopie, bez dodatkowych funkcji:

[Wykop X Style Ad Blocker](https://userstyles.world/style/8220/wykop-x-style-adblock) - https://userstyles.world/style/8220/wykop-x-style-adblock





## 🚯 Wykop X Style Ad Blocker

Każdy z dodatków Wykop X ma domyślnie włączone blokowanie reklam.

Jeśli jednak nie interesują Cię inne funkcje jak lista plusujących, zmiana wyglądu elementów Wykopu czy naprawianie wykopowych błędów, możesz skorzystać ze stylu CSS, który służy tylko do blokowania reklam i nie ma żadnych innych funkcji.

[Wykop X Style Ads Blocker](https://userstyles.world/style/8220/wykop-x-style-adblock) - https://userstyles.world/style/8220/wykop-x-style-adblock



![image](https://github.com/user-attachments/assets/19740b5b-d4a9-4018-9c34-0cbbefd76cdd)


## uBlock

"A co z moim domyślnym blockerem reklam?"

Edit: 2026-04-13
Najpopularniejsze oficjalne skrypty do uBlock zaczęły blokować nie tylko reklamy, ale też całą domenę "wykop.pl", przez co nie da się otworzyć Wykopu z włączonym filtrem.
   
<img width="642" height="603" alt="image" src="https://github.com/user-attachments/assets/df5a4b83-98d0-4dc1-bf7e-cdfec36c6274" />
   

---

Jeśli korzystasz z uBlock Origin, uBlock Lite, AdBlocka czy dowolnego innego mechanizmu blokującego reklamy, możesz z czystym sumieniem wyłączyć go dla domeny wykop.pl.

Reklamy na Wykopie mają sztywną formę i bardzo łatwo je zablokować - można to zrobić w zasadzie jedną, krótką linijką. 
   
W dodatkach Wykop X stosowane są te 3 reguły i są one całkowicie wystarczające do zablokowania absolutnie wszystkich form reklamy na wykopie, wraz z możliwością np. włączenia wyświetlania znalezisk sponsorowanych lub znalezisk promowanych.

```
    if(hideAds)
    {
        .pub-slot-wrapper { display: none!important; }
        .pub-slot-wrapper:has(section.premium-pub.link-block) { display: flex!important; }
    }
    if(hideSponsoredLinks)
    {
        .pub-slot-wrapper:has(section.premium-pub.link-block) { display: none!important; }
    }
    if(hideRecommendedLinks)
    {
        section.stream section.link-block:has(li.recommend-label) { display: none!important; }
    }
```
   
Każdy z dodatków Wykop X Style / Wykop XS w prosty i wydajny sposób blokuje wybrane reklamy, a **wyłączenie uBlocka** dla domeny wykop.pl spowoduje, że sam wykop będzie chodził nieco płynniej, ponieważ przeglądarka nie będzie musiała sprawdzać całej listy kilku tysięcy filtrów pod kątem domeny wykop.pl i elementów istniejących na tej stronie.
   
   
# Domyslny widok Wykopu 

A tak czasem wygląda strona główna Wykopu bez blokowania reklam ( ͡° ͜ʖ ͡°)
   
![FAJNY TEN WYKOP](https://github.com/user-attachments/assets/8b0270e8-6230-43ff-a4d8-07d5184635e9)
    
    




## 🚯 Blokowanie reklam na Twitterze / 𝕏 

Niedawno stworzyliśmy także styl CSS do blokowania wszystkich reklam na 𝕏 (Twitterze):

Możesz w nim wybrać blokowanie osobno reklam i Tweetów sponsorowanych.
Jeśli zdecydujesz się na nieblokowanie, możesz ustawić zmianę ich wyglądu, na przykład jako wyszarzone lub rozmyte, albo z dodatkowym znakiem "Advertisement".

[Twitter X Ads Blocker](https://userstyles.world/style/17771/twitter-x-ads-blocker) - https://userstyles.world/style/17771/twitter-x-ads-blocker

![image](https://github.com/user-attachments/assets/b6f643ee-a1b9-4440-a329-ef2ad462bee6)


