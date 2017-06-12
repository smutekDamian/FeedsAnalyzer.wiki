Welcome to the FeedsAnalyzer wiki!
### FeedsAnalyzer
  System do odpowiedniego przetwarzania danych z notek prasowych zapisanych w formacie csv jak i do pobierania nowych danych, tagowania ich według przyjętych reguł i zapisu ich do bazy danych. System oferuje również kilka metod służacych do wyodrębnienia z bazdy danych statystyk oraz zapisu tychże danych do plików csv gotowych do dalszej obróki -> np. generowaniu wykresów dzięki załączonym skryptom w języku R.
  
## Struktura systemu:
 * katalogi: 
   * Analysis - gotowe do generowania wykresów pliki csv po przeprowadzonej analizie
   * Feeds - pliki zawierające dane notek prasowych - nazwa odpowiada nazwie kodowej notki
   * TaggedFeeds - pliki Feeds po przeprowadzonym procesie tagowania
 * pliki orgs.csv, orgs_short.csv - zawierają słowniki do tagowania notek według organizacji
 * pliki Dico_Country_Free.csv i Dico_Ebola_Free.scv - pliki z tagami krajów i eboli
 * plik tagsAndCountries - zawiera pary trzy literowy skrótowiec - nazwa kraju -> plik służy do wstawienia tagów i krajów do tabel tags i countries
 * skrypt run.sh - uruchomienie spowoduje pobranie nowych notek --> uruchomienie klasy rss/Main
 * katalog src zawiera kod źródłowy systemu:
  * klasa analysis/AnalysisService zawiera metody do generowania statystyk/analiz
  * katalog csv - zawiera klasy do obslugi (zapisu i odczytu) plików csv przy użyciu biblioteki openCSV
  * katalog database - klasy POJO , klasa DAO do obsługi bazy, util -> gotowe metody do parsowania i wstawiania do bazy
  * katalog download - klasy do zapisu pobranych notek z kanałów rss
  * katalog rss - klasy do pobierania notek
  * tagger - moduł tagowania





