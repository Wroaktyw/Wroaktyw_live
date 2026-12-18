WROAKTYW LIVE - panel scouta v14 (posprzątana struktura PWA)

CO ZMIENIONO W v14
- zachowano oryginalne ikony boiska + LIVE w folderze icons/ (odrębne od ikony głównej aplikacji),
- usunięto zduplikowane pliki PNG z katalogu głównego,
- usunięto stare, zagnieżdżone archiwum wroaktyw-live-pwa.zip,
- usunięto 3 osadzone obrazy base64 z index.html i zastąpiono je ścieżkami do folderu icons/ (index.html zmniejszył się z 211 KB do ~62 KB),
- podbito pamięć podręczną Service Workera (sw.js) do wroaktyw-live-v14.

STRUKTURA PLIKÓW
- index.html
- manifest.webmanifest
- sw.js
- README.txt
- icons/ (icon-180.png, icon-192.png, icon-512.png, icon-maskable-512.png, wordmark.png)

JAK PRZETESTOWAĆ (bez Supabase)
1. Wgraj zawartość paczki do repozytorium (nadpisując stare pliki; usuń z repo stare duplikaty PNG i wroaktyw-live-pwa.zip).
2. Rozpocznij mecz, dodaj gola.
3. Wejdź w "Kolejka": wpis ma zielony ptaszek.
4. Zaznacz "Symuluj brak internetu", wróć do "Mecz", dodaj 2 zdarzenia: w Kolejce będą czerwone.
5. Odznacz "Symuluj brak internetu": przycisk "Uruchom kolejkę" się włączy. Dotknij go: ptaszki zmienią się na zielone.
6. Test na prawdziwym telefonie: tryb samolotowy zamiast pola symulacji.

NIEPRZETESTOWANE: praca z prawdziwą bazą Supabase (tryb real) i funkcją finish_match.
