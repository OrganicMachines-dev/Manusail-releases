# Składniki zewnętrzne Manusail 1.0.0

Licencja Manusail dotyczy własnych części aplikacji. Poniższe składniki zachowują własne licencje i oznaczenia praw autorskich. W [materiałach wydania](https://github.com/OrganicMachines-dev/Manusail-releases/releases/tag/1.0.0) znajdziesz archiwum `Manusail-1.0.0-OSS.zip` z tekstami licencji, informacjami autorów, wykazami bibliotek i źródłami oraz osobne archiwa źródeł LanguageTool i OpenJDK.

## Sprawdzanie tekstu

| Składnik | Warunki i źródła |
| --- | --- |
| [LanguageTool 6.8](https://github.com/languagetool-org/languagetool/tree/v6.8) — `languagetool-core`, `language-en`, `language-pl` | LGPL 2.1 lub późniejsza. Kod i pliki budowania w archiwum LanguageTool. Moduły dodatkowe `language-de`, `language-es`, `language-fr`, `language-pt` są pobierane oddzielnie. |
| [english-pos-dict 0.6](https://github.com/languagetool-org/english-pos-dict/tree/2c68994244eba9f54a0b561b9213c60c6cbf9c6c) | LGPL 2.1. Dane źródłowe w archiwum OSS. |
| [OpenRegex 1.1.1](https://github.com/knowitall/openregex/tree/v1.1.1) | LGPL 3.0. Kod i skrypt budowania w archiwum OSS. |
| [Hunspell dla Javy 2.1.2](https://gitlab.com/dumonts/hunspell-java) | Powiązania Java na Apache 2.0. Natywny [Hunspell](https://github.com/hunspell/hunspell/tree/1180421f50f211984211e968eb6801ffd3390b8f) ma odrębną licencję MPL 1.1 / GPL / LGPL. W archiwum OSS znajduje się kod podmodułu wskazanego przez projekt powiązań. |
| JNA i JNA Platform 5.12.1 | Dostępne na LGPL 2.1 lub późniejszej albo Apache 2.0. Dla tej dystrybucji wybrano Apache 2.0. |

Słowniki i dane wewnątrz modułów mają także własne warunki. Polski słownik Hunspell udostępniono na licencjach alternatywnych GPL, LGPL, MPL i CC ShareAlike. Dane PoliMorf mają licencję typu BSD. Zobacz pliki README w katalogach zasobów modułów i w `notices`.

## Pozostałe składniki

- Środowisko OpenJDK 25 podlega GPL 2 z wyjątkiem Classpath dla wskazanych plików. Teksty licencji, wyjątki i informacje o składnikach środowiska znajdują się w katalogu `legal` środowiska Java.
- `javax.activation-api` 1.2.0, `javax.annotation-api` 1.3.2, `jaxb-api` 2.3.1 i `com.sun.xml.bind:jaxb-core` 2.3.0.1 oferują CDDL lub GPL 2 z wyjątkiem Classpath. Korzystamy z opcji CDDL. Źródła znajdują się w `sources`.
- Walidator EPUBCheck 5.4.0 zawiera m.in. Saxon-HE 11.4 (MPL 2.0). Źródła Saxon-HE są w `sources`, a lista bibliotek walidatora w `epubcheck.txt`.
- Kotlin, Compose Multiplatform, AndroidX, Ktor i Apache PDFBox są dostępne na Apache 2.0. Informacje o bibliotekach JVM pochodzą z metadanych projektów i plików dystrybucji. W przypadku licencji alternatywnych obowiązują warunki wybranej opcji.
- Licencje fontów i wzorców dzielenia wyrazów znajdują się w `licenses`. W przypadku polskich wzorców wybrano MIT.
- Pobierany osobno silnik llama.cpp podlega MIT. Modele AI i dodatkowe pakiety wykonawcze mają własne warunki dostawców.

## Wymiana bibliotek LGPL

Możesz modyfikować biblioteki i używać ich zgodnych zamienników oraz analizować działanie połączonego programu w celu debugowania zmian. Aby sprawdzić zmodyfikowaną wersję, pracuj na kopii instalacji. Zamknij aplikację i w katalogu `app` na Windows lub `Manusail.app/Contents/app` na macOS zastąp odpowiedni JAR wersją zgodną z jego interfejsem. Zachowaj nazwę pliku wskazaną w `Manusail.cfg`. Zmiana może unieważnić podpis pakietu. Możesz też uruchomić klasę `manusail.app.MainKt` w JDK 25, używając ścieżek klas i opcji z konfiguracji programu. Zachowaj oryginalne pliki, aby móc przywrócić instalację.
