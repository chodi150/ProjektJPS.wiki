# Temat projektu
Implementacja gry w szachy z użyciem algorytmu Minimax z przycinaniem alfa beta

# Zaimplementowane algorytmy
## Funkcja oceny stanu
Wartość stanu jest liczona jako suma wartości poszczególnych figur przeciwnika pomniejszona o sumę wartości figur gracza.
Wagi poszczególnych figur:
* pion => 1
* skoczek => 3
* goniec => 3
* wieża => 5
* hetman => 9
* król => 1000

## Minimax
Podstawowym założeniem algorytmu Minimax dla problemu gry w szachy jest stworzenie drzewa, w którym korzeniem jest aktualny stan gry (definiowany jako aktualne rozmieszczenie figur gracza oraz przeciwnika na szachownicy), a kolejne węzły odpowiadają wszystkim stanom które można osiągnąć w jednym dozwolonym ruchu aktualnego gracza ze stanu rodzica. 
Drzewo rozwijamy do zadanej głębokości, ze względu na bardzo dużą ilość możliwych stanów. Dla każdego z liści obliczamy wartość stanu, korzystając z funkcji opisanej powyżej. Zadaniem komputera jest maksymalizacja funkcji oceny stanu, a zadaniem gracza jej minimalizacja. Przy wybieraniu następnego ruchu, komputer naprzemiennie analizuje zarówno swoje możliwe ruchy oraz możliwe ruchy gracza, w taki sposób, że zakłada najlepszy swój ruch (maksymalizujący funkcję oceny stanu) i przewiduje że gracz również wykona swój najlepszy możliwy ruch (minimalizujący funkcję oceny stanu). 
Wybierany jest ten stan, który po tylu ruchach ile wynosi głębokość, prowadzi do stanu o najwyższej wartości funkcji oceny stanu dla komputera. 

## Minimax z przycinaniem alfa beta
Modyfikacja powyższego algorytmu Minimax z uwzględnieniem przycinania alfa beta, pozwalająca na znaczne przyspieszenie działania algorytmu przy zachowaniu tej samej skuteczności. Przycinanie pozwala uniknąć rozwijania wszystkich stanów, nie są rozwijane stany, które nie miałyby szansy zostać wybrane (nie prowadzą do najlepszego możliwego ruchu dla komputera).
 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/AB_pruning.svg/1212px-AB_pruning.svg.png)
> źródło: https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/AB_pruning.svg/1212px-AB_pruning.svg.png

# Jak grać
![Szachownica](https://image.ibb.co/erdLVd/szachownica.jpg)

Figury gracza znajdują się u góry szachownicy.

Użytkownik w celu wykonania ruchu, podaje 2 cyfry odpowiadające rzędowi i kolumnie w których znajduje się figura, którą chce poruszyć oraz analogiczną sekwencję dla pozycji, w której chce umieścić figurę. 
Dla przykładu:
Aby poruszyć skoczkiem z pozycji (0,1) na pozycję (2,0), użytkownik powinien podać wartości:

Enter row of your figure to move
0
Enter column of your figure to move
1
Enter row where you want to move
2
Enter column where you want to move
0

Każdy wpisywany przez gracza ruch jest walidowany, tj. sprawdzane jest czy gracz posiada jakąkolwiek figurę na podanej pozycji oraz czy podany przez niego ruch jest możliwy dla tej figury.

Następnie wykonywany jest ruch komputera, po którym wyświetlana jest zaktualizowana szachownica, a użytkownik może podać następny ruch.

# Weryfikacja poprawności działania programu
Celem weryfikacji poprawności działania programu, napisane zostały 42 testy jednostkowe, walidujące różne możliwe scenariusze gry. 

# Wnioski
Po rozegraniu wielu partii szachów, stwierdzamy, że ciężko pokonać oponenta sterowanego przez komputer, a przycinanie alfa beta wpływa na zauważalne korzyści czasowe względem Minimaxa. 