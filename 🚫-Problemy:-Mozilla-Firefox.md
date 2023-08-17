1. Otwórz w Firefoxie stronę `about:config`   
   
![image](https://user-images.githubusercontent.com/123825950/221294962-e6a57c74-4238-45eb-8764-6aab9e8e8efb.png)

2. Wyszukaj opcję `layout.css.has-selector.enabled`    
   
![image](https://user-images.githubusercontent.com/123825950/221295170-e7bcd383-a7ee-4492-941d-85f465b45350.png)

3. Zmień wartość `layout.css.has-selector.enabled` na `"true"`    
   
![image](https://user-images.githubusercontent.com/123825950/221295231-65e6a09e-3c8d-4d9a-a616-3621d3c31eb9.png)


## UWAGA - BARDZO WAŻNE

**W FIREFOXIE NIE DZIAŁA BARDZO DUŻO FUNKCJI STYLU WYKOP X ORAZ SKRYPTU WYKOP XS**   
   

Domyślam się, że pewnie lubisz swojego Firefoxa, ale szczerze i całkowicie obiektywnie sugeruję zainstalowanie równolegle innej przeglądarki takiej jak Chrome, Opera czy Edge.

Mozilla Firefox pomimo próśb użytkowników już **od 15 lat (!)**   
niestety jest obecnie **JEDYNĄ przeglądarką internetową**,    
która **nie obsługuje** selektora stylów CSS **:has()**

https://caniuse.com/css-has

Używam tego selektora w mniej więcej 30% funkcji **Wykop X Style** oraz w rozszerzeniu **Wykop X**.   
(na 13 000 linijek kodu Wykop X Style selektor **:has** ten został użyty ponad 666 razy).  

![image](https://user-images.githubusercontent.com/123825950/219223839-1738e7a2-9707-443d-a3a3-1f6901fe8924.png)  

![image](https://user-images.githubusercontent.com/123825950/219224014-d6bfd03e-5cce-4f2e-ba56-f85edb608149.png)  



Niestety nic w tej sprawie nie mogę zrobić.   
Jeśli przeglądarka nie obsługuje kluczowych elementów CSS - dana opcja, która je wykorzystuje nie będzie działać.  

Nie będę przedstawiał mojej osobistej opinii na temat takiej decyzji twórców przeglądarki (chociaż można się domyślić jakie ono jest), więc jedynie przedstawię obiektywny fakt:   
Chrome, Opera, Edge, Safari - najpopularniejsze przeglądarki - radzą sobie z tym bez najmniejszego problemu i zapewniają pełne wsparcie wszystkich nowoczesnych selektorów CSS, których używam tworząc Wykop X. 

![image](https://user-images.githubusercontent.com/123825950/216233568-eff8e2e7-a465-475b-a3ac-1a4071663be9.png)

Dopóki twórcy Firefoxa nie zaimplementują obsługi nowoczesnych rozwiązań, które są obsługiwane przez pozostałe przeglądarki, niestety nie będzie on umiał sobie poradzić z funkcjami wykorzystującymi selektor :has() i kilkoma innymi - dlatego zwyczajnie w FIREFOXIE NIE BĘDĄ ONE DZIAŁAĆ**




