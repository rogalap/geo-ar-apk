# Geo AR – pliki do instalacji

Aplikacja na Androida: obraz z aparatu, a na nim skały, gleby, sztolnie, szczyty, zabytki i szlaki terenu, na który patrzysz.
Obszar: Walim, Góry Sowie, Świdnica i okolice (25×25 km). Poza nim nie pokaże warstw.

**Wymagania:** Android 14 lub nowszy, procesor 64-bitowy (ARM), żyroskop. Najlepiej sprawdzona na Pixelu 10; na innych telefonach kierunek może być mniej dokładny.

**Prywatność:** aplikacja nie ma dostępu do internetu. Położenie i obraz zostają w telefonie.

## Instalacja z automatycznymi aktualizacjami

1. Zainstaluj [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest) (zwykle plik `app-arm64-v8a-release.apk`).
2. W Obtainium wybierz „Dodaj aplikację” i wklej: `https://github.com/rogalap/geo-ar-apk`
3. Zainstaluj Geo AR. Telefon raz poprosi o zgodę na instalowanie aplikacji z Obtainium.
4. W ustawieniach Obtainium włącz aktualizacje w tle. Jeśli telefon ich nie pozwoli, Obtainium powiadomi o nowej wersji.

## Instalacja jednorazowa

Pobierz plik APK z [najnowszego wydania](https://github.com/rogalap/geo-ar-apk/releases/latest) i go otwórz.

## Uwaga

Dane mogą być niedokładne lub nieaktualne. Nie wchodź na ich podstawie do sztolni i nie używaj ich do pomiarów.

## Źródła danych

- © współtwórcy OpenStreetMap (© OpenStreetMap contributors), https://www.openstreetmap.org/copyright
- Państwowy Instytut Geologiczny – PIB (Szczegółowa Mapa Geologiczna Polski 1:50 000, baza CBDG); GUGiK; Geoportal Dolny Śląsk
- polska Wikipedia (skróty artykułów), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pl); Wikidata; Yale Bright Star Catalogue
- produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved
- krój pisma Manrope, licencja OFL

## Dane z OpenStreetMap

Przetworzone dane OpenStreetMap z każdej wersji aplikacji są dostępne na licencji
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) jako plik `geo-ar-<wersja>-osm.zip`
przy wydaniu (punkty, ulice i budynki, szlaki, korytarze; CSV, współrzędne EPSG:2180).
Paczki danych regionów mają taki plik przy swoim wydaniu: `geo-ar-<paczka>-<data>-osm.zip`.

Pełne podpisy źródeł są w aplikacji: Menu → „Źródła i wersja”.
