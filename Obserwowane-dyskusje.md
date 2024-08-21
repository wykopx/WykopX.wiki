Wprowadzone po ponad 9 miesiącach pracy programistów wykopu `Obserwowane dyskusje` mają niestety kilka niedociągnięć.
Na tej stronie dowiesz się jak sobie z nimi poradzić.
Limit 100 

### Komunikat `OSIĄGNIĘTO LIMI (100) OBSERWOWANYCH DYSKUSJI` 


![image](https://github.com/user-attachments/assets/c9457c32-a31f-4b22-905a-829b0fd1f92d)


Napisałem na szybko mały skrypcik, który dodaje tymczasowy przycisk do czyszczenia listy obserwowanych dyskusji
Zamiast klikać 100 razy ikonkę usuwania na 4 podstronach, skrypt robi to w około 10 sekund.

CO ROBI SKRYPT
Skrypt powoduje, że przestajesz obserwować wszystkie obserwowane dyskusje, które widać na:
https://wykop.pl/obserwowane/dyskusje

KOD DOSTĘPNY NA
https://github.com/wykopx/WykopX/blob/main/Wykop%20XS/wykop_xs_przycisk_do_usuwania_obserwowanych_dyskusji.js

INSTRUKCJA
Kod wystarczy skopiować i, będąc na stronie wykopu, wkleić w konsoli (F12 albo CTRL+SHIFT+C)
Pojawi się przycisk "Usuń obserwowane dyskusje".

JAK DZIAŁA TEN KOD?
- pobiera listę wszystkich obserwowanych dyskusji (wykop dzieli je po 25 sztuk, więc trzeba pobrać je 4 razy)
- wyświetla się monit pokazujący ile dyskusji obserwujesz (maks. 100 - taki jest limit wykopu)
- jeśli wybierzesz usuwanie idziemy dalej
- dla każdej dyskusji sprawdzamy jej typ - czy mamy do czynienia z wpisem / znaleziskiem / komentarzem do znaleziska
- usuwamy odpowiednią metodą (są 3 różne adresy API do usuwania każdego z typów)

--
Uwaga: skrypt NIE USUWA POWIADOMIEŃ KTÓRE JUŻ PRZYSZŁY

Żeby pozbyć się powiadomień (np. 999+ powiadomień)
1. wejdź na stronę: https://wykop.pl/powiadomienia/dyskusje

2. Kliknij przycisk kosza Usuń wszystkie
