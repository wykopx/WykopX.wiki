# Limit 100 obserwowanych

Wprowadzone po ponad 9 miesiącach pracy programistów wykopu `Obserwowane dyskusje` mają niestety kilka niedociągnięć.
Na tej stronie dowiesz się jak sobie z nimi poradzić.


# Jak pozbyć się komunikatu `OSIĄGNIĘTO LIMIT (100) OBSERWOWANYCH DYSKUSJI` 

Masz do wyboru dwie możliwości
1. [skorzystanie z mojego skryptu](https://github.com/wykopx/WykopX/wiki/Obserwowane-dyskusje#skrypt-do-resetu-listy-obserwowanych) - skrypt wyczyści listę obserwowanych w kilka sekund
2. [usunięcie ręcznie wszystkich](https://github.com/wykopx/WykopX/wiki/Obserwowane-dyskusje#r%C4%99czne-usuwanie-obserwowanych-dyskusji) dyskusji z listy obserwowanych

## 1. Skrypt do resetu listy obserwowanych

Skrypt ten po uruchomieniu dodaje na górną belkę przycisk `Usuń obserwowane dyskusje`.
Po kliknięciu przycisku wykonają się następujące akcje:
- skrypt sprawdzi na serwerze wykopu ile dyskusji masz zaobserwowanych
- pokaże ci okno z komunikatem i liczbą
- masz do wyboru kontynuowanie lub przerwanie
- jeśli wybierzesz kontynuowanie, skrypt rozpocznie usuwanie wszystkich obserwowanych wpisów, znalezisk i komentarzy pod znaleziskami
- po kilku sekundach skrypt przekieruje Cię na stronę z obserwowanymi dyskusjami, która powinna być pusta



### INSTRUKCJA UŻYCIA SKRYPTU
1. Wejdź na 
https://raw.githubusercontent.com/wykopx/WykopX/main/Wykop%20XS/wykop_xs_przycisk_do_usuwania_obserwowanych_dyskusji.js

2. Zaznacz całą treść kodu (`CTRL + A`) i skopiuj go (`CTRL + C`)

3. Wejdź na dowolną stronę wykopu

4. Otwórz konsolę narzędzi developerskich (klawisze `CTRL + SHIFT + J` lub w Firefoxie `CTRL + SHIFT + K`)

5. Niektóre przeglądarki ostrzegą Cię przed ryzykiem wklejania skryptów z niepewnych źródeł. 
Skrypt dla wykopu jest całkowicie bezpieczny, więc wpisujemy na klawiaturze:
`allow pasting` 

![image](https://github.com/user-attachments/assets/ae854ff2-39ac-4777-b871-ef3ffd9b0c54)

6. Wklejamy całość skryptu (klawiszami `CTRL + V`)

7. Pojawi się przycisk na górnej belce nawigacyjnej wykopu
   
![image](https://github.com/user-attachments/assets/493db33c-8855-4fa3-bc7f-d389b0fe3c4a)
   

8. Po kliknięciu przycisku i potwierdzeniu, skrypt rozpocznie usuwanie obserwowanych dyskusji

![image](https://github.com/user-attachments/assets/c9457c32-a31f-4b22-905a-829b0fd1f92d)



## 2. Ręczne usuwanie obserwowanych dyskusji

### 2.1 Usuwanie obserwowanych dyskusji na stronie www
   
Możesz wejść na stronę: https://wykop.pl/obserwowane/dyskusje i na niej usuwać zaobserwowane dyskusje ręcznie. Wykop podzielił 100 obserwowanych dyskusji na strony po 25 dyskusji. Musisz więc przeklikać się po kolejnych 4 stronach odklikując 25 elementów na każdej

![image](https://github.com/user-attachments/assets/936af77d-ba57-4a12-9ab8-7c27fb9d7076)

### 2.2 Usuwanie obserwowanych dyskusji w aplikacji mobilnej
   
Inną opcją jest skorzystanie z aplikacji w telefonie, gdzie Wykop wyświetla wszystkie obserwowane jedna po drugiej.
W aplikacji musisz 
- otworzyć menu po lewej stronie
- wybrać przycisk `Obserwowane`
- przejdź na kartę `Dyskusje`
- odznaczaj w aplikacji kolejno wszystkie obserwowane elementy


![image](https://github.com/user-attachments/assets/c3556912-87a4-4a3e-9f67-c509fcba0375)


### 999+ powiadomień z obserwowanych dyskusji
   
W grudniu 2023 roku Wykop [w tym wpisie](https://wykop.pl/wpis/73894889/dzien-dobry-wykop-dzis-chcielibysmy-poznac-wasze-z) zapowiedział, że powiadomienia w dyskusjach będą zgrupowane, to znaczy, że mieliśmy dostać tylko jedno powiadomienie do każdej z obserwowanych dyskusji z informacją o tym ile osób, dodało w niej nowe komentarze.

Oczywiste jest więc, że maksymalnie dostalibyśmy maksymalnie 100 powiadomień.

![Grupowanie powiadomień z dyskusji](https://github.com/user-attachments/assets/b73fc68d-8939-4611-9922-683e06b88e60)


Niestety funkcji grupowania powiadomień Wykop nie wprowadził, przez co każdy komentarz dodany pod dowolną obserwowaną dyskusją pojawia się jako **nowe powiadomienie**. A to oznacza, że powiadomień będzie wtedy bardzo, bardzo dużo. Niestety jest to najgorsza niedoróbka i gdyby Wykop jednak zdecydował się na zapowiadane grupowanie powiadomień, cała funkcja obserwowania dyskusji byłaby naprawdę niesamowicie przydatna i wygodna.

Na szczęście usunięcie wszystkich powiadomień, które już przyszły jest bardzo proste


1. wejdź na stronę: https://wykop.pl/powiadomienia/dyskusje

2. Kliknij przycisk kosza Usuń wszystkie

## Calkowite wylaczenie obserwowania dyskusji

Jeśli nie chcesz korzystać z funkcji powiadomień o obserwowanych dyskusjach, możesz ją wyłączyć.

1. Wejdź na https://wykop.pl/ustawienia/powiadomienia

2. `Odznacz` (wyłącz) trzy suwaki zaznaczone poniżej:

![image](https://github.com/user-attachments/assets/7edb8699-5df4-4cf5-b602-5042f19a68b5)



https://wykop.pl/wpis/77465943/jak-wylaczyc-nowa-funkcje-powiadomien-https-wykop-
