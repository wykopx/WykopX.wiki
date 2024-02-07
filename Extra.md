Wszystkie poniższe funkcje wymagają do działania zainstalowanego skryptu [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS)   

   
***

# XHR Blocker

https://github.com/wykopx/WykopX/wiki/XHR-Blocker
   
   
***
       
# Animacja plusowania

**Animowana eksplozja plusowania**

- podczas plusowania oraz minusowania pokazywana jest animacja
- im więcej plusów/minusów ma wpis tym większą eksplozję wywołasz
- animacja jest generowana dynamicznie - każda jest unikalna
- wciągające efekty wizualne 
- do wybrania kilka różnych animacji


![Animation](https://github.com/wykopx/WykopX/assets/123825950/44e77bc7-3625-4917-9ea3-92b6a4ab58b8)

***
    
# Notatkowator
Wyświetla notatki, które dodałeś do użytkowników bezpośrednio przy ich nicku.

![image](https://user-images.githubusercontent.com/123825950/219882266-3227e27b-22f7-4a4b-b7e8-d78fb5b366ed.png)
   
***
    


# InfiniteScroll   
Jeśli we wpisie jest ponad 50 komentarzy, wykop tworzy kolejne podstrony z komentarzami (paginacja)   
Zobacz wideo o [InfiniteScroll na YouTubie](https://youtu.be/HETC95nDzow)
  

![image](https://github.com/wykopx/WykopX/assets/123825950/055bf794-b4dc-46a9-a616-459f5db6d436)



![image](https://user-images.githubusercontent.com/123825950/218319139-35db04e2-c2da-4844-a00b-c09a88e02813.png)
  

   
Wykop XS po wejściu we wpis automatycznie ładuje wszystkie komentarze z kolejnych podstron i umieszcza je bezpośrednio pod wpisem na jednej stronie.
   
   
Od wersji Wykop X Style InfiniteScroll podzielony jest na dwie funkcje:
   
- `❎🔹 Wszystkie komentarze pod wpisem na jednej stronie (bez paginacji)`
- `❎🔶 Wszystkie komentarze pod znaleziski­em na jednej stronie (bez paginacji)`
   
![image](https://github.com/wykopx/WykopX/assets/123825950/03d185b3-07c9-49fa-a77a-06d8be89b700)




***


# Przejdź na #tag

**Edytuj nagłówek tagu, aby przejść na inny** 
- znana ze starego wykopu funkcja pozwalająca na przejście na dowolny tag po wpisaniu go w belkę wyświetloną na stronach #tagów
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b61ac825-cdcc-4cc2-83e1-a1c421c06a68)

    
Dodatkowo zamiast tagu można wpisać też @NazweUzytkownika, aby przejść na profil danej osoby.   

Jeśli wpiszesz zarówno #tag @NazweUzytkownika 
- Wykop X wyszuka wszystkie wpisy i znaleziska konkretnego użytkownika na danym tagu.
   
![image](https://github.com/wykopx/WykopX/assets/123825950/477af896-a29e-4809-8872-b5e626ccfb7e)




***
    


# Przekierowania URL  
Wykop X ułatwia korzystanie z wykopu dodając aliasy URL.  

| Alias URL  | Przykład  | Opis |
| ------------- | ------------- | ------------- |
| /**#nazwatagu**   | [wykop.pl/#wykopwnowymstylu](http://wykop.pl/#wykopwnowymstylu)  | Strona tagu  |
| /**@uzytkownik**  | [wykop.pl/@NadiaFrance](http://wykop.pl/@NadiaFrance)  | Profil użytkownika 
| /**@uzytkownik**/znaleziska | [wykop.pl/@NadiaFrance/znaleziska](http://wykop.pl/@NadiaFrance/znaleziska) | |
| /**@uzytkownik**/obserwowane/tagi| [wykop.pl/@NadiaFrance/obserwowane/tagi](http://wykop.pl/@NadiaFrance/obserwowane/tagi) | |
| /**@uzytkownik**/wpisy/plusowane | [wykop.pl/@NadiaFrance/wpisy/plusowane](http://wykop.pl/@NadiaFrance/wpisy/plusowane) | |
| /**@uzytkownik**/**#nazwatagu** | [wykop.pl/@m__b/#wykop](http://wykop.pl/@m__b/#wykop) | Wyszukaj wpisy i znaleziska @użytkownika z konkretnym #tagiem |
| /**#nazwatagu**/**@uzytkownik** | [wykop.pl/#wykop/@m__b](http://wykop.pl/#wykop/@m__b) | Wyszukaj wpisy i znaleziska @użytkownika z konkretnym #tagiem |
| /mikroblog/#dodaj  | [wykop.pl/mikroblog/#dodaj](http://wykop.pl/mikroblog/#dodaj) |  Edytor gotowy do pisania nowego wpisu na Mikroblogu |


Przykład działania aliasów URL w praktyce:  

![przekierowaniauzytkownikow2](https://user-images.githubusercontent.com/123825950/218269741-f6b13582-8f30-440f-8061-ec0fce1fae9b.gif)

 
***

# Aktywacja edytora

Przy przejściu na adres http://wykop.pl/mikroblog/#dodaj   
od razu aktywny jest **Edytor do pisania wpisu** -   
kursor znajduje się w polu i można od razu wpisywać treść nowego wpisu na Mikroblogu   


![edytor](https://user-images.githubusercontent.com/123825950/216472130-650d3dd0-aa0d-42d5-873a-58a0d349f0bc.png)

Z rozszerzeniem Wykop X dodanym do przeglądarki możesz także użyć szybkiego skrótu w pasku adresu:

**wx +m**

![image](https://github.com/wykopx/WykopX/assets/123825950/cdae8b2c-57aa-46d9-83f1-cf145a99a48b)



***






# Limity znaków

Próbując wkleić tekst do pól "Tytuł" (przy dodawaniu Linka lub Artykułu) oraz "Opis" (przy dodawaniu linka) tekst jest urywany jeśli przekracza limit danego pola.   
   
Dla pola "Tytuł" limit to **80 znaków**   
Dla pola "Opis" limit to **300 znaków**   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/7626be65-0f66-4fdb-bb45-0d0e1044eabb)

Utrudnia to edycję tytułu i opisu znaleziska.

Nowa funkcja Wykop XS 
- usuwa limit znaku w polach do wpisywania tekstu
Można wkleić dowolnie długi tekst i edytować go wewnątrz pola

- pokazuje liczbę znaków wpisanych w pole oraz limit danego pola
Jeśli przekroczono limit znaków, pojawia się czerwone ostrzeżenie.

Wykop X pozwala na usunięcie limitu znaków, aby można było swobodnie edytować tytuł i opis znaleziska.
Pamiętaj, że nie uda Ci się dodać Znaleziska z większą liczbą znaków niż jest możliwa.



Liczenie ile wpisano znaków i jaki jest limit podczas pisania nowego wpisu / komentarza:
      
![image](https://github.com/wykopx/WykopX/assets/123825950/637d42cf-cb57-4052-9a34-17f028fda11e)



![limity znakow](https://github.com/wykopx/WykopX/assets/123825950/caffda2e-ac10-4517-8596-9a1be2369ff9)
   
   
   
   


❎ Uwaga:   
Ta funkcja działa po zainstalowaniu [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS).    
Wyjątkowo do działania tej funkcji Wykop XS **nie jest wymagane włączenie Wykop X Style**.   
   
Za pomocą Wykop X Style można ją jednak wyłączyć :)   
      
