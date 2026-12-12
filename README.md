
node_modules/
dist/
mod/build/
mod/.gradle/
__pycache__/
launcher/resources/mods/*.jar

# Zorza Client

Launcher do Minecraft: Java Edition w stylu Lunar Client. **Wymaga kupionej gry**: logujesz się kontem Microsoft, a launcher przy każdym uruchomieniu sprawdza, czy konto ma licencję Minecraft Java Edition. Trybu offline nie ma.

Co potrafi:

- **FPS boost**: dokłada Sodium, Lithium, FerriteCore, ImmediatelyFast i EntityCulling (z Modrinth) oraz ustawia szybsze flagi Javy i wyższy priorytet procesu. Opcjonalnie raz ustawia lekką grafikę.
- **Własne mody**: przeciągasz pliki `.jar` (Fabric) na kartę „Mody”. Można je wyłączać i usuwać. Mody dokładane przez launcher leżą osobno, więc Twój folder `mods` zostaje nietknięty.
- **HUD**: FPS, CPS, ping, współrzędne, klawisze, zbroja, efekty mikstur, zegar, prędkość. Układ ustawiasz myszą w launcherze albo w grze (prawy Shift). Do tego zoom na klawiszu C.
- **Kosmetyki**: 4 peleryny, 3 pary skrzydeł, 2 aureole i 5 śladów cząsteczek, z podglądem 3D w launcherze.

## Najpierw przeczytaj: stan projektu

- Logika launchera (logowanie, sprawdzanie licencji, pobieranie gry, składanie polecenia startu, mody) ma 33 testy na symulowanych serwerach Microsoft, Mojang, Fabric i Modrinth. **Nie uruchamiałem jej z prawdziwym kontem ani z prawdziwą grą**, bo środowisko, w którym powstała, nie ma Minecrafta ani dostępu do tych usług.
- **Mod (HUD, kosmetyki, zoom) nie został skompilowany.** Pisałem go na Minecraft 26.3 na podstawie kodu bibliotek Fabric i NeoForge, ale bez kompilatora gry. Możliwe są drobne błędy kompilacji. Jeśli zbudowanie moda się nie uda, wklej mi log błędu, a poprawię (patrz „Budowanie”).
- HUD i kosmetyki działają tylko w **Minecraft 26.3**. Inne wersje (od 1.14) uruchomisz normalnie, z modami i FPS boost, ale bez HUD i kosmetyk Zorzy.
- Kosmetyki widzisz **tylko Ty**. Żeby widzieli je inni gracze, trzeba by serwera, który rozsyła wybory graczy. Tego w projekcie nie ma.

## Dwa kroki konieczne, żeby działało logowanie

Microsoft i Mojang wymagają, żeby każda aplikacja logująca do Minecrafta miała własny identyfikator. Launcher nie może go „pożyczyć” od innego programu, więc zrobisz go sam (zajmuje to kilkanaście minut).

**1. Zarejestruj aplikację w Azure**

1. Wejdź na https://portal.azure.com i zaloguj się kontem Microsoft (przycisk „Otwórz portal Azure” jest też w Ustawieniach launchera).
2. Wyszukaj **App registrations** (Rejestracje aplikacji) i wybierz **New registration**.
3. Nazwa: np. `Zorza Client` (nazwa **nie może** zawierać słowa „Minecraft”).
4. Supported account types: **Personal Microsoft accounts only**.
5. Redirect URI: typ **Public client/native (mobile & desktop)**, wartość `http://localhost`.
6. Po utworzeniu wejdź w **Authentication** i ustaw **Allow public client flows** na **Yes**.
7. Z karty **Overview** skopiuj **Application (client) ID**. To publiczny identyfikator, nie hasło.

Jeśli portal twierdzi, że nie masz katalogu (tenanta), załóż darmowe konto Azure. Może ono wymagać weryfikacji kartą. Microsoft co jakiś czas zmienia ten proces, więc wygląd ekranów może się różnić.

**2. Poproś Mojang o zatwierdzenie identyfikatora**

Wypełnij formularz https://aka.ms/mce-reviewappid (przycisk „Formularz zgody Mojang” w Ustawieniach). Do czasu zatwierdzenia ostatni etap logowania kończy się błędem 403 i launcher wyświetli komunikat o Application ID. Zatwierdzenie nie jest gwarantowane i bywa długie.

Gotowy identyfikator wpisz w launcherze: **Ustawienia → Application (client) ID**. Jeśli chcesz rozdawać instalator znajomym, wpisz go wcześniej w `launcher/src/config.js` (`MS_CLIENT_ID`), a będzie już w środku.

## Budowanie instalatora

### Najłatwiej: GitHub (nic nie instalujesz)

1. Załóż darmowe konto na github.com i nowe repozytorium (może być prywatne).
2. Wgraj do niego **całą zawartość** tego folderu, razem z ukrytym folderem `.github` (przeciągnij pliki na stronę repozytorium → *Commit changes*; albo użyj `git push`).
3. Wejdź w zakładkę **Actions**. Budowanie ruszy samo (albo: *Build Zorza Client → Run workflow*) i trwa kilka minut.
4. Otwórz zakończone uruchomienie, na dole w **Artifacts** pobierz `ZorzaClient-Setup`, rozpakuj i uruchom `ZorzaClient-Setup.exe`.

Zadanie „mod” może się zaświecić na czerwono, a instalator i tak powstanie, tylko bez HUD i kosmetyk. Wtedy otwórz zadanie „mod”, krok „Zbuduj mod”, skopiuj log błędu i wklej mi go.

### Lokalnie

- Launcher: Node.js 22+, potem `cd launcher`, `npm install`, `npm start`.
- Mod: JDK 25 i Gradle 9.9.2, potem `cd mod`, `gradle build`. Gotowy `mod/build/libs/zorza-client-1.0.0.jar` skopiuj jako `launcher/resources/mods/zorza-client.jar`.
- Instalator na Windows: `cd launcher`, `npm run dist` (wynik w `launcher/dist`).
- Testy: `cd launcher`, `npm test`.

Instalator nie jest podpisany certyfikatem, więc Windows SmartScreen pokaże ostrzeżenie. Wybierz „Więcej informacji”, potem „Uruchom mimo to”.

## Jak tego używać

1. **Zaloguj się przez Microsoft**: otworzy się przeglądarka, a launcher odbiera wynik przez adres `localhost`. Hasła nigdy nie widzi.
2. Wybierz wersję gry i kliknij **GRAJ**. Za pierwszym razem launcher pobiera grę, Javę od Mojang, Fabric Loader i zasoby (kilkaset MB).
3. **Mody**: przeciągnij `.jar` na kartę. Mody Forge i NeoForge są odrzucane, bo launcher używa Fabric. Przycisk „Otwórz folder gry” pokazuje, gdzie leżą pliki.
4. **HUD**: przeciągaj elementy po podglądzie, kółkiem zmieniaj rozmiar. W grze to samo otwiera prawy Shift.
5. **Kosmetyki**: wybierz i zapisz się samo. Podgląd obracasz myszą.
6. **Ustawienia**: pamięć RAM, rozdzielczość, FPS boost, ukrywanie launchera na czas gry, naprawa plików.

Jeśli któregoś moda wydajnościowego nie ma jeszcze dla Twojej wersji gry, launcher pomija go i zapisuje ostrzeżenie w „Dzienniku gry”.

## Bezpieczeństwo

- Logowanie w przeglądarce (OAuth z PKCE). Hasło nie przechodzi przez launcher.
- Token odświeżania jest szyfrowany przez system (w Windows DPAPI). Jeśli szyfrowanie jest niedostępne, nie trafia na dysk w ogóle. Do interfejsu tokeny nie docierają, a z dziennika gry są wycinane.
- Licencja Minecraft Java Edition jest sprawdzana przy każdym uruchomieniu gry.
- Pobierane pliki gry mają sprawdzane sumy SHA-1. Interfejs działa w piaskownicy Electrona z izolacją kontekstu i wąskim API.
- Mody z internetu to programy z dostępem do Twojego komputera. Instaluj tylko z zaufanych źródeł (np. Modrinth).

## Zasady Mojang

Zorza Client nie jest oficjalnym produktem Minecraft i nie jest zatwierdzony ani powiązany z Mojang ani Microsoft (ta informacja jest w launcherze). Według wytycznych Mojang nie wolno sprzedawać peleryn ani podobnych kosmetyk, więc kosmetyki w tym projekcie muszą pozostać darmowe. Szczegóły: https://www.minecraft.net/usage-guidelines

## Co jest w paczce

```
launcher/   aplikacja Electron (interfejs, logowanie, pobieranie gry, mody) i testy
mod/        mod Fabric dla 26.3 (HUD, kosmetyki, zoom, menu w grze)
tools/      make_textures.py: generuje tekstury peleryn, skrzydeł i aureoli
.github/    workflow, który buduje mod i instalator
```

Wszystkie tekstury są własnego autorstwa (generowane skryptem), więc możesz je swobodnie podmienić na własne pliki PNG o tych samych nazwach.
