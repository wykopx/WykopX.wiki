# Lista błędów na https://doc.wykop.pl


- ## ❌ - /profile/users/{username}/observed/tags/menu
Nie ma takiego endpointa. Prawidłowy endpoint to: - /profile/menu/tags

<img width="870" height="116" alt="image" src="https://github.com/user-attachments/assets/f6f026f5-a02a-49c6-8df3-f500d99a9cbd" />

<img width="1000" height="243" alt="image" src="https://github.com/user-attachments/assets/68277bf8-47d2-42f0-8ed6-9d882056050a" />



- ## ❌ - /profile/menu/tags
Ten endpoint pokazujący listę przypiętych, obserwowanych tagów (w menu po lewej)  nie jest w ogóle wymieniony na doc.wykop.pl



- ## ❌ /hits/entires 
Literówka, oczywiście poprawny endpoint to /hits/entries

<img width="505" height="209" alt="image" src="https://github.com/user-attachments/assets/9c16404c-0b00-4e65-bf8b-3542aab499d9" />

<img width="860" height="306" alt="image" src="https://github.com/user-attachments/assets/f1d2024d-0003-4dbc-afb6-f026c7e8d6ca" />


- ## ❌ /links parametry "category" i "bucket"

Po usunięciu nowej funkcji dodanej w 2023 wraz z nową wersją wykopu, dokumentacja nadal wspomina o parametrach, które nie są już obsługiwane - przy pobieraniu znalezisk parametry category oraz bucket powinny być usunięte, ponieważ nie działają.   


przykład:   

https://wykop.pl/api/v3/links?type=upcoming&category=motoryzacja   
https://wykop.pl/api/v3/links?type=upcoming&bucket=20k0dkmm2420k0dkmm24   
   

<img width="775" height="514" alt="image" src="https://github.com/user-attachments/assets/15bc6ecd-4851-4bae-90d7-a707712f506a" />

