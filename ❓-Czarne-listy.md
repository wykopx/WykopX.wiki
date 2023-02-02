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

Czarne listy:
- czarnolistowanie domen
Można dodać do czarnej listy pełną domenę, subdomenę lub konkretną ścieżkę w danej domenie 

![image](https://user-images.githubusercontent.com/123825950/216199359-e8af11b8-58c0-4dee-97fd-71530bdeacfa.png)

UWAGA
- każdy wpis trzeba ująć w cudzysłów
> Przykład: wszystkie znaleziska z domen facebook.com, facebook.pl, m.facebook.co.uk zablokujemy wpisując:  

`"facebook"` 

- każdą kropkę oraz znak ukośnika: `/` należy poprzedzić znakiem ukośnika wstecznego: `\` 
> Przykład: żeby zablokować całą stronę famemma.pl należy wpisać:  

`"famemma\.pl"`

- blokowanie znalezisk z konkretnej subdomeny:
> Przykład: chcemy widzieć wszystkie znaleziska z gazety.pl, ale nie te z radomia, należy wpisać:  

`"radom\.wyborcza\.pl"`

- blokowanie znalezisk z danej ścieżki domeny:
> Przykład: nie chcemy widzieć znalezisk linkujących do wpisów pewnego znanego historyka na Twitterze, należy wpisać:  

`"twitter\.com\/wolski_jaros"`
(czyli dodać znak `\` przed kropką oraz przed ukośnikiem)

Inne przykłady wpisów do blokowania:
`"pudelek\.pl\/gallery"`  
`"rmf24\.pl\/regiony\/zakopane"`


![image](https://user-images.githubusercontent.com/123825950/216200768-8147b6e9-5173-4ac2-8f00-bfff0c5480b8.png)


# Testowanie czarnych domen

Jeśli chcesz sprawdzić co zostanie ukryte, możesz włączyć `Tryb testowania czarnych list`

Polega on na tym, że znalezisk, wpisów oraz komentarzy, które zostały zakwalifikowane przez dodane przez Ciebie filtry czarnych list, nie ukrywa, lecz dodaje do nich grubą, kolorową ramkę. 

Kolor ramki odpowiada dopasowanemu filtrowi:

fioletowy - czarnolistowany tag
czerwony - czarnolistowany użytkownik
różowy - czarnolistowana domena (dotyczy tylko znalezisk)
zielony - brak jakiegokolwiek tagu we wpisie (dotyczy tylko wpisów na Mikroblogu)


Do normalnego użytkowania `Tryb testowania czarnych list` powinien być `WYŁĄCZONY`

![image](https://user-images.githubusercontent.com/123825950/216201600-f699a9ad-3474-462e-ba7d-bbf7e380476e.png)


