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

