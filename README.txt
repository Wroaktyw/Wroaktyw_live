WROAKTYW LIVE - panel scouta v13 (WERSJA TESTOWA: kolejka / Queue)

CO NOWEGO
- zakładki "Mecz" i "Kolejka" pod wynikiem,
- Kolejka to historia zdarzeń: zielony ptaszek = wysłano, czerwony = nie wysłano, żółty "…" = wysyłanie,
- po utracie internetu nowe zdarzenia dostają czerwone ptaszki, a nad zakładkami pojawia się czerwony pasek,
- gdy internet wróci, w Kolejce działa przycisk "Uruchom kolejkę": wysyła zaległe wpisy po kolei i zmienia ptaszki na zielone,
- "Koniec meczu" jest ostatnim wpisem kolejki (wysyła się po wszystkich zdarzeniach),
- bez konfiguracji Supabase serwer jest SYMULOWANY: w Kolejce jest pole "Symuluj brak internetu" do testów.

JAK PRZETESTOWAĆ (bez Supabase)
1. Wgraj folder (lub otwórz index.html). Rozpocznij mecz, dodaj gola.
2. Wejdź w "Kolejka": wpis ma zielony ptaszek.
3. Zaznacz "Symuluj brak internetu", wróć do "Mecz", dodaj 2 zdarzenia: w Kolejce będą czerwone.
4. Odznacz "Symuluj brak internetu": przycisk "Uruchom kolejkę" się włączy. Dotknij go: ptaszki zmienią się na zielone.
5. Test na prawdziwym telefonie: tryb samolotowy zamiast pola symulacji.

NIEPRZETESTOWANE: praca z prawdziwą bazą Supabase (tryb real) i funkcją finish_match.
