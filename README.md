# New Service 
# Dokumentacja rozwoju nowej usługi medycznej.

## Opis usługi medycznej oraz dokumentów stworzonych w projekcie.
Charakterystyka usługi: Tele-apteka
Projekt skupia się na wdrożeniu innowacyjnej usługi Tele-apteki, która stanowi pomost między tradycyjną farmacją a nowoczesną telemedycyną. Usługa ta jest dedykowana szczególnie osobom starszym, niepełnosprawnym oraz mieszkańcom terenów z ograniczonym dostępem do aptek stacjonarnych.

Wykaz stworzonych dokumentów:
README.md: Strona powitalna projektu z podstawowymi informacjami.

opis_usługi.txt: Kompleksowy dokument zawierający definicję usługi, jej cele oraz szczegółową sekcję korzyści dla pacjenta (oszczędność czasu, dostępność).

plan_wdrożenia.txt: Harmonogram prac podzielony na etapy (IT, szkolenia, marketing, start).

ryzyka.txt: Analiza SWOT w pigułce – identyfikacja zagrożeń związanych z bezpieczeństwem danych i barierami technologicznymi.

kampania_marketingowa.txt: Strategia promocji w mediach społecznościowych i tradycyjnych.

ankieta_pacjentów.txt: Narzędzie badawcze do weryfikacji potrzeb rynku przed pełnym uruchomieniem usługi.

## Instrukcje dotyczące pracy z repozytorium, w tym jak pobrać repozytorium, nawigować po gałęziach oraz jak przywrócić wcześniejsze wersje dokumentów.

1. Pobieranie projektu (Klonowanie)
Aby uzyskać lokalną kopię całego projektu wraz z jego historią, należy użyć polecenia:

git clone https://github.com/OlaKarmel/new_service_PD5358.git

1. Nawigacja między etapami (Gałęzie)
Projekt rozdziela prace nad dokumentacją ogólną od strategii promocyjnej:

Przejście do dokumentów marketingowych: git checkout marketing

Powrót do głównej dokumentacji (planu wdrożenia): git checkout master

3. Przywracanie wcześniejszych wersji (Rollback)
Jeśli zajdzie potrzeba wycofania zmian lub sprawdzenia poprzedniego stanu pliku:

Podgląd historii: git log --oneline (wyświetla listę zmian i ich identyfikatory).

Przywrócenie konkretnego pliku: Aby przywrócić plan_wdrożenia.txt do stanu z konkretnego commitu:

git checkout <ID_commitu> -- plan_wdrożenia.txt

## Informacje o wykorzystanych poleceniach GIT i ich zastosowaniach w projekcie (np. dodawanie plików, tworzenie gałęzi, scalanie).

Zad 1: Utwórz repozytorium projektu 
Utwórz nowe repozytorium lokalne o nazwie "new_service". Repozytorium to posłuży do zarządzania dokumentacją rozwoju nowej usługi medycznej. 
Po utworzeniu repozytorium wykonaj pierwszy commit, który zainicjuje projekt.

	mkdir new_service
	cd new_service
	git init
	echo -e "# New Service\nDokumentacja rozwoju nowej usługi medycznej." > README.md
	git add README.md
	git commit -m "Initial commit"



Zad 2 Utwórz i dodaj pliki początkowe
W repozytorium "new_service" utwórz dwa pliki tekstowe:

opis_usługi.txt – Plik ten ma zawierać krótki opis usługi medycznej, którą zamierzasz wprowadzić.

    cat > opis_usługi.txt << 'EOF'
    Nazwa usługi: Tele-apteka
    Opis: Tele-apteka to nowoczesna usługa zdalnej obsługi farmaceutycznej, która umożliwia pacjentom zamawianie leków na receptę oraz uzyskiwanie informacji na temat ich stosowania bez konieczności wizyty w aptece. Kontakt z farmaceutą odbywa się za pośrednictwem wideokonferencji, telefonu lub komunikatorów internetowych.
    Cele: Zwiększenie dostępności usług farmaceutycznych, szczególnie dla osób z ograniczoną mobilnością, oraz poprawa komfortu i bezpieczeństwa pacjentów.
    EOF

plan_wdrożenia.txt – Plik ten powinien zawierać plan działań niezbędnych do wdrożenia usługi.

    cat > plan_wdrożenia.txt << 'EOF'
    Etapy wdrożenia:
    1. Przygotowanie infrastruktury IT - do 30 czerwca 2026 r.
    2. Szkolenie personelu - do 15 lipca 2026 r.
    3. Kampania informacyjna dla pacjentów - do 1 sierpnia 2026 r.
    4. Uruchomienie usługi - 15 sierpnia 2026 r.
    EOF

Dodaj te pliki do repozytorium i wykonaj commit o treści "Dodano opis usługi i plan wdrożenia". 

    git add opis_usługi.txt plan_wdrożenia.txt
    git commit -m "Dodano opis usługi i plan wdrożenia"


Zad 3 Utwórz nowy plik moje_notatki.txt. Ten plik ma być ignorowany przez GIT. W tym celu dodaj odpowiedni wpis do pliku .gitignore.

    touch moje_notatki.txt
    echo "To są moje prywatne notatki." > moje_notatki.txt
    echo "moje_notatki.txt" > .gitignore

    git add .gitignore
    git commit -m "Dodano .gitignore i zignorowano plik moje_notatki.txt"


Zad 4 Utwórz katalog images

Ten katalog na razie będzie pusty, ale ma być śledzony przez GIT. W tym celu dodaj odpowiedni plik .gitkeep do tego katalogu. 

    mkdir images
    touch images/.gitkeep
    git add images/.gitkeep
    git commit -m "Dodano katalog images z plikiem .gitkeep"

Zad 5 Zaktualizuj opis_usługi.txt

Dodaj nową sekcję o nazwie "Korzyści dla pacjentów", opisującą korzyści wynikające z telekonsultacji.
Po dodaniu sekcji wykonaj commit o treści "Dodano sekcję korzyści dla pacjentów".

    cat >> opis_usługi.txt << 'EOF'
    Korzyści dla pacjentów:
    - Oszczędność czasu dzięki braku konieczności dojazdu.
    - Szybszy dostęp do specjalistów.
    - Możliwość uzyskania porady z dowolnego miejsca.
    EOF
    git add opis_usługi.txt
    git commit -m "Dodano sekcję korzyści dla pacjentów"

Zad 6 Utwórz nowy plik ryzyka.txt

W pliku tym wypisz potencjalne ryzyka związane z wprowadzeniem usługi.

Dodaj plik do repozytorium i wykonaj commit o treści "Dodano analizę ryzyk dla usługi".

    git add ryzyka.txt
    git commit -m "Dodano analizę ryzyk dla usługi"

Zad 7 Utwórz nową gałąź marketing
  
W tej gałęzi utwórz plik kampania_marketingowa.txt zawierający plan kampanii promującej usługę.
Dodaj plik i wykonaj commit o treści "Dodano plan kampanii marketingowej".
    git checkout -b marketing
    git add kampania_marketingowa.txt
    git commit -m "Dodano plan kampanii marketingowej"

Zad 8 Utwórz plik, który zawiera pytania do ankiety dla pacjentów na temat ich oczekiwań i opinii o telekonsultacjach.


Dodaj plik i wykonaj commit o treści "Dodano ankietę dla pacjentów".
    git add ankieta_pacjentów.txt
    git commit -m "Dodano ankietę dla pacjentów"

Zad 9 Scal gałąź marketing z główną gałęzią
Po scaleniu wykonaj commit scalający o treści "Scalono gałąź marketing z główną gałęzią".
    git checkout master
    git merge marketing
    git commit --amend -m "Scalono gałąź marketing z główną gałęzią"

Zad 10 Do katalogu images zapisz przykładowe logo swojego serwisu (wskazówka: możesz wygenerować unikalne logo za pomocą sztucznej inteligencji)

Skonfiguruj GIT tak, aby traktował ten plik jako binarny.
    git config --global diff.png.binary true
    echo "*.png binary" >> .gitattributes
    git add .gitattributes
    git commit -m "Dodano konfigurację plików binarnych i logo"

Zad 11 Dodaj tag do repozytorium, aby oznaczyć gotową wersję dokumentacji jako "v1.0 - Gotowy plan wdrożenia usługi medycznej" 
    got tag "v1.0-Gotowy-plan-wdrożenia-usługi-medycznej"

Zad 12 Stwórz zdalne repozytorium na GitHub o nazwie "new_service_PD1234", gdzie w miejsce PD1234 wstawisz swój numer słuchacza.

Zad 13 Połącz lokalne repozytorium ze zdalnym i wypchnij wszystkie zmiany, w tym tag "v1.0", na GitHub 

    git remote add origin https://github.com/OlaKarmel/new_service_PD5358.git
    git branch -M master
    git push -u origin master
    git push origin --tags

## Opis napotkanych problemów (jeśli wystąpiły) oraz sposobów, w jaki je rozwiązałeś, np. problemy z konfliktami podczas scalania.
Brak

