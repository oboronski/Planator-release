# Planator
Pomoc do układania planu dla MISMaP/UW

Użycie:
1. Rozpakuj folder .zip
2. Wejdź na usosweb,  stwórz plan ze wszystkimi przedmiotami, które chcesz dodać do programu. Przejdź do widoku planu i wybierz tryb html nowy.
3. Pobierz stronę (prawy przycisk myszy -> zapisz stronę jako [albo podobnie]) i 
4. Umieść pobrany plik w folderze "main/plan_files" (w rozpakowanym folderze programu)
5. Znajdź plik wykonywalny odpowiedni dla twojego systemu i uruchom go (dla windows po prostu main.exe)

Komendy:
1. Help - wyjaśnia użycie komend (po angielsku). (argument -v dla więcej informacji)
2. select <numery> - wybiera przedmioty według podanych indeksów, np. select 1,2,3
3. deselect <numery> - odznacza wybrane przedmioty według indeksów, np. deselect 1,2,3
4. show - pokazuje listę wszystkich przedmiotów i ograniczeń czasowych oraz ich status (wybrany/nie)
5. solve [liczba] - wyświetla rozwiązania (plany zajęć), opcjonalnie podaje liczbę rozwiązań do wyświetlenia
6. add_custom_subject <nazwa> <grupa1,grupa2,...> - dodaje własny przedmiot z podanymi grupami
7. add_time_constraint <nazwa> <dzień,godzina_początkowa,godzina_końcowa> ... - dodaje ograniczenie czasowe (np. add_time_constraint "Poranki" poniedziałek,08:00,10:00 wtorek,08:00,10:00)
8. select_time_constraints <numery> - wybiera ograniczenia czasowe według indeksów, np. select_time_constraints 1,2
9. deselect_time_constraints <numery> - odznacza ograniczenia czasowe według indeksów, np. deselect_time_constraints 1,2
10. add_file <ścieżka_do_pliku> - dodaje nowy plik HTML do przetwarzania (nieprzetestowane!)
11. exit - kończy działanie programu

