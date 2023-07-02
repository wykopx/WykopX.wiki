Wszystkie poniższe funkcje wymagają do działania zainstalowanego skryptu [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS)   

# Mirkowołacz

# Mirkolos

Losowanie jednego lub dowolnej liczby użytkowników spośród:
- plusujących wpis
- komentujących wpis
- plusujących komentarze pod wpisem
- wykopujących / zakopujących znalezisko
- komentujących znalezisko
   
Możliwość **wykluczenia** z losowania: 
- zielonek / bordo etc.
- różowych / niebieskich pasków
- blokowanych użytkowników
- siebie
   
Można dodać więcej niż jeden wpis/znalezisko i losować wśród użytkowników, którzy mieli w nich interakcje.
   
Domyślnie ustawiona jest logiczna suma (OR) - lista losowania wszystkich osób, które plusują minimum jeden wpis lub wykopały minimum jedno podane znalezisko.

Możliwość losowania tylko wśród osób, które np. plusują kilka wpisów albo jednoczeście plusują wybrany wpis i wykopują podane znalezisko (logiczny iloczyn AND)

Możliwość losowania wśród osób, które np. plusują dany wpis, ale nie plusują innych podanych wpisów (logiczna różnica NOT)

Przy losowaniu większej liczby użytkowników, użytkownicy już wylosowani nie są brani pod uwagę podczas dalszego losowania.

![image](https://github.com/wykopx/WykopX/assets/123825950/3af43ccb-c399-48c0-a493-0b0f6858ea1d)


# Notatkowator
Wyświetla notatki, które dodałeś do użytkowników bezpośrednio przy ich nicku.

![image](https://user-images.githubusercontent.com/123825950/219882266-3227e27b-22f7-4a4b-b7e8-d78fb5b366ed.png)

# Mirkoukrywacz   
Każdy wpis i komentarz możesz ukryć. 
Nie zobaczysz go więcej wyświetlanego na Mikroblogu czy pod znaleziskiem.

Możesz ukryć pojedynczy komentarz lub cały wpis razem ze wszystkimi komentarzami pod nim.

![image](https://user-images.githubusercontent.com/123825950/218318767-e39fea56-80b8-4603-ad9d-0123d161b49f.png)     
![image](https://user-images.githubusercontent.com/123825950/218318851-5c3c0a13-fa91-4506-86ad-216e9ec6b57f.png)    

W menu znajdującym się pod przyciskiem obrazka profilowego znajdziesz nową opcję:
`Wykop X - Mirkoukrywacz`

![image](https://user-images.githubusercontent.com/123825950/218269954-976886d3-3e39-4b3f-8ac1-e3232f06353a.png)

Otworzy się panel wyświetlający listę wszystkich ukrytych wpisów i komentarzy.   
Klikając na ❌ możesz usunąć dowolny element z listy aby ponownie wyświetlał się na wykopie.
  
![image](https://user-images.githubusercontent.com/123825950/218319000-140cb7e5-139f-4781-96cc-0161769cefca.png)
  

![image](https://user-images.githubusercontent.com/123825950/218318960-f318c30c-050b-46da-b6fd-410cb683ae3f.png)


***


# InfiniteScroll   
Jeśli we wpisie jest ponad 50 komentarzy, wykop tworzy kolejne podstrony z komentarzami (paginacja)   
Zobacz wideo o [InfiniteScroll na YouTubie](https://youtu.be/HETC95nDzow)
  
![image](https://user-images.githubusercontent.com/123825950/218319139-35db04e2-c2da-4844-a00b-c09a88e02813.png)
  


Wykop XS po wejściu we wpis automatycznie ładuje wszystkie komentarze z kolejnych podstron i umieszcza je bezpośrednio pod wpisem na jednej stronie.



***


# Liczba obserwujących tagi   
   
Podczas wpisywania #tagów w edytorze pojawia się okienko z podpowiadanymi tagami. 
Wykop X dodaje liczbę osób oraz graficzny wskażnik obserwujących każdy z zaproponowanych tagów.


![image](https://user-images.githubusercontent.com/123825950/218249018-a1da696b-1ba5-4766-a621-7ad382b26e4f.png)    
   
 
- na czerwono - tag obserwowany przez < 100 osob
- na pomarańczowo - tag obserwowany przez 100 < x < 500 osób
- na zielono dla najpopularniejszych tagów powyżej > 500 osób  

Zakres wskaźnika to 100% = minimum 1000 osób obserwująych tag

Podziękowania dla [@xXdeepfriedXx](https://wykop.pl/ludzie/xXdeepfriedXx),   
który wyraził chęć połączenia jego skryptu do Wykop X.   
Modyfikacje i dostosowanie kodu do Wykop X oraz dodanie graficznego wskażnika z mojej strony.


![zabawy z tagami](https://user-images.githubusercontent.com/123825950/218323315-cbee2147-377a-4bfe-89c8-d1d247a5722b.gif)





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

 


Przy przejściu na adres http://wykop.pl/mikroblog/#dodaj   
od razu aktywny jest Edytor do pisania wpisu -   
kursor znajduje się w polu i można od razu wpisywać treść nowego wpisu na Mikroblogu   

![edytor](https://user-images.githubusercontent.com/123825950/216472130-650d3dd0-aa0d-42d5-873a-58a0d349f0bc.png)


