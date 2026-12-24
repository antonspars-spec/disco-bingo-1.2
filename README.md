# Disco Bingo v1.7 (created by Anton)

- **Titelmusik (`midnight_jackpot.mp3`):** Läuft im Loop in Lobby/Vorbereitung und stoppt automatisch, sobald die Runde mit **SET — Start** startet.
- **Bingo-Jingle (`winning_hand.mp3`):** Startet bei jedem Bingo, pausiert automatisch den laufenden Song im Host-Player (`#hostAudioPlayer`) sowie die Titelmusik und setzt den Song nach Ende (falls er vorher lief) wieder fort.
- **Hinweis zu den Audio-Dateien:** Lege deine beiden Dateien als `public/audio/midnight_jackpot.mp3` und `public/audio/winning_hand.mp3` ab (der Server liefert sie unter `/audio/...` aus).
