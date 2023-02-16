Na Firefoxie może wystąpić błąd podczas otwarcia Wykop X jeszcze przed jego instalacją.

![image](https://user-images.githubusercontent.com/123825950/219226239-88f60910-d5fa-4c35-b9dc-85f123f166fd.png)


Nie na każdym Firefoxie ten błąd występuje.

Jeśli masz wersję Firefoxa, która nie pozwala dodać Wykop X i pokazuje ten błąd, 
możesz spróbować okrojonej wersji **Wykop X sprzed kilkunastu dni**:
  
Ale weź pod uwagę:  
- jest to wersja już dosyć stara i nieaktualna  -  nie ma wielu dodanych później funkcji  
- nawet jeśli uda Ci się ją zainstalować - na Firefoxie i tak nie będzie działać około 30% opcji Wykop X (więcej o tym poniżej)  

Zamiast tego tak naprawdę zdecydowanie zalecam   
**UŻYCIE INNEJ, NOWOCZESNEJ PRZEGLĄDARKI**  

Stary Wykop X w wersji okrojonej pod Firefoxa:      
https://userstyles.world/style/8414/old-version-of-wykop-x-2-4-9-for-firefox   
https://userstyles.world/style/8530/old-version-of-wykop-x-2-6-8-for-firefox   

PRZY OKAZJI - **UWAGA - BARDZO WAŻNE**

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


### Dla zaawansowanych

Jest problem w silniku Gecko, który jako jedyny gryzie się z preprocesorem Stylus (żadna inna przeglądarka, nawet Kiwi ma Androidzie nie ma tego problemu), więc na niektórych Firefoxach występuje problem z parsowaniem kodu. Co ciekawe zależy to też od komputera, bo na niektórych Firefoxach działa. 

Błąd naprawiony w tym commicie:

https://github.com/openstyles/stylus/commit/2cceff9c9755e9ae1747118dc68fd7db0df94b19

niedługo powinna pojawić się wersja Stylusa, która prawdopodobnie obejdzie ten błąd.

Ale nawet jak wyjdzie, nie zmieni to faktu, że Firefox i tak nie będzie umiał sobie poradzić z funkcjami wykorzystującymi selektor :has() i zwyczajnie po prostu nie będą one działać.


