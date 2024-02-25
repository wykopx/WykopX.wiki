# Zaawansowane czarnolistowanie

- `X Style` ta funkcja dostępna jest w [Wykop X Style](https://github.com/wykopx/WykopX/wiki/Wykop-X-Style)     
   
---
       
    
# Czarnolistowanie @ użytkownków

Aby ukryć wszystkie znaleziska, wpisy oraz komentarze wybranego użytkownika wpisz jego nick ujmując go w cudzysłów. Wpisz sam nick, nie dodawaj "@" na początku.  

Przykład: nie chcesz widzieć komentarzy uzytkownika @paliwoda, wpisz:  

`"paliwoda"`

![image](https://user-images.githubusercontent.com/123825950/216201820-65e73abb-4430-4892-8810-8329d899e760.png)



# Czarnolistowanie # tagów
Możesz ukryć wszystkie znaleziska i wpisy na Mikroblogu zawierające konkretny # tag.  
Wpisz samą nazwę taga, nie dodając "#" na początku.  

Przykład: nie chcesz widzieć wpisów i znalezisk dotyczących Fame MMA, wpisz:  

`"famemma"`

![image](https://user-images.githubusercontent.com/123825950/216201725-d7b9a2cd-28ba-4eed-ae9b-fe5237ce301a.png)


# Czarnolistowanie znalezisk z domen internetowych

Od wersji 2.4.2 można czarnolistować również znaleziska z konkretych domen, subdomen i ścieżek na stronach internetowych

Można dodać do czarnej listy **pełną domenę**, **subdomenę** lub **konkretną ścieżkę w danej domenie** 

![image](https://user-images.githubusercontent.com/123825950/216199359-e8af11b8-58c0-4dee-97fd-71530bdeacfa.png)

UWAGA
- każdy wpis trzeba ująć w cudzysłów
> Przykład: wszystkie znaleziska z domen facebook.com, facebook.pl, m.facebook.co.uk zablokujemy wpisując:  

`"facebook"` 

- każdą kropkę oraz znak ukośnika: `/` należy poprzedzić znakiem ukośnika wstecznego: `\` 
> Przykład: żeby zablokować całą stronę famemma.pl należy wpisać:  

`"famemma\.pl"`

### Blokowanie znalezisk z konkretnej subdomeny:
> Przykład: chcemy widzieć wszystkie znaleziska z gazety.pl, ale nie te z radomia, należy wpisać:  

`"radom\.wyborcza\.pl"`

### Blokowanie znalezisk z pojedynczej ścieżki domeny:
> Przykład: nie chcemy widzieć znalezisk linkujących do wpisów pewnego znanego historyka na Twitterze, należy wpisać:  

`"twitter\.com\/wolski_jaros"`
(czyli dodać znak `\` przed kropką oraz przed ukośnikiem)

### Inne przykłady wpisów do blokowania:
`"pudelek\.pl\/gallery"`  
`"rmf24\.pl\/regiony\/zakopane"`


![image](https://user-images.githubusercontent.com/123825950/216200768-8147b6e9-5173-4ac2-8f00-bfff0c5480b8.png)


# Testowanie czarnych list

Jeśli chcesz sprawdzić co zostanie ukryte, możesz włączyć `Tryb testowania czarnych list`

Polega on na tym, że znalezisk, wpisów oraz komentarzy, które zostały zakwalifikowane przez dodane przez Ciebie filtry czarnych list, nie ukrywa, lecz dodaje do nich grubą, kolorową ramkę. 

Kolor ramki odpowiada dopasowanemu filtrowi:

fioletowy - czarnolistowany tag
czerwony - czarnolistowany użytkownik
różowy - czarnolistowana domena (dotyczy tylko znalezisk)
zielony - brak jakiegokolwiek tagu we wpisie (dotyczy tylko wpisów na Mikroblogu)


Do normalnego użytkowania `Tryb testowania czarnych list` powinien być `WYŁĄCZONY`

![image](https://user-images.githubusercontent.com/123825950/216201600-f699a9ad-3474-462e-ba7d-bbf7e380476e.png)


# Czarne listy na Wykopie

Wykop umożliwia czarnolistowanie użytkowników, tagów oraz domen. 

Użytkownicy wielokrotnie jednak zgłaszali, że nadal wyświetlają im się:
- znaleziska i wpisy, które zawierają czarnolistowany przez nich # tag  
- znaleziska, wpisy i komentarze użytkowników, których zczarnolistowali

Dodanie tagu, użytkownika i domeny do czarnych list w Wykop X rozwiązuje ten problem - nie zobaczysz żadnego z odfiltrowanych wyników.

### Czarnolistowanie domen na Wykopie

Wykop pozwala na czarnolistowanie domen oraz subdomen w znaleziskach.
Niestety nie da się zablokować **ścieżek** na konkretnych stronach.

Przykładowo, nie jest możliwe dodanie do czarnej listy znalezisk z Twittera konkretnej osoby.
Przy takiej próbie czarnolistowana jest CAŁA DOMENA i nie zobaczymy wtedy żadnych znalezisk z Twittera

![image](https://user-images.githubusercontent.com/123825950/216202413-8b23a313-c30e-4374-abba-8f95cdb72dff.png)


![image](https://user-images.githubusercontent.com/123825950/216202488-4feebb9f-97e7-47ae-8c3b-e0890d206678.png)

Wykop X umożliwia czarnolistowanie samych ścieżek bez blokowania całej domeny, a więc np. blokowanie adresów typu
`https://www.rmf24.pl/regiony/zakopane/*` czy `https://twitter.com/wolski_jaros/*`

Zobacz jak to zrobić: [Czarnolistowanie znalezisk z domen internetowych lub konkretnych ścieżek w domenie](https://github.com/wykopx/WykopX/wiki/%E2%9D%93-Czarne-listy#czarnolistowanie-znalezisk-z-domen-internetowych)
