# Blokowanie reklam na wykopie

Każdy z dodatków 
- style z serii Wykop X Style
- skrypty z serii Wykop XS 

Mają domyślnie włączone blokowanie reklam

Jeśli interesuje Cię wyłącznie blokowanie reklam, skorzystaj ze specjalnego stylu 
Wykop X Style - AdBlock - blokowanie reklam na wykopie:

https://userstyles.world/style/8220/wykop-x-style-adblock

![image](https://github.com/user-attachments/assets/19740b5b-d4a9-4018-9c34-0cbbefd76cdd)


### A co z moim domyślnym blockerem reklam?

Jeśli korzystasz z uBlocka, AdBlocka czy dowolnego innego mechanizmu blokującego reklamy, możesz z czystym sumieniem wyłączyć go dla domeny wykop.pl.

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
   
Każdy z dodatków Wykop X Style / Wykop XS w prosty i wydajny sposób blokuje wybrane reklamy, a **wyłączenie uBlocka** dla domeny wykop.pl spowoduje, że sam wykop będzie chodził nieco płynniej.


