# Plusowanie i minusowanie


- `XS` część opisanych tu funkcji wymaga włączonego skryptu [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS)      
- `X Style` część opisanych tu funkcji wymaga włączonego stylu [Wykop X Style](https://github.com/wykopx/WykopX/wiki/Wykop-X-Style)      
      
---
     


# Plusy na żywo   
**Wykop XS - Aktualizowane liczby plusów** 
   
Skrolujesz mikroblog, stronę jakiegoś #tagu lub po prostu czytasz komentarze pod popularnym wpisem. 
Wykop XS na bieżąco sprawdza liczbę plusów i pokazuje Ci zarówno aktualny stan liczby plusów/minusów oraz krótką animację ile ich przybyło.
    
    
![WykopX](https://github.com/wykopx/WykopX/assets/123825950/27243a9c-7bbd-4092-a639-4d9da57e06f5)
    
    
Możesz otworzyć wpis, który ma nawet kilkaset komentarzy! Sprawdzanie plusów na żywo jest specjalnie zoptymalizowane i sprawdza na bieżąco wyłącznie wpisy i komentarze, które widzisz aktualnie w przeglądarce (najczęściej są to 3-4 wpisy lub komentarze w zależności od tego jak wielki masz ekran).

Plusy we wpisach i komentarzach które są wyżej lub niżej nie są aktualizowane, aż do momentu kiedy przeskrolujesz stronę, aby je zobaczyć.
Nie są sprawdzane również plusy na nieaktywnych kartach Wykopu. 

Dzięki temu pobieranych jest bardzo mało danych, a procesor Twojego komputera praktycznie w ogóle tego nie odczuwa.



***
    
# Ostatnia cyfra
   
**Wykop XS - Zabawa w ostatnią cyfrę po plusowaniu**    
   
W starym Wykopie z 2022 roku po zaplusowaniu Wykop sprawdzał w bazie danych ile nowych plusów przybyło odkąd wpis/komentarz zostały otworzone, dodawał Twojego plusa i wyświetlał łączną, zaktualizowaną liczbę.    
   
Nowy Wykop 2023 niestety zawsze po prostu dodaje +1 do liczby, nawet jeśli międzyczasie ktoś ten wpis zaplusował.      
Niestety z takim zachowaniem zabawa w "ostatnią cyfrę po zaplusowaniu" nie ma żadnego sensu:   
   
- wiesz jaką liczbę wylosujesz jeszcze przed oddaniem plusa
- liczba po zaplusowaniu nie jest aktualna, więc tak naprawdę nie znasz prawdziwej liczby
   
Wykop X przywraca sens udziału w tej zabawie:         
- aby nie zdradzać od razu jaki będzie wynik "losowania" - liczba plusów jest ukryta np. zamiast    
       
![image](https://github.com/wykopx/WykopX/assets/123825950/d8af4874-2899-43f2-9cdc-f0c658d4ad91)    
    
wyświetla się liczba        
      
![image](https://github.com/wykopx/WykopX/assets/123825950/bfba982e-693b-490d-8635-ac81257439ab)      
   

- po zaplusowaniu sprawdzana jest aktualna liczba plusów we wpisie z danymi z serwera Wykopu

- wyświetlona jest liczba Twojego plusa wraz z animacją pokazującą którą liczbę od **0** do **9** wylosowałeś 
    
   
     
***

  
# Animacja plusowania

**Animowana eksplozja plusowania**

- podczas plusowania oraz minusowania pokazywana jest animacja
- im więcej plusów/minusów ma wpis tym większą eksplozję wywołasz
- animacja jest generowana dynamicznie - każda jest unikalna
- wciągające efekty wizualne 
- do wybrania kilka różnych animacji


![Animation](https://github.com/wykopx/WykopX/assets/123825950/44e77bc7-3625-4917-9ea3-92b6a4ab58b8)


    
