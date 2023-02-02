# Czarnolistowanie @ użytkownków

Aby ukryć wszystkie znaleziska, wpisy oraz komentarze wybranego użytkownika wpisz jego nick ujmując go w cudzysłów. Wpisz sam nick, nie dodawaj "@" na początku.  

Przykład: nie chcesz widzieć komentarzy uzytkownika paliwoda, wpisz:  

`"paliwoda"`


# Czarnolistowanie # tagów
Możesz ukryć wszystkie znaleziska i wpisy na Mikroblogu zawierające konkretny # tag.  
Wpisz samą nazwę taga, nie dodając "#" na początku.  

Przykład: nie chcesz widzieć wpisów i znalezisk dotyczących Fame MMA, wpisz:  

`"famemma"`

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