Na Firefoxie może wystąpić błąd podczas otwarcia Wykop X jeszcze przed jego instalacją.
   
![image](https://user-images.githubusercontent.com/123825950/219226239-88f60910-d5fa-4c35-b9dc-85f123f166fd.png)

Nie na każdym komputerze i nie na każdym Firefoxie ten błąd występuje. Na niektórych działa, na niektórych nie.   
Masz po prostu pecha, sorki :) 

Co możesz zrobić:

A. [Zainstaluj naprawioną wersję rozszerzenia Stylus](https://github.com/wykopx/WykopX/wiki/%F0%9F%9A%AB-Problemy:-Mozilla-Firefox#a-zainstaluj-naprawion%C4%85-wersj%C4%99-rozszerzenia-stylus)
   
   
B. Możesz spróbować [zainstalować starą, nieaktualną wersję Wykop X](https://github.com/wykopx/WykopX/wiki/%F0%9F%9A%AB-Problemy:-Mozilla-Firefox#b-instalacja-starej-nieaktualnej-wersji-wykop-x)   
C. [skorzystaj z dowolnej innej przeglądarki](https://github.com/wykopx/WykopX/wiki/%F0%9F%9A%AB-Problemy:-Mozilla-Firefox#uwaga---bardzo-wa%C5%BCne) (Chrome, Edge, Opera itd.) [**ZALECANE!**]


## A. Zainstaluj naprawioną wersję rozszerzenia Stylus

Instalacja rozszerzenia z pliku .zip działa na: 
- Firefox Developer
- Firefox Nightly
- Firefox ESR

Uwaga!   
Na standardowym "normalnym" Firefoxie oraz na Firefox Beta   
nie uda Ci się zainstalować zewnętrznego rozszerzenia z pliku .zip   
   
![image](https://user-images.githubusercontent.com/123825950/221278991-1f2a0ab2-c2c0-43bf-ad34-66ab72a940c9.png)

### Instrukcja instalacji Stylusa w Firefoxie:

**1. Zainstaluj Firefoxa**   
Możesz wybrać wersję normalnie instalowaną w systemie lub wersję przenośną (portable), którą można skopiować np. na pendrive czy do dowolnego folderu

| Wersja Firefoxa  | Strona do pobrania - mozilla.org/ | Strona do pobrania portableapps.com |
| ------------- | ------------- | ------------- |
| Firefox Developer | [[wersja instalacyjna](https://www.mozilla.org/pl/firefox/developer/)] PL | [[wersja portable](https://portableapps.com/apps/internet/firefox-developer-portable)] ENG |
| Firefox Nightly  | [[wersja instalacyjna](https://www.mozilla.org/pl/firefox/channel/desktop/#nightly)] PL | [[wersja portable](https://portableapps.com/apps/internet/firefox-portable-nightly)] ENG |
| Firefox ESR 102 | [[wersja instalacyjna](https://www.mozilla.org/pl/firefox/all/?q=Polish,%20Polski#product-desktop-esr)] PL | [[wersja portable](https://portableapps.com/apps/internet/firefox-portable-esr)] ENG |

2. Otwórz w Firefoxie stronę `about:config`   
   
![image](https://user-images.githubusercontent.com/123825950/221294962-e6a57c74-4238-45eb-8764-6aab9e8e8efb.png)

3. Wyszukaj opcję: `xpinstall.signatures.required`   
    
![image](https://user-images.githubusercontent.com/123825950/221295065-750137ee-d9f5-4c30-830f-51ce284a5eff.png)

4. Zmień wartośc opcji `xpinstall.signatures.required` na `"false"`    
   
![image](https://user-images.githubusercontent.com/123825950/221295128-58dcb3e7-d916-43e6-883e-17a45c8dc5de.png)

5. Wyszukaj opcję `layout.css.has-selector.enabled`    
   
![image](https://user-images.githubusercontent.com/123825950/221295170-e7bcd383-a7ee-4492-941d-85f465b45350.png)

6. Zmień wartość `layout.css.has-selector.enabled` na `"true"`    
   
![image](https://user-images.githubusercontent.com/123825950/221295231-65e6a09e-3c8d-4d9a-a616-3621d3c31eb9.png)

7. Otwórz stronę `about:addons`      
    
![image](https://user-images.githubusercontent.com/123825950/221295295-809616d0-6b9f-4ea0-bd85-943bf15bdb05.png)

8. Kliknij na przycisk `⚙` i z menu wybierz `Zainstaluj dodatek z pliku`   
    
![image](https://user-images.githubusercontent.com/123825950/221296672-73b80f58-970b-4023-a8a9-b7dc7e8f56b4.png)

9. Wklej adres do spakowanego pliku z rozszerzeniem Stylus: `http://stylus.wykopx.pl`   
_Jeśli chcesz, możesz też pobrać plik [stylus.zip](https://github.com/wykopx/WykopX/raw/main/stylus-for-firefox/stylus.zip) i otworzyć go z dysku twardego_      
   
![image](https://user-images.githubusercontent.com/123825950/221313970-3625eb61-ba54-4a9e-af3b-c4630685d981.png)   
   
10. Potwierdź klikając na `Dodaj`    
   
![image](https://user-images.githubusercontent.com/123825950/221290583-194b03ed-4d4d-4e3a-ae84-644ec9ad6785.png)
  
11. Zaznacz opcję `To rozszerzenie może działać w oknach prywatnych`   
   
![image](https://user-images.githubusercontent.com/123825950/221290648-3acf4500-247f-4072-b6f5-63a7d89d6e2d.png)
  
10. Otwórz i zainstaluj rozszerzenie Wykop X: [Wykop X](https://userstyles.world/api/style/8174.user.css)   
_Strona rozszerzenia Wykop X:_ https://userstyles.world/style/8174/wykop-x

  
Pamiętaj, żeby zainstalować też skrypt Wykop XS:   
https://github.com/wykopx/WykopX/wiki/Wykop-XS#jak-zainstalowa%C4%87-wykop-xs

***   
   
Informacje dotyczące pliku stylus.zip   
- adres http://stylus.wykopx.pl przekierowuje i otwiera plik:  
https://github.com/wykopx/WykopX/raw/main/stylus-for-firefox/stylus.zip
- jest to spakowana wersja najnowszej wersji Stylusa dostępnej na oficjalnym GitHubie rozszerzenia Stylus:  
https://github.com/openstyles/stylus)


***

## B. Instalacja starej, nieaktualnej wersji Wykop X

Jeśli masz wersję Firefoxa, która nie pozwala dodać Wykop X i pokazuje błąd, 
możesz spróbować okrojonej wersji **Wykop X z końca stycznia**:
  
Ale weź pod uwagę:  
- jest to wersja już dosyć stara i nieaktualna  -  nie ma wielu dodanych później funkcji  
- nawet jeśli uda Ci się ją zainstalować - na Firefoxie i tak nie będzie działać około 30% opcji Wykop X (więcej o tym poniżej)  


Stary Wykop X w wersji okrojonej pod Firefoxa:      
https://userstyles.world/style/8414/old-version-of-wykop-x-2-4-9-for-firefox   
https://userstyles.world/style/8530/old-version-of-wykop-x-2-6-8-for-firefox   

***
## UWAGA - BARDZO WAŻNE

**W FIREFOXIE NIE DZIAŁA BARDZO DUŻO FUNKCJI STYLU WYKOP X ORAZ SKRYPTU WYKOP XS**   
   

**Domyślam się, że pewnie lubisz swojego Firefoxa, ale szczerze i całkowicie obiektywnie sugeruję zainstalowanie równolegle innej przeglądarki takiej jak Chrome, Opera czy Edge**

Mozilla Firefox pomimo próśb użytkowników już **od 15 lat (!)**
niestety jest obecnie **JEDYNĄ przeglądarką internetową**, która **nie obsługuje** selektora stylów CSS **:has()**    
 
Używam tego selektora w mniej więcej 30% funkcji Wykop X.   
(na 5500 linijek kodu, który napisałem selektor ten został użyty mniej więcej 200 razy).  

![image](https://user-images.githubusercontent.com/123825950/219223839-1738e7a2-9707-443d-a3a3-1f6901fe8924.png)  

![image](https://user-images.githubusercontent.com/123825950/219224014-d6bfd03e-5cce-4f2e-ba56-f85edb608149.png)  



Niestety nic w tej sprawie nie mogę zrobić.   
Jeśli przeglądarka nie obsługuje kluczowych elementów CSS - dana opcja, która je wykorzystuje nie będzie działać.  

Nie będę przedstawiał mojej osobistej opinii na temat takiej decyzji twórców przeglądarki (chociaż można się domyślić jakie ono jest), więc jedynie przedstawię obiektywny fakt:   
Chrome, Opera, Edge, Safari - najpopularniejsze przeglądarki - radzą sobie z tym bez najmniejszego problemu i zapewniają pełne wsparcie wszystkich selektorów CSS, których używam tworząc Wykop X. 



![image](https://user-images.githubusercontent.com/123825950/216233568-eff8e2e7-a465-475b-a3ac-1a4071663be9.png)


## Wyjaśnienie dla zaawansowanych

Jest problem w silniku Gecko, który jako jedyny gryzie się z preprocesorem Stylus (żadna inna przeglądarka, nawet Kiwi ma Androidzie nie ma tego problemu), więc na niektórych Firefoxach występuje problem z parsowaniem kodu. Co ciekawe zależy to też od komputera, bo na niektórych Firefoxach działa. 

Błąd naprawiony w tym commicie:

https://github.com/openstyles/stylus/commit/2cceff9c9755e9ae1747118dc68fd7db0df94b19

Nie wiadomo kiedy Mozilla zwerifykuje i zatwierdzi nową wersję poprawionego rozszerzenia Stylus w serwisie z dodatkami Mozilla Addons. 
Robią to niestety z bardzo dużym, kilkumiesięcznym opóźnieniem. Nie mniej jednak wersja Stylusa, która naprawia ten błąd w Firefoxie jest już gotowa i wysłana do weryfikacji.

PAMIĘTAJ JEDNAK, ŻE 
nawet jak działające rozszerzenie zostanie zweryfikowane i zatwierdzone, nie zmieni to faktu, że 
**Firefox i tak nie będzie umiał sobie poradzić z funkcjami wykorzystującymi selektor :has() i zwyczajnie po prostu w FIREFOXIE NIE BĘDĄ ONE DZIAŁAĆ**


