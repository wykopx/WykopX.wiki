> Ta strona dostępna jest pod adresem `https://wykopx.pl/changelog`

# [3.6.3] #upadekwykopu
> 2026-10-21

<img width="830" height="1005" alt="image" src="https://github.com/user-attachments/assets/37123b73-e98f-4ddb-bbc7-52bbe516abeb" />



# [3.6.1] "Odpowiedz"
> 2026-10-10
   
Po kliknięciu na przycisk "Odpowiedz" dodaje nazwę uzytkownika do pola wpisywania komentarza:    
     
<img src="https://github.com/user-attachments/assets/89424061-80b2-477a-b04c-76f08441eb86" />

Funkcja dodana w skryptach:   
- Wykop XS 3 - https://wykopx.pl/skrypt   
- Wykop XS - Ban info - https://wykopx.pl/baninfo   
- Wykop XHR - https://wykopx.pl/xhr   
- Wykop XS - Lista plusujących animowane avatary - https://wykopx.pl/lista   
   
   
   ---
   
   
# [3.6.0] Wykop XS
> 2026-09-29

Skrypt Wykop XS v3.6.0 do ViolentMonkey/Tampermonkey 
- pobierz na:  https://wykopx.pl/skrypt    
   
Poradnik: Jak zainstalować Wykop XS - krok po kroku   
https://github.com/wykopx/WykopX/wiki/Wykop-XS#jak-zainstalowac-wykop-xs   


## Co nowego w wersji 3.6.0:

- automatycznie wczytuje **wszystkie komentarze** zamiast pokazywać "Jeszcze 1 komentarz"

- **PRZYCISK PLUSOWANIA** z powrotem w górnym prawym rogu wpisu/komentarza
- liczba plusów **zielona** (kolor zielony z wykopu w 2022 roku)

<img src="https://github.com/user-attachments/assets/b7b29648-65c5-4c65-8997-dd4c159c6f8e" />   
-     
   
- usuwa przycisk zwijania całego wpisu po lewej stronie   
   
<img width="394" height="294" alt="image" src="https://github.com/user-attachments/assets/0e1ff866-6e26-4a25-992c-a5cf670bbfd0" />
<img width="397" height="288" alt="image" src="https://github.com/user-attachments/assets/cfb7287d-f4fa-43c8-bd1e-8b326007ad90" />   
-         
   
- automatycznie rozwija długie wpisy zamiast wyświetlać "POKAŻ CAŁOŚĆ"  
          
<img width="595" height="147" alt="image" src="https://github.com/user-attachments/assets/01854f29-aa4b-452d-82b9-fda083bb17c8" />     
-     
   
- automatycznie otwiera wszystkie spoilery  
      
- naprawia odtwarzanie streamable.com:   
      
<img width="340" src="https://github.com/user-attachments/assets/4e26e560-900f-4471-b774-25ffcf7d197e" /> <img width="340" src="https://github.com/user-attachments/assets/2a0b2c5f-fd1f-4e45-9273-026188cffe5d" />   
-   
   
   
- usuwa przycisk dodawania nowego wpisu w dolnym prawym rogu:    
   
<img width="359" height="153" alt="image" src="https://github.com/user-attachments/assets/152b56e2-3854-4e9c-b9b1-5c4e0070f903" />    
-   

   
  
---
   
   


Aktualizacja wszystkich skryptów Wykop XS oraz Wykop X Style:   
     
### Skrypty JavaScript:   
⭐ Wykop XS 3 - główny skrypt z największą liczbą funkcji:   
https://wykopx.pl/skrypt
    
⭐ Wykop XS Ban Info - informacje o powodach i dacie końca bana:   
https://wykopx.pl/baninfo
   
⭐ Wykop XS - Lista plusujących wpis/komentarz + Animowane Avatary   
https://wykopx.pl/lista  
   
⭐ Wykop XHR Blocker - blokowanie śledzących skryptów, ciasteczek, trackerów i iframes   
https://wykopx.pl/xhr    
   
### Style CSS:
⭐ Wykop X Style - główny skrypt zawierający 900 różnych funkcji zmiany wyglądu Wykopu   
https://wykopx.pl/styl    
   
⭐ Wykop X Blank - to samo co X Style tylko z wyłączonymi domyślnie funkcjami     
https://wykopx.pl/blank     

⭐ Wykop X Style - AdBlocker - wyłącznie funkcje do blokowania reklam  
https://userstyles.world/style/8220/      
    
⭐ Wykop X Style - zielonki - zaawansowane ukrywanie wpisów i znalezisk zielonek (wykrywanie spamu)   
https://userstyles.world/style/8177/   
   
⭐ Wykop X Style - powiadomienia    
https://userstyles.world/style/8178/    
   


     

   
**Każdy ze skryptów oraz styli ma wbudowane automatyczne blokowanie wszystkich reklam oraz kilka podstawowych funkcji naprawiających wykop:**   

- blokowanie reklam
- ukrywanie spamu z wordziela i fralio
- ukrywanie sekcji "Dla Ciebie" na głównej
- ostrzeżenie przed złośliwymi linkami w treściach wpisów i komentarzy
- ukrywanie okna "We value your privacy"
- przeniesienie przycisku plusowania w prawy górny róg
- ukrycie przycisku do zwijania całego wpisu
- ukrywanie przycisku nowego wpisu w prawym dolnym rogu

  
---
   
    
# [3.5.5] 
> 2026-09-28  
**Wykop X Style + Wykop X Blank**  
    
- **ponowne ukrycie okna RODO**   
   
Wykop dodał 2026-09-26 anty-blokowanie ukrywania okienka "Privacy settings - We value your privacy"  
Użytkownicy Wykop X Style zobaczyli to okno pierwszy raz od 2023 roku:   


<img width="400" src="https://github.com/user-attachments/assets/a27b5cc5-13d3-49ee-a933-4ea86a92114f" />
   
    
```
<div class="app_gdpr--SPx19r" style="display: block !important;">
   <div class="ulheJb0a" style="display: flex;">
```
    
---
   
- **naprawienie <select> na stronie tagu**     
   
Wykop w nowym UI na mikroblogu zaczał używać natywnego <select> w HTML, ale zapomnieli dodać kolorystykę menu w Trybie nocnym:   
      
<img width="432" height="215" alt="image" src="https://github.com/user-attachments/assets/c4e7205d-4507-4a2c-b269-84dd411e035f" />   
<img width="394" height="215" alt="image" src="https://github.com/user-attachments/assets/3c914127-1d46-42c7-82ff-fe072cb7d804" />   
    
   
**Wykop X Style** naprawia i zmienia wygląd <select> w tym białe tło:   
    
<img width="432" height="219" alt="image" src="https://github.com/user-attachments/assets/ee967c8b-2038-4a51-ac2f-ed3ca2287c01" />   
<img width="432" height="214" alt="image" src="https://github.com/user-attachments/assets/5578d351-2ce1-435d-aa56-c4c3d0acb8b4" />  
     
   
---
   
- przesunięcie przycisku do plusowania spod wpisu w prawy górny róg
   
<img src="https://github.com/user-attachments/assets/1b8681c3-a0b8-440f-9911-710f6fcfbcb6" />    
   
        
<img src="https://github.com/user-attachments/assets/ef9c3a2b-b9ce-4fbd-ba5b-03a88f86afd0" />
   
   

   

---

- UKRYCIE PRZYCISKÓW Google Accounts, Facebook Login, Apple login W LEWYM MENU
   
<img width="350" src="https://github.com/user-attachments/assets/f93c020d-22cb-4962-b1be-1889dc78978d" />
<img width="350" src="https://github.com/user-attachments/assets/7d35fe7b-caa2-4e13-9970-da30ce3f92ba" />
   
      
   
<img src="https://github.com/user-attachments/assets/c60c02cd-ffce-47e4-ae3e-074adf88d633" />
     
    

---
   

# [3.5.4]  Exploity 
> 2026-09-27     

Edit: Wykop naprawił bug z exploitami o godzinie 22:36, 27 września 2026
   
   
**Wykop X Style - Blokowanie exploitów**
      
Wykop X Style od wersji 3.5.4 blokuje złożliwe exploity, skrypty i linki które potencjalnie mogą wykraść Twoje dane.     
   
      
<img src="https://github.com/user-attachments/assets/195422fd-b04d-47d7-b3fa-0b1d1dd23c2b" />      
   
   
   
<img width="593" height="341" alt="image" src="https://github.com/user-attachments/assets/03df89b0-86c5-461b-a963-260d4465df56" />
     
Żródło: https://wykopx.pl/wpis/87753831/ale-fajny-link-a-https-a-link-onmouseover  
     


Po włączeniu Wykop X Style pojawia się komunikat ostrzegający przed zagrożeniem:  
      
   
<img src="https://github.com/user-attachments/assets/029bab4b-b1d8-40dd-98d6-7d055f883d7c" />

     
   

### Spoilery i złośliwe linki     
   
    
W nocy z 26 na 27 września pojawiły się na mikroblogu exploity javascript ukryte w spoilerach.   
Pozwalały one na wykonanie dowolnego kodu JavaScript.   
    
Bardzo niebezpieczne, potencjalnie jest to zagrożenie umożliwiające uzyskanie dowolnej osobie na przejęcie konta i dostep do wszystkich prywatnych danych na koncie wykopowym dowolnego użytkownika.  


   
O godzinie 5 Wykop załatał tę lukę.     
Użytkownicy odkryli jednak drugą, jeszcze powazniejszą lukę - tworzenia specjalnie spreparowanych linków, których nawet nie trzeba klikać, aby wykonać złośliwy kod - wystarczy najechać na nie kursorem myszy.   
   
Przykład: złośliwy link umieszczony we wpisie który plusuje ten wpis i dodaje na mikroblogu nowy wpis z konta użytkownika z treścią pasty o serwerowni:  
       
      
<img src="https://github.com/user-attachments/assets/7cc4d876-d320-491e-a34c-9877d47b6d57" />
      
         
Przykład takiego wpisu ze złośliwym linkiem:        
https://wykopx.pl/wpis/87757163/pod-zadnym-pozorem-nie-klikaj  
       
<img src="https://github.com/user-attachments/assets/367f5c79-1da6-4ccb-af64-9e46d4a38cf9" />   
   

<img src="https://github.com/user-attachments/assets/aee16682-d246-4d40-840f-5c5c7b719de1" />





# [3.5.2]    
> 2026-09-25       
    
Wykop XS   
- usunięcie zbędnych funkcji, które są dostępne w Wykop X Style:   
- - ukrywanie przycisku "Udostępnij"    
- - sortowanie listy plusujących:  
   
```
	settings.votersGenderF = false;			// pokazuje różową kropkę przed kobietami
	settings.votersGenderM = false;			// pokazuje niebieską kropkę przed mężczyznami
	settings.votersColorGreen = true;		// pokazuje zielonki w kolorze
	settings.votersColorOrange = false;		// pokazuje pomarańczowych użytkowników w kolorze
	settings.votersColorBurgundy = true;		// pokazuje użytkowników bordo w kolorze
	settings.votersFollowFirst = true;		// pokazuje użytkowników, których obserwujesz pierwszych na liście
	settings.votersBlackFirst = false;		// pokazuje plusy od moderacji pierwsze na liście (konta typu @wykop, @m__b, @a__s itd.)
	settings.votersBurgundyFirst = false;		// pokazuje użytkowników bordo pierwszych na liście
	settings.votersOrangeFirst = false;		// pokazuje zielonki pierwszych na liście
	settings.votersGreenFirst = false;		// pokazuje pomarańczki pierwszych na liście
	settings.votersBlacklistLast = false;		// pokazuje użytkowników, których zablokowałeś na końcu listy
	settings.votersRemovedLast = false;		// pokazuje usunięte konta na końcu listy
	settings.votersBannedLast = false;		// pokazuje zbanowanych na końcu listy
	settings.votersSuspendedLast = false;		// pokazuje konta w trakcie usuwania na końcu listy
```


# [3.5.1] Wykop XS     
> 2026-09-26   
    
**WYŁĄCZENIE DRZEWA KOMENTARZY I NOWEGO MIKROBLOGA**   
    
Aby przywrócić stary układ UI mikrobloga i wpisów wystarczy jedna linijka zmieniająca konfigurację VUE:  
   
```
document.body.querySelector("section")?.__vue__?.$store?.commit("config/setCommentsTreeEnabled", false);
```
   
   
- przywrócenie starego układu (widok bez drzewa komentarzy)   
- aktualizacja filtrów reklamowych - wykrywanie nowych natrętnych reklam na Wykopie  
  

# [3.5.0] Nowy Wykop - Drzewo komentarzy
> 2026-09-25 Nowy Wykop 

Wykop wprowadził nowy UX/UI na stronach:
- mikrobloga
- strony tagu
- strony wpisy

UX/UI nie został zmieniony na stronie profilu użytkownika, dzięki czemu wygląd wpisów na stronie profilu jest bez zmiany wyglądu.
Przykładowo:
<img width="621" height="657" alt="image" src="https://github.com/user-attachments/assets/199747bc-08df-4780-a32d-e00375cd1a30" />


Nowy UX to wprowadzenie widoku komentarzy w drzewie:

- odpowiadać można zagłębiając się w kolejne poziomy odpowiedzi

- kolor liczby plusów nie jest już zielony, tylko szary:   
<img src="https://github.com/user-attachments/assets/2aa5ff08-215d-438f-bdcf-34843e443bf4" /> 


- przycisk "plusowania" został przeniesiony z prawego górnego rogu w dolny lewy róg, pod wpisem

- próba zaplusowania często kończy się zwinięciem całego wpisu

- problem: po kliknięciu "Odpowiedz" nie jest już wstawiany nick użytkownika, któremu odpowiadamy, przez co, jeśli nie wpiszemy ręcznie tego nicku, użytkownik nie dostanie powiadomienia


Została dodana nowa strona "Widok komentarza" 
- strona komentarza pod konkretnym wpisem
- nowy link używany jest w powiadomieniach o nowych komentarzach pod wpisami

Poprzednio URL linkował do "Widoku wpisu" z hashtagiem scrollującym do konkretnego wpisu:
https://wykop.pl/wpis/80222871/mateusz-słobodzian/#279452427

Nowy URL z "Widokiem komentarza":
https://wykop.pl/wpis/80222871/komentarz/279452427

Na tej stronie nie ma przycisku plusowania samego wpisu

<img src="https://github.com/user-attachments/assets/ea7529b4-e1cc-4524-82cb-672346fc99b5" />


**Wykop X Style 3.5.1**
Dodaje funkcje:

- Plusy w górnym prawym rogu (przywrócenie poprzedniej pozycji przycisku)

- Ukryj przycisk po lewej stronie zwijający cały wpis 

- Ukryj przycisk zwijający drzewo komentarzy


<img   src="https://github.com/user-attachments/assets/f2bfde2f-b266-4f9f-83c7-3faa57588d3a" />

 

---  



# [3.4.5] 
> 2026-07-13   
      
BELKA NA DOLE (W WIDOKU MOBILNYM):         
**- 📱🚫 Ukryj przycisk Hity (🔥)**   
**- 📱🚫 Ukryj przycisk "Dodaj znalezisko­" (+)**   
   
<img alt="Wykop X Style" src="https://github.com/user-attachments/assets/45174de4-ad2d-4e95-9170-e8a30d04cac0" />
   
DLA NIEZALOGOWANYCH:   
**- 🚫 Ukryj przycisk "Zaloguj się" (górna belka)**   
**- 🚫 Ukryj przycisk "Dodaj znalezisko­" (+) (belka mobilna na dole)**   
   
<img alt="Wykop X Style" src="https://github.com/user-attachments/assets/679a5e41-3006-4487-83a3-2b22df2111da" />
   
   
---
   


# [3.4.4] Wykop X Ad Blocker
> 2026-07-11 
   
   
- blokowanie wpisów z samym #tagiem bez żadnej treści dodawanych przez pomyłkę po kliknięciu na przycisk "Wyślij" zamiast na "Następna"   
Możesz wybrać czy ukrywać wszystkie puste wpisy czy tylko dodane przez zielonki.
      

     
Funkcja dostępna w   
- [Wykop X Style](https://userstyles.world/style/8174/wykop-x-style) (domyślnie włączona)     
- [Wykop X Style - Ad Blocker](https://userstyles.world/style/8220/dwykop-blokowaie-reklam-wykopx)   (domyślnie włączona)   
- [Wykop X Blank](https://userstyles.world/style/8419/wyopx-x-blank)   
   
      
    
<img alt="Wykop X AdBlocker" src="https://github.com/user-attachments/assets/038ddcc6-877a-4227-99e8-0e52fe0e2a8f" /> 
   
  
       
--- 
   

# [3.4.3] Spam wordziel.pl
> 2026-07-06 Blokowanie spamu z wordziel.pl i flagle.io

Od tygodni na mikroblogu pojawiają idiotyczne wpisy z gier wordziel i flagle. 
Apliakcje są na tyle głupio zapropgramowane, że przy udostepnianiu swoich wyników rozwiązywanych zagadek, nie dodawany jest automatycznie tag np. #wordziel przez co nie da się zablokować tego typu wpisów:

Nowa opcja w Wykop X Style blokuje tego typu nieotagowany spam:
   
     
<img alt="Wykop X - wordziel" src="https://github.com/user-attachments/assets/08b3607e-a97c-4ea6-b858-35cf86667b82" />
      
      
<img alt="Wykop X - wordziel"  src="https://github.com/user-attachments/assets/d6f7fb79-1971-4edf-ae97-6e24b9997bed" />
   
     
     
Funkcja dostępna w   
- [Wykop X Style](https://userstyles.world/style/8174/wykop-x-style) (domyślnie włączona)     
- [Wykop X Style - Ad Blocker](https://userstyles.world/style/8220/dwykop-blokowaie-reklam-wykopx)   (domyślnie włączona)   
- [Wykop X Blank](https://userstyles.world/style/8419/wyopx-x-blank)   

---
   
# [3.4.0] Nowe reklamy!
> 2026-06-22 Nowe, mega natrętne reklamy

Wykop wprowadził nowe, natrętne reklamy, których **nie blokuje uBlock**.      
Każdy styl zserii **Wykop X Style** jak i każdy ze skryptów **Wykop XS** blokują wszystkie reklamy na Wykopie, także te nowe.
      
**uBlock Origin** - wyświetlają się reklamy:   
   
<img alt="image" src="https://github.com/user-attachments/assets/07be46cb-9d30-4a5e-af34-98281390a076" />

**Wykop XS - brak reklam:**   
   
<img alt="image" src="https://github.com/user-attachments/assets/f1da7365-a36f-4adb-ac1e-924a7192a467" />

**Wykop X Style - brak reklam**   
   
<img  alt="image" src="https://github.com/user-attachments/assets/566e434a-a64b-461a-900c-d94418e0b705" />


# Anna Stecka manipuluje glosami na Wykopie
> 2026-06-14   
**Na głównej Wykopu pojawiają się nisko plusowane linki z Wykopaliska wykopywane przez Annę Stecką (@a__s)**


Aby dostać się na stronę Główną Wykopu - każde znalezisko musi zyskać na popularności będąc w "Wykopalisku", które działa jak swoista "poczekalnia". Jeśli jest bardzo ineresujące i zyska określoną liczbę Wykopów i komentarzy, zwiększających jego popularność ma szansę zostać "opublikowane" - tzn. trafić na stronę Główną serwisu dostępną bezpośrednio pod ścieżką wykop.pl/   

Zazwyczaj, aby wejść na główną Znalezisko musiało zdobyć minimum 80-100 Wykopów. Wyjątkiem były Znaleziska linkujące do portali takich jak rmf.fm, fxmag.pl, które wykupiły sobie odpowiedni pakiet sponsorski - wtedy wystarczało około 40 Wykopów.
   
Od niedawna strona Główna pokazuje jednak na pierwszym miejscu Znaleziska z... ośmioma, dziesięcioma albo piętnastoma Wykopami.
Ba, zdarzy się czasem, że nawet z zaledwie dwoma Wykopami.
   
Okazuje się, że Wykop zmienił algorytm, ponieważ te **znaleziska, które nie przekroczyły żadnego progu popularności są na Głównej nie dlatego, że zdobyły popularność i zostały "opublikowane" tylko dlatego, że wykopała je Anna Stecka z konta @a__s.** 
   
Tak. 
Anna Stecka łamie w ten sposób Regulaminu Wykopu poprzez **manipulację głosami** oraz **działaniem zakłócającym funkcjonowanie Serwisu** Wykop.pl.
   
**Gdy znalezisko z kilkoma plusami zostaje Wykopane przez Annę Stecką, z automatu trafia jako pierwsze znalezisko na stronie głównej**   
https://wykop.pl   
   
**Regulamin Wykopu.**
**5.8 Użytkownicy są zobowiązani do powstrzymania się od jakichkolwiek działań, mających na celu manipulowanie treściami lub wynikami Znalezisk w Serwisie Wykop.pl (...) oraz do powstrzymywania się od jakichkolwiek działań mogących utrudnić lub zakłócić funkcjonowanie Serwisu Wykop.pl i korzystanie z jego usług w sposób uciążliwy dla innych Użytkowników.**
   
<img src="https://github.com/user-attachments/assets/633ee0f4-f0cb-492a-a615-7fd5b0023bb8" />
  

    

Przykład 1.   
Znalezisko z 8 wykopami i bez żadnych komentarzy na pierwszym miejscu strony głównej   
   
<img src="https://github.com/user-attachments/assets/c1dc6c00-d49d-46da-9b76-d13d188da169" />
   
<img src="https://github.com/user-attachments/assets/790a3b43-9c1a-4d8a-81f7-f2b436fa4bef" />
   
   
Przykład 2.   
26 wykopów, 4 komentarze   
<img src="https://github.com/user-attachments/assets/26832653-e737-4255-8c37-c87fb58d82e5" />
      
<img src="https://github.com/user-attachments/assets/e7fd7119-b22f-4268-aa16-251a9ca1dd2e" />
   
   
---   
   


# [3.3.3] Lista plusujacych

Od kilku tygodni niektórzy użytkownicy Wykop X zgłaszali, że **Lista plusujących przestała się pokazywać**. Dziwiło mnie to, bo nie miałem żadnego problemu i u mnie lista plusujących wyświetlała się na każdej przeglądarce: Chrome, Firefox, Edge, Opera... Dzisiaj po raz pierwszy zauważyłem, że lista plusujących nie wyświetliła się także u mnie - po przypadkowym włączeniu uBlock Origin na stronie wykop.pl

Okazało się, że winny jest jeden konkretny filtr uBlock Origin, który 
przy włączonej opcji:   

```Parse and enforce cosmetic filters```:   
<img src="https://github.com/user-attachments/assets/e8863074-3712-458d-9404-678afeca4904" />   
   
dodaje regułę ukrywającą **Listę plusujących dodawaną przez Wykop XS**:   
   
```
footer ~ * {
    display: none !important;
}
```
  
Ta konkretna reguła dodawana jest przez filtr   
** pl: Oficjalne Polskie Filtry do uBlocka Origin**:   
          
<img  src="https://github.com/user-attachments/assets/e35249c4-d1a2-4b39-9783-81a26b27444a" />
   
To właśnie w Filtrach "Oficjalne Polskie Filtry do uBlocka Origin" dodana jest reguła blokująca listę plusujących na Wykopie. 
      
<img width="487" height="141" alt="image" src="https://github.com/user-attachments/assets/50f50e22-e382-40ae-862c-23f102e4db65" />  
      
    
<img alt="image" src="https://github.com/user-attachments/assets/678182a0-d073-433a-a3fc-ed8c95d77f34" />

Regułę dodał 12 kwietnia 2026 roku @krystian3w:   
      
https://github.com/MajkiIT/polish-ads-filter/commit/7e5f92b9dc286134aef584a3235c214a7ad595d9
   
<img width="910" height="78" alt="image" src="https://github.com/user-attachments/assets/e8389c52-efc5-44fa-96dc-193b4c083ca7" />



---


# Kolejny ban - WykopX_5

Pomimo dodania tylko jednego wpisu 5 dni temu Moderacja znowu zbanowała moje kolejne konto za:
```
- naruszenie praw autorskich
- naruszenie znaku towarowego;
- prośby skierowane do serwisu, między innymi usunięcie własnej treści, edycja własnego, znaleziska, dodatnie wskazanego tagu do własnej treści, itp;
- wszystkie inne...
```

Konto na którym wykonana była jedna aktywność - dodanie tego wpisu:
```
Bardzo proszę Administrację Wykopu o przypisanie do mojego konta tagów autorskich:
#wykopx oraz #wykopwnowymstylu

#moderacja #moderacjacontent #wykop #nowywykop
@a__s @m__b @p__p @brechtbakker @Moderacja @wykop
```

Wpis:
https://wykopx.pl/wpis/86344835/bardzo-prosze-administracje-wykopu

<img src="https://github.com/user-attachments/assets/4d2c35da-74b9-4923-a206-f36cbf8bd139" />


Usunięty został cały profil (zdjęcie profilowe, zdjęcie w tle, opis, linki)
<img  src="https://github.com/user-attachments/assets/360a6542-68d7-4a4e-ad87-e05827d7f4e9" />





# [3.3.0] "Dla Ciebie"
> 2026-05-29 Wykop X v.3.3.0 

13 maja 2026 r. na Wykopie pojawiła się nowa, rewolucyjna funkcja.

**Sekcja "Dla Ciebie" na stronie głównej** wyświetla 3 losowo wybrane (!) znaleziska dodane w przeciągu ostatniego tygodnia
W ten sposób na stronie głównej to samo znalezisko może pojawić się dwukrotnie (zobacz zrzut ekranu poniżej) 

    
Wykop X Style odkąd ta funkcja się pojawiła czyli od 13 maja, blokował ją automatycznie.
**Wykop X Style od wersji 3.3.0 pozwala na włączanie/wyłączanie sekcji "Dla Ciebie".**
     
<img alt="Jak ukryć sekcję Dla Ciebie na stronie głównej wykopu - Wykop X Style" src="https://github.com/user-attachments/assets/7612d0a3-913a-4432-af0f-0a2fccabad28" />
      
     
<img alt="Jak ukryć sekcję Dla Ciebie na stronie głównej wykopu - Wykop X Style" src="https://github.com/user-attachments/assets/45ebc9bb-c94e-4fda-aced-d618c6f9ac25" />
      
Użytkownicy, jak zwykle przy wprowadzaniu nowych, niepotrzebnych funkcji, oczywiście nie są zainteresowani i pytają jak to wyłączyć. 
     
https://github.com/user-attachments/assets/dcfc0663-faf1-4b27-acf2-299613ccb5ef
     
    
<img width="1624" alt="Dla Ciebie - opinie uzytkownikow wykop pl" src="https://github.com/user-attachments/assets/419c6808-e1c6-47a7-9bff-d5fe8a1936c0" />




---







# Ban permanentny 

Za co? Za napisanie jednego, krótkiego wpisu:   
https://wykop.pl/wpis/85704605/wykop   


Oficjalny powód:
- naruszenie praw autorskich
- naruszenie znaku towarowego

Niestety nie podano czyich praw autorskich i jakiego znaku towarowego dotyczyło naruszenie w pytaniu o to co dzieje się na wykopie.
   

   
![Wpis](https://github.com/user-attachments/assets/bbbeeb58-0d2d-4fbd-941f-967fedfb7472)
   
<img  alt="image" src="https://github.com/user-attachments/assets/e2b8aca9-ef0f-41d1-8c6b-c9820b72ebf1" />
   
   
<img alt="image" src="https://github.com/user-attachments/assets/a85f358e-747e-40e0-910b-c9931d9e371f" />
   


2026-04-14 
Znalezisko o błędnym filtrze uBlocka, który blokował całą domenę wykop.pl
https://wykop.pl/link/7926711/wykop-blokuje-ublock

<img width="712" height="160" alt="image" src="https://github.com/user-attachments/assets/f8d679d3-69ef-4e21-b87b-076e7fd9c075" />


- znalezisko - usunięte za rzekome

**naruszenie regulaminu - informacja nieprawdziwa:**
https://wykop.pl/link/7926711/wykop-blokuje-ublock/komentarz/136468881/to-nie-wykop-blokuje


<img width="968" height="185" alt="image" src="https://github.com/user-attachments/assets/72d8d533-d1f4-4b1b-bd93-511704355b82" />


- Dodany przeze mnie link powiązany z kilkudziesięcioma plusami do strony [Blokowanie reklam na Wykopie](https://github.com/wykopx/WykopX/wiki/X-AdBlock-Blokowanie-reklam) - usunięte

- mój komentarz pod znaleziskiem - usunięty

<img width="966" height="533" alt="image" src="https://github.com/user-attachments/assets/71ea7352-6feb-40ad-950a-3023f3ee39ca" />



Autor znaleziska uznanego za "nieprawdziwą informację" o dziwo bana nie dostał:
<img width="387" height="202" alt="image" src="https://github.com/user-attachments/assets/d783f6e0-9ff0-43d4-985d-85e486078653" />


- ja natomiast dostałem ban permanentny
   
<img width="438" height="340" alt="image" src="https://github.com/user-attachments/assets/130aa34e-c394-44bf-a879-151c914b70e9" />
   
- powód bana? Oczywiście jak zawsze - nieznany. 

<img width="749" height="307" alt="image" src="https://github.com/user-attachments/assets/a95b8bfb-ef6b-4d81-8df1-f90bd43e6959" />


- mój wpis opisujący błąd w commicie na GitHubie - usunięty:

<img width="632" height="1218" alt="image" src="https://github.com/user-attachments/assets/19ce86b2-e890-47b3-8529-a93bc138e51f" />
https://wykopx.pl/wpis/85741409/krystian3w-jednym-commitem-polozyl-wykop
   
   

---
# [3.2.2] Blokowanie reklam
> 2025-04-11 Wykop X Style + Wykop XS v.3.2.2

# [3.1.7] Reklama Lidl #parkside
> 2025-03-24 Wykop X v.3.1.7

# [3.1.6] Reklama Lisek App
> 2026-02-20 Wykop X v.3.1.6 

Zaktualizowane zostały:

- wszystkie skrypty ([Wykop XS](https://greasyfork.org/pl/users/1016629-wykop-x))
https://greasyfork.org/pl/users/1016629-wykop-x

- style ([Wykop X Style](https://userstyles.world/style/8174/wykop-x-style-3) oraz [Wykop X Style Blank](https://userstyles.world/style/8419/wykop-x-style-3-blank))   
https://userstyles.world/style/8174/wykop-x-style-3   
https://userstyles.world/style/8419/wykop-x-style-3-blank   

Niezależnie od tego, którego dodatku używasz, blokowanie reklamy LisekApp już powinno u Ciebie działać.

Rozszerzenie [Awesome Wykop X²](https://chromewebstore.google.com/detail/awesome-wykop-x%C2%B2/beklflicdekggpdfmpcliimhekdhjpkb?hl=pl) w Chrome Web Store - aktualizacja za kilka dni   
https://chromewebstore.google.com/detail/wykop-x/beklflicdekggpdfmpcliimhekdhjpkb


## Nowa reklama na Wykopie - LisekApp
Wykop wprowadził nową formę reklamy, której nie wyłapują powszechne blockery reklam takie jak uBlock Origin, AdBlock, Brave, itp. dotychczasowe reguły CSS użyte w Wykop X, Wykop X Style i Wykop XS również nie blokowały tej reklamy. 
   
Użytkownicy Wykop X zobaczyli dziś na Wykopie pierwszą reklamę od stycznia 2023 roku ;)   


Do tej pory wszystkie reklamy na Wykopie miały dodawaną klasę:
```
class="pub-slot-wrapper"
```

Natomiast kod reklamy Lisek App wygląda inaczej:

```
<section class="lisek-app" style="opacity: 1;">
  <div class="wrapper"><img src="/static/img/pub/lisek-app.png" alt="">
    <a href="https://ad.bluepartner.eu/redirect?partner_id=7016&amp;creation_type=LINK&amp;creation_id=2770" target="_blank"></a>
  </div>
</section>
```



<img width="891" height="73" alt="image" src="https://github.com/user-attachments/assets/9a5ba4c0-5322-494f-980d-e3b723380af7" />


Reklama Lidl Parkside z marca 2026 roku:

<img width="570" height="480" alt="image" src="https://github.com/user-attachments/assets/eb3b4dd2-5fb8-46bd-b08f-2b1f76cd7202" />
   

Tak pojawia się w prawym sidebarze na szerokim ekranie:
   
<img width="341" height="616" alt="image" src="https://github.com/user-attachments/assets/cb7d578b-0e38-490d-ab83-5af660c7a4e6" />
   


A tak na wąskim ekranie i na telefonach

<img width="569" height="366" alt="image" src="https://github.com/user-attachments/assets/a46084c7-6841-4bbe-9345-401717f56f8d" />

   
   
# [4.0.0] Wykop X²
> 2025-11-13 

Rozszerzenie Wykop X² do przeglądarek Chrome, Edge, Opera:
### Rozszerzenie Chrome
Pobierz na przeglądarkach Chrome/Edge/Opera/Brave/Comet/Chromium:
[https://chromewebstore.google.com/detail/WykopX
](https://chromewebstore.google.com/detail/WykopX/beklflicdekggpdfmpcliimhekdhjpkb
)   

Więcej informacji o rozszerzeniu Wykop X²:   
https://github.com/wykopx/WykopX/wiki/Wykop-X
   
   
<img width="939" height="357" alt="image" src="https://github.com/user-attachments/assets/98fa024a-379b-47a5-9df1-a5cd9f1b6412" />
      
<img width="866" height="242" alt="image" src="https://github.com/user-attachments/assets/7c3c1a2f-4fa7-4483-8f9c-2c8ac711062d" />
   
<img width="792" height="247" alt="image" src="https://github.com/user-attachments/assets/0dcb5ca6-bd79-40b7-a8a1-ed49f55be234" />
   
   
(_Niedługo dostępne będzie również w Microsoft Add-ons_)



---
# [3.1.5] Linkowany wpis/znalez.
Dotyczy tylko użytkowników Wykop XS.

Naprawienie uciążliwego błędu tekstu wyjeżdzającego poza ramkę linkowanego wpisu / znaleziska
https://github.com/wykopx/WykopX/issues/186

<img width="652" height="489" alt="image" src="https://github.com/user-attachments/assets/d7d275a1-c711-440e-b4e6-b95bd8e96494" />


---
# [3.1.0] Usunięcie Kategorii
> 2025-06-30 Wpis: https://wykop.pl/wpis/82163221/zmiany   
> 2025-09-02 Wpis: https://wykop.pl/wpis/82923931/zmiany-w-lewym-menu   

Wykop po 3 latach od wprowadzenia nowego wykopu, opartego o całkowicie nową funkcję "Kategorii" postanowił usunąć tę funkcję. 

Przycisk "Hity" został przeniesiony z menu po lewej na pasek górny. 
Funkcja ta istniała **od 3 lat w Wykop X**, więc nie jest już potrzebna i zostaje usunięta.

<img width="600" height="416" alt="image" src="https://github.com/user-attachments/assets/64c81228-87ab-4ad1-a8c0-d7190ffccc9c" />

W Wykop X Style istniało kilkadziesiąt różnych opcji pozwalających na zmianę, ukrywanie, modyfikacje działania kategorii na Wykopie, zarówno w "menu kategorii" po lewej stronie jak i w innych miejscach portalu (np. ukrywanie przycisku "Dodaj tag do kategorii").
- wszystkie te funkcje zostają więc usunięte. 
- zmiana nazwy "Menu kategorii" na "Menu boczne"



<img width="548" height="953" alt="image" src="https://github.com/user-attachments/assets/bd02408a-05d2-4a64-994c-c997783672af" />
<img width="555" height="869" alt="image" src="https://github.com/user-attachments/assets/1bbac3c9-328c-46dd-afda-5257287be737" />
<img width="558" height="391" alt="image" src="https://github.com/user-attachments/assets/c94ae81a-c06e-4f47-9135-5da9ac8af9dc" />



---
# [3.0.85] Judyta Papp
> 2025-05-17

COPYRIGHT TROLLING - JUDYTA PAPP

W maju Wykop.pl musiał przez miesiąc wyświetlać przeprosiny dla Judyty Papp po wygranej przez nią sprawie copyright trollingu.
Opcja pozwala na ukrycie tych przeprosin wyświetlanych na stronie głównej.

<img width="722" height="193" alt="image" src="https://github.com/user-attachments/assets/05d3b56e-2962-48cd-8686-7aa785bf396c" />


   
      
---





# Info o zmianach na wykopie

Od kilku dni (22-24.05) Wykop wprowadza spore zmiany na stronie internetowej.   

Między innymi:   
- usunięto listę wykopujących i zakopujących przenosząc ją do osobnego okienka po kliknięciu
- przez prawie cały dzień (24.05) nie działał ranking, wszyscy użytkownicy (w tym bordo) byli pomarańczowi

Przy okazji zmian, zmieniono strukturę kodu, przez co kilka elementów w Wykop X Style przestało działać. Informowaliśmy, że takie zdarzenia mogą mieć miejsce przy sporych zmianach na wykopie i o ile rzadko one występują, w tym tygodniu właśnie takie nastąpiło.   
   
### Aktualne problemy

W poniedziałek 27 maja   
- dawno przeczytane powiadomienia z zeszłego tygodnia pojawiły się jako znowu nieprzeczytane   
- przychodzą powiadomienia z #tagów, których nie obserwujesz (a nawet z #tagów, który NIKT nie obserwuje)   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/78e635be-42b4-4fac-b60d-4926e802ab7d)
   
   
### Wykop X Style
- wyświetlanie obrazka profilowego i loginu jest niepoprawne (odstęp pomiędzy)
- zniknęło wyświetlanie różowych i niebieskich pasków   
![image](https://github.com/wykopx/WykopX/assets/123825950/de32c638-88c1-4b1f-96f7-cd242bb731b4)
      
### Wykop XS    
- `naprawione`  lista obserwowanych tagów w bocznym sidebarze nie wyświetla się poprawnie    
         
![image](https://github.com/wykopx/WykopX/assets/123825950/53c995ad-1a1a-4480-8d05-4423d98aa6cf)   
        
- `naprawione`  liczba i procent zakopów przy diagramie nie wyświetla się poprawnie
   
![image](https://github.com/wykopx/WykopX/assets/123825950/6a8f19a5-4be6-4e8e-87cf-8a8f7f3209ec)
   
   
 
### Wykop XS, Wykop XS - Lista plusujących   

- `naprawione` ikonka gwiazdki `⭐` przy dodawaniu do ulubionych nie wyświetla się poprawnie   
![image](https://github.com/wykopx/WykopX/assets/123825950/6dca2fa3-5489-46c6-9d7a-6fc84bf946b3)    



---
# [3.0.66] Usunięte komentarze
> 2024-06-10

Komentarze usunięte (przez autora komentarza, autora wpisu lub przez moderację) są wyszarzone tylko gdy nie ma nad nimi kursora myszy. Po najechaniu kursorem tekst "Komentarz usunięty" jest kolorystycznie identyczny z treścią normalnego, nieusuniętego wpisu.   
     
![image](https://github.com/wykopx/WykopX/assets/123825950/e17c746f-49d3-4d59-abe0-90a8001832be)
   
Po włączeniu nowej funkcji:   
`❌ Tekst 'Komentarz usunięty' po najechaniu na niego kursorem nadal wyszarzony`   
   
informacja o tym, że ten komentarz został usunięty jest dużo lepiej widoczna   
      
![image](https://github.com/wykopx/WykopX/assets/123825950/6d65f471-6332-445a-a800-41469ae65d57)
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/893e470f-98ee-4d5e-8a1d-7ba51fde14fc)
   
   

---
# [3.0.60] Hity na głównej
> 2024-06-07
   
Z tą wersją sporo domyślnych opcji, które były do tej pory włączone zostają wyłączone przez wzglą na sugestie użytkowników.   
Część najbardziej podstawowych opcji (np. kolory tagów we wpisach i komentarzach) nadal będzie włączona.    
     
Wersja Wykop X Style Blank z wyłączonymi wszystkimi opcjami pozostaje oczywiście nadal dostępna.
   
   
Hity na głównej
Całkowicie od nowa stworzone manipulowanie hitami na głównej
- preset z 11 predefiniowanymi ustawieniami, w tym:
 - wygląd Hitów z Wykopu w roku 2023 (5 miniaturek w jednym rzędzie)

![image](https://github.com/wykopx/WykopX/assets/123825950/91a8f1b2-6ea0-4480-a472-a34a183f9a82)

Dodatkowe opcje konfiguracji miniaturek 
- wyświetlanie miniaturek jako kafelki (w kilku rzędach) i w jednym rzędzie
- włączenie / wyłączenie możliwości scrollowania miniaturek w jednym rzędzie
- możliwość ustawienia ile miniaturek ma się wyświetlać (domyślnie Wykop wyświetla 12 miniaturek hitów)
- możliwość zmiany wysokości (we wszystkich układach) oraz szerokości (w trybie układu poziomego ze scrollowaniem)
- możliwość wyłączenia obrazków w miniaturkach
- możliwość ukrycia przycisku `PRZEJDŹ DO HITÓW`
- możliwość całkowitego ukrycia Hitów wykopu na stronie głównej

![image](https://github.com/wykopx/WykopX/assets/123825950/c5d153ef-e5ce-41fe-9246-663986dfdab9)



---
# [3.0.59] Ban Info i Mikroczat
> 2024-06-06


**Wykop XS - Mikroczat**   
   
Nowy przycisk `Czat` w menu kategorii po lewej stronie, pozwalający w łatwy sposób zalogować się na mikroczat także na smartfonie
      
![image](https://github.com/wykopx/WykopX/assets/123825950/833886f8-9747-4bc5-a19e-da62f1cfa282)
   
      
---
   
**Wykop XS - Ban Info**
Poprawki w skrypcie Wykop XS - Ban Info 
- poprawienie wykrywania banów permanentnych
- poprawka przy wyświetlaniu statusu konta w trakcie usuwania
- inne drobne poprawki

      


---
# [3.0.58] Logo Wykop
> 2024-05-31

Denerwowało mnie już dłużczy czas to logo na belce nawigacyjnej z końcówką ".pl" więc od dzisiaj można je ustawić na sam "Wykop".   
Poprawiłem także wygląd logo "wykopx".
   
Oryginalne logo Wykop.pl:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b9029cfc-ea04-468a-b155-6f7f1b28d19a)
   
   
Logo "wykop":
   
![image](https://github.com/wykopx/WykopX/assets/123825950/8901c3e7-7088-4183-bc05-9dc1b0b67e0d)   
   
Logo "wykopx"   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/6a881fe3-033b-4a57-bf09-4038be4322aa)   
   
   

---
# [3.0.57] AMA
> 2024-05-26
   
Korzystając z dzisiejszego AMA dodana została nowa funkcja - wykrywania znalezisk AMA:
   
![image](https://github.com/wykopx/WykopX/assets/123825950/c0aecc02-aadb-4021-a1fd-cd178c36b909)
   
      
   
![image](https://github.com/wykopx/WykopX/assets/123825950/f15a88bb-7359-48cb-9ff7-8d591e8004d4)
   
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/5743cd2d-d9c0-4aee-beb8-0bc47260f7f7)
   
---

# [3.0.54] Użytkownik z banem
> 2024-05-25 Wykop X Style + Wykop XS
   
Nowe funkcje, działające tylko, gdy użytkownik ma bana
- wykrywanie, czy użytkownik ma aktywnego bana na wykopie
- ukrywanie przycisków plusowania 
- ukrycie przycisku `Odpowiedz` pod wpisami i/lub znaleziskami
- możliwość pokazania informacji w oknie edytora, o tym, że w trakcie bana nie można dodawać treści
      
     

![image](https://github.com/wykopx/WykopX/assets/123825950/04af5271-79b5-4d76-98cf-627c59f86986)
   
      
![image](https://github.com/wykopx/WykopX/assets/123825950/d305be9d-ebf9-45dd-8dc6-d58dec64fbff)
   
   
- po wykryciu, że użytkownik ma bana, wyłączana jest wewnętrznie funkcja Block Detector.    
Jeśli użytkownik ma włączoną funkcję Block Detector, a Wykop XS wykryje, że użytkownik ma bana, nie będzie dokonywane sprawdzanie, którzy użytkownicy mają Cię na czarnej liście. Wynika to z ograniczenia API wykopu dla zbanowanych kont.
   
![image](https://github.com/wykopx/WykopX/assets/123825950/d17bfb91-0cfb-4070-ac37-fe920e29ae55)
   
   
- możliwość ukrycia przycisku `18+` w edytorze nowego wpisu/komentarza   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/bf4ed021-d25b-4176-85df-de92e1812e5b)
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/e4bb41d0-0da6-4366-819c-059d814942a1)
   
   
---

   
# [3.0.52]
> 2024-05-12 


**Nowy styl - naprawianie liczby powiadomień** 

Ponieważ kilka razy w tygodniu użytkownicy Wykopu narzekają na błąd z powiadomieniami, postanowiliśmy stworzyć nowy, osobny styl, którego jedyną funkcję jest naprawienie właśnie tego błędu.

**Nowy styl `Wykop X Style - Ikonki powiadomień` z funkcją naprawiania błędu liczby powiadomień, gdy wszystkie powiadomienia są przeczytane**     
`Styl` https://userstyles.world/style/8178/wykop-x-style-ikonki-powiadomien
      
Ta funkcja istnieje w Wykop X Style już od grudnia 2023 r., natomiast jest ona także dostępna w każdym ze skryptów "Wykop XS". 
Jeśli korzystasz z Wykop X Style / Wykop X Style Blank lub dowolnego skryptu Wykop XS, nie musisz instalować tego stylu.   
   
   
Natomiast jeśli zależy Ci tylko na naprawieniu tego konkretnego błędu wykopu - ten styl jest dla Ciebie.   
      
`Szczegóły`  https://github.com/wykopx/WykopX/wiki/X-Liczba-powiadomien

      
![image](https://github.com/wykopx/WykopX/assets/123825950/6750df4c-6719-48d9-ae74-cef70a037eb2)   
   
   
   
--- 
      
**Nowy styl z funkcjami wyłącznie blokowania zielonek**     
      
`Styl` https://userstyles.world/style/8177/wykop-x-style-zielonki   
   
Ma on te same funkcje blokowania aktywności nowych (zielonych) kont, które istnieją w Wykop X Style od kilku miesięcy.   
Jeśli nie chcesz korzystać z rozbudowanego stylu Wykop X Style, a zależy Ci na przykład tylko na zablokowaniu pustych wpisów zielonek (wpisów, z samym tagiem) - ten styl jest dla Ciebie.
      
     
`Szczegóły`  https://github.com/wykopx/WykopX/wiki/X-Blokowanie-spamu-zielonek   
   
    
![image](https://github.com/wykopx/WykopX/assets/123825950/4666349a-1f89-4a2e-bd0a-6cbc792ddd2b)
     

--- 

**Możliwość ukrycia baneru Wykop XS**   
Wykop X Style dodaje baner informacyjny o Wykop XS.   
Jeśli używamy któregokolwiek ze skryptów Wykop XS - np. `Wykop XS 3`, `XS Ban Info`, `XS Lista plusujących` (https://greasyfork.org/en/users/1016629-wykop-xs) ten baner znika.       
            
![image](https://github.com/wykopx/WykopX/assets/123825950/357809a7-b027-4812-b266-6cb15ef5d3b7)   
            

Jeśli nie chcesz zamiaru korzystać z żadego skryptu Wykop XS, możesz wyłączyć ten baner, za pomocą funkcji:   
`🚫 Ukryj baner informacyj­ny o skrypcie Wykop XS`   
      
![image](https://github.com/wykopx/WykopX/assets/123825950/22f026cb-225d-4ac5-8472-3163f652a15a)
   
   
--- 
   
# [3.0.51]

[3.0.51] Numeracja komentarzy

Wykop X Style 3   
Nowa funkcja:
- numerowanie wpisów na mikroblogu
- numerowanie komentarzy pod wpisem i w znalezisku

![image](https://github.com/wykopx/WykopX/assets/123825950/8788cdaa-4b18-4258-9c47-819d326f5db1)
   
Przykładowa numeracja komentarzy i podkomentarzy w znalezisku:   
![image](https://github.com/wykopx/WykopX/assets/123825950/caa5cd15-c10c-4ace-b1dc-776c4c488bee)   
   
Przykład numeracji wpisów na mikroblogu:      
![image](https://github.com/wykopx/WykopX/assets/123825950/ee78c79f-cd43-4d58-857c-2f2dce174a64)
   
Przykład numeracji komentarzy pod wpisem:   
![image](https://github.com/wykopx/WykopX/assets/123825950/05b0635a-240c-46ec-8083-2c44b7244142)

   

Poprawki:
- naprawienie błędnego wyświetlania animowanych gifów dołączoych do wpisów i komentarzy. Animowany gif wyświetlany był pod spodem statycznego obrazka, przez co nie było widać animacji.   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/01f8db22-a9b8-41c8-b206-39393f2669d6)
   
   
Wykop XS 3    
- naprawienie błędu na Firefoxie, który nie obsługuje [Navigation API > window.navigation ](https://developer.mozilla.org/en-US/docs/Web/API/Window/navigation)   
   
[3.0.50] Wykop XS    
- usprawnienie kodu wczytywania ustawień i naprawienie pod kątem starych Chrome 109 i Firefoxa 115   
- wszystkie skrypty Wykop XS (XHR Blocker, Lista plusujących, Ban info) mają domyślnie włączone blokowanie reklam. Można je wyłączyć za pomocą Wykop X Style.
- naprawienie błędu eksplozji plusów gdy nie ma zainstalowanego Wykop X Style (eksplozje są wtedy wyłączone)
- naprawienie błędu wyswietlania banera promocyjnego Wykop XS nawet gdy Wykop XS jest zainstalowany
- wszystkie skrypty Wykop XS (XHR Blocker, Lista plusujących, Ban info) ukrywają teraz baner promocyjny Wykop XS
- wyświetlanie najnowszego wpisu domyślnie wyłączone bez zainstalowania Wykop X Style
- naprawienie banera promocyjnego Wykop X Style który wyświetlał sie w jasnym kolorze przy trybie nocnym wykopu
   
[3.0.45] Wykop XS 
- naprawienie klikania tagów środkowym oraz lewym przyciskiem myszy      
   
   
---
# WYKOP X STYLE 3.0 i XS 3.0 ❗
[3.0.44]  2024-05-12 

NOWA WERSJA WYKOP X STYLE 3.0
- około 200 nowych funkcji, nad którymi pracowałem od grudnia
- ulepszone i rozbudowane istniejące funkcje
- integracja z mikroczat.pl oraz Archiwum X z usuniętymi wpisami

NOWA WERSJA WYKOP XS 3.0
- optymalizacja kodu w skrypcie Wykop XS
- kilkadziesiąt nowych, zaawansowanych funkcji
- dodane funkcje ze osobnych skryptów Wykop XS: XHR Blocker, BanInfo, Lista plusujących
- całkowite pozbycie się biblioteki jQuery i przepisanie kodu na Vanilla JavaScript


W końcu został publikowany Wykop X Style 3.0 oraz Wykop XS 3.0. Pożegnaliśmy się z wersją 2, która nie będzie już rozwijana, ale nadal dostępna jest na githubie. Zarówno style Wykop X Style 2 oraz Wykop X Style 2 Blank, a także skrypt Wykop XS 2 znajdziesz tutaj:  
   
https://github.com/wykopx/WykopX
   
Po wybraniu pliku, kliknij na przycisk `Raw`. Jeśli masz zainstalowanego Stylusa/ViolentMonkey/TamperMonkey - rozszerzenie powinno od razu zaproponować instalację starej wersji stylu/skryptu.
   

# [3.0.15] Znalezisko do wpisu
2024-03-26 

Większość znalezisk na Wykopie kieruje do zewnętrznych stron np. artykułów, filmów na YouTube, tweetów na 𝕏.    
Zdarza się jednak, że użytkownicy dodają jako znalezisko **link do wpisu na Mikroblogu** lub link do **osobnego Artykułu** napisanego przez użytkownika jako nowe Znalezisko.   
   
Dwie nowe funkcje Wykop X Style pozwalają na wyróżnienie znalezisk linkujących do:   
- wpisów na Mikroblogu 
- wykopowych artykułów 
      
       
![image](https://github.com/wykopx/WykopX/assets/123825950/b9ac50fb-cc41-4aa9-af1c-d58784eab634)
      
    
![Link to Entry or Article](https://github.com/wykopx/WykopX/assets/123825950/678875e2-d36d-4918-8fc5-bf9f1431bcd3)

  



---
# Wykop XS Ban Info
2024-03-21 
Nowy skrypt, który może działać równlolegle ze skryptem Wykop XS.

Skrypt [Wykop XS Ban Info](https://greasyfork.org/pl/scripts/490495-wykop-xs-informacje-o-banach) pokazuje informacje o banach na profilach zbanowanych użytkowników.    
     
Skrypt dostępny jest na:   
https://greasyfork.org/pl/scripts/490495-wykop-xs-informacje-o-banach   
          

Więcej na temat funkcji pokazywania informacji o banach na stronie:    
https://github.com/wykopx/WykopX/wiki/X-Informacje-o-banach          
    
         
![image](https://github.com/wykopx/WykopX/assets/123825950/96c4efed-922a-49bc-a23b-20935da86ce0)    
         
        
![image](https://github.com/wykopx/WykopX/assets/123825950/95efd300-f7d2-41dd-933a-108e46ad0760)   
         
        
       
---

# [3.0.13] Etykieta 'Autor'
2024-03-24 [wpis na mikroblogu](https://wykop.pl/wpis/75572167/aktualizacja-etykiety-autor-przy-komentarzach-op-a)   
   
[21 marca](https://wykop.pl/wpis/75532503/etykieta-autora) Wykop wprowadził nową funkcję - wyświetlanie etykiety "Autor" przy komentarzach OP-a (czyli autora wpisu lub autora znaleziska).

Wykop X Style umożliwia 
- dostosowanie lub ukrycie etykiety `Autor`
- zmiana wyświetlanego tekstu np. na `OP`, `op` lub `Autor wpisu` / `Autor znaleziska`
- zmiana koloru wtykiety Autora

Pasek po lewej stronie oznaczającego komentarz Autora
- możliwość ustawienia dowolnego koloru paska komentarzy Autorów
- ukrycie paska przy komentarzach Autora
      
   
![image](https://github.com/wykopx/WykopX/assets/123825950/9a402270-9c6e-4e91-95e2-494aaaa3d41f)

    
![image](https://github.com/wykopx/WykopX/assets/123825950/7bdff7ce-da61-48b5-b8d3-21c151df2bd7)
   

   
     
    
![Etykiety autora wpisu i znaleziska](https://github.com/wykopx/WykopX/assets/123825950/807f91e3-26db-48df-b9ef-0dd1ecc49527)




----



# [2.50.0] Strona mobilna
_2024-03-09_    Wersje: `Wykop X Style 3`, `Wykop X Style 2`, `Wykop X Blank 2`
   
Nowe funkcje pozwalające na   
- ukrycie przycisków `Główna`, `Znalezisko`, `Mikroblog` na belce mobilnej
- ukrycie liczby znalezisk na przycisku `Znalezisko`
- ukrycie stopki na dole strony mobilnej
   
![image](https://github.com/wykopx/WykopX/assets/123825950/d2fd39ad-ffa0-44c6-a911-8955809f31b8)
     
   
---

**Stylus**

Od tej wersji na stronie listy zainstalowanych stylów    
łatwiej znaleźć **style z rodziny Wykop X**
- włączone style Wykop X są podświetlone na zielono
- wszystkie style Wykop X są wyświetlane pierwsze na liście
- przycisk `⚙` do otwierania okna ustawien Wykop X jest teraz powiększony i podświetlony
   
![image](https://github.com/wykopx/WykopX/assets/123825950/5f60627f-9f8a-43cc-b2b5-ebd8c2073c3d)



---   
   
   
# [3.0.0] Blokowanie powiadomien
2024-03-02 [wpis na mikroblogu](https://wykop.pl/wpis/75284377/jesli-obserwujesz-popularne-tego-czesto-dostajesz-)   
   
   
Do tej pory można było ukrywać znaleziska oraz wpisy zielonek (tak samo jako bordo i pomarańczek). 
Powiadomienia o nowych wpisach i nowych znaleziskach pojawiały się jednak nadalw menu powiadomień.

Kilka nowych funkcji pozwala na blokowanie:
- powiadomień o nowym wpisie z obserwowanym tagiem dodanym przez zielonkę (AntySpam)
- powiadomień o nowym znalezisku z obserwowanym tagiem dodanym przez zielonkę (AntySpam)
- te same opcje również dla pomarańczek i bordo

Dodatkowe opcje wyróżniania powiadomień od użytkowników bordo/pomarańczek/zielonek.

Przykład:   
   
Po włączeniu opcji    
` 🟢🔶🉑🚯 AntySpam: Blokuj powiadomie­nia o nowych znaleziska­ch zielonek `     
zaznaczone powiadomienia o nowych znaleziskach wysłane przez nowe konto spamujące    
   
  
![image](https://github.com/wykopx/WykopX/assets/123825950/8ca6fcc4-ee46-4e1b-8eeb-dec19873b0b5)
    
    

---

# [2.48.0] Hity Wykopu
_2024-02-29_    [wpis na mikroblogu](https://wykop.pl/wpis/75246127/wczoraj-wykop-wprowadzil-nowy-wyglad-hitow-wykopu-)   
**Przywrócenie poziomej listy miniaturek z HITAMI WYKOPU na stronie głównej**

29 lutego Wykop wprowadził nowy wygląd miniaturek Hitów Wykopu na stronie głównej. 
Klasyczny, poziomy rząd miniaturek został zastąpiony dziwną kafelkową siatką miniaturek.

Wykop X Style dodaje funkcję pozwalającą na przywrócenie klasycznej, poziomej listy Hitów.
Dodatkowo możemy ustawić rozmiary miniaturek, dzięki czemu możemy zmieścić więcej hitów wyświetlanych jednocześnie.



   
---   
   
KLASYCZNY POZIOMY UKŁAD HITÓW Z WŁĄCZONYM WYKOP X STYLE:   
   
![Hity w poziomie](https://github.com/wykopx/WykopX/assets/123825950/9369abe8-8ab3-40d0-a20d-76b0a10a9a23)
     
      
![image](https://github.com/wykopx/WykopX/assets/123825950/8b3aec9b-329a-42b7-8905-a55e6a66a780)
   
   
---

NOWY UKŁAD HITÓW - KAFELKI   (wprowadzone na Wykopie 28 lutego 2024)
      
![image](https://github.com/wykopx/WykopX/assets/123825950/ab6338d7-468c-450f-a0c6-43ff8dc7c1f8)
   
      
NOWY UKŁAD HITÓW - KAFELKI (PO ROZWINIĘCIU)   
         
![image](https://github.com/wykopx/WykopX/assets/123825950/18ebeb68-6c90-494b-af44-14df72f948d1)


---   

   
# [3.0] 

## Premiera aktualizacji Wykop X Style 3.0 już wkrótce!   
Na początku 2024 roku.   
   
Zmiany w "Wykop X Style" oraz w skrypcie "Wykop XS".   
    
- mnóstwo nowych funkcji, 
- optymalizacja kodu, szybsze działanie
- sporo nowych udogodnień.
   
   
   
# Edytor wpisów/komentarzy
   
## `CTRL`+`V` Wklejanie obrazkow ze schowka 
   
**Wklejanie zdjęć skrótem `CTRL` + `V` ze schowka prosto do wpisu podczas pisania wpisu lub komentarza**   
   
Szczegółówy opis wklejania obrazków ze schowka znajdziesz na stronie:   
https://github.com/wykopx/WykopX/wiki/X-Wklejanie-obrazkow-ze-schowka    
   
- Możesz zaznaczyć plik *.jpg, *.png, *.webp na pulpicie i wcisnąć `CTRL` + `C`
- Możesz dowolny obrazek znaleziony w internecie kliknąć prawym przyciskiem myszy i z menu wybrać "Kopiuj"  
   
...a następnie w polu edycji pisanego komentarza **wciśnij `CTRL` + `V`**. Zdjęcie zostanie dodane automatycznie.
   
**Obsługa formatu obrazków "WEBP"**    
Jeśli wklejany plik graficzny będzie w formacie *.webp Wykop XS automatycznie przekonkwertuje go na *.png i od razu doda do wpisu/komentarza.   
Nie musisz już bawić się w konwertowanie zdjęcia *.webp w programach graficznych, przesyłania do serwisów konwertujących czy robienia screenshota obrazka. 
   

![image](https://github.com/wykopx/WykopX/assets/123825950/deae0364-b4c2-4f71-ba3b-777e6dacc65a)

    
***
    

## `CTRL`+`ENTER` Wysylanie komentarzy
      
Możesz wybrać skrót klawiaturowy, który w trakcie pisania/edycji komentarza lub wpisu wyśle go.  
Nie trzeba w ten sposób klikać na przycisk WYŚLIJ.    

[Wpis na mikroblogu](https://wykop.pl/wpis/75158719/wyslij-ctrl-enter)   

Domyślnie, aby wysłać komentarz, należy kliknąc przycisk `WYŚLIJ`.       
Wykop udostępnia wysyłania za pomocą klawisza `ENTER`.    
Można ją włączyć za pomocą przycisku `↲`   
      
![image](https://github.com/wykopx/WykopX/assets/123825950/6f69d49a-e5c6-4b9b-863c-b9027fe9539f)
   
oraz w ustawieniach profilu:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/9f356ae8-97af-4017-b1aa-8a2c219ede41)
   
   
Wysyłanie klawiszem ENTER może być dla niektórych niewygodne, ponieważ w trakcie edycji nową linię można wtedy uzyskać wyłącznie za pomocą    
skrótu `SHIFT` + `ENTER`.    
   
Standardem w aplikacjach jest możliwość wysłania    
za pomocą skrótu `CTRL` + `ENTER` i ten skrót jest **domyślnie włączony w Wykop X**. 
   
Dostępne skróty klawiaturowe:
- `ENTER`
- `CTRL` + `ENTER`  (włączony domyślnie)
- `CTRL` + `S`

Wybrany skrót klawiaturowy wyświetli się na przycisku "WYŚLIJ". 
   
![image](https://github.com/wykopx/WykopX/assets/123825950/6dd02b7c-56d0-404a-b9d3-1b7fff7c17eb)
   
   
Nowe opcje edytora wpisów/komentarzy:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/46442ba7-bb22-4bb6-8402-c8d13fea605d)
     

***
   
## Nazwa konta przy dodawaniu wpisu/komentarza
      
Masz multikonto? Oj, nieładnie ( ͡º ͜ʖ͡º) 
   
Nowa funkcja dodaje jasną informację **z jakiego konta** dodajesz komentarz lub nowy wpis.    
   
Nazwa konta, na które jesteś aktualnie zalogowany pojawia się w kilku miejscach:
- w przycisku "WYŚLIJ"
- w edytorze przed wpisywanym tekstem
- w nagłówku na stronie mikrobloga i stronach #tagów przy dodawaniu nowego wpisu ("DODAJ WPIS JAKO <nazwa użytkownika>").
            
            
![image](https://github.com/wykopx/WykopX/assets/123825950/9fb58ea5-e9ea-40ca-b4b7-a04934db8282)
        
   
   
***

# Zbanowani uzytkownicy🍌

Na starym wykopie użytkownicy, którzy dostali bana oraz ci, którzy usunęli konto byli wyróżniani innym kolorem niż pomarańczowy/zielony/bordo.
Nowy wykop nie pokazuje kolorem kto ma bana, więc nie widać działań moderacji i banowanych masowo kont. O tym, że ktoś ma bana widzisz dopiero po wejściu na jego profil. 
   
Wykop X zmienia tę sytuację - od razu widać, którzy użytkownicy dostali bana.
   
## Wyróżnianie zbanowanych🍌
- wyróżnienie użytkowników, którzy mają bana za pomocą koloru
- domyślnie jest to kolor "bananowy" (żółty), można go zmienić np. na szary lub czerwony
- można włączyć wyróżnianie kolorów zbanowanych użytkowników we wpisach i komentarzach oraz osobno na liście plusujących

Ikonka banana 🍌
Przy nicku użytkownika, który ma bana pojawia się ikonka 🍌
- ikonkę banana można zmienić na inną np. 🚫 lub ❌
   
Ikonka pojawia się:
- przy nicku we wpisach i komentarzach
- przy nicku w dodanym znalezisku
- przy nicku na liście plusujących
   
Przykład znaleziska zbanowanego użytkownika:
   
![image](https://github.com/wykopx/WykopX/assets/123825950/efc1b2e6-5643-4586-83b6-fb2583599bfa)
   
     
## Informacja o banie   
   
Na **stronie profilowej zbanowanego użytkownika** pojawia się szczegółowa informacja:   
- za co użytkownik dostał bana   
- na jak długo (np. "Ban kończy się za 4 miesiące")   
- dokładna data i czas końca bana  
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/c71db271-7fb3-4290-a4c9-5df5a31535f1)
   
  
Dodatkowa informacja o błędzie Wykopu źle wyświetlającym czas końca bana zimą i jesienią (w trakcie trwania czasu zimowego)
   
![image](https://github.com/wykopx/WykopX/assets/123825950/10aa0dd3-a8cf-4a63-83b8-7d21175a9417)
   
   
       
***
     
      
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
    
   
# Notatki

**Nowy Notatkowator** wzbogacony o więcej przydatnych funkcji i poprawioną szybkością działania    

- nowy styl wyswietlania notatek znany ze starego Notatkowatora2000 - notatka wyswietla sie koło profilu

- mozliwosc wybrania separatora / ikonki oddzielajacej notatke od nazwy uzytkownika lub wybranie dowolnego własnego znaku, emoji lub tekstu
   
- całkowicie nowy, usprawniony i szybszy sposób sprawdzania notatek z serwera wykopu
    
Szczegółówy opis działania nowego Notatkowatora na stronie:    
https://github.com/wykopx/WykopX/wiki/X-Notatkowator
    
## Lista wszystkich notatek
Wykop XS buduje tabelę w której znajdują się wszyscy użytkownicy wraz z notatkami, które przy nich zapisałeś.
   

***
   
## Ukrywanie fragmentu notatki   
**UKRYWANIE FRAGMENTU NOTATKI ZNAKIEM PIONOWEJ KRESKI |**
- funkcja ukrywania fragmentu notatki który znajduje się za znakiem |   
   
Na przykład w notatce `fajny kolega | urodziny w styczniu` notatka koło nazwy użytkownika pokaże: "**fajny kolega...**" oznaczając wielokropkiem, że jest jeszze ukryta część notatki. Po najechaniu myszą na notatkę zobaczysz jej pełną treść.
       
![image](https://github.com/wykopx/WykopX/assets/123825950/440d9abc-1e6b-42fd-942b-68daf48c8e00)
     
    
***
    

## Przełączniki    
   
Jeśli w notatce umieścisz jeden z przełączników włączysz jedną z wybranych funkcji:   

- zmiana koloru notatki    

![image](https://github.com/wykopx/WykopX/assets/123825950/5165f688-fa9e-4caf-9094-b4bb77344355)


- oznaczenie prawdziwej płci użytkownika (kolor paska) tzw. "fałszywy różowy pasek".
Na przykład jeżeli wiesz, że jakiś Mirek ukrywa się za kontem z różowym paskiem, 
dodaj notatkę: `+m` (m od "mężczyzna")    
lub np. `Ten kolega próbuje wystrychnąć mnie na dudka +m`
   
Za każdym razem, gdy znów trafisz na jego wpisy lub komentarze - Wykop XS zmieni jego pasek z rózowego na niebieski.    
Niebieski może być także jego avatar, a nawet nazwa nicku - jeśli włączysz odpowiednie funkcje w Wykop X Style.
    

Przykład:
### Fałszywy różowy pasek
     
    
1.   Spotykasz komentarz fałszywego różowego paska:    
   
![image](https://github.com/wykopx/WykopX/assets/123825950/4fae4fb6-ac17-4db7-9525-4ac5c8cf82b0)
     
    
    
2.   Dodaj notatkę zawierającą w treści **+m**  (m od "mężczyzna"):
   
![image](https://github.com/wykopx/WykopX/assets/123825950/53276673-342d-45fa-b158-234b270277a2)
      
    
    
3.   Od tej pory ten użytkownik będzie oznaczany niebieskim, a nie różowym paskiem:
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b17a8fb5-1e5c-4d17-a0fe-92fdc7b7c811)

     
     
Przełącznik możesz umieścić w dowolnym miejscu w treści notatki, zarówno na początku, na końcu jak i w środku 
      
| przełącznik | nazwa skrótu | opis działania | alternatywne skróty
|---|---|---|---|
|     |     |     |    |
| **+m** | **m**ężczyzna | zmienia pasek użytkownika na niebieski | +male +mężczyzna +niebieski
|     |     |     |    |
| **+k**  | **k**obieta  |  zmienia pasek użytkownika na różowy | +kobieta +f +female +różowa
|     |     |     |    |
| **+c** | **c**zerwony | kolor notatki: czerwony | +czerwony +red
| **+z** | **z**ielony | kolor notatki: zielony | +zielony +green
| **+n **| **n**iebieski | kolor notatki: niebieski | +blue
| **+p** | **p**omarańczowy | kolor notatki: pomarańczowy | +pomarańcz +pomarańczowy +orange
| **+r** | **r**óżowy | kolor notatki: różowy | +róż +różowy +pink
| **+ż** | **ż**ółty | kolor notatki: żółty | +z +żółty +yellow
|     |     |     |    |
| **+b** | **b**old | **notatka pogrubiona** | +bold +bolder +strong +pogrubienie
| **+i** | **i**talics | __notatka kursywą__ | +kursywa +italics
| **+u** | **u**nderline | podkreślenie pod notatką | +underline +podkreślenie

   
  
   
***   
     
   
# Mirkoukrywacz   
- możliwość **ukrywania Znalezisk na głównej i w Wykopalisku**    
- poprawki Mirkoukrywacza   
- optymalizacja szybkosci dzialania   
- możliwość **wyczyszczenia starych wpisów z Mirkowołacza jednym kliknięciem** - usunięcie np. wszystkich elementów ukrytych ponad 7 dni temu   


Szczegółówy opis działania nowego Notatkowatora na stronie:    
https://github.com/wykopx/WykopX/wiki/X-Mirkoukrywacz

![image](https://github.com/wykopx/WykopX/assets/123825950/22f4d9f1-32c7-4618-a068-b9e5be2b1aeb)

![image](https://github.com/wykopx/WykopX/assets/123825950/501bd722-9803-4e14-be10-35f364665b87)

![image](https://github.com/wykopx/WykopX/assets/123825950/e1106c71-2367-4b8f-a1ed-26d12018c545)



***

# Lista plusujących
Zaawansowane dostosowanie listy plusujących

- włączenie wyświetlania nazw użytkowników w odpowiadających im kolorach
Do wyboru możliwość osobnego włączenia/wyłączenia wyświetlania koloru zielonek/bordo/pomarańczek


- sortowanie według kolorów (według jednej z 6 kolejności)
   
![image](https://github.com/wykopx/WykopX/assets/123825950/9aeb5273-26a3-48e8-ac04-2edfdb576c21)
   
![image](https://github.com/wykopx/WykopX/assets/123825950/091db9e5-37e9-42e5-9f65-c1f11feb6b8d)
   
   
- wyświetlenie plusów od oficjalnych kont Wykopowych aka 'moderacja' np. od Michała, Ani lub konta @wykop jako pierwszych na liście
   
![image](https://github.com/wykopx/WykopX/assets/123825950/4e534210-e3a8-4e32-8378-8fba61aea476)
   
   
- usunięcie podkreślenia z linków po najechaniu na nazwę użytkownika

- możliwość usunięcia z listy plusujących kont które są już usunięte lub przesunięcie ich na sam koniec listy


![image](https://github.com/wykopx/WykopX/assets/123825950/66d67ee8-7471-4210-b849-208fe4f49952)

![image](https://github.com/wykopx/WykopX/assets/123825950/fdfab66d-1346-4d37-9bdc-bdb257005eb9)

- wyróżnienie nazwy ulubionych Mireczków na liście plusujących osób za pomocą pogrubionej czcionki i czarnego tła pod nickiem

   



 

   
   
***
   
   
**INNE NOWE FUNKCJE:**   
   

## Spoilery w tekście
Rozwijanie spoilerów
Nowa funkcja automatycznego rozwijania spoilerów umieszczanych w tekście za wykrzyknikami np.:

! treść ukrytego spoilera


## Strona główna
**Znaleziska na stronie głównej / wykopalisko**   
   
- Czarne tło podczas odtwarzania wideo bezpośrednio ze strony głównej / wykopaliska.
Działa dla YouTube, Streamable a także podczas wczytywania Tweetów   
      
![image](https://github.com/wykopx/WykopX/assets/123825950/368fe32e-4ccc-48ea-ab9f-dab6d866f1c9)
      
     
Przed:    
![image](https://github.com/wykopx/WykopX/assets/123825950/5df253ad-a15b-4104-8136-153c56b5338c)   
    
Po:    
![image](https://github.com/wykopx/WykopX/assets/123825950/9d2da43d-d392-4721-8dd0-6d3d176662e9)   
   
Twitter:   
![image](https://github.com/wykopx/WykopX/assets/123825950/261b3cc9-3a1f-449f-ac70-22762d3252f8)
   


   
***
   
   


Wykop XS - wyświetlania liczby powiadomień w tytule karty Wykopu
- naprawienie błędu nie wyswietlania liczby powiedomień o nowych znaleziskach z obserwowanym tagiem

- poprawki przy wyświetlaniu oznaczeń "Przeczytanych" znalezisk

- obrazek Doodle nie zasłania już przycisków "Mikroblog", "Mój Wykop", "Ulubione" itd.

-- "--autoOpenMoreContentEverywhere" domyslnie włączona i dziala bez Wykop X Style

- poprawiona animacja eksplozji plusowania przy wpisach, które mają obrazek/wideo - plusy nie znikają za obrazkiem we wpisie

- poprawienie wyświetlania nazwy obserwowanego Mireczka wśród plusujących wpis


***


# [2.46.1] 
_2024-02-06_

Możliwość kopiowania treści wpisów umieszczonych w sidebarze po prawej stronie.    
   
[[Issue #177](https://github.com/wykopx/WykopX/issues/177)] | [[Wpis z pomysłem na mirko](https://wykop.pl/wpis/74932507/obserwuj-mirkoanonim-jak-mnie-wkurwia-te-umobilnia)]
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/650dc8da-1e14-4853-bed9-88fad6c19c94)

   
   
---
   

# [2.46.0] Bot @wykop-gpt
_2024-02-06_


# [2.45] Pobieranie obrazkow
**Przesunięty przycisk do pobierania obrazków**

2024-01-22 [wpis na mikroblogu](https://wykop.pl/wpis/74719571/wykopx)

Podczas gdy nowa wersja Wykop X Style i Wykop XS ([v.3.0](https://github.com/wykopx/WykopX/wiki/Changelog#30)) nadal jest w fazie przygotowywania, po 9 miesiącach od wprowadzenia przycisku "Pobierz obrazek" Wykop zmienił w końcu, na wielokrotne prośby użytkowników - umiejscowienie tego przycisku. Od 12 kwietnia zasłaniał on całkiem sporą część obrazka w jego prawym górnym rogu.   
   
Użytkownicy Wykop X Style już dwa dni później - 14 kwietnia ([zobacz changelog v. 2.11.20](https://github.com/wykopx/WykopX/wiki/Changelog#21120)) mogli ukryć ten przycisk lub przesunąć go w dowolne miejsce albo ustawić jego stopień przezroczystości:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/70bc276c-51c7-4c2e-be71-ea7ac90f8b7f)
   
   
Porównanie przycisku z 14 kwietnia oraz 16 stycznia:    
   
![image](https://github.com/wykopx/WykopX/assets/123825950/4c4835c8-9fb5-47cb-8be6-bac4401d9aa5)
   


Wraz z przesunięciem przycisku w inne miejsce - kod strony trochę się zmienił, przez co - naturalnie - opcje Wykop X Style dotyczące tego przycisku przestały działać. Wersja 2.45 usuwa więc tymczasowo funkcje zmiany przezroczystości i położenia przycisku "pobierz obrazek" wprowadzając w zamian nową funkcję:     
   
`Ukryj przycisk do pobierania obrazków`
   
![image](https://github.com/wykopx/WykopX/assets/123825950/e082284e-0e8e-4131-a2e0-44109ef95047)
   
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/eb0a06fd-ec62-4baf-b921-fc100bef7b8a)

   
 ***

***

## QuickLinks

> 2023-11-20

💻❎ QuickLinks - Szybkie linki do przycisków w górnej belce ⭐

Nowa funkcja "**QuickLinks**" - szybkie linki do kategorii Strony głównej, Wykopaliska, Mikrobloga, Mojego wykopu, Profilu, itp.

![image](https://github.com/wykopx/WykopX/assets/123825950/ad874ddf-b27c-4ff3-bca2-e3ee13b51217)


![image](https://github.com/wykopx/WykopX/assets/123825950/fd583d6a-e9a1-4e19-91a1-e6037fc480e9)

![image](https://github.com/wykopx/WykopX/assets/123825950/ce6f4c13-4ab9-4559-8322-12b9042bd6fa)

![image](https://github.com/wykopx/WykopX/assets/123825950/ca97e841-b7a2-43d6-abd3-f52b38eff34b)

![image](https://github.com/wykopx/WykopX/assets/123825950/fbfa132b-b040-44b8-a362-06b7cb4dfbf5)

![image](https://github.com/wykopx/WykopX/assets/123825950/22922ec5-a527-47d2-86db-87eef90c77b3)

![image](https://github.com/wykopx/WykopX/assets/123825950/350d29b8-2045-4218-bbcd-6b8d9aea36e5)
    


***

   
**BELKA NAWIGACYJNA**   
- Możliwość zmiany wielkości czcionki w górnej belce nawigacyjnej
   
![image](https://github.com/wykopx/WykopX/assets/123825950/8e700a5c-08b1-4509-9494-6f00b4fee4c9)
       
     
***  
    
## Ulubione #tagi  
- można teraz wybrać dwa ulubione tagi
- nowa funkcja przypinająca na liście powiadomień wpisy/znaleziska z ulubionymi tagami na szczyt listy

![image](https://github.com/wykopx/WykopX/assets/123825950/df2f8a81-248b-4e2c-a6be-5e0cc612b732)


   
    

- Konfiguracja Wykop X Style jest teraz dostępna w Stylusie na każdej stronie, nie tylko na stronie Wykopu
    
![image](https://github.com/wykopx/WykopX/assets/123825950/cdd6b6d9-2062-487a-8934-a13dc94fb70e)


Wykop XS:
Od tej wersji w Wykop XS poniższe funkcje działają już bez Wykop X Style

- 💻❎ Pokaż przycisk 𝗨𝗹𝘂𝗯𝗶𝗼𝗻𝗲
- 💻❎ Pokaż przycisk 𝗛𝗶𝘁𝘆
- 💻❎ Pokaż przycisk 𝗠𝗼𝗷 𝘄𝘆𝗸𝗼𝗽
- 💻❎ Pokaż przycisk + (Dodaj Znalezisko­)
- 💻❎ Pokaż przycisk + (Dodaj wpis na Mirko)
    
Za pomocą Wykop X Style lub [Wykop XS Config](https://userstyles.world/style/8179/wykop-xs) można je wyłączyć :)
    
![image](https://github.com/wykopx/WykopX/assets/123825950/df6e53f6-420f-48cf-b3a9-75dc57e25cc7)



Ulepszenie wyświetlania panelu konfiguracji Stylusa dla wąskich ekranów
   
![image](https://github.com/wykopx/WykopX/assets/123825950/0a789e8a-951b-4898-93fa-a4dcd901cd1b)
   
   
   
Poprawki   
- poprawka stopki z numerem wersji Wykop X Style na dole strony
- poprawki napisów w belce nawigacyjnej dla Wykop XS
- błąd czarnego koloru tekstu w przyciskach na belce
- błąd przycisku Mirkoukrywacza otwierającego stronę ustawień








   
***
   




# Wesołych Świąt
> 2023-12-24

https://go.wykopx.pl/.97UGC     
   
[![WykopX-Wesolych-Swiat](https://github.com/wykopx/WykopX/assets/123825950/5e83d30c-ff44-4305-af9f-e5a898fee9f5)](https://go.wykopx.pl/.97UGC)

   
***
   

# Firefox 121
> 2023-11-20

Wykop X Style oraz Wykop XS działają w Firefoxie!
Zapowiadana od jakiegoś czasu obsługa selektora :has() w końcu została zaimplementowana w Firefoxie.
Webdeveloperzy czekali na ten moment 16 lat, ale w końcu się stało! 
19 grudnia 2023 roku przeglądarka Firefox - jako ostatnia - nauczyła się rozpoznawać selektor :has()

Dzięki temu Wykop X Style oraz skrypt Wykop XS oficjalnie działa już także w Firefoxie

Z tej okazji w najnowszej wersji nowa tapeta belki nawigacyjnej oraz nowe logo Wykopu przedstawiające liska:


![image](https://github.com/wykopx/WykopX/assets/123825950/bff41534-6372-4416-94c3-3e5e0141c877)




***

# [2.44.3] Styl dla Wykop XS ❎
> 2023-11-19


Stworzenie stylu **Wykop XS Config ❎**

Dla osób, które nie chcą mieć włączonego stylu Wykop X Style/Wykop X Blank powstał osobny styl, w którym będą wyłącznie funkcje do włączania, wyłączania i konfigurowania ustawień Wykop XS, czyli te, które oznaczone są ikonką: ❎ i działają po włączeniu skryptu Wykop XS.

Styl dla **Wykop XS Config** dostępny jest tutaj:   
https://userstyles.world/style/8179/wykop-xs   
   
Przypominam, że sam **skrypt Wykop XS** jest tu:   
https://greasyfork.org/en/scripts/458860-wykop-xs   
       
![image](https://github.com/wykopx/WykopX/assets/123825950/a07423aa-ff6e-49b0-80c0-cf6170256471)
   

Oczywiście w stylach 
- Wykop X Style oraz 
- Wykop X Blank nadal znajdują się opcje do konfiguracji Wykop XS

Jeśli korzystasz z jednego z nich, nie potrzebujesz nowego stylu. Jest on tylko dla osób, które szukaja wyłącznie funkcjonalności dodawanej przez skrypt np. Notatkowatora, Mirkowołacz, Eksplozja plusowania, Infinite scroll, Wklejanie obrazków CTRL+V itd.

Więcej informacji o Wykop XS na Wiki: https://github.com/wykopx/WykopX/wiki/Wykop-XS
   


**Ulepszenie sktuktury kodu**
- przeniesienie nowych funkcji w odpowiednie miejsca w sekcjach tematycznych
- reorganizacja kolejności sekcji tematycznych
- poprawki pomagające w łatwiejszym przygotowywaniu Wykop X Blank

Zmiana wyglądu panelu Stylusa na telefonach - bardziej czytelne wyświetlanie poszczególnych opcji   
Nazwa każdej z funkcji jest teraz góry, a pole wyboru u dołu - zajmują dzięki temu teraz całą dostępną szerokość   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/515b84b9-b8d5-4447-8f61-4924879055d2)   

   


# [2.44.2] Umieść na 𝕏
> 2023-11-19

**Nowe opcje ukrywania elementów wpisów na mikroblogu i znalezisk z głównej**
- ukrywanie przycisków Udostępnij na Twitterze/Facebooku
- poprawienie działania ukrywania przycisków "Zgłoś" oraz całego menu akcji

![image](https://github.com/wykopx/WykopX/assets/123825950/49be2de7-5e35-485f-b2a0-c8aed7b08e05)


![image](https://github.com/wykopx/WykopX/assets/123825950/f5982be9-5b34-49c9-ad44-61cc0b0f6c00)


W odpowiedzi na spostrzeżenie i sugestię użytkownika [MikroblogPytania](https://wykop.pl/ludzie/MikroblogPytania) 
- **zmiana w przyciskach nazwy z "TT" oraz "Twitter" na "𝕏"**
[[wpis na mirko](https://wykop.pl/wpis/74180083/pytanie-heheszki-wykop)]
![image](https://github.com/wykopx/WykopX/assets/123825950/0b5c1251-0d8f-4472-88b2-cc0a96707c3b)
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/8568a9de-956d-403e-bc51-d1bb5dbb74ff)
   
   
- możliwość wyświetlenia nazwy Facebook/Twitter/X obok przycisków udostępniania zamiast samej ikonki
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/00853f9f-b879-4469-a649-c55493979cf9)
   


# [2.44.0] 
> 2023-11-19

Zaawansowane funkcje blokowania wpisów na mikroblogu 
- ukrywanie wpisów na mikroblogu, komentarzy pod wpisami i/lub pod znaleziskami
- filtr czy we wpisie/komentarzu jest dołączony obrazek
- filtr czy oprócz obrazka jest jakaś treść
- możliwość ukrywania obrazka lub całego wpisu
- możliwość ukrywania komentarza pod znaleziskiem + dodatkowo ukrywanie samego obrazka jeśli są odpowiedzi na komentarz

- **Bez nocnej zmiany** - ukrywanie wpisów, które nie mają żadnego #tagu
- **Tylko nocna** - ukrywanie wpisów, które zawierają chociaż jeden #tag

- Ukrywanie wpisów z ustawionym zakresem liczby tagów w treści np. zawierających mniej niż 2 #tagi lub więcej niż 10 #tagów

![image](https://github.com/wykopx/WykopX/assets/123825950/917366f7-e332-48b9-98f7-944522ffc8bb)


# [2.43.0] 
> 2023-11-18

- Poprawki i ulepszenie działania funkcji zmiany tytułu karty Wykopu
- rozdzielenie funkcji zmiany ikonki karty, tytułu karty i wyświetlenia w karcie liczby powiadomień    
Można teraz włączyć liczbę powiadomień nie zmieniając tytułu karty   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/dad647bb-82fa-4922-b465-f30925078b92)
   
- Dodatkowa funkcja usuwania z tytułów stron wykopu obciachowej części ":: Wykop.pl"

![image](https://github.com/wykopx/WykopX/assets/123825950/fcd06060-f06d-4517-8c32-a2e7eb8919ed)

- Poprawki w wyświetlaniu powiadomień w tytule karty

![image](https://github.com/wykopx/WykopX/assets/123825950/9357d2fe-8ea7-48c9-8005-7784a0a8784a)


# [2.42.5] 
> 2023-11-17 


Przy włączonych opcjach ukrywania przycisków "Wykopalisko" oraz "Mikroblog" i włączonych opcjach pokazywania przycisków "Dodaj nowe znalezisko" oraz "Dodaj nowy wpis na mikroblogu" zamiast samego plusa " + " pojawia się teraz dodatkowy tekst opisujący ten przycisk.
   
   
Przyciski "Wykopalisko" oraz "Mikroblog" włączone:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/e238646a-8ab4-455c-85e5-0d68658d7e41)
   
   
Przyciski "Wykopalisko" oraz "Mikroblog" wyłączone:    
   
![image](https://github.com/wykopx/WykopX/assets/123825950/a70ecc83-275d-46bf-9866-88f516cf7283)



Poprawki
- naprawienie błędu ukrywania przycisków "Główna", "Wykopalisko" i "Mikroblog" z górnej belki nawigacyjnej
- poprawki w wyświetlaniu niektórych elementów (np. nazw użytkowników w niektorych miejscach), które były mikroskopijne
- na stronie /wiadomosci podczas rozmowy zużytkownikiem sekcja "Twoje obserwowane tagi" nie jest już wyświetlana jako pierwsza tylko pod listą ostatnich konwersacji


***

# [2.42.3] Ban na Wykopie
> 2023-11-16 

🍌 Dla zbanowanych:
- możliwość ukrycia panelu z informacją o banie
- możliwość przeniesienia panelu z informacją o banie na sam dół prawego sidebara

![image](https://github.com/wykopx/WykopX/assets/123825950/694296d4-fcbd-4240-9f8e-2efbd627d1d6)
   
   
   
**Kolor na przycisku "Obserwujesz" jeśli obserwujesz dany tag**   
   
Zaproponowane przez użytkownika @Goglez [[wpis na mirko](https://wykop.pl/wpis/70566025/wygodniej)]
[[Issue #75](https://github.com/wykopx/WykopX/issues/75)]   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/6dad92ca-82a4-4fab-843d-319dae4987b2)
   
Kolor tła przycisku "Obserwujesz tag" to kolor wiodący, który można ustawić samodzielnie:
   
![image](https://github.com/wykopx/WykopX/assets/123825950/8b612e2a-0ded-4d8a-b8cf-0fb18a1699d1)
  
    
*** 

# [2.42.0] #nsfw i 18+
> 2023-11-15 [wpis na mirko](https://wykop.pl/wpis/74153125/wykop-x-style-2-42)

Możliwość zablokowania wpisów, które mają tag #nsfw i/lub są oznaczone 18+
Możliwość wyświetlania wyłącznie wpisów, które mają tag #nsfw i/lub są oznaczone 18+

Blokowanie wpisów wysyłanych przez pomyłkę
- poprawienie działania (nie blokowało wpisów z samym tagiem, które ktoś zaplusował)
- możliwość ukrycia wpisów  samym #tagiem ale tylko tych, które dodały zielonki (zazwyczaj użytkownicy z dłuższyms stażem garniają działanie mikrobloga)


![image](https://github.com/wykopx/WykopX/assets/123825950/09fe6e58-fdd0-4398-b039-5e2c7e25caac)



- naprawienie niedziałającej funkcji  `🔴 Ukrywaj wpisy bordo na mikroblogu` > `Zwinięte`   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/6252c203-1214-4fb4-a273-be9f7d357e5e)
   

***

# [2.41.2] ANTI EMBARRASSMENT
> 2023-11-15

- [PRESET] ANTI EMBARRASSMENT MODE 
Jest to preset ustawień. Jeśli włączysz tę funkcję aktywowane zostaną **wszystkie** funkcje Wykopu, które ukrywają słowa "Wykop", logo Wykopu i wszystkie inne elementy kojarzące się z wykopem. Na ich miejsce wstawione są słowa typu "Najnowsze" (zamiast Wykopalisko) "Obserwowane" (zamiast "Mój Wykop") "Strona główna" (zamiast "Wykop.pl"). Logo Wykopu zamienia się w logo YouTube, tak samo jak ikonka i tytuł karty. Ukrywany jest Twój nick oraz avatar.


![image](https://github.com/wykopx/WykopX/assets/123825950/efbd5ead-4a76-4b20-9cf1-a11b7b30da59)


**Uwaga. Funkcje oznaczone jako [PRESET] mają priorytet. **
Jeśli włączysz [PRESET] funkcje, które on zmienia nie będą reagowały na włączanie i wyłączanie.
Na przykład jeśli włączysz [PRESET] ANTI EMBARRASSMENT MODE - nie będzieszm mógł zmienić logo Wykopu albo wyłączyć funkcji zmiany nazwy "Obserwowane" na "Mój Wykop".

Jeślij przełączaszj jakąś funkcję i nie widzisz żadnej zmiany - prawdopodonnie jest ona modyfikowana przez włączony [PRESET]

Wszystkie funkcje [PRESET] są domyślnie WYŁĄCZONE w dodatku Wykop X Style





# [2.41.1] Favicony i YouTube
> 2023-11-15 [[wpis na mirko]](https://wykop.pl/wpis/74144227/wykop-x-style-oraz-wykop-xs-v-2-41-2-wykopwnowymst)

Nowe funkcje:
- zmiana favicona w kartach wykopu
- zmiana tytulu karty wykopu na dowolny tekst lub jeden z predefiniowanych np. YouTube
- liczba powiadomień w tytule karty (suma liczby powiadomień np. `(7)` lub osobno:  `✉1 🕭4 #2`
- możliwość zmiany tytułu i faviconki karty wykopu tylko, kiedy jest w tle   
  

![image](https://github.com/wykopx/WykopX/assets/123825950/ac1ae4bf-e4cd-4d53-8f65-20c64e4964e0) 
   

![image](https://github.com/wykopx/WykopX/assets/123825950/a4071c53-86f0-4c28-8895-8ea31a83af8d)

     
- Funkcja: `💻❎ Zmień nazwę `**Mój wykop**` na `**Obserwowane**`   
![image](https://github.com/wykopx/WykopX/assets/123825950/b1b62b06-2382-4901-b2f3-4d633668a906)
     
   
Poprawki w funkcji `Logotyp 𝘄𝘆𝗸𝗼𝗽.𝗽𝗹`
- możliwość zmiany logotypu na logo YouTube
    
 

Poprawki w funkcji zmiany przycisku profilowego (w prawym górnym rogu)
- możliwość ustawienia dowolnego tekstu koło avatara np. "UStawienia"
- możliwość zamiany avatara na jedną z emoji: 👤 ⚙ 🔻
    
![image](https://github.com/wykopx/WykopX/assets/123825950/2e922399-3169-48b3-85db-40e47a379edd)
   


***

# [2.40.2]
> 2023-11-14
   
- aktualizacja filtrów blokowania discordów.    
Do tej pory blokowane były wpisy z linkami "discord.gg/..." oraz znaleziska z tymi adresami w opisie.      
Teraz blokowane będą także discord.com/channel/....   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/4c9aed6d-f5e0-4359-968f-433d901ecc04)   
   

   
***
   
# [2.40.0] Doodle Sejm
> 2023-11-12


- ⛄ Wracają bałwanki okołosejmowe 

- Ukrywanie przycisku "SEJM" przenoszącego do tagu [#sejm](https://wykop.pl/tag/sejm/wpisy) na Mikroblogu
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b6c3fc2d-5da1-4e84-9d3b-c155dc390f46)   
   
   
Kilka nowych logo Wykopu. Do sygnetów z PiS i Orlenem dołączają nowe z Platormą i Tuskiem

Było:   
![image](https://github.com/wykopx/WykopX/assets/123825950/3229e948-ae44-42b9-8f8d-7145e77ec0c4)


Jest:   
![image](https://github.com/wykopx/WykopX/assets/123825950/b96e8066-c4df-4e14-875c-59393bf3f146)
   

 
 
 ***


# [2.39.0] Przyciski formatowania
> 2023-11-10

**Funkcja `Zawsze widoczny pasek z przyciskam­i formatowan­ia`**   

Przy pisaniu dłuższych wpisów lub komentarzy wysokość okna edytora powiększa się i znikają przyciski formatowania:

![image](https://github.com/wykopx/WykopX/assets/123825950/9585c3a7-7f21-4c4d-9c3d-a90f1820f0d9)

Nowa funkcja `Zawsze widoczny pasek z przyciskam­i formatowan­ia` sprawia, że przyciski są widoczne - przy dłuższym tekście zostają przyklejone do góry i wyświetlane nad edytowanym tekstem.

![image](https://github.com/wykopx/WykopX/assets/123825950/d81475c9-bc73-4af2-bbbb-59067d3e85a3)



*** 

# [2.38.0] Limity znaków
> 2023-11-10

Nowa funkcja:   

![image](https://github.com/wykopx/WykopX/assets/123825950/986bf7a7-8d5c-4b18-b691-978dc0e95f95)

Demonstracja działania:
   
![limity znakow](https://github.com/wykopx/WykopX/assets/123825950/caffda2e-ac10-4517-8596-9a1be2369ff9)
   
   
Prośba od [POPCORN-KERNAL](https://wykop.pl/ludzie/POPCORN-KERNAL) we wpisie:   
https://wykop.pl/wpis/73985357/limit-znakow-przy-wklejaniu-opisu-znaleziska#260952743   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/72fd07da-e9c7-43c0-8753-caa7337c1fcf)
   
   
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

❎ Uwaga:
Ta funkcja działa po zainstalowaniu [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS). 
Wyjątkowo do działania tej funkcji Wykop XS **nie jest wymagane włączenie Wykop X Style**.

Za pomocą Wykop X Style można ją jednak wyłączyć :)
   
   
   
***


# [2.37.1] Spam discordami
> 2023-11-10


Nowe funkcje AntySpam do blokowania spamów zielonek:

- 📵🔷 **Blokuj wpisy spamujące linkami na Discordy** (AntySpam)   
- 📵🔶 **Blokuj znaleziska spamujące linkami na Discordy** (AntySpam)   
- 🟢🚯🔶 Ukrywaj znaleziska zielonek > Ukrywaj znaleziska zielonek w Wykopalisku

![image](https://github.com/wykopx/WykopX/assets/123825950/85b2d75a-044d-4f5a-bb95-1e4628ce5f89)   
   
      
  
     
   
Funkcja 📵🔷 **Blokuj wpisy spamujące linkami na Discordy** skutecznie blokuje wpisy z linkami do discorda, których nie da zablokować się np. czarnolistując tagi:   
        
![image](https://github.com/wykopx/WykopX/assets/123825950/9718a6d4-07f7-4940-9908-f493ce02a19a)      
      
    


Do opcji ukrywania znalezisk zielonek została dodana nowa opcja: 
- Ukrywaj znaleziska zielonek tylko w Wykopalisku     

![image](https://github.com/wykopx/WykopX/assets/123825950/ea69d253-e70e-49f3-854f-c4f9f2a171ab)   
     
   
   
Włącz tę opcję, aby ukrywać wszystkie znaleziska zielonek w Wykopalisku. 
Jeśli znalezisko będzie wartościowe i dostanie się na główną - będzie wyświetlone.


Przykładowe znalezisko spamujące linkami do Discorda blokowane przez tę funkcję:     
   

![image](https://github.com/wykopx/WykopX/assets/123825950/2983b917-e7e3-45ee-8f92-f9d4866517ec)

    
![image](https://github.com/wykopx/WykopX/assets/123825950/0058b446-c609-4101-bf09-f713d8ad8a07)   
    


***

# [2.37.0] Ulubiony #tag
> 2023-11-09
   
Wybierz swój ulubiony #tag
- powiadomienia z ulubionym tagiem są dodatkowo wyróżnione
   
![image](https://github.com/wykopx/WykopX/assets/123825950/60deb68e-0ae9-4974-84bf-e6e4258e31b4)   
    

***

# [2.36.0] Sidebar
> 2023-11-08 
   
**Dodano 28 nowych funkcji umożliwiających dostosowanie prawego sidebara**, m.in:
- możliwość zmiany kolejności wyświetlania sekcji sidebara
- możliwość ukrycia dowolnych sekcji np. "Aktywne znaleziska"
   
![image](https://github.com/wykopx/WykopX/assets/123825950/1bc46961-b80f-4b5d-b170-a4ab9fbeaa5d)
![image](https://github.com/wykopx/WykopX/assets/123825950/389e9457-6d11-484b-b1b8-e567a69efa8b)


Możliwość dostosowania wyglądu dwóch wpisów wyświetlanych w prawym sidebarze.   
Dotyczy sekcji **"Gorące wpisy"**, **"Aktywne wpisy"** oraz **"Popularne wpisy w kategorii"**:
- możliwość zmiany rozmiarów obrazków we wpisach tak, żeby obrazek zajmował 100% szerokości sidebara
- możliwość ukrycia tekstu/obrazków/#tagów we wpisach
- możliwość ukrycia wpisów, które mają lub nie mają obrazków/treści      
- kilka opcji justowania tekstu wpisów, m.in. `text-wrap: pretty` oraz `text-wrap: balance`
   
![image](https://github.com/wykopx/WykopX/assets/123825950/4f2a8ec3-52bf-4dc6-8fb1-62db5556723a)

- wyświetlanie obrazka nad treścią wpisu    
   
![image](https://github.com/wykopx/WykopX/assets/123825950/f201377b-660f-4d5b-b27f-883d8a6a18b4)


- poprawki wyglądu wyszukiwania "Przejdź na #TAG lub @PROFIL"
- poprawki wyglądu "TWOJE OBSERWOWANE TAGI"

![image](https://github.com/wykopx/WykopX/assets/123825950/edb9ef8d-7d03-43fc-96d3-d91e2a0c1b3e)

- poprawki w wyświetlaniu ikon powiadomień przy włączonych panelach bocznych powiadomień

![image](https://github.com/wykopx/WykopX/assets/123825950/8457d4c4-b66a-49b7-a85c-49c9cb296d99)

- poprawki w wyświetlaniu głównego bloku strony przy ukrytych sekcjach sidebara po prawej


***

# [2.35.1] 
> 2023-11-07 [[wpis na mirko](https://wykop.pl/wpis/73971451/wykopx)]
   
Nowa funkcja: `💻⭐ Zwiększ czytelność ikonek powiadomie­ń na tapecie`

Jeśli używasz jasnej tapety na belce nawigacyjnej warto włączyć opcje zwiększania czytelności przycisków i ikonek powiadomień.

![image](https://github.com/wykopx/WykopX/assets/123825950/ef20c87d-1abc-4252-963f-4e75632e5f3f)


***

# [2.35.0] 
> 2023-11-06 [[wpis na mirko](https://wykop.pl/wpis/73971451/wykopx)] [[opis funkcji](https://github.com/wykopx/WykopX/wiki/Wykop-X-Style#liczba-powiadomien-po-przeczytaniu)]
   
Naprawienie błędu wyświetlania liczby nieprzeczytanych powiadomień, gdy wszystkie są przeczytane:
   
   
![fixed notif badge](https://user-images.githubusercontent.com/123825950/288565527-607de959-3bf5-4461-b2fb-25f9966783bb.gif)




***


# [2.34.1] Mikolajki
> 2023-11-06

**Ukrywanie nazistowskiego Mikołaja na belce nawigacyjnej**
   
![image](https://github.com/wykopx/WykopX/assets/123825950/89864438-dec6-4ab4-a5f6-859409a57fb9)
   
   
Świąteczna ekipa:   
   
![santa4](https://github.com/wykopx/WykopX/assets/123825950/198c52e6-451a-4935-8be1-9ecde749eddb)

   
   
![nazi santa2](https://github.com/wykopx/WykopX/assets/123825950/c8151eb1-1f28-4330-9ac7-c7d9af5a4700)
   

![image](https://github.com/wykopx/WykopX/assets/123825950/0b5151ec-01b8-4083-a5d7-6c04159326ea)
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/d6576374-5019-4f22-ab14-799b16dbd433)


# [2.33.0] Statsy zakopów
> 2023-11-02   
Wpis na mirko: [/73909059](https://wykop.pl/wpis/73909059/wykop-x)

Wprowadzone w wersji [2.29.0](https://github.com/wykopx/WykopX/wiki/Changelog#2290-statsy-zakop%C3%B3w) Statystyki znalezisk można teraz konfigurować, włączać / wyłączać za pomocą panelu ustawień Wykop X Style:

- 📊❎ Włącz analizowan­ie znalezisk   
Włącza lub wyłącza działanie analizatora. Jeśli wyłączysz tę opcję, pozostałe opcje nie będą działać


- 📊❎ Wyświetl liczbę ZAKOPÓW

- 📊❎ Wyświetl procent liczby zakopów

- 📊❎ Wykres słupkowy proporcji wykopów do zakopów

![image](https://github.com/wykopx/WykopX/assets/123825950/75112eeb-416e-4a66-8b1c-3aa5e9fa41bb)


Nowa funkcja pozwalająca na posortowanie wyświetlonych znalezisk od najpopularniejszego (według liczby zakopów)

📊❎ Znaleziska na głównej sortowane wg liczby wykopów

![image](https://github.com/wykopx/WykopX/assets/123825950/c69e3183-719b-4acf-8a53-500882b610cc)



***

# [2.32.3] 
> 2023-11-02

Nowe funkcje dotyczące ikonek powiadomień. Dotychczas można było ukryć ikonki powiadomień na stałe.
Teraz dodana została funkcja, która ukrywa te ikonki tylko, kiedy nie ma nowych, nieprzeczytanych powiadomień.
Gdy dostajesz nowe powiadomienie - ikonka wraca na belkę nawigacyjną dopóki nie przeczytasz powiadomienia.

![image](https://github.com/wykopx/WykopX/assets/123825950/c48e46e3-5a49-4c0a-88fe-bb35f8c7df94)

- ukrycie ikonek powiadomień /z tagów /z wołań /nowych wiadomości prywatnych jeśli brak nowych powiadomień

- poprawki dotyczące wyświetlania i chowania bocznych panelipowiadomień z #tagów i @wołań

- [naprawione] błąd wyświetlania ikonek przy włączonym panelu bocznym z powiadomieniami, gdy brak nowych powiadomień
Issue #154: https://github.com/wykopx/WykopX/issues/154

# [2.32.2] 
> 2023-11-02
Poprawki:

- [naprawione] W opcji "Wyświetl nazwę użytkownika" po wybraniu "nie pokazuj" ikonka avatara wyglądała na skurczoną 
Komentarz ze zgłoszeniem błędu od [Jednorenki_Bandyta](https://wykop.pl/ludzie/Jednorenki_Bandyta):

https://wykop.pl/wpis/73883995/X#260680587

![image](https://github.com/wykopx/WykopX/assets/123825950/4ea3b529-3890-4aa4-845f-c07ce97fc36b)

- [naprawione] przy włączonej opcji Panelu bocznego z powiadomieniami kliknięcie na ikonkę powiadomień z wpisów lub tagów nic nie robi (brak powiadomień) i jest tylko białe tło, które sprawia wrażenie błędu.

Komentarz ze zgłoszeniem błędu od [cutecatboy](https://wykop.pl/ludzie/cutecatboy)
[cutecatboy](https://wykop.pl/ludzie/cutecatboy):

https://wykop.pl/wpis/73883995/X#260665887

![image](https://github.com/wykopx/WykopX/assets/123825950/ed80fb56-80c1-4062-8e08-31ef2decee01)

Po naprawie ikonki powiadomień, w których nie ma nieprzeczytanych powiadomień są półprzezroczyste, a po kliknięciu mają półprzezroczyste tło:

![image](https://github.com/wykopx/WykopX/assets/123825950/3f0cf6f8-0c14-4d9b-aa0b-e7f7b01c4958)

![image](https://github.com/wykopx/WykopX/assets/123825950/95f08998-a470-4cab-98ec-34368728679b)






# [2.32.1] Dla niezalogowanych
> 2023-11-01
Elementy specjalnie przydatne osobom niezalogowanym oznaczone są emoji 👤

Możliwość ukrycia elementów, które nie działają dla niezalogowanego użytkownika:
- przycisk "Utwórz kategorię" w menu bocznym kategorii
- przycisk "Wykop" pod każdym znaleziskiem
- przycisk "Obserwuj tag" na stronach #tagów
- przycisk "Dodaj do kategorii" na stronach #tagów

Powyższe przyciski kierują i tak do strony logowania, więc dla osób, które nie chcą mieć konta na wykopie / nie chcą być zalogowane są całkowicie niepotrzebne.

Możliwość ukrycia przycisków na górnej belce nawigacyjnej:
- przycisk Zaloguj się
- przycisk Załóż konto


<img width="1333" alt="image" src="https://github.com/wykopx/WykopX/assets/123825950/c64529d1-390b-4c44-b3f0-98c4d1d1dcf8">
    
Możliwość ukrycia bloku "Znalazłeś ciekawe treści? Podziel się nimi! ZAŁÓŻ KONTO"   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/e6479a18-2961-4e8d-9e0b-748e9f2b6160)
   

![image](https://github.com/wykopx/WykopX/assets/123825950/9bee7598-8276-47fa-b74c-12cc0027ff8b)


*** 
# [2.32.0]
> 2023-11-01
- poprawienie działania przycisku "Tryb nocny/Tryb dzienny" w górnej belce nawigacyjnej
Przełączenie trybu nocnego/dziennego nie wymaga już przeładowania całej strony. Tryb zmieniony jest natychmiastowo po kliknięciu 
![image](https://github.com/wykopx/WykopX/assets/123825950/fe7fb5be-efa1-4341-b4a0-d348fa8cbf21)
![image](https://github.com/wykopx/WykopX/assets/123825950/ff3caa50-904f-4cef-9969-95473adeb683)

- naprawienie błędu #152    
[przycisk "Przełącz na tryb dzienny/nocny" jest wciąż aktywny pomimo włączenia opcji schowania go](https://github.com/wykopx/WykopX/issues/152)

- naprawienie błędu najeżdzających się na siebie przycisków "Zaloguj" i "Zarejestruj" niezalogowanego użytkownika   
   
Było:
   
![image](https://github.com/wykopx/WykopX/assets/123825950/f89c3816-fb24-4f67-9dae-5b79d1313fa9)

Naprawione:   
![image](https://github.com/wykopx/WykopX/assets/123825950/2b153059-2f0a-42d7-a3dc-a28ed8591a1a)



***


# [2.31.0]
> 2023-11-30
**Wyświetlanie tylko wpisów/tylko znalezisk na stronie głównej tagu [#157](https://github.com/wykopx/WykopX/issues/157)**   
Wpis na mirko z requestem użytkownika [@6i0_oi9](https://wykop.pl/ludzie/6i0_oi9):   
https://wykop.pl/wpis/73696407/da-sie-jakos-zablokowac-wpisy-z-tagu-a-zostawic-sa  
   
       
Gdy przechodzimy na #tag i jego "stronę główną" domyślnie włączony jest filtr "Wszystkie"   
Wyświetlają się wtedy zarówno Znaleziska jak i Wpisy z mikrobloga.   
   
Dopiero po kliknięciu na jeden z filtrów `Znaleziska` lub `Wpisy` wczytują się tylko wybrane elementy po przejściu na stronę np.:   
https://wykop.pl/tag/wykop/znaleziska lub https://wykop.pl/tag/wykop/wpisy   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/022b1d3a-71e6-40a1-bfb3-a0c25ce04c43)     
   
**Funkcja** `Na stronie głównej #tagu wyświetlaj: Tylko wpisy / Tylko Znaleziska`   
pozwala nam na ukrycie Znalezisk lub Wpisów na stronie głównej (filtr "Wszystkie").   
   
Po włączeniu tej opcji (np. wybranie "Tylko wpisy" nadal mamy możliwość przejścia na filtr ze znaleziskami z danego tagu klikając na przycisk "Znaleziska".   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/1c3c9b5c-f520-4aed-92eb-b85be707c3c0)

   
# [2.30.0]
> 2023-11-29

Informacja o nowej wersji Wykop X Style

Sprawdzana będzie dostępność aktualizacji stylu Wykop X Style. Jeśli dostępna będzie nowa wersja, pojawi się komunikat na stronie wykopu:

Ta funkcja zaproponowana była już dawno przez @SPSPSP10000 tutaj: [Request #46](https://github.com/wykopx/WykopX/issues/46)

![image](https://github.com/wykopx/WykopX/assets/123825950/922e3dfd-2e2d-4a98-a864-d38bacbe3b28)


Do tej pory pokazywana była tylko informacja o nowej wersji Wykop XS:

![image](https://github.com/wykopx/WykopX/assets/123825950/3d87853a-9f9e-41cb-a551-707bd58921ac)


***


# [2.29.0] Statsy zakopów
> 2023-11-29
   
![image](https://github.com/wykopx/WykopX/assets/123825950/aeaff554-2388-45c7-97b5-d665f9759fa5)
    
   
![image](https://github.com/wykopx/WykopX/assets/123825950/bcbd8b5e-d6ca-474e-ac2d-97ef9a3a733d)
   
![image](https://github.com/wykopx/WykopX/assets/123825950/bd35f2ec-a415-4500-ba7b-2eb20f34f97d)
   
   
***
   
   
# [2.28.5] Wpisy na Głównej
> 2023-11-28
Moderacja Wykopu przypina często na stronie głownej 1, 2 lub 3 wpisy z Mikrobloga.
Nie są to wpisy wysoko plusowane lub komentowane, tylko takie, które moderacja uważa za "ciekawe".
Pojawiają się one często nawet, gdy mają zaledwie kilka plusów i wiszą na stronie głównej kilka lub kilkanaście godzin.

![image](https://github.com/wykopx/WykopX/assets/123825950/eb730664-622c-4e7c-b5e0-eb7db4a943e0)


Wykop X Style pozwala na dostosowanie przypiętych przez moderację wpisów na stronie głównej:

   
`🔹 Położenie przypiętyc­h wpisów na głównej`:
- wyświetlenie przypiętych wpisów na samej górze strony głównej 
- - "Jako pierwsze (z priorytetem)" - nad wszystkimi znaleziskami 
- - "Jako pierwsze" - nad normalnymi znaleziskami, ale pod znaleziskami z priorytetem - tymi, które zawierają słowo kluczowe i są wyświetlone jako pierwsze

- wyświetlenie przypiętych wpisów na samym dole strony głównej pod znaleziskami

- ukrycie wszystkich przypiętych wpisów 

- ukrycie wybranych wpisów (np. wyświetlenie tylko jednego i ukrycie 2 pozostałych)

`🔹❎ Ukrywaj przypięte wpisy, które mają mniej niż X plusów`   
Ukrywa wpisy przypięte dopóki nie zyskają wybranej liczby plusów. Kiedy wpis zdobęcie określoną liczbę plusów, zostanie u Ciebie wyświetlony w normalny sposób. Do tej funkcji wymagany jest skrypt Wykop XS.

`🔹 Wyróżnij wpisy przypięte przez moderację`   
Funkcja jest domyślnie włączona i wpisy oznaczone są pinezką:

![image](https://github.com/wykopx/WykopX/assets/123825950/788a786b-8e2e-4306-9795-0cdc294bcb60)


# [2.27.7] 
> 2023-11-26
- Naprawiona funkcja `💻❎🖱 Otwórz obrazek w nowej karcie`   
Włączając tę opcję wybierasz jeden z przycisków myszy, który po kliknięciu otwierać będzie obrazki we wpisach i komentarzach w nowym oknie przeglądarki.

![image](https://github.com/wykopx/WykopX/assets/123825950/fce3a8e8-c681-4d41-ac2a-d9f59519f4de)

# [2.27.6] 
> 2023-11-26
- Ulepszenie działania funkcji `Odstępy pomiędzy wpisami [px]`  

- **Nowa funkcja:** `Odstępy pomiędzy znaleziskami [px]`

![image](https://github.com/wykopx/WykopX/assets/123825950/4b24a25b-c403-4177-a657-f9c5481edfb6)



# [2.27.1] "PILNE" znaleziska
> 2023-11-11 
Dodatkowa opcja wyświetlania żółtego wyróżnika przy znaleziskach ze słowym kluczowym
- wyświetlanie ikonki "wykrzyknika" 
- wyświetlenie słowa kluczowego (wybranego przez użytkownika)
- brak wyróżnika

![image](https://github.com/wykopx/WykopX/assets/123825950/81fe111c-130b-4de8-a498-48ac5962b865)

![image](https://github.com/wykopx/WykopX/assets/123825950/1da58d97-64c2-4490-8380-6ee4920d60d7)
   


# [2.26.0] ✔ PRZECZYTANE
> 2023-11-11 
**Oznaczanie odwiedzonych znalezisk**   
   
Opcja `⭐ Zaznaczaj [✔ PRZECZYTANE] znaleziska`   
Po włączeniu tej opcji każde ze znalezisk, które zostało już odwiedzone jest oznaczane napisem **[✔ PRZECZYTANE]**   

![image](https://github.com/wykopx/WykopX/assets/123825950/c3e82021-dbcf-4fbf-ad96-ce8a52dbb2dd)


Kolor napisu można dostosować za pomocą włączenia opcji    
`Własne kolory tekstu` w sekcji `KOLORYSTYKA`    
i ustawiając dowolny `Kolor wiodący`.   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/945fc80e-622d-478d-a5e4-a79a98e028a3)

   
   
**Tytuł odwiedzonego znaleziska zostaje wyszarzony **
(Issue: #139 https://github.com/wykopx/WykopX/issues/139)   
Propozycja [@matisiarz1](https://wykop.pl/wpis/72107437/dzien-dobry-wykop-prosilismy-was-ostatnio-o-feedba/strona/2#254973979) oraz [@Paputka](https://wykop.pl/wpis/72107437/dzien-dobry-wykop-prosilismy-was-ostatnio-o-feedba/strona/3#254979083)   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/3693d687-3794-4ff0-abe9-3842cb189e0e)
   


Przykłady:  
   
![image](https://github.com/wykopx/WykopX/assets/123825950/32d90136-1ddc-4c10-b990-f91e3ab84bf6)
   
![image](https://github.com/wykopx/WykopX/assets/123825950/a68e4f18-0968-42c0-a539-d37cb5c617aa)

    
![image](https://github.com/wykopx/WykopX/assets/123825950/99001535-613a-4491-a853-0fcef88e9b7b)
   
   
Ze względu na ograniczenia dotyczące prywatności historii przeglądania stron, z którego wynika bardzo ograniczone działanie pseudo selektora :visited, nie da się zmodyfikować innych niż kolor i ramka przeczytanych znalezisk.   
   
https://hacks.mozilla.org/2010/03/privacy-related-changes-coming-to-css-vistited/   
https://developer.mozilla.org/en-US/docs/Web/CSS/:visited   
   
***
   
# [2.25.0] Słowa kluczowe
>  2023-11-11     **Słowa kluczowe wyszukiwane w tytułach znalezisk**   
 
   
**Czarnolistowanie znalezisk, zawierających słowo kluczowe.**     
Przykład:     
Po ustaleniu słowa kluczowego np. "korwin" albo "tusk" ze Strony głównej oraz z Wykopaliska znikną wszystkie znaleziska zawierające wybrane słowo w tytule.   
      

**Wyróżnienie kolorem znaleziska ze słowem kluczowym + dodatkowo możliwość wyświetlenia go na pierwszym miejscu.**
  
Przykład:   
Domyślnie podane jest słowo "PILNE". 
Jeśli w tytule znaleziska będzie słowo "PILNE" będzie ono wyróżnione kolorystycznie oraz przeniesione na pierwsze miejsce listy znalezisk.
Jeśli interesują Cię informacje dotyczące jednego, popularnego w danym tygodniu tematu, który nie ma swojego tagu, dodaj tutaj takie słowo, żeby łatwiej wyszukiwać znaleziska. Możesz wpisać np.: "afera", "uwaga".

![image](https://github.com/wykopx/WykopX/assets/123825950/24b067dd-9f04-48e8-a5da-78905229a06a)

![image](https://github.com/wykopx/WykopX/assets/123825950/00106c0c-f0e7-48fe-a459-467a4ae4bea0)

Feature request #145: https://github.com/wykopx/WykopX/issues/145

Wpisane słowo kluczowe wyszukiwane jest bez uwzględniania wielkości liter, a więc "pilne", "PILNE" oraz "Pilne" działają identycznie.   
https://css4-selectors.com/selector/css4/attribute-case-sensitivity/


***

# [2.24.0] Eksplozje plusów
> 2023-11-10 Wykop XS: **Animacja plusowania i minusowania**   
   
Przeczytaj [wpis na mirko](https://wykop.pl/wpis/73611639/zrobilem-dzisiaj-ficzer-do-wykopu-dodajacy-w-css-a)

![Animation](https://github.com/wykopx/WykopX/assets/123825950/191c6304-fbd4-499a-a533-cdb42a544ce9)



****   

# [2.23.0] Progress bar
> 2023-11-07  **Pasek postępu czytania**   
 
    
![image](https://github.com/wykopx/WykopX/assets/123825950/bc0ba496-cd3f-4386-b40f-1315b271d54b)   
    


***


# [2.22.0] AntyRumun, AntySpam
> 2023-10-18 Blokowanie trollingu, spamu i wpisów zielonek

[[wpis na Mikroblogu](https://wykop.pl/wpis/73298939/funkcja-antyrumun-https-github-com-wykopx-wykopx-w)]   

Nowe funkcje pozwalająca na ukrywanie treści łamiących regulamin dodawanych przez konta zielonek.
   
**"AntyRumun"** oraz **"AntySpam"**, dzięki którym można zablokować wyświetlanie wpisów zielonek w zależności od tego co zawierają. 
   
![image](https://github.com/wykopx/WykopX/assets/123825950/cbfaaf97-8e41-4d19-b16c-1e314fde1d07)   

Można całkowicie zablokować i ukryć wyświetlanie na Mikroblogu:
- wpisów zielonek **zawierających w treści odnośnik** (np. spam linkami do discordów)
- wpisów zielonek zawierające **dołączone zdjęcie/GIF-a**
- wpisów zielonek zawierających **dołączony filmik** (np. na YouTube, Streamable itp.)


Domyślnie wszystkie w/w funkcje są włączone, dzięki czemu uzytkownicy Wykop X Style nie są narażeni na oglądanie **obrzydliwych i niecenzuralnych treści** oraz **spamu zielonek** podczas popularnych wydarzeń.

Dodatkowa funkcja pozwala na zwinięcie **wszystkich wpisów Zielonek**.  
![image](https://github.com/wykopx/WykopX/assets/123825950/9f3f970d-24f1-4793-838b-b84a8881c6b7) 
W ten sposób wpisy **wszystkich zielonek są zminimalizowane** i otwierają się po najechaniu na nie kursorem myszy.

Jeśli chcesz, możesz też **całkowicie ukryć wszystkie wpisy Zielonek** i mieć z nimi spokój ;)
![image](https://github.com/wykopx/WykopX/assets/123825950/14b62613-3497-4304-b2af-2ee34041532b)

Możesz także ukryć Znaleziska dodawane na Wykopalisko przez Zielonki:
![image](https://github.com/wykopx/WykopX/assets/123825950/a6af47b9-dab8-4a05-ade9-5a303c83e134)
   
Szczegółowy opis funkcji AntyRumun, AntySpam, Ukrywanie wpisów zielonek tutaj:   
https://github.com/wykopx/WykopX/wiki/Wykop-X-Style/#ukrywanie-wpis%C3%B3w-zielonek

Jest to jedyna techniczna możliwość, na zablokowanie np. tego typu wpisów ze spamem:

![image](https://github.com/wykopx/WykopX/assets/123825950/2a0bc3e1-0652-4300-968b-c4d5cf416712)



   
***   
   
# [2.21.0] 
> 2023-10-17

`🚫 Ukrywaj wpisy z samym #tagiem (bez żadnej treści)`    [[wpis na Mikroblogu](https://wykop.pl/wpis/73299089/ukrywanie-wpisow-na-mikroblogu-z-samym-tagiem-http)]   
ukrywanie wszystkich wpisów na Mikroblogu, które zostały wysłane przez przypadek i nie zawierają żadnej dodatkowej treści oprócz #tagu
   
![](https://user-images.githubusercontent.com/123825950/276345741-965a6970-de08-468c-9a36-dd5478b348b0.png)
   
Szczegółowy opis funkcji Ukrywanie wpisów z samym #tagiem tutaj:   
https://github.com/wykopx/WykopX/wiki/Wykop-X-Style#ukrywanie-wpis%C3%B3w-z-samym-tagiem   

   
***   
   

# [2.20.0] PhotoViewer
> 2023-10-17

Szczegółowy opis funkcji PhotoViewer tutaj:   
https://github.com/wykopx/WykopX/wiki/Wykop-X-Style/#photoviewer
   
Funkcja "**Photo Viewer**" pozwala na przeglądanie **wyłącznie zdjęć/obrazków** dodanych we wpisach na danym tagu.

Jest to funkcja przywracająca przeglądanie "mediów" w starym wykopie, której niestety nie zaimplementowano w nowym wykopie 2023.

- Funkcja `Wykop X Photo Viewer`:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b969ea90-f1be-4bc9-add4-252d3bbde7d6)   
    
- `Wykop X Photo Viewer - Tryb ultra kompaktowy (same zdjęcia)`: 
wyświetlane jest samo zdjęcie bez informacji o autorze, dacie i liczbie plusów      
      
![image](https://github.com/wykopx/WykopX/assets/123825950/a5a6a8b1-4fe9-4590-93c4-aa5b1364bbf6)   
   
   
- Możliwość zmiany liczny wyświetlanych grafik w jednym wierszu (liczba kolumn) **od 1 do 7**
    
Przykładowo 3 grafiki:

![image](https://github.com/wykopx/WykopX/assets/123825950/0f9034bc-c436-4c2e-ac78-66eadf71de26)

Przykładowo 6 grafik:

![image](https://github.com/wykopx/WykopX/assets/123825950/6cf6f6e5-e8cc-4d24-b67a-f8dc5207886a)


***


# [2.19.0] 

**🔥 Tapeta w górnej belce nawigacyjn­ej**

Możliwość ustawienia tła na górnej belce nawigacyjnej na jedną z 20 przygotowanych grafik, przykładowo:

![image](https://github.com/wykopx/WykopX/assets/123825950/b36ce18b-9816-452d-8e8b-21121404676e)

![image](https://github.com/wykopx/WykopX/assets/123825950/d115a5cf-8fd5-4351-8f97-be81e993485f)

![image](https://github.com/wykopx/WykopX/assets/123825950/a3392799-2da3-4b97-9d91-ce979538390c)

![image](https://github.com/wykopx/WykopX/assets/123825950/daebcb74-8b66-437e-938b-b766cb5a3ec5)

![image](https://github.com/wykopx/WykopX/assets/123825950/fa2c30b9-9e7f-4d9a-adb7-750dfd7bd82f)

![image](https://github.com/wykopx/WykopX/assets/123825950/88517bd7-f2ac-4d7f-8b67-7d93cab6fcc4)

![image](https://github.com/wykopx/WykopX/assets/123825950/aa84d937-ae4a-4eea-9774-f0dd4fa2f1fb)








# [2.18.0]
> 2023-07-06 

Funkcja "`Ukryj przycisk "Dodaj do Kategorii" na stronach #tagów`"

![image](https://github.com/wykopx/WykopX/assets/123825950/b917aa6a-4f8b-4794-b697-840bbc21c070)


![image](https://github.com/wykopx/WykopX/assets/123825950/b8f13c90-71b9-44a3-9fcd-205c338da608)

***

# [2.17.3] 
Bug wykopu: Jeśli użytkownik usunie wpis, który był przypięty przed moderację wykopu na główną, Wykop nadal go wyświetla na głównej wraz z informacją, że ten wpis został usunięty. Nie można go zaplusować, ani go otworzyć, ale wyświetla się nadal xD

Fixed issues:   
https://github.com/wykopx/WykopX/issues/135   

![image](https://github.com/wykopx/WykopX/assets/123825950/68e740a5-14b5-4ef8-ad02-a2e2785a3bfd)

Po włączeniu nowej funkcji Wykop X naprawiającej ten błąd:

`⭐⛔✔ Popraw błąd: Wykop wyświetla na głównej usunięte wpisy z mikrobloga [issue #135]`
   
...wpisy na głównej, które zostały usunięte nie będą wyświetlane.

![image](https://github.com/wykopx/WykopX/assets/123825950/81b6274c-664a-4ba8-a98c-1a3abd89b16d)


***

# [2.17.0]
Chowanie edytora 

***

# [2.16.0]
**Ukrywanie wpisów i znalezisk zielonek**   
2023-07-02 Wykop X Style [[wpis na mikroblogu](https://wykop.pl/wpis/71918965/ukrywanie-wpisow-zielonek)]   
   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/c642788e-0dff-4709-b429-d6725affc661)   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/244f8ef7-cf39-4384-b243-a65a4f8e3bee)   
   
   
Dodatkowo można wyróżniać kolorem wpisów oraz znalezisk użytkowników bordo lub pomarańczowych.   
![image](https://github.com/wykopx/WykopX/assets/123825950/3c89e283-7d54-4cf9-bf7f-0d16569c5f5e)   
![image](https://github.com/wykopx/WykopX/assets/123825950/12a9694a-508b-4c69-8002-c057daac2040)   
   
   
Przykładowo strona główna z wyróżnianiem znalezisk użytkowników bordo:   
   
![image](https://github.com/wykopx/WykopX/assets/123825950/090d9117-e118-493a-9a44-389f29ebd0fa)   
   

***

# [2.15.0]
2023-06-27 Wykop X Style [[wpis na mikroblogu](https://wykop.pl/wpis/71864669/wykop-x-style-w-wersji-2-15)]

![image](https://github.com/wykopx/WykopX/assets/123825950/445d40f8-dfb4-4491-ae0d-e2f2e41d5ec2)


Nowa funkcja - menu konkstekstowe po najechaniu na #tag lub domenę znaleziska
- wyświetlenie opcji do zablokowania, obserwowania tagu lub stworzenia nowej kategorii
- wyświetlenie opcji do zablokowania danej domeny, otworzenia bezpośrednio strony linkującej w znalezisku (zamiast znaleziska z komentarzami) oraz wyszukanie znalezisk z tej samej domeny internetowej

Dodatkowo menu kontekstowe posiada:
- opis wykonywanej akcji, zamiast samej ikonki
- czytelniejszy i bardziej wyrazisty wygląd menu i opcji


![image](https://github.com/wykopx/WykopX/assets/123825950/88d2711b-230d-4e00-8a56-ddacdcc649f6)


![image](https://github.com/wykopx/WykopX/assets/123825950/352b0cf9-5f0a-4f5f-ae3d-5852cd0eee3a)




Możliwość wyłączenia menu kontekstowego.


Przykład działania na GIF-ie:

![menu kontekstowe](https://github.com/wykopx/WykopX/assets/123825950/56ef91b7-d727-498e-ae12-ed42bd6cad6f)



# [2.14.4]
2023-06-27 Wykop X Style [wpis na mikroblogu](https://wykop.pl/wpis/71860149/wykop-x-v-2-14-4-aktualizacje-wykop-x-style-https-)

Aktualizacja [Wykop X Blank](https://userstyles.world/style/8419/wykop-x-blank) (wersja z wszystkimi funkcjami domyślnie wyłączonymi) do wersji 2.14.4
https://userstyles.world/style/8419/wykop-x-blank

***

Poprawki i elepszenia funkcjonowania funkcji  

**`🔥🚯✔ Popraw błędny tekst 'komentarz użytkownika z czarnej listy'`**
- poprawne wykrywanie użytkowników, których **faktycznie blokujemy**
- usprawnienie algorytmu rozpoznawania komentarzy uznanych za zablokowane przez Wykop:
 
   
Wykop domyślnie zwija (minimalizuje) komentarze, które   
- są napisane przez użytkownika, którego czarnolistujesz   
- mają w treści czarnolistowany przez Ciebie #tag   

Niestety zwinięte komentarze oznaczone są belką, która w obu przypadkach wyświetla komunikat
'Komentarz użytkownika z czarnej listy' - także, jeśli ten użytkownik nie jest blokowany, tylko blokowany jest użyty w treści #tag.
Co więcej, tak samo zwinięte są również Twoje komentarze i wyświetlony komunikat, jeśli Ty sam w swoim komentarzu, użyjesz taki #tag.

Niestety** Wykop w ogóle nie wczytuje treści zwiniętego komentarza** - w źródle strony nie jest on w ogóle dostępny, dlatego nie da się przeanalizować dlaczego Wykop zdecydował się ukryć dany komentarz. Treść wczytywana jest dopiero po kliknięciu w belkę zwiniętego komentarza i dopiero wtedy można określić, czy w treści jest jakiś #tag. Jeśli nie ma - oznacza to, że blokujesz autora komentarza.

Niestety sytuacja jest jeszcze trudniejsza, kiedy komentarz jest długi i pojawia się przycisk "Pokaż więcej".
Wtedy wykop również nie wczytuje do kodu strony całej treści, dopóki nie klikniemy przycisku "Pokaż więcej". Jeśli więc czarnolistowany tag znajduje się na końcu takiego wpisu, to dopóki przycisk "Pokaż więcej" jest widoczny - nie możemy stwierdzić czy blokada jest przez czarnolistowany tag.

Jeszcze inna sytuacja jest w przypadku komentarza usuniętego.
Usunięte komentarze w ogóle nie mają treści, ale Wykop nadal blokuje je - nawet jeśli w treści komentarza był czarnolistowany tag, a treści już nie ma (komentarz został usunięty) to Wykop i tak zablokuje ten komentarz i wyświetli tylko belkę z informacją, że jest to komentarz czarnolistowanego użytkownika. Nie da się tutaj sprawdzić, czy w treści był czarnolistowany komentarz, bo tej treści już i tak nie ma.

Wyjątkiem jest sytuacja, w której zwinięty jest Twój komentarz.
Niezależnie, czy Twój komentarz jest usunięty czy nie - wiadome jest, że może być on zablokowany tylko w jednym przypadku - gdy użyjesz blokowanego przez siebie #tag - Nie można mieć samego siebie na czarnej liście.

Dlatego też Wykop X, aby dać jak najwięcej jak najczytelniejszych informacji, 
w poszczególnych sytuacjach pokazuje komunikat jak najbardziej zbliżony jaki w danej sytuacji jest możliwe.
Gdy zablokowany komentarz jest Twój, Wykop X informuje, że:
   - **Twój komentarz zawiera #tag, który czarnolistujesz**
   - **Twój usunięty komentarz zawierał #tag, który czarnolistujesz**

Jeśli nie da się od razu zidentyfikować przyczyny blokady komentarza, Wykop X poprawia domyślną (mylącą) informację na:
   - **Komentarz zawiera czarnolistowany #tag lub blokujesz autora**

Jeśli jest to komentarz, który został usunięty, pokazuje się:
   - **Usunięty komentarz miał blokowany #tag lub blokujesz autora*

Jeśli rozwiniesz komentarz, ale jest on długi i pojawia się przycisk "Pokaż więcej", nadal wyświetlone będzie:
   - **Komentarz zawiera czarnolistowany #tag lub blokujesz autora**

Jeśli da się zidentyfikować, że w komentarzu nie ma żadnego #tagu, wtedy Wykop X wyświetli na czerwono komunikat:
   - _🚯 Blokujesz tego użytkownika_
a przy nazwie użytkownika pojawi się dodatkowa informacja, np.:   

![image](https://github.com/wykopx/WykopX/assets/123825950/483df019-6297-44d9-b781-88578d0d4d90)   
   
   
Ponieważ komunikaty są precyzyjne, są niestety dosyć długie. 
Na wąskich ekranach, np. smartfonów, są one skrócone dla większej czytelności.

Przykłady znajdują się na zrzutach ekranu poniżej:

![image](https://github.com/wykopx/WykopX/assets/123825950/24e33949-de63-4201-9b31-2176d9b5ebca)

![image](https://github.com/wykopx/WykopX/assets/123825950/c16c852c-1757-4070-8fe6-d517f8c7fc9f)



Te same komentarze, po kliknięciu (rozwinięciu).
![image](https://github.com/wykopx/WykopX/assets/123825950/7a0e10eb-1489-4386-8c68-501119c9d2d3)


![image](https://github.com/wykopx/WykopX/assets/123825950/094d5cc8-cd81-4122-b625-43f8833efa41)






   
***
   
# [2.14.3]   
2023-06-26  Wykop X Style  
   
Optymializacja i znacząca poprawa szybkości działania Wykop X Style  
- optymalizacja blokowania użytkowników, ukrywania znalezisk i wpisów z #tagami i z określonych domen.   
   
   
Możliwość WYŁĄCZENIA:  
- wyróżniania wpisów i znalezisk wybranych użytkowników   
- ukrywania czarnolistowanych tagów/użytkowników i znalezisk z domen.   
   
Uwaga! 
Chodzi o czarnolistowanie za pomocą list Wykop X, które jest zupełnie innym blokowaniem niż blokowanie #tagów i @użytkowników bezpośrednio w wykopie.

![image](https://github.com/wykopx/WykopX/assets/123825950/55c632ca-7b93-47c6-9ad9-1f5317326230)


Więcej informacji o czarnych listach Wykop X tutaj: https://github.com/wykopx/WykopX/wiki/%E2%9D%93-Czarne-listy
   

Jeśli WYŁĄCZYMY te opcje, Wykop X nie będzie brał pod uwagę wpisów znajdujących się tutaj:

![image](https://github.com/wykopx/WykopX/assets/123825950/50b38448-6cc0-47aa-a444-f760c57abeb5)

![image](https://github.com/wykopx/WykopX/assets/123825950/9c2ef073-acfd-42f3-9c42-e48b50979a16)

![image](https://github.com/wykopx/WykopX/assets/123825950/a8808682-485b-466a-82a3-28b9d5b0368f)


***
   

# [2.14.1] 
2023-06-26  Wykop X Style



Nowe funkcje:
- `⭐🚯 Komentarze zablokowan­ych użytkownik­ów` (możliwość całkowitego ukrycia komentarzy blokowanych użytkowników)
- `⭐🚯 Komentarze zablokowan­ych użytkownik­ów - kolor` (wyróżnianie kolorem komentarzy użytkowników, których czarnolistujemy)

- `⭐⛔ Moje usunięte komentarze - kolor` - możliwość podświetlenia własnych komentarzy, które są usunięte na:
   - czerwono
   - pomarańczowo
   - niebiesko


Przykłady:

![image](https://github.com/wykopx/WykopX/assets/123825950/7361f05f-10d6-417f-84d6-23f893bdb498)

![image](https://github.com/wykopx/WykopX/assets/123825950/8b9deac5-185c-472e-bfc7-ee806bf4e63e)

![image](https://github.com/wykopx/WykopX/assets/123825950/6884148d-3355-47a4-9dfa-3e426a688abe)

![image](https://github.com/wykopx/WykopX/assets/123825950/66ecef21-14b9-4021-b687-8199aa298349)

![image](https://github.com/wykopx/WykopX/assets/123825950/e4179da0-134c-4c89-806d-3b968986f38f)

https://wykop.pl/wpis/71777937/test-hiperprzestrzeni-wykop-prosze-nie-plusowac

***

# [2.14.0] 
2023-06-24  Wykop X Style + Wykop XS 

`❎ 𝗡𝗼𝘁𝗮𝘁𝗸𝗼𝘄𝗮𝘁𝗼𝗿 - wyswietlaj notatki przy uzytkownikach`
Notatkowator znowu działa!

- poprawienie wydajności i szybkości działania Notatkowatora
- Funkcja `❎ 𝗡𝗼𝘁𝗮𝘁𝗸𝗼𝘄𝗮𝘁𝗼𝗿 - aktualizuj jeśli notatka starsza niż [X] h`
Notatkowator od teraz aktualizuje notatkę przy użytkownikach jeśli widzimy wpis/komentarz tego użytkownika po raz pierwszy od x godzin.
Jeśli dodaliśmy notatkę do użytkownika, zostanie ona zaktualizowana po określonym czasie.
- Notatkowator zapisuje teraz przy użytkowniku
   - notatkę (także pusty ciąg znaków "" jeśli żadnej notatki przy danym użytkowniku nie mamy
   - godzinę pobrania/zaktualizowania notatki

`❎ Pokazuj 𝗧𝘄𝗼𝗷𝗲 𝗼𝗯𝘀𝗲𝗿𝘄𝗼𝘄𝗮𝗻­𝗲 𝘁𝗮𝗴𝗶 w sidebarze po prawej`
- znowu działa!
- tagi przekierowano są teraz przez [Wykop Go!](https://github.com/wykopx/WykopX/wiki/WykopGo!/) np. https://go.wykopx.pl/heheszki

Funkcja `❎ Edytuj nagłówek tagu, aby przejść na inny tag lub wyszukać użytkownik­a`
- znowu działa!
- przechodzenie na #tagi oraz na profil @użytkownika dla sprawniejszej obsługi zostało przekierowane na [Wykop Go!](https://github.com/wykopx/WykopX/wiki/WykopGo!/) np. https://go.wykopx.pl/#heheszki albo https://go.wykopx.pl/@NadiaFrance


# Wykop Go!
2023-06-23 - www.wykopx.pl  oraz Wykop Go! (https://go.wykopx.pl) 

- Aktualizacja algorytmu Wykop Go! o obsługę przekierowań #tagów np. 
https://go.wykopx.pl/#heheszki
https://go.wykopx.pl/heheszki
https://www.wykopx.pl/heheszki
https://www.wykopx.pl/#heheszki

- Aktualizacja algorytmu Wykop Go! o obsługę przekierowań nazw @użytkowników np.:
https://go.wykopx.pl/@NadiaFrance
https://go.wykopx.pl/NadiaFrance
https://www.wykopx.pl/@NadiaFrance
https://www.wykopx.pl/NadiaFrance

- dodanie obsługi subdomen oraz domain redirect /x/ np. https://wykopx.pl/x/changelog oraz https://changelog.wykopx.pl 
- aktualizacja certyfikatu SSL 


# [2.13.4] 
2023-06-21 Wykop X  [wpis na mikroblogu](https://wykop.pl/wpis/71784891/wykop-x-2-13-4-czyli-aktualizacja-wykopwnowymstylu)

**`🔥🚯✔ Popraw błędny tekst 'komentarz użytkownika z czarnej listy'`**

Przy komentarzach, w których ktoś doda czarnolistowany tag, Wykop zwija ten komentarz i błędnie pokazuje informację, jakoby był to komentarz zablokowanego użytkownika, co nie jest prawdą:

![image](https://github.com/wykopx/WykopX/assets/123825950/fd648e54-fa54-4722-8a7b-0b8fdb68c656)

Nowa funkcja `🔥🚯✔ Popraw błędny tekst '𝗞𝗼𝗺𝗲𝗻𝘁𝗮𝗿𝘇 𝘂𝘇̇𝘆𝘁𝗸𝗼𝘄𝗻𝗶­𝗸𝗮 𝘇 𝗰𝘇𝗮𝗿𝗻𝗲𝗷 𝗹𝗶𝘀𝘁𝘆'` poprawia ten nieprawidłowy opis zmieniając go na poprawną informację, że komentarz mógł zostać zwinięty także ze względu na czarnolistowany tag:

![image](https://github.com/wykopx/WykopX/assets/123825950/c9210f9b-cdc3-4a10-8439-68513ca8d861)

***

Funkcja **`⛔ Usunięte komentarze`**
Komentarze, które zostały usunięte (albo przez moderatora, przez autora wpisu lub przez osobę, która napisała komentarz) mogą być teraz:
- pokazane normalnie (domyślnie)
- zwinięte
- całkowicie ukryte

Funkcja **`⛔ Usunięte komentarze - kolor`**
Komentarze, które zostały usunięte (albo przez moderatora, przez autora wpisu lub przez osobę, która napisała komentarz) mogą być teraz:
- wyszarzone (domyślnie)
- wyróżnione na czerwono


***

Jeśli natrafimy na usunięty komentarz użytkownika, którego faktycznie zablokowaliśmy, mamy teraz do wyboru:
🚯 Usunięte komentarze zablokowan­ych użytkownik­ów
- wyświetlić normalnie
- zwinąć go
- całkowicie ukryć

🚯 Usunięte komentarze zablokowan­ych użytkownik­ów - kolor 
- może być wyszarzony jak każdy usunięty komentarz
- wyróżniony na czerwono



Działanie powyższych funkcji wygląda przykładowo tak:

![image](https://github.com/wykopx/WykopX/assets/123825950/6f767d66-68a1-4ec8-9982-ff23873afa96)



***

# [2.13.1]
2023-06-21 Wykop X 

Aktualizacja Wykop X Blank (wersja z wszystkimi funkcjami domyślnie wyłączonymi) do wersji 2.13.1

***

Zmienione zostało wyświetlanie streszczeń generowanych przez bota [auto tl;dr](https://wykop.pl/ludzie/autotldr)
- przed komentarzem dodatkowa informacja, że jest to **Streszczenie artykułu wygenerowane za pomocą AI** 
- dodatkowy watermark w tle streszczenia z napisem "Generated by Artificial Intelligence"
- ukrycie tekstów typu "To najlepszy tl;dr, jaki mogłem zrobić, oryginał zmniejszony o 70% (jestem botem)"
- zmiana stylu streszczenia z pisanego kursywą na normalny tekst dla większego komfortu czytania
- usunięcie informacji o liczbie minusów w streszczeniu - wyświetlają sie tylko plusy

![image](https://github.com/wykopx/WykopX/assets/123825950/ebc41cd7-26f6-418e-8c7e-6e595e631815)

![image](https://github.com/wykopx/WykopX/assets/123825950/acffcf9c-1d57-4cc1-a9a0-3908b34d7766)



***


# [2.12.5]
2023-06-21 Wykop X 

Naprawienie błędu wyświetlającego statyczny obrazek poniżej animowanego gifa.
![image](https://github.com/wykopx/WykopX/assets/123825950/2ae5961f-219f-41f4-9a9a-548a1c2eb256)

Po 4 miesiącach Wykop naprawił w końcu błąd związany z GIF-ami, który istniał od połowy lutego:
https://github.com/wykopx/WykopX/issues/37

Ich naprawa spowodowała, że część kodu w stylu Wykop X Style jest już niepotrzebna i powodowała wyświetlenie zarówno animowanego gifa jak i jego statycznej wersji poniżej, więc w tej wersji została usunięta.

[Test wyświetlania GIF-a ](https://wykop.pl/wpis/71777937/test-hiperprzestrzeni-wykop-prosze-nie-plusowac)

***

# [2.12.4]
2023-06-18 Wykop X  [wpis na mikroblogu](https://wykop.pl/wpis/71736105/wykop-x-naprawienie-proporcji-skurczonych-obrazkow)

Domyślnie Wykop zmienia proporcje wysokich obrazków, skurczając je w wysokości i ucinając dolną część, którą trzeba kliknać, aby wyświetlić pełnyobrazek.
Wykop X ma od teraz dodatkowe opcje pozwalające na przywrócenie poprawnej proporcji wysokości do szerokości oraz usunięcie dolnej części zasłaniającej obrazek oraz kolejną opcję, która po włączeniu będzie wyświetlać pełny obrazek w maksymalnej, oryginalnej szerokości i wysokości ograniczonej jedynie wielkością okna przeglądarki.   
   
⭐ ✔ Napraw błąd skurczonej wysokości wysokich obrazków we wpisach i komentarza­ch   
⭐ ✔ Napraw błąd skurczonej wysokości - minimalna szerokość obrazka   
   
⭐ Wyświetl obrazek w pełnej wysokości i oryginalny­ch rozmiarach     
   

Przykład działania:

![ratio gif](https://github.com/wykopx/WykopX/assets/123825950/af8f5317-fa69-471a-8f81-8b280ca5e653)


***

# [2.12.4]
2023-06-17 Wykop XS [wpis na mikroblogu](https://wykop.pl/wpis/71731387/aktualizacja-dodatku-wykop-xs-wykopwnowymstylu-hej)
   
Naprawienie Wykop XS po majowych zmianach kodu HTML Wykopu.
Wykop XS znowu działa.

UWAGA! Jest to OSTATNIA lub jedna z ostatnich aktualizacji skryptu Wykop XS.

Nowe funkcjonalności nie będą już dodawane w skrypcie Wykop XS na rzecz powstającego osobnego rozszerzenia Wykop X, który docelowo zastąpi userscript Wykop XS.

Niemniej jednak Wykop XS jest nadal kompatybilny z Wykop X Style (CSS) oraz rozszerzeniem przeglądarki Wykop X.

***


# [2.11.21]
2023-04-25 [wpis na mikroblogu](https://wykop.pl/wpis/71135977/wykop-x-v-2-11-21-nowe-funkcje-pokaz-przycisk-funk)

Nowe funkcje:
- ⭐ Pokaż przycisk Ulubione
Funkcja dodająca przycisk Ulubionych w górnej belce nawigcyjnej.

Usunięte funkcje:
- Od niedawna Wykop dodał w końcu funkcję wyświetlania liczby w podpowiadanych tagach, zatem po dwóch miesiącach funkcja ta znika z Wykop X.

![image](https://user-images.githubusercontent.com/123825950/234282720-8aacf8f5-1c21-434e-9bd4-5e348f1126fc.png)


***

# [2.11.20] Pobieranie obrazków
2023-04-14 [wpis na mikroblogu](https://wykop.pl/wpis/71026839/wykop-x-wersja-2-11-20-od-dwoch-dni-mamy-nowy-ficz)

Od dwóch dni mamy nowy ficzer na wykopie - przycisk pobierz. O ile na kompie jest spoko, to na telefonie jest umiejscowiony w prawym górnym rogu i zawsze widoczny - może to trochę irytować i przeszkadzać. Na tablecie przycisk w ogóle jest niewidoczny, więc nie da się go użyć.

Na screenie - po lewej widok z komputera, pośrodku na komórce, po prawej - z włączonym Wykop X
(przycisk Pobierz wyświetla się jako półprzezroczysta ikona w lewym dolnym rogu).

![image](https://user-images.githubusercontent.com/123825950/234282680-00cb84f8-6b93-460f-8ea8-a1b75cf1abaf.png)

![image](https://github.com/wykopx/WykopX/assets/123825950/37722e5a-c43e-4103-9c89-ffa080f4034b)


Z dodatkiem Wykop X możesz dowolnie dostosować wygląd, położenie i ukrycie przycisku "Pobierz", zarówno na komórce, tablecie jak i komputerze.

⭐ Przycisk Pobierz - ikona i tekst przycisku "Pobierz"
- wyświetlaj ikonę i tekst
- wyświetlaj tylko ikonkę
- wyświetlaj tylko tekst "Pobierz"

⭐ Przycisk Pobierz - widoczność przycisku
- Wyświetlaj zawsze
- Wyświetl półprzezroczysty (przezroczystość: 80% / 50% / 20% / 5%)
- Przycisk ukryty

⭐ Przycisk Pobierz - ukryj lub pokaż przycisk
- pokaż po najechaniu kursorem na przycisk
- pokaż po najechaniu kursorem na obrazek
- pokaż po najechaniu kursorem na wpis

⭐ Przycisk Pobierz - położenie
- na obrazku (w dowolnym rogu)
- nad / pod obrazkiem
- po lewej / po prawej
- na środku

***


# [2.11.17]
2023-04-06 [wpis na mikroblogu](https://wykop.pl/wpis/70950081/dodatek-do-przegladarki-wykop-x-aktualizacja-2-11-)

Od dwóch dni użytkownicy narzekają na to, że "Wykop nie działa, nie można scrollować strony".

Winny temu jest przeglądarkowy bloker reklam (adBlock/uBlock itp), który blokuje okienko: "We value your privacy" z opcjami, do zaznaczenia lub odznaczenia akceptowanych zgód dotyczących prywatnośc (RODO/GDPR).

![image](https://user-images.githubusercontent.com/123825950/230394652-8fa1ced2-f4b4-4bea-a373-4fd5fb2391cb.png)

Niestety nie wystarczy okienka ukryć, co robią AdBlockery/uBlocki i inne narzędzia posiadające filtry do ukrywania okienek dotyczących cookies i akceptowania polityki prywatności na stronach.

Wykop podczas wyświetlenia tego okienka dodaje bowiem do całej strony "overflow: hidden", które w istocie blokuje możliwość scrollowania (a chodzi o to, żeby całe okienko wyświetliło się na całej szerokości okna bez pasków przewijania).

![image](https://user-images.githubusercontent.com/123825950/230394426-73096da1-287d-4a84-9885-f06fd29da7d5.png)

Nowa funkcja Wykop X `⭐ ✔ Napraw błąd zablokowan­ego scrollowan­ia strony`:

- ukrywa przycisk ⚙ 𝗣𝗿𝗶𝘃𝗮𝗰𝘆 𝘀𝗲𝘁𝘁𝗶𝗻𝗴𝘀 

![image](https://user-images.githubusercontent.com/123825950/230395344-a6538e19-5d1d-40aa-b5ac-11e43fd2a1ae.png)

- ukrywa okienko "We value your privacy" oraz backdrop zasłaniający całą stronę

- **przywraca możliwość scrollowania** na całej stronie 

Z dodatkiem Wykop X możesz korzystać z Wykopu bez akceptowania zgód na jakiekolwiek polityki prywatności.


***

Naprawienie błędu związanego z panelami powiadomień, które mają ustawioną różną szerokość (wyświetlało się białe tło)
![image](https://user-images.githubusercontent.com/123825950/230350815-48de3c0a-6236-40ed-b91e-f6add0b18d70.png)

![image](https://github.com/wykopx/WykopX/assets/123825950/2fad02b9-d0bb-4361-a969-f814fdf3f8c6.png)


***

***
Naprawienie błędu obrazków, które mają białą belkę z podpisem i czasem wyświetlają się z ustawioną wysokością 0px:

![image](https://user-images.githubusercontent.com/123825950/230380802-49b80c57-dbaa-447a-9dd5-e5a97ddd0f25.png)


***


Wyłączenie podświetlenia pod przyciskami "@wołania" i "#tagi" jeśli włączone są panele powiadomień

![image](https://user-images.githubusercontent.com/123825950/230352500-db7f66f4-b1ec-488d-b0c6-d64a3b5d7bda.png)


***

# [2.11.16]
2022-04-05



⭐ Obsługa trzeciego bota, [@ISSTrackerPL](https://wykop.pl/ludzie/ISSTrackerPL) wrzucającego informacje o przelotach ISS na mikrobloga.   
Poprzednie to @mirko_anonim na mikroblogu oraz @autotldr pod znaleziskami.   
   
Oprócz ukrycia wpisów każdego z botów z osobna oraz wyróżnieniu ich doszła nowa opcja.
   
- możliwość zwinięcia wpisów lub komentarzy dodanych przez boty:   
- aby rozwinąć ukryty wpis bota wystarczy go zaplusować:   
   
      
![image](https://user-images.githubusercontent.com/123825950/230226624-8ebdd169-8122-4df3-9342-76d25a3285a0.png)   
   
![image](https://user-images.githubusercontent.com/123825950/230226768-f3354ac1-5fe9-4562-8478-959d78ee159e.png)   
   
![image](https://user-images.githubusercontent.com/123825950/230227280-1811f289-af5e-4a0f-8cd6-38a68e7e99ad.png)   
   
Po zaplusowaniu:   
   
![image](https://user-images.githubusercontent.com/123825950/230227364-39ddddd1-2eef-4e3a-9035-1a044f56a3c2.png)   
   
![image](https://user-images.githubusercontent.com/123825950/230226451-09608518-f0d0-4074-838b-2688e221057d.png)   
   

Zmiany w opcjach:   
- `Zwiń ⛔ Komentarze usunięte (przez autora lub moderację)`   
- `Znalezisko: Zwiń zminusowane przez Ciebie komentarze`     
   

Zwinięte komentarze (usunięte lub zaminusowane przez Ciebie):   
- zajmują teraz mniej miejsca   
- obok avatara i nazwy uzytkownika zwiniętego komentarza pojawia się napis **(komentarz zminusowany)** lub **(komentarz usunięty)**   
Do tej pory zwinięte komentarze nie informowały w jasny sposób dlaczego są zwinięte.   

  
![image](https://user-images.githubusercontent.com/123825950/230199777-77938355-fe36-4f3a-8561-db90997bc195.png)

***

Dopracowana funkcja `Wyłącz animacje i efekty zanikania`:     
- usunięte są teraz **wszystkie** animacje na wykopie, zarówno domyślne animacje wykopu jak i animacje dodane przez Wykop X   
- z wyjątkiem funkcji `Dodaj animację plusowania i minusowania`     
    
***
   
Poprawki ukrywania / wyróżniania treści umieszczanych przez boty:      
   
- poprawione wykrywanie wpisów @mirko_anonim (dla wyrózniania i ukrywania)     
- możliwość ustawienia:      
"Wpisy anonimowe: Wyróżniaj"    
oraz jednocześnie:    
"Wpisy anonimowe niskiej jakości: wyświetlaj normalnie (domyślnie)"   
(wyróznia tylko wpisy anonimowe z #mirkoanonim, ale nie z #biedanonim)   
   
***   
   
Poprawki czarnolistowania użytkowników   
- wpisów zablokowanych @użytkowników wyświetlających się w prawym sidebarze w aktywnych i gorących wpisach w sidebarze po prawej   
- po przejściu na URL (permalink) wpisu użytkownika, który jest zbanowany, wpis teraz będzie się wyświetlał (do tej pory wyświetlała się pusta strona)   
- po przejściu na profil zablokowanego użytkownika widzimy wszystkie jego wpisy (ale nadal nie komentarze)   
   
   
*** 



***
    
# [2.11.14] Bot @[autotldr](https://wykop.pl/ludzie/autotldr)
2023-04-04  [[wpis na mirko](https://wykop.pl/wpis/70927421/tl-dr-bot-autotldr-wyroznianie-streszczen-tl-dr)]

Obsługa komentarzy ze streszczeniami TL;DR bota @[autotldr](https://wykop.pl/ludzie/autotldr)   
można więc:   
⭐ wyróżnić streszczenia @[autotldr](https://wykop.pl/ludzie/autotldr) żeby były widoczne wyraźniej niż reszta komentarzy pod wpisem   
⭐ ustawić, żeby streszczenie @[autotldr](https://wykop.pl/ludzie/autotldr) było wyświetlane zawsze jako pierwszy komentarz pod znaleziskiem   
(niezależnie od wybranej opcjo sortowania "Najnowsze"/"Najlepsze"/"Najstarsze")   

Alternatywnie, jesli ktoś nie chce korzystać z generowanych TL;DR można:   
⭐całkowicie wyłączyć wyświetlanie komentarzy @[autotldr](https://wykop.pl/ludzie/autotldr) pod znaleziskami   
⭐ ustawić, żeby streszczenia były wyświetlane zawsze na końcu jako ostatni komentarz   


![image](https://user-images.githubusercontent.com/123825950/229749025-3705bba9-daf4-4082-8bf4-36b3dcb81739.png)

![image](https://user-images.githubusercontent.com/123825950/229749062-af9d2115-6780-449d-8db7-a34f3c72315d.png)

***

Wpisy linkujące do YouTube są teraz łatwiejsze do zauważenia poprzez ikonkę YouTube obok linku:
![image](https://user-images.githubusercontent.com/123825950/229749462-cff17f56-9969-4fd6-aeec-891bab14fe90.png)

Działa także przy linkach, które opisane są tekstem, a także linkujące nie tylko do filmików ale też np. do kanałów:
![image](https://user-images.githubusercontent.com/123825950/229749807-8349a070-b76c-4568-a8a3-d2b91e210cb6.png)






# [2.11.13] Lenny Face
2023-03-31   
   
Zmiany okienku wybierania Lenny Face. Nowe funkcje:
  
⭐ ( ͡° ͜ʖ ͡°) Okienko wyboru LennyFace - kolorystyka: "Białek" / "Czarnek"     
⭐ ( ͡° ͜ʖ ͡°) Okienko wyboru LennyFace WykopX - odblokowuje możliwość zmian nastepujących opcji:     
⭐ LennyFace pisany tą samą czcionką co tekst   
⭐ ( ͡° ͜ʖ ͡°) Okienko wyboru LennyFace nad edytorem    
⭐ ( ͡° ͜ʖ ͡°) Rozmiar LennyFace   
⭐ ( ͡° ͜ʖ ͡°) Wysokość okienka wyboru LennyFace   
⭐ ( ͡° ͜ʖ ͡°) Liczba LennyFace w jednym rzędzie     
   
⭐ Nie ukrywaj treści w edytorze podczas wybierania LennyFace   
(Wykop z jakiegos powodu ukrywa cały tekst wpisywanego komentarza gdy otwieramy okno LennyFace. Domyślnie tego nie widać, bo okiekno Lenny Face zakrywa edytor, ale jeśli przeniesiesz go nad edytor, widać, że tekst znika. Po co? Nie mam pojęcia)
 
Fixed GitHub issues:   
https://github.com/wykopx/WykopX/issues/16   
https://github.com/wykopx/WykopX/issues/101   

![image](https://user-images.githubusercontent.com/123825950/229124978-50e961f3-282f-4c32-9c7f-7a7c73442dd9.png)
   
   
![image](https://user-images.githubusercontent.com/123825950/229123441-3764360d-6be4-4ec0-b94a-d625b0174336.png)
   
   
***

# [2.11.11] Bot @mirko_anonim
2023-03-30

Nowe funkcje:   
⭐ wyróżnianie wpisów anonimowych z tagu #[mirkoanonim](https://wykop.pl/tag/mirkoanonim)   
⭐ całkowite ukrywanie z mikrobloga anonimowych wpisów   
⭐ wyróżnianie albo ukrywanie wpisów anonimowych niskiej jakości (#[biedanonim](https://wykop.pl/tag/biedanonim))   
⭐ wyróźnianie albo ukrywanie KOMENTARZY napisanych przez @[mirko_anonim](https://wykop.pl/ludzie/mirko_anonim)   

Możemy więc np. wyróżnić wpisy z #[mirkoanonim](https://wykop.pl/tag/mirkoanonim), ale ukryć wpisy z #[biedanonim](https://wykop.pl/tag/biedanonim). Jeśli nie interesują nas anonimowe komentarze pod wpisami, również można je wyłączyć.   
   
Mam nadzieję, że bot mirko_anonim będzie prężnie rósł i zyska popularność taką jak @[AnonimoweMirkoWyznania](https://wykop.pl/ludzie/AnonimoweMirkoWyznania)
   
![image](https://user-images.githubusercontent.com/123825950/228867042-f607be91-ec82-44f5-9268-bc776b5bea53.png)   
   

Wpis na mikroblogu:   
https://wykop.pl/wpis/70870647/wykop-x-wersja-2-11-12-osluga-anonimowych-wpisow   
   

***
# [2.11.10] 
2023-03-29

⭐ Ukryj przycisk ⚙ 𝗣𝗿𝗶𝘃𝗮𝗰𝘆 𝘀𝗲𝘁𝘁𝗶𝗻𝗴𝘀


***
# [2.11.6] Panele powiadomień
2023-03-26

Poprawki:
- poprawione ukrywanie domyślnych kategorii na podstronach wykopu

40 nowych opcji dotyczących zmiany layoutu i wprowadzających sprawniejsze korzystanie z powiadomień z obserwowanych tagów i powiadomień o tym, że ktoś woła Cię w komentarzu/wpisie/znalezisku.

Przede wszystkim: 
- wyświetlanie powiadomień z #tagów i z @wołań ("Moje powiadomienia")
jako zawsze widoczne panele z boku strony (po lewej lub po prawej, do wyboru).
- lista powiadomień z tagów i lista powiadomień z wołaniami mogą być teraz widoczne cały czas w formie sidebarów
- sidebary z powiadomieniami można umieścić po lewej lub po prawej stronie
- sidebary z powiadomieniami mogą zajmować całą wysokość ekranu lub być "pod belką nawigacyjną"

![image](https://user-images.githubusercontent.com/123825950/228871059-96b1669b-3581-4c60-9521-ea26f159652e.png)

![image](https://user-images.githubusercontent.com/123825950/228871129-25046956-3290-4305-975d-1171cb918859.png)

![image](https://user-images.githubusercontent.com/123825950/228871195-721a8680-ab1e-4b05-ac8f-22359814cea1.png)

![image](https://user-images.githubusercontent.com/123825950/228871285-bf0b32d8-4f9c-4de7-b4c0-5e97895e79f0.png)
![image](https://user-images.githubusercontent.com/123825950/228871486-9855217b-c36c-48fe-902f-b33c4de3e05d.png)





![image](https://user-images.githubusercontent.com/123825950/228868916-1fc2a40a-0a5d-4c0c-bd29-91a7df3e1d21.png)

![image](https://user-images.githubusercontent.com/123825950/228869283-1b7c8d84-83b1-48d1-963a-84c07beed2a4.png)

![image](https://user-images.githubusercontent.com/123825950/228869818-1d6d919f-1d1a-4f18-b7dd-e95b64ca98dd.png)

![image](https://user-images.githubusercontent.com/123825950/228870731-b7b545b4-c4d9-4130-b45b-c1778f9dd9e2.png)




***


# [2.10.15]   
2023-03-23   

Uporządkowanie kilkudziesięciu nowych funkcji z ostatnich kilku wersji i umieszczenie ich w odpowiednich Sekcjach tematycznych

Dodanie nowej sekcji "Komentarze" z opcjami dotyczącymi komentarzy zarówno na Mikroblogu jak i pod Wpisami.

![image](https://user-images.githubusercontent.com/123825950/227188874-f723fcc4-78a2-46f6-9e5f-d30f5a162c3e.png)

Opcje dotyczące komentarzy wyłącznie na Mikroblogu znajdują się nadal w Sekcji "Mikroblog", na przykład
"Ukryj listę plusującyc­h wpis/komentarz" oraz "Dwa najlepsze komentarze"

![image](https://user-images.githubusercontent.com/123825950/227189327-42023784-2e05-45f7-92be-66a1dee230fd.png)




# [2.10.14] Belka nawigacyjna
2023-03-22 [[info wykop](https://wykop.pl/wpis/70788751/14-nowych-opcji-w-wykop-x-aktualizacja-do-wersji-w)]


![przezroczysta7](https://user-images.githubusercontent.com/123825950/227188600-6282bbc9-a9a7-4391-b635-62058490f4e0.gif)


14 nowych opcji do zmiany wyglądu górnej belki nawigacyjnej:
między innymi 
- możliwość ustawienia przezroczystości belki
- efekt półprzezroczystości "Acrylic" / "Aero" na belce (rozmyte elementy pod belką) 
- pełna zmiana kolorystyki belki, napisów oraz przycisków
- jeśli nie zmieniliśmy koloru logotypu Wykopu, zmieni on kolor na taki sam jak kolory napisów/przycisków
- osobne ustawienia kolorów dla trybu dziennego i nocnego

- zmiany w domyślnej skórce Wykop X

![image](https://user-images.githubusercontent.com/123825950/226902446-e4ec7b91-cb67-4acf-9039-e98ac3dcf677.png)



# [2.10.13] Własne kolory
2023-03-20


Kolory wybierane przez użytkownika

![image](https://user-images.githubusercontent.com/123825950/226303585-6b312e02-244e-49b6-8664-2e363ff35203.png)

- możliwość zdefiniowania osobno kolorów dla skórki nocnej i dziennej
- zmiana domyślnego koloru odnośników do stron na wykopie na niebieski
- zmiana domyślnego koloru odnośników zewnętrznych na czarny (w trybie dziennym) i biały (w trybie nocnym)

Naprawienie błędów 
- odnośniki do stron na wykopie w trybie dziennym były niewidoczne (miały biały kolor)
- ustawione ręcznie kolory nie zmieniały kolorów na wykopie (nie działały)

###

# [2.10.11] Obserwowane tagi  
2023-03-08

Dodanie do panelu "𝗧𝘄𝗼𝗷𝗲 𝗼𝗯𝘀𝗲𝗿𝘄𝗼𝘄𝗮𝗻­𝗲 𝘁𝗮𝗴𝗶" pola, w którym można wpisać:
- dowolny tag, aby przejść od razu na stronę mikrobloga tagu  np. :

![image](https://user-images.githubusercontent.com/123825950/223708695-ce4e2d71-dadd-4df3-a922-1c8479b48cdb.png)

- nazwę dowolnego użytkownika, aby przejść na jego profil np.
@NadiaFrance

![image](https://user-images.githubusercontent.com/123825950/223708769-82859f28-543f-4a1f-8f0a-7994a51b2c54.png)


- tag orag nazwę użytkownika, aby wyszukać wpisy konkretnego użytkownika w konkretnym tagu np.:
@NadiaFrance #francja

![image](https://user-images.githubusercontent.com/123825950/223708846-27d38b79-bab1-44bf-a3a2-53956d5904cd.png)

*** 

Funkcja `💻❎⭐ Sortuj "𝗧𝘄𝗼𝗷𝗲 𝗼𝗯𝘀𝗲𝗿𝘄𝗼𝘄𝗮𝗻­𝗲 𝘁𝗮𝗴𝗶" alfabetycz­nie` [[Request #98](https://github.com/wykopx/WykopX/issues/98)]

![image](https://user-images.githubusercontent.com/123825950/223707890-2ba192df-2989-4a3e-9b57-39492caf5b23.png)

![image](https://user-images.githubusercontent.com/123825950/223708049-38b08264-75f6-4e8b-b3ab-9107ba8c98e1.png)



***

# [2.10.9]   
2023-03-05

Nowe funkcje:   
Funkcja `🌘❎ Pokaż przycisk "Tryb nocny" na górnej belce`   
Funkcja `🌘 Przycisk "Tryb nocny" w Menu kategorii`   
Funkcja `✔ Odległość Menu kategorii od krawędzi`   
Funkcja `Minimalist­yczne Menu kategorii po zminimaliz­owaniu przyciskie­m ☰`   
Funkcja `Minimalist­yczne Menu kategorii - położenie`   
Funkcja `💻 Menu kategorii: położenie`   
Funkcja `Wysokość górnej Belki`   
Funkcja `Komentarze usunięte (przez autora lub moderację)`

***
![image](https://user-images.githubusercontent.com/123825950/222957635-1bb8d7ce-cd83-42a4-8877-a3c7599a6a06.png)

***

Funkcja `🌘❎ Pokaż przycisk "Tryb nocny" na górnej belce`
   
Funkcja `🌘 Przycisk "Tryb nocny" w Menu kategorii`
- na dole   
- na górze   
- nie pokazuj przycisku Tryb nocny   
   
![image](https://user-images.githubusercontent.com/123825950/222955578-40b298b5-eb62-462f-bc97-31e1e290036f.png)
   
***

Funkcja `✔ Odległość Menu kategorii od krawędzi`

![image](https://user-images.githubusercontent.com/123825950/222955815-e852060c-410a-4979-ac54-7daa2c1c445d.png)
![image](https://user-images.githubusercontent.com/123825950/222955816-cc154325-9782-4800-bd4d-09f78587a473.png)
![image](https://user-images.githubusercontent.com/123825950/222956025-de752c3f-187b-40a2-ae66-16f17f8202ee.png)
![image](https://user-images.githubusercontent.com/123825950/222956185-6be6fce8-6f60-4dae-957a-5fac92bc2e08.png)

   
![image](https://user-images.githubusercontent.com/123825950/222955920-db72a7c8-4088-42e2-8aca-5d6cbc47dc47.png)

***
MINIMALISTYCZNE MENU KATEGORII:

Funkcja `Minimalist­yczne Menu kategorii po zminimaliz­owaniu przyciskie­m ☰`

Funkcja `Minimalist­yczne Menu kategorii - położenie`
- na górze
- na środku strony
- na dole

![image](https://user-images.githubusercontent.com/123825950/222956233-55a40eb3-9f59-4a67-9d36-54e9de65378b.png)



Funkcja `💻 Menu kategorii: położenie`
- po lewej (domyślnie)
- po prawej

![image](https://user-images.githubusercontent.com/123825950/222956250-7dd3b011-070e-49ae-b244-930bd9b50e0f.png)



Funkcja `Wysokość górnej Belki`
![image](https://user-images.githubusercontent.com/123825950/222956450-68298605-926e-4443-ac41-2b66d7ffbef5.png)
   
![image](https://user-images.githubusercontent.com/123825950/222956268-5c4e6a37-b591-48d1-88af-c6f813a3c114.png)
   
***   
   
Komentarze usunięte (przez autora lub moderację)
- pokazuj wyszarzone (domyślnie)
- zwiń usunięte komentarze (wyświetla tylko nick)
- nie pokazuj usuniętych komentarzy


![image](https://user-images.githubusercontent.com/123825950/222957218-ec461cf7-a747-4468-914e-f6c84f8f6986.png)

![image](https://user-images.githubusercontent.com/123825950/222957254-c7adad8a-61e6-4fde-b89d-daaae7cc3db9.png)



***


# [2.10.6]   
2023-03-03


Funkcja `💻❎ Pokazuj "𝗧𝘄𝗼𝗷𝗲 𝗼𝗯𝘀𝗲𝗿𝘄𝗼𝘄𝗮𝗻­𝗲 𝘁𝗮𝗴𝗶" w sidebarze po prawej`   
Funkcja `💻❎ "𝗧𝘄𝗼𝗷𝗲 𝗼𝗯𝘀𝗲𝗿𝘄𝗼𝘄𝗮𝗻­𝗲 𝘁𝗮𝗴𝗶" - odświeżaj listę co [X] h`   
Funkcja `⭐💻 Szerokość lewego menu na PC`   
Funkcja `⭐📱 Szerokość lewego menu na telefonie`   
Funkcja `📱✔ Napraw wysuwanie lewego menu na telefonie`   
Funkcja `🌞 Skórka (tryb dzienny)`   
Funkcja `🌘 Tryb nocny: Super Black dla ekranów AMOLED 🔋`   
Funkcja `⚫ Wyświetlaj ciemną stronę 404`   
Funkcja `👤 Przezroczyste tło w domyślnych avatarach`   


![image](https://user-images.githubusercontent.com/123825950/222729653-65657ad0-7682-41f0-b11c-c361c56e1ff8.png)

![image](https://user-images.githubusercontent.com/123825950/222729373-ec7bddc4-d927-4922-9cff-64be3003ecec.png)
   
Obserwowane tagi są pobierane i aktualizowane co jakiś czas.   
Możesz zmienić częstotliwość pobierania odświezonej listy z serwera Wykopu   
wybierając interwał czasowy:     
- maksymalnie co 30 minut  
- minimalnie co 24 godziny
   
![image](https://user-images.githubusercontent.com/123825950/222737213-250fd9e9-355f-4469-bc7c-29ba6ba30042.png)   
   


# [2.10.4] Tryb AMOLED Black
2023-03-01 - aktualizacja Wykop.pl    
_wprowadzono liczbę powiadomień i wyświetlanie wszystkich powiadomień w menu pod przyciskami_   
***

Funkcja `🌙 Super AMOLED Black 🔋`     
Funkcja `🌙 Wyświetlaj ciemną stronę 404`    
Funkcja `Znaleziska­: Miniaturki obrazków - po lewej stronie (Wykop 1.0)`      

***

**Funkcja `🌙 Super AMOLED Black 🔋`** [[Pomysł 89](https://github.com/wykopx/WykopX/issues/89)]`     
   
   
Zamienia Tryb nocny na tryb Super Black dla ekranów AMOLED (oszczędzanie baterii przez całkowicie czarny kolor)   i bardzo ciemnych pomieszczeń.
Wykop zamiast szaro-brązowy jest teraz całkowicie czarny (kolory **rgb(0, 0, 0)**  czyli **#000000**)
   
![image](https://user-images.githubusercontent.com/123825950/222324955-773e7abe-9036-4758-addd-7f28a83b2e81.png)
   


***
   
**Funkcja `🌙 Wyświetlaj ciemną stronę 404`** [[Pomysł #84](https://github.com/wykopx/WykopX/issues/84)]
   
Trafiłem dzisiaj przypadkiem na komentarz z 29 stycznia, w którym użytkownik [Catharsis](https://wykop.pl/ludzie/Catharsis) prosi twórcę stylu wykopthebeststyle, żeby w swojej skórce zrobił także ciemną stronę 404. No ale nie zrobił do tej pory.       
   
![image](https://user-images.githubusercontent.com/123825950/222272119-443b4ab6-a338-442d-84de-3f0f71c06560.png)      
   
A szkoda, bo to bardzo słuszna sugestia, przy przeglądaniu strony w trybie nocnym przejście na błędną stronę 404 daje bardzo duże światło z ekranu.
   
Dlatego też w kilka chwil dodałem funkcję:   
`🌙 Wyświetlaj ciemną stronę 404`   
   

Trudne to nie było, jedna linijka kodu:   
```
body:not(:has(> section.default-layout)) { background-color: black!important; }
```
   
Sterowanie przyciskiem w konfiguracji Wykop X:      
![image](https://user-images.githubusercontent.com/123825950/222322418-79613775-df20-4f86-a269-53beacefb726.png)
      
         
      
![image](https://user-images.githubusercontent.com/123825950/222323426-a4cd0363-19d3-4245-8745-3314c63cbc02.png)   
         
         
![image](https://user-images.githubusercontent.com/123825950/222323358-9d239d83-f7d9-48d4-a908-dd4dacc8d28a.png)
      
      
      
***
         
**Znaleziska­: Miniaturki obrazków**  
**- po lewej stronie (Wykop 1.0)**   
      
    
Wraca jedna z pierwszych funkcji Wykop X, która była dostępna pod koniec stycznia, ale musiała zostać usunięta.   
Teraz zrobiona już z dużą dokładnością całkowicie zmienia strukturę wszystkich elementów wyświetlanego znaleziska na stronie głównej.   
Wydawałoby się, że co to za problem, przenieść obrazek z jednej strony na drugą.    

Okazuje się, że żeby zrobić to jak należy, potrzeba było 337 linijek kodu i dwóch dni roboty, żeby poskładać to tak jak powinno to zostać zrobione.
Dzięki temu będę mógł swobodnie dodawać kolejne modyfikacje wyglądu znalezisk.

Co ciekawe elementy HTML znaleziska są usuwane, a wczytywane sę inne, zmieniając położenie jeśli zmienimy szerokośc strony (na węższą tak jak na komórce) - więc na komórce struktura poszczególnych elementów jest znacząco różna co jeszcze utrudniło sprawę.


Ale udało się.    

![image](https://user-images.githubusercontent.com/123825950/222330084-44145f5d-2680-4166-bdb7-cf3fb64936b2.png)

![image](https://user-images.githubusercontent.com/123825950/222330471-2d178e9d-5435-4eb3-982c-2a7acf9ec64d.png)
   
![image](https://user-images.githubusercontent.com/123825950/222330972-75c2260c-b255-4b4b-8912-b01c83eef4ca.png)



![image](https://user-images.githubusercontent.com/123825950/222330007-be44f470-3104-480c-8526-a65eb83ba3e0.png)



***   
Naprawienie błędu wyświetlającego oprócz animowanego gifa także wersję statyczną [[Issue #37](https://github.com/wykopx/WykopX/issues/37)]
    
![image](https://user-images.githubusercontent.com/123825950/222321304-d02c43d8-4cb7-4e7e-b572-13bf99cd6d49.png)
   
***
Naprawienie pokazywania / ukrywania przycisków do pobierania obrazków i otwierania w nowym oknie   
   
![image](https://user-images.githubusercontent.com/123825950/222280323-3a4bf15e-7e0b-4743-bdb5-b3632a61d8df.png)



# [2.10.3]    

Naprawienie białego tła pod białym napisem loginu użytkownika, gdy otwarte jest menu.   

![image](https://user-images.githubusercontent.com/123825950/221724878-12004286-8829-4756-8977-f68570d50f58.png)
![image](https://user-images.githubusercontent.com/123825950/221725235-f50b24ab-c9d8-4b9d-baf1-6e0163c98b01.png)
![image](https://user-images.githubusercontent.com/123825950/221725124-ebc2278d-d950-4884-9a8c-80bf988d757d.png)
![image](https://user-images.githubusercontent.com/123825950/221725170-858db62b-bafe-4102-a689-fe334a14499f.png)



# [2.10.2] Zminusowane komentarze
Funkcja `⭐ Ukryj zminusowan­e komentarze w znaleziska­ch`

Wariacja funkcji znanej ze starego wykopu - po zaminusowaniu komentarza jest on ukrywany (zwijany) i wyszarzony.
[[Reqest 36](https://github.com/wykopx/WykopX/issues/36)]

![ukry zminusowane komentarze](https://user-images.githubusercontent.com/123825950/221558587-2544e8bc-c77e-4a93-8f6d-441908780aa7.gif)



***

# [2.10.0]
2023-02-27 Wykop X 

Panel konfiguracji Wykop X

**Nowy wygląd panelu konfiguracyjnego Wykop X w Stylusie**
     
- lepszy, ładniejszy wygląd  
- wyłączone opcje są wyszarzone   
- okno konfiguracyjne może być teraz szerokie na 600-800 pikseli, dzięki czemu wszystkie opisy mieszczą się w jednej lini!   
- okno konfiguracyjne na Androidzie (w Kiwi Browser) jest rozszerzone na pełną szerokość okna telefonu   
- przycisk "X" do zamykania okienka jest większy i łatwiejszy do dotknięcia na ekranie dotykowym   

![image](https://user-images.githubusercontent.com/123825950/221480635-c9133cc4-a588-4316-9e44-96c83c7d080c.png)


Zmienia się tez nieznacznie "legenda" ikonek    
- 📱 oznacza, że ta funkcja **działa tylko na telefonie** (wąski ekran)
- 💻 oznacza, że ta funkcja **działa tylko na komputerze** (szeroki ekran)
- jeśli brak przy nazwie funkcji ikonek 💻 albo 📱 - oznacza, że ta funkcja działa z**arówno na komputerze** jak i na **telefonie z Androidem**
- ❎ oznacza, że ta funkcja wymaga zainstalowanego skryptu [Wykop XS (na greasemonkey)](https://greasyfork.org/pl/scripts/458860-wykop-xs)   
   
Pozostałe ikonki nie mają szczególnych znaczeń, są tylko dla urozmaicenia wyglądu nazw funkcji.

Dodatkowe segmenty do segregowania opcji w panelu konfiguracyjnym.   
⭐ ANONIMIZAC­JA   
⛔ USUWANIE REKLAM (AdBlock)
✔ NAPRAWIANI­E BŁĘDÓW WYKOPU
MENU BOCZNE PO LEWEJ STRONIE [▍   ]     
KATEGORIE W MENU BOCZNYM [☰   ]    
KATEGORIE DOMYŚLNE [☰   ]     
STRONA ZNALEZISKA    
[   ▐] SIDEBAR PO PRAWEJ    
WYRÓŻNIANI­AJ UŻYTKOWNIK­ÓW   
CZARNE LISTY - BLOKUJ UŻYTKOWNIK­ÓW   
CZARNE LISTY - BLOKUJ #TAGI   
CZARNE LISTY - BLOKUJ ZNALEZISKA Z DOMEN   



![2 10 0](https://user-images.githubusercontent.com/123825950/221483815-44d9cd1c-4a09-42bc-aec7-e77053bb5990.png)


***  
   



# [2.9.5] Ukryj Sidebar
2023-02-26   
Funkcja `💻 Ukryj cały Sidebar po prawej`


***

Funkcja `⭐ Szerokośc lewego menu [px]`   
   
Możesz ustawić szerokość lewego menu z kategoriami w zakresie 
od 0 px (menu całkowicie ukryte) do 900 px szerokości.   
Wartośc domyślna Wykopu to **250px;**   
   
Przydatne szczególnie, jeśli skorzystamy ze zmiany opcji `🆎 Zmień rozmiar tekstu` na dużo mniejszy lub dużo większy od standardowego.   
   
![image](https://user-images.githubusercontent.com/123825950/221424153-cda2c65e-1740-4c31-8ed9-5c3eab1b7395.png)  

  
![image](https://user-images.githubusercontent.com/123825950/221424145-be52c7d9-fd6f-4183-ba2b-e56b13757b3a.png)


***

Naprawienie błędu wykopu:   
- Funkcja `⭐ Ukrywaj zduplikowane alerty np. "Wystąpił błąd"` [[Issue #64](https://github.com/wykopx/WykopX/issues/64)] 

![image](https://user-images.githubusercontent.com/123825950/221420509-865f9a9b-6060-4d4b-a5e2-6233eefb8538.png)

***

Naprawienie błędu wykopu:   
- **Alert "Pojawiły się nowe treści" blokuje tekst poniżej na całej szerokości wpisu** [[Issue #59](https://github.com/wykopx/WykopX/issues/59)]   

https://github.com/wykopx/WykopX/issues/59

![image](https://user-images.githubusercontent.com/123825950/221416950-bce327d0-b346-4009-9426-971a1a59cfb0.png)


***

# [1.1.1] Blokowanie reklam 
   
Aktualizacja dodatku:   
    
**Wykop X - blokowanie reklam (AdBlock / uBlock)**   do wersji 1.1.1
https://userstyles.world/style/8220/x-blokowanie-reklam    

- `⭐ Usuń reklamy`   
- `⭐ Ukryj znaleziska "Wykop Poleca"`   
- `⭐ Ukryj znaleziska "Wykop Sponsorowa­ny"`   

![image](https://user-images.githubusercontent.com/123825950/221407655-a1474507-bd34-438f-a4ad-fda2bc88aa3b.png)

***

# [2.9.3] Rozmiar tekstu 
2023-02-26   

Funkcja `🆎 Zmień rozmiar tekstu` została napisana całkowicie na nowo
- po ustawieniu własnego rozmiaru czcionek zmieniają się wszystkie treści na wykopie (teksty wpisów, komentarzy, tytuły znalezisk, loginy, przyciski etc.)
- w tej wersji około tylko 5% elementów (np. liczba plusów) nie zmienia swojej wielkości - zostanie to poprawione w przyszłych aktualizacjach

Masz możliwośc wyboru 12 różnych rozmiarów - od najmniejszego do ogromnego. Przy nazwie wielkości podana jest podstawowa wielkość fontu, która stosowana jest do większości elementów. Elementy z mniejszym/większym fontem zostaną automatycznie przeskalowane bazując na ustawieniu podstawowej wielkości.

![image](https://user-images.githubusercontent.com/123825950/221410711-7ca82247-582d-4263-8c63-0c82d28069a5.png)

Przykłady:

Domyślna wielkość Wykop 2.0 to 16px:

![image](https://user-images.githubusercontent.com/123825950/221410862-48969e10-28bc-4c57-9612-2c1a8a5bf9ad.png)

Przy ustawieniu `19px - duży`:   

![image](https://user-images.githubusercontent.com/123825950/221410837-23769022-9d69-4584-b8fc-9ef080f25b7e.png)

Przy ustawieniu `12px - mały`:   

![image](https://user-images.githubusercontent.com/123825950/221410926-810d7c99-66a0-404d-a62f-34c090f04b9c.png)


***

Funkcja `⭐ Mikroblog: treść wpisów i komentarzy wyjustowan­a ☰` [[Req. #62](https://github.com/wykopx/WykopX/issues/62)]  
   
![image](https://user-images.githubusercontent.com/123825950/221410075-0ca0ab11-c32e-4ce0-b860-b0dd08958dd1.png)
   


***

# [2.9.2] Anonimizacja 
2023-02-25      
Funkcja `⭐ Zmień nazwę Twojego loginu`

Kolejny sposób na anonimizację. Jeśli chcesz całkowicie ukryć Twoją nazwę użytkownika, możesz wpisać dowolne słowo/nick.
Wszystkie wystąpienia Twojego nicku (np. w Twoich wpisach, komentarzach, a także jeśli ktoś Ciebie zawoła) będą wyświetlać nową nazwę zamiast Twojego prawdziwego loginu


Żeby ta funkcja działała poprawnie, musisz wpisać swój prawdziwy login w pole: "Wpisz Twój login"

Przykładowo, w pole `Zmień nazwę Twojego loginu` wpisałem nazwę nicku **SEBA XD**, po czym mój wpis oraz wołania mojego nicku, a także wyświetlany nick w prawym górnym rogu koło avatara zostały zamienione na **SEBA XD**   

Zauważ, że w zmienionym loginie możesz uzyć spacji podczas gdy loginy na Wykopie nie mogą ich mieć w nazwie.

![image](https://user-images.githubusercontent.com/123825950/221410373-f2e7b88a-0ba6-4a47-ac06-f440ac3331d3.png)

***

# [2.9.1] Wykop Poleca  
2023-02-25   
Funkcja `⭐ Ukryj znaleziska "Wykop Poleca"`


***

# [2.9.0] Wyszukiwanie #tagów
2023-02-24   
     
**Funkcja** `⭐ Edytuj nagłówek tagu, aby przejść na inny ❎`   
Znana ze starego wykopu funkcja pozwalająca na **przejście na dowolny #tag po wpisaniu go w belkę** 
- wpisz **#heheszki** lub po prostu **heheszki** - aby przejść na stronę mikrobloga z danym tagiem
- wpisz **@NadiaFrance** - aby przejść na profil wybranego użytkownika
- aby wyszukać wszystkie wpisy i znaleziska konkretnej osoby w danym tagu wpisz:
  - **#francja @NadiaFrance** 
  - **@NadiaFrance #francja**
  - **francja @NadiaFrance**
  - **@NadiaFrance francja**

![image](https://user-images.githubusercontent.com/123825950/221101199-1eb3b31a-0552-4490-81a3-dc24751d3b05.png)
   
![image](https://user-images.githubusercontent.com/123825950/221101064-6b9f67fd-0ef5-463b-a6c3-8d4c286097b4.png)

Uwaga. ❎ Do działania tej funkcji niezbędny jest skrypt [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS)  
Ze względu na [ułomność Firefoxa](https://github.com/wykopx/WykopX/wiki/%F0%9F%9A%AB-Problemy:-Mozilla-Firefox#uwaga---bardzo-wa%C5%BCne) ta funkcja (tak jak wiele innych) nie działa w tej przeglądarce. 
   
***   
   
   
[InfiniteScroll](https://github.com/wykopx/WykopX/wiki/Extra#infinitescroll) znowu działa:   
Funkcja `🔥 Wyłącz paginację komentarzy (wszystkie na jednej stronie) ❎`   
   
Jeśli wpis ma ponad 50 komentarzy, Wykop tworzy paginację i rozdziela na poszczególne strony.   
Funkcja ta wczytuje wszystkie komentarze z kolejnych podstron i dodaje je na jednej stronie pod wpisem od razu po wejściu.   

***

# [2.8.6]

Naprawienie błędu Wykopu w przypadku użycia tagu z wielką literą np. #Heheszki lub #COVID ❎   
   
Szczegóły błędu: https://github.com/wykopx/WykopX/issues/21
   
Jeśli natkniesz się na wpis/komentarz, w którym ktoś użył wielkiej litery, lub wpiszesz ręcznie tag z wielkiej litery - Wykop przekieruje Cię do strony tagu, na której będą treści z tagu z wielką literą - najczęściej są to puste strony, np.    
https://wykop.pl/tag/WYKOP/wpisy/     


Wykop X domyślnie naprawia ten błąd i nawet jeśli klikniesz w tag #WYKOP zostaniesz przeniesiony na  
https://wykop.pl/tag/wykop
  
Uwaga. ❎ Do działania tej funkcji niezbędny jest skrypt [Wykop XS](https://github.com/wykopx/WykopX/wiki/Wykop-XS)  


![Animation](https://user-images.githubusercontent.com/123825950/221016513-ced30271-634d-437a-9b9c-de155b520f09.gif)
https://streamable.com/ftm7fj


![image](https://user-images.githubusercontent.com/123825950/221005359-3bdd3fa9-2b3a-4b29-99e8-e89fb41cb4a5.png)  
   


# [2.8.5] Otwórz w nowej karcie
**Funkcja** `⭐ Otwórz obrazek w nowej karcie klikając`
- Nie otwieraj w nowej karcie (domyślnie)
- Lewym przyciskiem myszy   
- **Środkowym przyciskiem myszy**
- Prawym przyciskiem myszy

Możesz teraz otwierać obrazki w nowym oknie klikając jeden z wybranych przycisków myszy.

Uwaga. 
Jeśli wybierzesz otwieranie prawym przyciskiem myszy i klikniesz nim na obrazku - nie pojawi się menu kontekstowe przeglądarki, tylko obrazek otworzy się w nowej karcie.

![image](https://user-images.githubusercontent.com/123825950/220972293-88c17511-1a54-454a-bc6b-6ba61b0a90cd.png)

Poprawiono:
- otwieranie obrazka środkowym przyciskiem myszy nie wywołuje funkcji "scrollowania" strony [[Fix #52](https://github.com/wykopx/WykopX/issues/52)]


***

Poprawki:
- naprawienie błędu wyświetlania listy ukrytych wpisów w Mirkoukrywaczu na telefonie:

![image](https://user-images.githubusercontent.com/123825950/220979202-eafad288-866b-4ce0-9bad-89ade27db8e9.png)

***

# [2.8.4] Wykop Sponsorowany

Funkcja `⭐  Ukryj znaleziska "Wykop Sponsorowa­ny"`  
   
Do tej pory wszystkie reklamy były ukrywane funkcją `💻📱 Usuń reklamy`.     
Od teraz sponsorowane znaleziska są ukrywane osobną funkcją.      
Domyślnie jest ona włączona, więc użytkownik nie zauważy różnicy, zarówno reklamy jak i Wykopy sponsorowane są ukryte. Jeśli użytkownik chce widzieć Wykopy sponsorowane, może wyłączyć funkcję `⭐ Ukryj znaleziska "Wykop Sponsorowa­ny"` i widzieć je razem z innymi Znaleziskami na stronie głównej i w Wykopalisku.

![image](https://user-images.githubusercontent.com/123825950/220960939-92c84dcf-774a-482b-8463-2270ca6a288c.png)
   
*** 
  
**Funkcja** `⭐ Ukryj przycisk "Dodaj komentarz" w znalezisku`   
Ukrywa przycisk "Dodaj komentarz", wyświetlający się zamiast liczby komentarzy w znalezisku, w którym nie dodano jeszcze żadnego komentarza
 
![image](https://user-images.githubusercontent.com/123825950/220956829-14021fe7-25ff-4fc7-b164-355ab6737dd5.png)

  

**Funkcja** `⭐ Ukryj liczbę komentarzy w znalezisku`   

Poprawki wyświetlania liczby komentarzy, przycisku "Dodaj komentarz" i innych elementów przy włączonych funkcjach:
- 💻📱 Ukryj datę znaleziska
- 💻📱 Ukryj nick, źródło i datę
- 💻📱 Ukryj tagi znaleziska
- 💻 Liczba komentarzy pod liczbą wykopów [[Fix #51](https://github.com/wykopx/WykopX/issues/51)]  
  
![image](https://user-images.githubusercontent.com/123825950/220955539-725a2db5-ba7e-4756-af2c-ccf23af7a6bd.png)  
  
![image](https://user-images.githubusercontent.com/123825950/220956932-cfc65a01-14c9-44fb-84b6-7cda51a50c9f.png)


# [2.8.3] Kolory nicków
Zmiany kolorów nicków.   
**Funkcja** `Kolory nicków: bordo`      
**Funkcja** `Kolory nicków: pomarańczo­we`     
**Funkcja** `Kolory nicków: zielonki`     
   
W każdej z tych opcji wybrać można jedną z opcji:   
- Bordo   
- Pomarańczowy   
- Zielony   
- Kolor paska (różowy/niebieski).  



Można więc ustawić dowolną kombinację, np.:   
- wyświetlanie nicków nie według stażu, ale według płci - użytkownicy na niebiesko, użytkowniczki na różowo    
- wyświetlanie wszystkich jako pomarańczki (jeśli nie chcesz wyróżniać użytkowników zielonych i bordo)  
- wyświetlanie użytkowników bordo jako bordo, pozostałych jako zielonki   
etc.   

![image](https://user-images.githubusercontent.com/123825950/220859412-7b47c55e-b3fe-4909-9b48-b75d1da870ac.png)   
![image](https://user-images.githubusercontent.com/123825950/220859652-db3a4ea8-0481-46c4-bb72-3f94378db42a.png)
![image](https://user-images.githubusercontent.com/123825950/220859772-bf48db61-dd07-4889-ac67-5c5dc93fccd1.png)
![image](https://user-images.githubusercontent.com/123825950/220860028-e547e318-3594-4a55-abe9-d0ea3b846eca.png)

***
**Funkcja** `Ukryj przycisk "☆ Ulubione" ze znalezisk`  [[request 41](https://github.com/wykopx/WykopX/issues/41)]  
**Funkcja** `Ukryj przycisk "☆" (Dodaj do ulubionych­) z komentarzy`   [[request 41](https://github.com/wykopx/WykopX/issues/41)]  

***

**Funkcja** `Uznaj użytkowników bez zaznaczonej płci jako` 
- bez płci (domyślnie) - kolor szary
- różowe
- niebieskich

Dotyczy to kolorowania nicków według koloru paska, koloryzowania avatara względem koloru paska oraz ustawienie samego koloru paska z szarego na wybrany.


***
# [2.8.2] Przyciski MIRKO
Zmiany w funkcjonowaniu lewego menu oraz przycisków 𝗠𝗜𝗥𝗞𝗢:

**Funkcja** `🔥 Przycisk 𝗠𝗜𝗥𝗞𝗢 otwiera:`  
- Ostatnio wybrane (domyślnie)
- Aktywne
- Najnowsze
- Gorące 2h
- Gorące 6h
- Gorące 12h
- Gorące 24h

Możesz wybrać który filtr Mikrobloga ma być ustawiony po kliknięciu w kategorii w lewym menu na przycisk "𝗠𝗜𝗥𝗞𝗢".  
Domyślnie Wykop przy przejściu na Mikroblog aktywuje ostatnio używany filtr.  
Ustawiając w tej funkcji np. "Gorące 6h" przycisk 𝗠𝗜𝗥𝗞𝗢 przeniesie nas zawsze na mikroblog danej kategorii z ustawionym filtrem Gorących z ostatnich 6 godzin.  
![image](https://user-images.githubusercontent.com/123825950/220834272-bb360c1d-20b3-4611-843b-f9d8dc1fa3b7.png)    
![image](https://user-images.githubusercontent.com/123825950/220834475-8e26fba6-dfdb-439c-b361-af9f4e873f05.png)  
![image](https://user-images.githubusercontent.com/123825950/220832793-872bd0ca-5338-4bcf-b510-235365877082.png)   
 
***


**Funkcja** `Aktywna kategoria pierwsza na liście`   
Po zaznaczeniu kategorii własnej znajduje się ona jako pierwsza na liście kategorii:   

![image](https://user-images.githubusercontent.com/123825950/220838188-ec408017-984c-44c9-af2a-6b1199cdd971.png)


***  

**Funkcja** `Kategorie z nowymi wpisami jako pierwsze`    

Kategorie, w których są jakieś nowe znaleziska lub wpisy wyświetlać się będą jako pierwsze, natomiast kategorie bez nowych znalezisk/wpisów - poniżej.  

![image](https://user-images.githubusercontent.com/123825950/220833808-730717b0-3074-4552-87a0-91f7f9f0b0a9.png)

***

**Funkcja** `⭐ Kategorie bez nowych wpisów`  
- Wyświetlaj normalnie (domyślnie)
- Wyszarzone
- Nie pokazuj kategorii bez nowych wpisów   

Jeśli w danej kategorii własnej nie ma żadnych nowych znalezisk/wpisów może ona być **wyszarzona** lub **w ogóle się nie wyświetlać**.  

![image](https://user-images.githubusercontent.com/123825950/220834009-fce48bd6-8dc8-4de0-932d-5455e8dd95ea.png)
![image](https://user-images.githubusercontent.com/123825950/220833845-8c34b098-9937-475e-8176-85994682688d.png)
![image](https://user-images.githubusercontent.com/123825950/220833903-0a0f7433-ff8a-4d60-a8e1-98eaccc9f98b.png)


***

Poprawki:
- Przy przyciskach przeniesionych na dół i Ukryciu przycisku Wykop.pl u góry menu pozostawała linia oddzielająca sekcje.  
Od teraz linia ta jest ukrywana razem z przyciskiem Wykop.pl:  
  
![image](https://user-images.githubusercontent.com/123825950/220832340-4fda98b3-8286-46f2-92f4-2f32e2f32da4.png)

- naprawienie błędów w przyciskach Mirko dla "Technologii" i "Gospodarki"

***

# [2.8.1]
2023-02-22
Funkcja `💻📱 Ukryj zwinięte komentarze użytkownika z czarnej listy`

Nowa funkcja na Wykopie: komentarze użytkowników na czarnej liście są teraz wyświetlone jako zwinięte [[wpis](https://wykop.pl/wpis/70500605/)]
Świetna opcja.

![image](https://user-images.githubusercontent.com/123825950/220771997-5fb47c43-ee5b-4ef2-815f-835abda453b5.png)
***
![image](https://user-images.githubusercontent.com/123825950/220771885-00151ae9-df78-4f4c-9eb8-3665152d922e.png)

Jeśli jednak nie chcesz, żeby spermiarskie wypociny idiotów w ogóle wyświetlały się pośród komentarzy i niepotrzebnie zajmowały przestrzeń - możesz przywrócić działanie starego Wykop 1.0 i całkowicie ukryć komentarze użytkowników z czarnej listy.  
Włącz funkcję `💻📱 Ukryj zwinięte komentarze użytkownika z czarnej listy` i już nigdy ich nie zobaczysz :)

***

# [2.8.0] Notatkowator
Wykop XS

Funkcja `Notatkowator`
Wyświetlanie notatek zapisanych przy użytkownikach

***

# [2.7.7] 
Funkcja `⭐ Przycisk do otwierania obrazka w nowej karcie`  
Możliwość włączenia i wyłączenia przycisku do otwierania obrazka w nowej/karcie w nowym oknie  

![image](https://user-images.githubusercontent.com/123825950/219334464-f0f9fdfb-ecf4-425b-ae91-fb84acbffb21.png)  


***
Funkcja `⭐Nie deaktywuj przycisku WYŚLIJ w czasie pisania`  

Podczas pisania edytor co chwilę dezaktywuje i aktywuje przycisk Wyślij co powoduje irytujące miganie tego przeycisku.

![image](https://user-images.githubusercontent.com/123825950/219334916-7d91f735-6f0f-41a5-9a87-5cd64515c328.png)



***

- naprawienie wyświetlania przycisków MIRKO w panelu po lewej stronie:
1. będąc na mikroblogu kategorie domyślne dostawały przycisk, który kierował na /mikroblog/mikroblog wywołując błąd 404
2. kategorie domyślne dostawały przycisk /undefined/mikroblog przez bindowanie routingu w VUE (niedostępny dla JS atrybut href, pomimo że jest w DOM)





***


# [2.7.6] Kolory avatarów   

![image](https://user-images.githubusercontent.com/123825950/218783254-595eb60b-cc97-44df-8191-4ba165559fe5.png)  


Funkcja `⭐ Kolory avatarów`   [Request #38](https://github.com/wykopx/WykopX/issues/38)   
- avatar domyślny (pomarańczowy) może być szary tak jak w starym Wykopie
- wszystkie avatary mogą być w odcieniach szarości
- kolor avatara zmienia się na różowy/niebieski/szary w zależności od koloru paska (płci użytkownika)

Funkcja `⭐ Ukryj pasek płci`   [Request #33](https://github.com/wykopx/WykopX/issues/33)   
- jeśli płeć jest dla nas nieważna albo nie wierzymy, że coś takiego jak "płeć" istnieje ;)

![image](https://user-images.githubusercontent.com/123825950/218782859-631ec638-b1f0-4448-8bf0-fc054f6b0415.png)   

***

# [2.7.5]
- naprawienie źle wyświetlanych znalezisk na komórce

![image](https://user-images.githubusercontent.com/123825950/218735831-a8385d21-2bb2-411b-87c2-9cf4df9ec32b.png)


***

# [2.7.4]
2023-02-14

Funkcja `⭐ Wyświetl nazwę użytkownik­a`
- Pokaż obok avatara   (po lewej / po prawej)

![image](https://user-images.githubusercontent.com/123825950/218624148-f9d5ac2b-86a5-420a-b00d-d8394f7d8882.png)

- Pokaż zamiast avatara   

![image](https://user-images.githubusercontent.com/123825950/218624268-c82b2a5a-2073-44fa-9262-c9ba0cacf334.png)


***

# [2.7.3]

Funkcja `⭐ Przycisk do pobierania obrazków` [Request #29](https://github.com/wykopx/WykopX/issues/29) 

Pod każdym obrazkiem są dwa przyciski. Jeden otwierający obrazek w nowej karcie, drugi - pobierający obrazek na dysk (działa zarówno na komputerze jak i na telefonie).

![image](https://user-images.githubusercontent.com/123825950/218592110-ef02123e-0b09-4663-ae92-e045edd26473.png)


***

# [2.7.2]  
  
Funkcja `⭐ Kliknięcie w logo wykopu odświeża stronę ❎`     [Request #19](https://github.com/wykopx/WykopX/issues/19)  
Funkcja `⭐ Kliknięcie w Mikroblog odświeża stronę ❎`   [Request #13](https://github.com/wykopx/WykopX/issues/13)    
  

***

# [2.7.1]  
Funkcja `⭐Środkowy przycisk otwiera obrazek w nowej karcie`    [Request #26](https://github.com/wykopx/WykopX/issues/26)    
Funkcja `⭐Środkowy przycisk otwiera powiadomienie w nowej karcie`   [Request #22](https://github.com/wykopx/WykopX/issues/22)     
Funkcja `⭐Powiadomienie o wołaniu przenosi bezpośrednio do komentarza z wołaniem`       

https://wykop.pl/wpis/70400107/wykop-x-v-2-7-1-wykopwnowymstylu-wykopx


![image](https://user-images.githubusercontent.com/123825950/218517759-e00cf7d8-b634-44dc-ad5e-3b579cd3ec55.png)


***

Funkcja `💻📱 Główna: opis znaleziska wyjustowan­y`

![image](https://user-images.githubusercontent.com/123825950/218547057-898a875e-36cc-47da-89a7-37accad16103.png)


***

- poprawka przekierowania URL aktywująca pisanie wpisu na mikroblogu wykop.pl/mikroblog/#dodaj
- poprawienie wyświetlania kolorów nicków zielony/bordo
- poprawki wyświetlania własnych kolorów odnośników, tagów i użytkowników w treściach wpisów i w komentarzach
- poprawki kolorów czcionki na stronie profilu


# [2.7.0]  Mirkoukrywacz 
**💻📱 Mirkoukrywacz** 
[Request #5](https://github.com/wykopx/WykopX/issues/5)  

Narzędzie do ukrywania postów, komentarzy i znalezisk. Klikasz i znika na zawsze!
https://github.com/wykopx/WykopX/issues/5#issuecomment-1425302604

![image](https://user-images.githubusercontent.com/123825950/218318767-e39fea56-80b8-4603-ad9d-0123d161b49f.png)    
  
![image](https://user-images.githubusercontent.com/123825950/218270030-a0f9a83f-ed4b-45bf-8d76-d6e5e6bdae1e.png)  

![image](https://user-images.githubusercontent.com/123825950/218269954-976886d3-3e39-4b3f-8ac1-e3232f06353a.png)    
   
![image](https://user-images.githubusercontent.com/123825950/218270086-762bba22-153b-471f-bd48-0d326e787efd.png)  


![image](https://user-images.githubusercontent.com/123825950/218270108-ab68af97-7b12-4384-be35-3c98f2f4fca5.png)   



***
# [2.7.0]  Przekierowania URL

**[Przekierowania adresów URL](https://github.com/wykopx/WykopX/wiki/Extra#przekierowania-url)**   

  
- `wykop.pl/@uzytkownik`  
Otwiera profil użytkownika (styl Twitterowy)  
Działa także z dodatkowymi parametrami, przykładowo:   
--  `wykop.pl/@uzytkownik/znaleziska`    
--  `wykop.pl/@uzytkownik/obserwowane/tagi`   
--  `wykop.pl/@uzytkownik/wpisy/plusowane`    

- `wykop.pl/#nazwatagu`   
Przenosi na podany po ukośniku tag    

- `wykop.pl/@uzytkownik/#nazwatagu`   albo     
- `wykop.pl/#nazwatagu/@uzytkownik`   
  
Wyszukuje wszystkie znaleziska i wpisy konkretnej osoby w danym tagu.  

- `wykop.pl/mikroblog/#dodaj`
Otwiera mikroblog z od razu aktywowanym polem edytora do pisania nowego wpisu na Mirko  

![przekierowaniauzytkownikow2](https://user-images.githubusercontent.com/123825950/218269741-f6b13582-8f30-440f-8061-ec0fce1fae9b.gif)

Sugestia od @look997 na https://github.com/Wykop-pl/Issues/issues/45  

  
***
Ulepszenie działania funkcji `❎📱💻 Automatycz­nie "pokaż całość" długich treści`   

Rearanżacja opcji oraz dodanie kategorii w okienku konfiguracyjnym Wykop X: 
Wykopx / Extra / Belka mobilna / Znaleziska / Główna / Edytor   
   
Aktualizacja strony [Lista wszystkich funkcji Wykop X](https://github.com/wykopx/WykopX/wiki/Lista-wszystkich-funkcji-Wykop-X)
***


# [2.6.8]  
[FIX] Naprawienie błędu na telefonach, gdzie menu akcji przy komentarzach jeśli wyłączona jest stopka wykopu było zakryte przez belkę mobilną.

![image](https://user-images.githubusercontent.com/123825950/217977307-d303aef9-5a7a-4288-8c8a-d02afdab3d68.png)  
 
***


Naprawienie na telefonach łamiącej się nazwy kategorii, jeśli ustawionych jest na górnej belce więcej ikonek.  

![image](https://user-images.githubusercontent.com/123825950/217989297-f51ee880-dc6d-4ffc-98ed-46d54a0082f3.png)  
![image](https://user-images.githubusercontent.com/123825950/217989324-ee08312d-d3ac-42d0-ac07-6573ef23703a.png)  
![image](https://user-images.githubusercontent.com/123825950/217989390-ee370c16-0d84-4405-be86-982114a54014.png)  
  
Zmiana wielkości czcionki nazw kategorii, wielkości całego logo + usunięcie ".pl" w logotypie:  

![image](https://user-images.githubusercontent.com/123825950/217989492-1804646a-ffab-4ed1-9368-45cc013c078c.png)  
  
W przypadku długich nazw kategorii tekst nie jest łamany tylko ukrywany:  

![image](https://user-images.githubusercontent.com/123825950/217989594-05f6e931-5c03-4942-b769-01a1de8911a5.png)  
![image](https://user-images.githubusercontent.com/123825950/217989628-a12ceed8-6b37-4d58-a652-69fc8c772708.png)  


***

# [2.6.7]  

💻📱 Znalezisko­: Treści powiązane  
  - Zawsze wyświetlaj (domyślnie)
  - Wyświetlaj, ukryte jeśli brak powiązanych
  - Zwinięte
  - Zwinięte, ukryte jeśli brak
  - Nie pokazuj

Treści powiązane mogą być ukryte lub zwinięte.   
Dodatkowa opcje ukrywania tylko jeśli powiązane są puste.  
  
![Ukryj menu akcji2](https://user-images.githubusercontent.com/123825950/217912751-57fb75d7-b42d-4fb3-8282-fdf66492a00d.gif)


***


💻📱 Ukryj menu akcji

Od teraz menu akcji nie jest ukryte jeśli dotyczy własnego komentarza/wpisu/znaleziska lub powiązanego linka,
ale ukrywane jest menu akcji przy treściach innych użytkowników.

![image](https://user-images.githubusercontent.com/123825950/217906157-c8b84669-d04e-467f-9aed-cb5f9897083a.png)
![image](https://user-images.githubusercontent.com/123825950/217906825-8909e669-1e4c-441e-81ee-94852f5f3e62.png)



***



# [2.6.6]

Funkcja `📱Edytor: ukryj dolną belkę podczas pisania`

Kiedy na telefonie aktywujemy pole edytora podczas pisania komentarza i pojawia się klawiatura do pisania, 
jednocześnie znika dolna belka z przyciskami, żeby nie przeszkadzały. 

Jest to sugestia od [choosewisely](https://wykop.pl/wpis/70208561/sluchajcie-geniusze-od-projektowania-aplikacji-mob)


***  

Funkcja `❎📱💻Automatycz­nie "pokaż całość" długich treści`

Jeśli ta opcja jest włączona Wykop X będzie automatycznie rozwijał wszystkie długie komentarze,   
w których występuje przycisk `POKAŻ CAŁOŚĆ`  

![image](https://github.com/wykopx/WykopX/assets/123825950/0951f84a-2b7d-422f-acad-26935f74533e)



Funkcja `❎📱💻Automatycz­nie rozwiń komentarze (przycisk "POKAŻ KOMENTARZE") pod znaleziskami i na mikroblogu`

Jeśli ta opcja jest włączona Wykop X będzie automatycznie rozwijał wszystkie komentarze w znalezisku oraz pod wpisami wyświetlanymi na mikroblogu i na stronach kategorii. 
   
Przycisk `POKAŻ KOMENTARZE` pojawia się, gdy dodano więcej niż dwa komentarze.
   
![image](https://github.com/wykopx/WykopX/assets/123825950/b64718c3-b194-4776-a37d-7670b2baacbb)

  
***

Funkcja `📱💻Przyciski głównych akcji po lewej`


Ta opcja zmienia położenie głównego przycisku akcji (np. przycisków TAK i NIE w oknach dialogowych podczas usuwania wszystkich powiadomień).  
Jest to sugestia [@Szary_Anon](https://wykop.pl/wpis/70335373/wykop-czy-przy-odznaczaniu-wszystkich-powiadomien-)


![image](https://user-images.githubusercontent.com/123825950/217621298-fb9584dc-57c4-4c89-9c43-84f155557eab.png)  
  

![image](https://user-images.githubusercontent.com/123825950/217621081-e1dcf53c-6d20-44fa-baa5-6536de23bd15.png)  

W edytorze przycisk "Wyślij" wyświetla się wtedy po lewej stronie:  

![image](https://user-images.githubusercontent.com/123825950/217620864-b06e4629-dfb7-4d21-a162-2c281697ea5b.png)

Przycisk "Wyczyść" pozostaje nadal po prawej stronie:  

![image](https://user-images.githubusercontent.com/123825950/217621792-080310cd-edf7-46ed-9a84-2428f520564f.png)




***

Dodano czytelne komunikaty w konsoli deweloperskiej dla ciekawskich użytkowników  ( ͡° ͜ʖ ͡°)  `CTRL`+`SHIFT`+`J`

![image](https://user-images.githubusercontent.com/123825950/217638997-77c257d5-b9a3-47ee-a605-6354e0bb3710.png)


***


# [2.6.5]
Uwaga, do poprawnego działania zaktualizować należy również [skrypt Wykop XS](https://greasyfork.org/en/scripts/458860-wykop-dla-wykop-pl)

Funkcja `❎📱Belka mobilna: Dodaj przycisk 👤`  

Na belce mobilnej pojawi się przycisk przenoszący na profil użytkownika.   

![image](https://user-images.githubusercontent.com/123825950/218308795-9d977cb5-3394-4182-933e-492328a8a526.png)


![image](https://user-images.githubusercontent.com/123825950/217622067-8eb95a0f-7093-47b2-a65a-226c78448523.png)

***


W menu profilu (po kliknięciu obrazka profilowego)  pojawia się informacja o liczbie nowych powiadomień:  

Widok na komputerze:  
![image](https://user-images.githubusercontent.com/123825950/217417817-3ad59e51-f030-4e96-b03a-90ff8f9f890a.png)

Menu na telefonie:  
![image](https://user-images.githubusercontent.com/123825950/217423013-32efda08-9130-45c5-b610-8942fbd1a634.png)

![image](https://user-images.githubusercontent.com/123825950/217542068-91f9af68-aac9-442e-ab46-7ef0d1df24d4.png)  

![image](https://user-images.githubusercontent.com/123825950/217542129-1bce6904-3150-4f24-819c-f73cb7ce4e5e.png)  


***

Poprawione działanie przycisku podsumowania powiadomień @ ✉ # wyświetlanego na telefonach.  

![image](https://user-images.githubusercontent.com/123825950/217423321-d47a8b22-78ad-430b-9a7d-51089dfa7e96.png)

Do tej pory przycisk przekierowywyał zawsze na /powiadomienia/moje  
Teraz, jeśli nie będzie żadnych zawołań @ do komentarzy, a jedynie powiadomienia o obserwowanych #tagach  

![image](https://user-images.githubusercontent.com/123825950/217423863-d810d159-3522-4b81-9fd6-bdba7817016e.png)  
kliknięcie w przycisk przekieruje na stronę z nieprzeczytanymi powiadomieniami z tagów: 
https://wykop.pl/powiadomienia/tagi



***

# [2.6.4]  

Funkcja `❎📱💻Kategorie: pokaż przyciski Mirko`

Przy każdej kategorii pojawia się przycisk "Mikroblog" ![image](https://user-images.githubusercontent.com/123825950/217260612-c3760687-7284-48e5-ac29-702a0dace81c.png) . Kliknij go, aby przejść od razu do sekcji mikrobloga dla kategorii. Do tej pory po kliknięciu kategorii otwierała się strona znalezisk z danej kategorii i trzeba było kliknąć przycisk "Mikroblog" znajdujący się w belce (górnej lub dolnej). 
Teraz wystarczy jedno wygodne kliknięcie nowego przycisku.


![image](https://user-images.githubusercontent.com/123825950/217259781-d82c9a6b-f4cc-4776-a634-3824425c218d.png)  
![image](https://user-images.githubusercontent.com/123825950/217259867-4afa8b53-601e-490f-b167-6b23e1a32d12.png) 


[FIX z wersji 2.5.6]
Na telefonie belka mobilna (na dole):
- nowy przycisk `Mój Wykop`
- nowy przycisk `Wiadomości`
- sama ikonka - brak opisu słownego "Główna", "Wykopalisko", "Mikroblog"
- zmieniona kolorystyka

![ezgif-1-1f62bf8416](https://user-images.githubusercontent.com/123825950/216776532-60c535c8-3270-4107-979e-ad6adb5327c0.gif)


***

# [2.6.0]    
Rumun znowu zaatakował, więc aktualizacja filtrów anty-rumun.  

![image](https://user-images.githubusercontent.com/123825950/217127109-1f091b6d-9d48-40e1-a7fc-1a27736561de.png)

***

Poprawione wyświetlanie przycisków menu przeniesionych na dół:  
![image](https://user-images.githubusercontent.com/123825950/217119174-3193501b-cbd1-4a25-952a-b551d9512311.png)


***


Jeśli nie jest zainstalowany Wykop XS informacja podczas wpisywania tagu o możliwości wyświetlenia liczby obserwujących tag osób:  

W wyszukiwarce:  
![image](https://user-images.githubusercontent.com/123825950/217108575-3a30e55a-967b-4467-a176-7230894a77d6.png)  

Podczas edycji wpisu/komentarza:  
![image](https://user-images.githubusercontent.com/123825950/217108616-53ef922f-e5fc-4755-bae6-1801d9cb6614.png)  


***


Informacje o przyszłych nowych aktualizacjach skryptu Wykop XS  

![image](https://user-images.githubusercontent.com/123825950/217108146-00330117-ab1a-4c83-80eb-b2691df4cdda.png)  

Jeśli nie jest zainstalowany Wykop X pojawi się delikatne przypomnienie o instalacji:  
Jeśli nie jest zainstalowany skrypt Wykop XS pojawi się delikatne przypomnienie o instalacji:  

![image](https://user-images.githubusercontent.com/123825950/217108281-1630ce3f-5185-4d1d-9763-ac356b1ae2a1.png)
![image](https://user-images.githubusercontent.com/123825950/217108348-49f99c0d-7d69-4866-8347-217c2ee024ed.png)




# [2.5.7]

Funkcja `💻📱Edytor: pokazuj liczbę obserwując­ych tagi ❎`

Od teraz nie tylko w edytorze, ale także w wyszukiwarce po wpisaniu #tagu pojawi się liczba obserwujących tagi osób  

![image](https://user-images.githubusercontent.com/123825950/216903016-e401cb53-668a-469b-92c0-5895359e1487.png)  

![image](https://user-images.githubusercontent.com/123825950/216903849-7972e90d-5133-480a-a967-509598853671.png)  



# [2.5.5]

Uwaga, do poprawnego działania zaktualizować należy również [skrypt Wykop XS](https://greasyfork.org/en/scripts/458860-wykop-dla-wykop-pl)

Na telefonie belka mobilna (na dole):
- nowy przycisk `Mój Wykop`
- nowy przycisk `Wiadomości`
- sama ikonka - brak opisu słownego "Główna", "Wykopalisko", "Mikroblog"
- zmieniona kolorystyka

![ezgif-1-1f62bf8416](https://user-images.githubusercontent.com/123825950/216776532-60c535c8-3270-4107-979e-ad6adb5327c0.gif)


***


Automatyczne ukrywanie znalezisk rumuna na stronie Wykopaliska [update g.7 rano] xD

`💻Powiadomienia: położenie ikonek` > `Po prawej stronie`  

`⭐💻❎📱Belka: Mikroblog koło avatara`

`💻📱Mirko: opisy "via Wykop"­, "via Android"`
   - Kolor zielony (domyślny)
   - Kolor szary
   - Prawie niewidoczne
   - Pokaż po najechaniu na komentarz
   - Nie pokazuj

Infinite scroll dla wpisów na Mikroblogu (brak paginacji)

# [2.5.0] @ ✉ #
Funkcja `📱Powiadomienia: @ ✉ # podsumowanie`     ❎  
Funkcja `📱Powiadomienia: MW (Mój Wykop) koło avatara`     ❎  
Funkcja `💻📱 Belka: wyszukiwarka 🔎`  
 - 💻 Pole wyszukiwania
 - Pokaż tylko ikonkę 🔎
 - Nie pokazuj wyszukiwarki

Funkcja `📱 Powiadomienia: ukryj kropkę nad avatarem`  

Funkcja `💻Powiadomienia z #tagów`  
- Znaleziska i wpisy wymieszane (domyślnie)  
- Grupuj (wpisy pierwsze)  
- Grupuj (znaleziska pierwsze)  
- Ukryj powiadomienia o znaleziskach  
- Ukryj powiadomienia o wpisach  
  
Funkcja `📱💻 Wyróżniaj #tagi autorskie`  
Funkcja `📱💻 Ukryj podpisy pod obrazkami`

Zmiany wyświetlania `Powiadomień` na stronie wykop.pl/powiadomienia     



***
Funkcja `📱Powiadomienia: @ ✉ # podsumowanie`     ❎  

![powiadomienia podsumowanie](https://user-images.githubusercontent.com/123825950/216750943-9c1971af-8875-4f1a-94f4-52f356784fa3.gif)


Na telefonie brakuje ikonek z powiadomieniami, które są na komputerze i niestety na telefonie wykop całkowicie usuwa je z kodu, nie da się więc ich tam "przesunąć" z powrotem. 

Dodajemy ikonkę, która w zależności od tego jakie mamy nowe powiadomienia (wiadomości, wołanie i z #tagów) wyświetla trzy, dwie lub jedną ikonkę symbolizujące rodzaj aktywnych powiadomień:


![image](https://user-images.githubusercontent.com/123825950/216706976-6ad582ac-40e7-4f62-9393-aa3654df21ce.png)  
![image](https://user-images.githubusercontent.com/123825950/216707038-5f457769-aea9-447d-ab5f-87eec4301584.png)  
![image](https://user-images.githubusercontent.com/123825950/216707146-e46d115a-8413-4207-b4cf-b0fa59b24be5.png)  
![image](https://user-images.githubusercontent.com/123825950/216706844-bdfad8d6-cf51-42d2-b7a2-1269f871351a.png)  
![image](https://user-images.githubusercontent.com/123825950/216707369-aa2eebcc-a585-4b41-9624-25c86801a27b.png)   


***
Funkcja `📱Belka: MW (Mój Wykop) koło avatara` ❎
 
Dodanie do górnej belki ikonki przenoszącej na "Mój Wykop". Przydatne w szczególności na telefonach.

![image](https://user-images.githubusercontent.com/123825950/216706165-afc84966-e8fd-4843-b307-568fdfbb3464.png)

***
Funkcja `💻📱 Belka: wyszukiwarka 🔎`  
 - 💻 Pole wyszukiwania (tylko na komputerze)
 - Pokaż tylko ikonkę 🔎 
 - Nie pokazuj wyszukiwarki

Możliwość ukrycia lub zmniejszenia wyszukiwarki jedynie do ikonki.
Po najechaniu na ikonkę 🔎 kursorem pokazuje się pole wyszukiwania.

![ukrywanie wyszukiwarki](https://user-images.githubusercontent.com/123825950/216705188-c3211c75-a48f-4d64-bbff-f2eec23b81e3.gif)


***  
Funkcja `📱Powiadomienia: @ ✉ # podsumowanie`     ❎  



Funkcja `📱 Powiadomienia: ukryj kropkę nad avatarem`

Na telefonie wykop.pl wyświetla irytującą ikonkę.
Teraz można ją wyłączyć.

![image](https://user-images.githubusercontent.com/123825950/216703814-8d39f514-2874-4655-ab17-2c615178bef8.png)


***  

Funkcja `💻Powiadomienia z #tagów`  

Możliwość **grupowania powiadomień** z #tagów
- osobna grupa powiadomień z wpisów
- osobna grupa powiadomień z nowych znalezisk

Można ustawić, która grupa wyświetla się jako pierwsza.

Możliwość nie wyświetlania powiadomień z wybranej grupy
na przykład jeśli interesują nas powiadomienia tylko z #tagów na mirko
![grupowanie i ukrywanie powiadomien z tagow2](https://user-images.githubusercontent.com/123825950/216725915-335e549c-34cc-4cf3-9493-86c743cbd707.gif)



***

Funkcja `📱💻 Wyróżniaj #tagi autorskie`

![image](https://user-images.githubusercontent.com/123825950/216638241-9f5d8210-4644-472c-9aa1-af7f25c4dadb.png)

  
***
 

Funkcja `📱💻Ukryj podpisy pod obrazkami`  

pozbywa się podpisów pod obrazkami dodawanymi automatycznie do zdjęć, wrzucanych przez użytkowników, którzy nie wyłączyli opcji w ustawieniach.

![ukrywanie podpisow pod obrazkami](https://user-images.githubusercontent.com/123825950/216497013-e4dfd1a9-cea7-4322-9c4f-a4f57cc8b606.gif)


  
https://wykop.pl/ustawienia/ogolne   
  
![image](https://user-images.githubusercontent.com/123825950/216488098-a8a5b254-9614-46f0-a2d3-fb1e60a27b8a.png)



***

Zmiany wyświetlania `Powiadomień` na stronie wykop.pl/powiadomienia
   
Przycisk `✖` do usuwania powiadomień jest ukryty - pojawia się po najechaniu myszką.
Utrudnia to usuwanie powiadomień na urządzeniach z ekranem dotykowym.
Wykop X zmienia to zachowanie przycisku - będzie on cały czas widoczny.
Przy okazji jest też lepiej umiejscowiony.

![image](https://user-images.githubusercontent.com/123825950/216471942-47cecfad-c214-430b-b345-8a06fcbd77d5.png)

***

Poprawki
- poprawienie wyglądu ikon powiadomień po najechaniu kursorem


# [2.4.4] Kolory linków i #tagów   
   
Funkcja `📱💻 Własne kolory odnośników i #tagów`  
  
Kolory tagów, kolory @Użytkowników, kolory linków zewnętrznych i kolory linków do wykopu
Po zmianie kolorystycznej Trybu nocnego linki, #tagi i @wołania przestały być jakkolwiek odróżniające się od tekstu. 
Są w prawie tym samym kolorze.

Wykop X zmienia kolory na bardziej czytelne. Każdy z kolorów możesz ustawić własnoręcznie, na przykład:
![image](https://user-images.githubusercontent.com/123825950/216320449-a741577f-4340-4acd-ae59-409bf153ad6e.png)

![image](https://user-images.githubusercontent.com/123825950/216320484-829d937a-d36a-4cde-b69d-d2378642ed20.png)

![colors_gif](https://user-images.githubusercontent.com/123825950/216321555-8ea6bc80-df95-4f20-84a2-b919ef71aed0.gif)

# [2.4.3] Przycisk WYCZYŚĆ
> 2023-02-02 

Podczas pisania komentarza wyświetlone są wszystkie przyciski do formatowania tekstu.(Pogrubienie, Kursywa, Cytat, Kod oraz Spoiler)  

![image](https://user-images.githubusercontent.com/123825950/216389103-f9a35a12-c190-4368-af81-dc2740a41ea7.png)


`📱💻Edytor: przycisk WYCZYŚĆ`  
- po prawej (Domyślnie)  
- po lewej  
- nie pokazuj  
  
Przycisk "WYCZYŚĆ" pojawia się w Edytorze w trakcie pisania komentarza.  
Podczas pisania dotykając ekranu na smartfonie lub tablecie można bardzo łatwo dotknąć tego przycisku i usunąć całą treść wpisanego komentarza. 
Warto przesunąć go na lewą stronę lub całkowicie wyłączyć. 
  

![przycisk wyczysc 2](https://user-images.githubusercontent.com/123825950/216271456-be85506c-c113-4331-9dd9-b1be54d8d937.gif)


***


Przyciski w menu po lewej stronie:  
`Hity`, `Obserwowane`, `Ulubione` 
  
Domyślnie przyciski te wyglądają tak:  
  
  ![image](https://user-images.githubusercontent.com/123825950/216252655-3c89b4f8-0149-4fe2-b7d5-d3aa7abad072.png)  


  
  
**Funkcja** `📱💻Menu: ukryj nazwy przycisków`  
  

Możliwość wyświetlenia samych przycisków, bez ich tekstowego opisu.  
![image](https://user-images.githubusercontent.com/123825950/216252850-502b023e-9bb4-406c-a617-6f34749d7548.png)   
  

***

Przy włączaniu 1 lub 2 opcji:    
  
`📱💻Menu: ukryj przycisk "Hity"`  
`📱💻Menu: ukryj przycisk "Obserwowan­e"`  
`📱💻Menu: ukryj przycisk "Ulubione"`  
  
przyciski będą teraz zajmować połowę lub całą przestrzeń, zamiast zostawiać pustą przestrzeń po wyłączonym przycisku/przyciskach.
   
![image](https://user-images.githubusercontent.com/123825950/216253187-a1c7b058-9529-410d-9473-cd791af5aef4.png)   
![image](https://user-images.githubusercontent.com/123825950/216254358-33b1c49b-b813-4d3c-865f-b34bf19bb5ac.png)  
  
  
![image](https://user-images.githubusercontent.com/123825950/216253522-ea2e75a0-cf70-4109-867a-f058df33cc9c.png)  
![image](https://user-images.githubusercontent.com/123825950/216253555-e633d230-c2ca-439a-9411-423129725289.png)  


***

Funkcja `📱💻Menu: przyciski na dole`  
Przeniesienie przycisków na dół lewego menu, tuż nad przycisk zmiany Trybu dziennego/nocnego  
  
![image](https://user-images.githubusercontent.com/123825950/216254595-e9908701-8523-4d91-aeac-ad9e3a399725.png)  
  
  
![przyciski w menu](https://user-images.githubusercontent.com/123825950/216262610-b9d9d9d8-f433-4eba-88f2-1d7ba2935cd9.gif)


   
   
***
   
![image](https://user-images.githubusercontent.com/123825950/216247283-af456fe1-7560-44e0-8445-c6ce2e59574e.png)

Funkcja [`📱Edytor: pokaż wszystkie przyciski formatowan­ia`](https://github.com/wykopx/WykopX/wiki/Lista-wszystkich-funkcji:-Edytor-wpis%C3%B3w-i-komentarzy#edytor-poka%C5%BC-wszystkie-przyciski-formatowania)`


Wykop na smartfonie i niektórych tabletach domyślnie pokazuje tylko przyciski  
`Dodaj link`, `Lenny face`, `Dodaj zdjęcie`, `Ankieta`.  
Pozostałe 5 przycisków jest niedostępne.  

Włączając tę opcję wyświetlane będą wszystkie przyciski, a więc także dodatkowo:  
`Pogrubienie`, `Kursywa`, `Cytat`, `Kod` oraz `Spoiler`. 

Dodatkowo przyciski rozmieszczone są na całą szerokość ekranu, dzięki czemu łatwiej je dotknąć.

![image](https://user-images.githubusercontent.com/123825950/216246935-9e202ab9-169f-429b-a5d7-23b5aa882254.png)


***

`Automatyczne aktywowanie Edytora`

Przy przejściu na adres z końcówką #dodaj
https://wykop.pl/mikroblog/#dodaj  
od razu aktywny jest Edytor do pisania wpisu - kursor znajduje się w polu i można od razu wpisywać treść nowego wpisu na Mikroblogu

Ta funkcja jest włączona zawsze w Wykop X. Nie da się jej wyłączyć.

***


# [2.4.2]
> 2023-02-02  

### Funkcja `💻Mikro: Odstępy pomiędzy wpisami [px]`  


![](https://user-images.githubusercontent.com/123825950/216212677-90047e8a-91c5-4f54-900a-e8200d2839d2.png)

Możliwość zmiany odstępów pomiędzy wpisami na mikroblogu

![Mikro odstepy miedzy wpisami](https://user-images.githubusercontent.com/123825950/216212620-cfac515a-8ad8-47a1-b378-f743a9a8d78c.gif)


### Funkcja `Czarne listy - blokowanie domen`
Można dodać do czarnej listy pełną domenę, subdomenę lub konkretną ścieżkę w danej domenie 
Uwaga, każdą domenę należy ująć w cudzysłów, każdą kropkę oraz ukośnik poprzedzić znakiem `\`  

Instrukcja blokowania domen tutaj: [❓ Czarne listy](https://github.com/wykopx/WykopX/wiki/%E2%9D%93-Czarne-listy)

### Blokowanie wybranych ścieżek w domenie
Wykop nie ma funkcji blokowania jedynie wybranych ścieżek.  
Na przykład nie da się zablokować wyłącznie znalezisk kierujących do wpisów: `https://twitter.com/wolski_jaros/*`.  
Przy próbie dodania takiego filtra zostaje zablokowana cała domena `twitter.com` 

Wykop X posiada jednak taką funkcję.  
Zobacz jak to zrobić: [❓ Czarnolistowanie znalezisk z pojedynczej ścieżki w domenie](https://github.com/wykopx/WykopX/wiki/%E2%9D%93-Czarne-listy#blokowanie-znalezisk-z-pojedynczej-%C5%9Bcie%C5%BCki-domeny)

![image](https://user-images.githubusercontent.com/123825950/216200768-8147b6e9-5173-4ac2-8f00-bfff0c5480b8.png)

# [2.4.1]
> 2023-02-02 

[fix] naprawienie błędu powodujące ukrycie wszystkich znalezisk w profilu użytkownika (zgłoszone przez @dos_badass)


# [2.4.0]
> 2023-02-01
- stworzenie niniejszej Wiki wraz z instrukcjami instalacji Wykop X  
https://github.com/wykopx/WykopX/wiki

- `📱💻Dodaj znak + przed liczbą plusów (Wykop 1.0)`  
Przywraca znak "+" przed liczbą plusów tak jak było to na starym wykopie  
Porównaj:  
![image](https://user-images.githubusercontent.com/123825950/215968870-12acdc7d-a1b4-4376-9eb2-d2cd9bc3c2ed.png)  
![image](https://user-images.githubusercontent.com/123825950/215968926-9ec91f9b-9018-4a03-8ebd-4a14cff43411.png)  

- `📱💻Dodaj animację plusowania i minusowania`  


- `📱💻Styl plusów i minusów`  
Do wyboru cztery style plusów i minusów:  
![image](https://user-images.githubusercontent.com/123825950/215969111-ac5f7d0d-1985-4698-9715-7afa3bbc8c7d.png)  

![image](https://user-images.githubusercontent.com/123825950/215969236-8fbcb321-ca28-420c-87db-1f4fda20adf3.png)  

![image](https://user-images.githubusercontent.com/123825950/215969288-a9ebcd8b-06d3-4ea1-92b0-998483bf249b.png)  

![image](https://user-images.githubusercontent.com/123825950/215969348-d8b58202-adfb-45cd-8758-c70e40c35acc.png)  




- `❎Edytor odpowiedzi: pokazuj liczbę obserwujących tagi`  

Podczas pisania komentarza po wpisaniu # i początku nazwy pojawia się lista podpowiedzi tagów wraz z liczbą obserwujących dany tag użytkowników wraz z graficzną reprezentacją
- na czerwono - tag obserwowany przez < 100 osob
- na pomarańczowo - tag obserwowany przez 100 < x < 500 osób
- na zielono dla najpopularniejszych tagów powyżej > 500 osób
Zakres wskaźnika to 100% = minimum 1000 osób obserwująych tag

Podziękowania dla [@xXdeepfriedXx](https://wykop.pl/ludzie/xXdeepfriedXx), który wyraził chęć połączenia jego skryptu do Wykop X. 
Drobne modyfikacje i dostosowanie kodu do Wykop X z mojej strony.

Działanie: https://streamable.com/gi7r61

![image](https://user-images.githubusercontent.com/123825950/215962998-2b85bc6f-ecb2-4e66-abd7-a2daf35300cc.png)

- `❎💻Powiadomienia: wyświetl liczbę nowych powiadomień zamiast kropki`
  
Jeśli zainstalowany jest Wykop ❎ zliczane są nieprzeczytane powiadomienia w menu (od 0 do 5) i wyświetlana jest ich liczba przy ikonce  
![image](https://user-images.githubusercontent.com/123825950/215971155-9b831052-2751-45fe-ae61-b6286ac0e5c2.png)  



Jeśli Wykop ❎ nie jest zainstalowany ikonki będą miały kolor biały przy powiadomieniach lub kolor jasnoniebieski przy braku jakiegokolwiek powiadomienia  
![image](https://user-images.githubusercontent.com/123825950/215970653-c53758a9-9b15-42cf-a2c9-7ebdb4afeb18.png)    

Przy wyłączonej opcji pokazują się okrągłe powiadomienia w stylu Wykop 2.0  
![image](https://user-images.githubusercontent.com/123825950/215970902-b221a581-1643-42f9-9818-de4ace3ec37a.png)  



- `❎Belka: pokaż przycisk + (dodaj wpis na Mirko)`  

- `❎Belka: pokaż przycisk + (dodaj Znalezisko) ` 

- `❎Belka: pokaż przycisk "Hity  `

- `❎Belka: pokaż przycisk "Mój Wykop`  

![image](https://user-images.githubusercontent.com/123825950/215969714-33330246-b653-41d4-9513-072c1e56b27e.png)

- `💻Powiadomienia: ukryj ikonkę tagów #`  
Można ukryć nową ikonkę z powiadomieniami z obserwowanych tagów  
![image](https://user-images.githubusercontent.com/123825950/215973927-f7e0590a-c797-407d-9e30-d715f6a5a511.png)  


- `💻Ukryj odczytane na stronie /powiadomienia/`  
Przed włączeniem:  
![image](https://user-images.githubusercontent.com/123825950/215971615-147f8f7c-7f08-43cf-abe5-dd3734805081.png)
Po włączeniu:  
![image](https://user-images.githubusercontent.com/123825950/215971672-f7092edb-dfcf-421b-a947-4aa3f325f312.png)



- `Tak, mam zainstalowany "WYKOP ❎`  
Użytkownik powinien włączyć tę opcję, jeśli posiada zainstalowany skrypt Wykop ❎  
Dzięki niemu działać będą dodatkowe funkcje.

- `💻Belka: styl klasycznego Wykopu 1.0`  
Włączenie tego trybu ustawi kolory, wygląd, czcionkę na gornej belcej nawigacyjnej takie jakie były na starym wykopie

- `💻Włącz wszystkie opcje w stylu Wykop 1.0`  
Włączenie tej opcji spowoduje jednoczesne włączenie WSZYSTKICH opcji, jakie posiada Wykop X, które zmieniają wygląd i działanie wykopu na podobieństwo starego wykopu
m.in. kolorystyka belki, ustawienie kolorów plusów i minusów, logo wykopu, wygląd liczby wykopalisk w belce, styl powiadomień (pomarańczowy), klasyczne paski przewijania zamiast nowych, ukrycie przycisku "Główna", wyświetlenie przycisków "Mikroblog" i "Hity", dodanie "+" przed plusami w znaleziskach i.t.p.  

- `📱💻Edytor odpowiedzi: ukryj przycisk WYCZYŚĆ`  
Podczas pisania lub przy próbie wysłania komentarza można niechcąco wcisnąć przycisk "WYCZYŚĆ" który kasuje całą napisaną treść.

![image](https://user-images.githubusercontent.com/123825950/215966626-8d327d60-67cf-4fdf-ad5b-fb1485bbaf90.png)

- `Edytor odpowiedzi dostosowuje wysokość do długości tekstu`  
Podczas pisania dłuższego tekstu okienko edytora powiększało się ale tylko do pewnego momentu. Było zbyt niskie i trudno się w nim pisało. Od teraz im więcej napiszesz, tym większe ono będzie. Miejsca nie zabraknie.



Czarne listy:
- czarnolistowanie tagów
Po wejściu na wpis bezposrednio z adresu URL zawierający czarnolistowany tag, wpis i tak się wyświetli, nie będzie blokowany. Do tej pory po wejściu na czarnolistowany wpis była pusta strona. 


- czarna lista nie będzie usuwała żadnych wpisów z czarnolistowanymi tagami na **profilach uzytkowników** (widzimy wszystko co ktoś zapostował).

- **Testowanie czarnych list**  
Rozróżnienie kolorami obramowania każdego ze sposób blacklistowania - kolor informuje jaka regula zostala zastosowana do zablokowania wpisu / komentarzu / znaleziska  

zielony - brak tagów we wpisie  
fioletowy - czarnolistowany tag  
czerwony - czarnolistowany użytkownik    

![image](https://user-images.githubusercontent.com/123825950/215964491-61468626-9651-43d4-9b92-045ab749db3b.png)


- Powiadomienia [do tej funkcji potrzebny jest zainstalowany Wykop ❎]   
Jeśli wszystkie powiadomienia z wołań/tagów w okienku powiadomień (czyli maks. 5) są przeczytane - usuwa ikonkę liczby powiadomień.  
Powiadomienia nieprzeczytane (powyżej 5.) są nadal, ale trzeba i tak wejść na stronę [wykop.pl/powiadomienia](http://wykop.pl/powiadomienia)  
  
![image](https://user-images.githubusercontent.com/123825950/215963326-440aa849-d079-4b27-8faf-7c81ee7d7241.png)

- 2 nowe logo  
![image](https://user-images.githubusercontent.com/123825950/215963536-5ad57af4-1ff7-401b-b687-8610520cfc94.png)


- [FIX] 💻📱 Naprawienie błędu uniemożliwiającego zainstalowanie Wykop X w Mozilla Firefox  

![image](https://user-images.githubusercontent.com/123825950/215972086-eb1a3188-ba17-444d-bfed-02600cf3701e.png)



- [FIX] 💻 Przy włączonej opcji `💻Główna: liczba komentarzy pod liczbą wykopów` liczba komentarzy w Wykopalisku była zbyt wysoko i najeżdżała na przycisk do głosowania i zakopywania [[zgłoszenie](https://wykop.pl/wpis/70234085/wykop-x-2-3-12-nowe-funkcje-wykopwnowymstylu-ukryc#249237085): @ultrasonic]  

- [FIX] Naprawienie wyświetlania menu powiadomień, wiadomości i profilu gdy właczona jest opcja "`Górna belka - ukryj przy przewijaniu`"



# [Wykop XS 1.3.0]  
- `❎ Edytor odpowiedzi: pokazuj liczbę obserwujących tagi`

Podczas pisania komentarza po wpisaniu # i początku nazwy pojawia się lista podpowiedzi tagów wraz z liczbą obserwujących dany tag użytkowników wraz z graficzną reprezentacją
- na czerwono - tag obserwowany przez < 100 osob
- na pomarańczowo - tag obserwowany przez 100 < x < 500 osób
- na zielono dla najpopularniejszych tagów powyżej > 500 osób
Zakres wskaźnika to 100% = minimum 1000 osób obserwująych tag

Podziękowania dla [@xXdeepfriedXx](https://wykop.pl/ludzie/xXdeepfriedXx), który wyraził chęć połączenia jego skryptu do Wykop X. 
Drobne modyfikacje i dostosowanie kodu do Wykop X z mojej strony.

Działanie: https://streamable.com/gi7r61

![image](https://user-images.githubusercontent.com/123825950/215962998-2b85bc6f-ecb2-4e66-abd7-a2daf35300cc.png)


 
❎Belka: pokaż przycisk + (dodaj wpis na Mirko)  
❎Belka: pokaż przycisk + (dodaj Znalezisko)  
❎Belka: pokaż przycisk "Hity  
❎Belka: pokaż przycisk "Mój Wykop  

![image](https://user-images.githubusercontent.com/123825950/218308652-dfe71fe7-2519-4137-bcfd-06855779e6af.png)



***



# [2.3.9]
- W powiadomieniu o wołaniu do wpisu/komentarza wyróżniony jest przycisk "komentarz" przenoszący bezpośrednio do komentarza, a nie na samą górę wpisu.

- Naprawienie wyświetlania menu powiadomień, wiadomości i profilu gdy właczona jest opcja "Górna belka - ukryj przy przewijaniu"

***

# [2.3.8]
Testowanie blacklist. Przy włączonej opcji wpisy, komentarze i znaleziska nie będą ukrywane, tylko wyróżnione grubą kolorową ramką. 
Kolorowe oznaczenie oznacza, że dany wpis/komentarz/znalezisko zostało zakwalifikowane przez czarną listę i nie będzie on wyświetlany.

ramka fioletowa - czarnolistowany tag
ramka czerwona - czarnolistowany użytkownik"""
ramka zielona - brak taga we wpisie

- Zmiana - blacklista nie będzie teraz usuwała żadnych wpisów z czarnolistowanymi tagami na profilach uzytkowników (na jego profilu widzimy wszystkie posty).

- Blacklisty: naprawienie błędu, który powodował brak okienka edycji własnego wpisu
- Blacklisty: naprawienie błędu, który usuwał bardzo dużą część komentarzy pod znaleziskami
- Blacklisty: z głównej usunięte zostaną wpisy z mikrobloga, które mają czarnolistowany tag
- Blacklisty: z sidebarów (aktywne, gorące itd) usunięte są wpisy z mikrobloga zawierające czarnolistowany tag
zmiana działania czarnolistowania tagów - po wejściu na wpis zawierający czarnolistowany tag, wpis i tak się wyświetli, nie będzie blokowany.

***

# [2.3.7]
- W trybie "Wstydzę się wykopu" zamienia przycisk "Mój Wykop" na "Mój Serwis"
"Zwiększenie czytelności menu konfiguracji Wykop X. 

- Funkcje dotyczących tych samych elementów zostały pogrupowane w menu ustawień Wykop X
(osobno są np. opcje zmieniające Górną belkę, osobno są zmieniające lewe menu, osobno dotyczące prawego sidebara itd.)

Do każdej opcji zostały dodane ikonki 💻 i/lub 📱 oznaczające, że ta funkcja działa w przeglądarce na komputerze / na smartfonie."

Ikonka ⭐ oznacza niedawno dodaną funkcję.

***

# [2.3.5]
- fixy dotyczące górnej belki nawigacyjnej. 
- logo wykop + wersja Wykop X
- poprawienie zbędnego artefaktu nad liczbą znalezisk w belce górnej

***

# [2.3.4]
Zmiana logo wykopu
- nowe logo: Chomik
- nowe logo: Mucha
- nowe logo: Kolorowy wykop
- każde animowane logo (GIF) jest teraz oznaczone znaczkiem ⁽ᴬ⁾
- przy włączonym domyślnym logo Wykopu można zmienić kolor i przeźroczystość logo (sygnet + logotypu)
- po najechaniu na logo jest ono podświetlone, do tej pory było statyczne i nie widać było interakcji

- lepsze odróżnienie wpisów Wyróżnionych mireczków w sekcji Aktywne wpisy w prawym sidebarze
- osobne wpisy z mikrobloga są od siebie delikatnie oddzielone w prawym sidebarze
- fixy dotyczące górnej belki nawigacyjnej
- naprawienie niedziałającego ukrywania górnej belki nawigacyjnej podczas scrollowania strony spowodowanego błędem innej skórce
- poprawki trybu "Wstydzę się wykopu" - do przycisku "vote down" ("Zakop") przywrócono liczbę wykopów 
- poprawki trybu "Wstydzę się wykopu" - przycisk "vote up"


# [2.3.3]
🔥 Mój Wykop - przycisk na górnej belce

- poprawki przy wyświetlaniu plusów wyróżnianych Mireczków

⭐Główna: nie ucinaj długich opisów znaleziska. Wyświetlaj cały opis.

# [2.3.2]
⭐ Wyświetlaj menu kontekstowe wpisów i komentarzy jako przyciski obok siebie 
- dotyczy list wybierania: 
Gorące [2h, 6h, 12h, 24h] 
Główna [Najnowsze, aktywne]
Wykopalisko [Najnowsze, aktywne, wykopywane, komentowane]


- Po wejściu w gorące na mikroblogu wyświetla listę [2h, 6h, 12h, 24h] do wybrania zakresu
- Do działania niezbędny jest userscript: https://greasyfork.org/en/scripts/458860-wykop-x (działa w https://www.tampermonkey.net/#download)

# [2.3.1]
⭐Tryb testowania blacklisty - włącz, jeśli chcesz sprawdzić co jest blokowane
🔥 Blacklisty - blokuje znaleziska według blacklistowanych #tagów


# [2.3.0]
🔥 BLACK LISTY - działająca CZARNA LISTA #tagów i użytkowników 
- blacklistuj użytkownika (wpisy, komentarze, znaleziska na głównej)
- blacklistuj tagi (wpisy na mikroblogu, znaleziska na głównej)

⭐ Ukrywanie wpisów na Mikroblogu, które nie mają w treści żadnego tagu #

UWAGA. Blacklistowanie wpisów na Mirko po #tagu niestety nie zadziała w przypadku, gdy #tag ukryty jest w dalszej części wpisu ukrytej pod przyciskiem "POKAŻ CAŁOŚĆ".
Niestety dopóki nie klikniesz w ten przycisk, w kodzie strony nie ma tego #taga - jest on wczytywany dopiero po kliknięciu. 
Dlatego jeśli jest tam #tag na czarnej liście - wpis zostanie ukryty po kliknięciu przycisku "POKAŻ CAŁOŚĆ".


# [2.2.1]
⭐ ukrywanie w menu bocznym zwijaczy "Kategorie" i "Kategorie własne"
⭐ ukrywanie w menu bocznym przycisków "Hity", "Obserwowane", "Ulubione"

- zmiana kolejności opcji w menu konfiguracji:
-- 1. jako pierwsze - opcje wspólne (czyli działające i na smartfonie i na komputerze)  
-- 2. 📱 opcje polecane do włączenia na smartfonie
-- 3. 💻 opcje polecane do włączenia na komputerze


# [2.2.0]
⭐ "Oddziel białka" - jeśli Twój wpis lub komentarz zaplusuje Michał Białek to od razu to zobaczysz
- poprawka błędu przy najechaniu kursorem na "Wykopalisko"
- usunięto funkcję "Sortuj 2 komentarze pod wpisem chronologicznie" - bo m__b naprawił już :)

# [2.0.18]
- poprawki w ukrywaniu tagów w znaleziskach
⭐Mirko: ukryj menu akcji
⭐Mirko: ukryj akcję "Umieść na FB"
⭐Mirko: ukryj akcję "Umieść na TT"              
⭐Mirko: ukryj akcję "Zgłoś"
⭐Paski przewijania
⭐Główna: liczby komentarzy i wykopów razem obok znaleziska
⭐Mikroblog - komentarze pod wpisami 
- możliwość ukrycia obu lub jednego z komentarzy pod wpisami
- można tez ukryć przycisk "Pokaż komentarze"
⭐liczba wykopalisk wygląda jak na starym wykopie
⭐można zmienić wygląd liczby wykopalisk lub całkowicie ją schować


# [2.0.17]
⭐ Sortowanie w mikroblogu 2 najbardziej plusowanych komentarzy chronologicznie, a nie wg liczby plusów
⭐ Ustaw nowe logo wykopu jednym z przygotowanych plików (⌐ ͡■ ͜ʖ ͡■)
⭐ Zmień logo na dowolny plik z internetu. 
Ustawiając własny plik wpisz adres URL pliku ujmując go w cudzysłów np.tak: "https://i.imgur.com/VeMb5Qg.png"

# [2.0.16]
⭐Menu po lewej stronie: 
   - Zawsze pokazuj
   - Nie pokazuj
   - Autoukrywanie (🔥 wypróbuj koniecznie)
       Autoukrywanie menu to funkcja podobna do "Autoukrywania paska zadań" znana z Windows. 
       Menu jest schowane po lewej stronie. 
       Po najechaniu myszą pokazuje się. Przycisk ☰ jest ukryty.
       Menu zachowuje się tak jak w aplikacji mobilnej na Androida

- poprawka przy wyświetlaniu i ukrywaniu domyślnych kategorii



❗ Sortuj 2 komentarze chronologicznie  ---- NIE UŻYWAJ TEJ FUNKCJI PODCZAS NORMALNEGO KORZYSTANIA Z WYKOPU.

Po wczorajszej zmianie na Mikroblogu wyświetlane są dwa najbardziej plusowane komentarze.
Są jednak one sortowane według liczby plusów zamiast chronologicznie od najstarszego XD

Po włączeniu tej funkcji te 2 komentarze są już posortowane poprawnie - najpierw starszy, potem nowszy.
Funkcja ta pokazuje, że da się to osiągnąć nawet wyłącznie za pomocą Stylusa. 

UWAGA, jest do wersja tylko do testów, ponieważ bardzo obciąża komputer i działa tylko
w zakresie komentarzy o ID: 249055000 do ID: 249075000
co pokrywa się z 20 tys. komentarzy - zaledwie kilkunastoma ostatnimi godzinami na wykopie.

NIE UŻYWAJ TEJ FUNKCJI PODCZAS NORMALNEGO KORZYSTANIA Z WYKOPU.


Jeśli chcesz płynnie i szybko działające sortowanie tych 2 komentarzy chronologicznie
ZAINSTALUJ prosty skrypt JavaScript "Wykop X", 
który robi tylko to - sortuje chronologicznie komentarze na mikroblogu xD

https://greasyfork.org/en/scripts/458860-wykop-x

Zainstaluj rozszerzenie Tampermonkey w swojej przeglądarce: https://www.tampermonkey.net/

Szczegóły opisane we wpisie na Mikroblogu.


# [2.0.15]
⭐Belka: ukryj przycisk ☰ otwierający menu po lewej stronie
⭐Belka: ukryj przycisk"Wykopalisko" i liczbę nowych wykopalisk
⭐Belka: ukryj przycisk "Mikroblog"
⭐Belka: ukryj ikonkę ✉ panelu wiadomości prywatnych
⭐Belka: ukryj ikonkę 🔔 panelu powiadomień
⭐Belka: ukryj avatar - zamień obrazek Twojego profilu na ikonkę 🔽

❌Usunięto opcję: Ukryj przycisk "Nowości"


# [2.0.13]
⭐Główna: ukryj nick i źródło
💻( ͡° ͜ʖ ͡°) Napraw tagi 

# [2.0.12]
⭐Nie zmieniaj kolorów kategorii 
- Nie zmieniaj kolorów belki górnej i lewego menu po przejściu do jednej z domyślmych kategorii



# [2.0.7]
✔ możliwość ukrycia pojedynczych kategorii domyślnych 
Na przykład: można ukryć wszystkie domyślne kategorie zostawiając tylko "Technologia" i "Ciekawostki"

# [2.0.5]
Strona główna:
✔ możliwość **ukrycia tagów przy każdym znalezisku**
✔ możliwość ukrycia **daty dodania znaleziska** (ta data jest błędna i nie ma nic wspólnego z rzeczywistością XD)

Classic wykop (zobacz dołączony obrazek)
✔ Wyraźne powiadomienia w stylu klasycznego wykopu **przy kategoriach**
✔ Wyraźne powiadomienia w stylu klasycznego wykopu **przy powiadomieniach z wołania**
✔ Wyraźne powiadomienia w stylu klasycznego wykopu **przy powiadomieniach nowych wiadomości PM**


# [2.0.0]
- zintegrowanie wszystkich modów "Wykop X" w jeden
- możliwość włączenia/wyłączenia dowolnej funkcji w ustawienich stylusa


# [1.1]
- Odległość między wpisami została nieco zmniejszona (była zbyt duża)
- Zaokrąglone rogi we wpisach i komentarzach zostały przywrócone




***

Ta strona dostępna jest pod skróconym URL:   
http://changelog.wykopx.pl  

***
