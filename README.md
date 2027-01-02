# Porównanie wybranych metod uczenia maszynowego w wykrywaniu ataków sieciowych

Kod eksperymentów do pracy dyplomowej inżynierskiej.

- **Autorka:** Karolina Kaczmarczyk
- **Promotor:** dr hab. inż. Jerzy Domżał, prof. AGH
- **Uczelnia:** Akademia Górniczo-Hutnicza im. Stanisława Staszica w Krakowie, Wydział Informatyki, Elektroniki i Telekomunikacji, kierunek Cyberbezpieczeństwo

## Zakres

Notebook porównuje pięć algorytmów klasyfikacji: regresję logistyczną, drzewo decyzyjne, las losowy, metodę k najbliższych sąsiadów (KNN) i maszynę wektorów nośnych (SVM). Modele są uczone i oceniane na zbiorze CICIDS2017 w dwóch wariantach:

1. klasyfikacja binarna (ruch normalny/atak),
2. klasyfikacja wieloklasowa (7 klas), z porównaniem wariantu z metodą SMOTE i bez niej.

## Dane

Zbiór CICIDS2017 nie jest częścią repozytorium. Można go pobrać ze strony Canadian Institute for Cybersecurity: <https://www.unb.ca/cic/datasets/ids-2017.html> (archiwum `MachineLearningCSV`, 8 plików CSV).

## Uruchomienie

Notebook przygotowano w Google Colab.

1. Umieść 8 plików CSV na Dysku Google w folderze `MyDrive/CICIDS2017`.
2. Otwórz notebook w Colab i uruchom wszystkie komórki. Notebook sam zamontuje Dysk Google, a wykresy zapisze w folderze `MyDrive/CICIDS2017_wyniki`.

Przy uruchomieniu poza Colab trzeba zmienić ścieżkę `DATA_DIR` w sekcji 4 i usunąć montowanie Dysku Google.
