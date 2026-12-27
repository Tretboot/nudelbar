# NUDELBAR — Patch- und Update-Historie

> Vollständiges Protokoll aller Änderungen. Neueste zuerst.
> Der Arbeitsname „DAMPF & PHASE“ (leider) ist mit v2.5 beerdigt; der Ordner hieß bis
> dahin `dampf-and-phase/`. Die Vita des sichtbaren Barnamens: „NUDELBAR“ (v2.2/2.3) →
> „PHASE VOLL“ (v2.4) → **„NUDELBAR“** (v2.5, *fertig*, *einfach*, *simpl*).
> v2.9.2 wurde von einem **externen Prüfer** nachgeführt, nachdem das Patchlog drei
> Versionen lang nicht mitgegangen war. Das ist kein Scherz. Das ist der Hauptfund.

---

## V2.9.2.12 — „Die Blasen-Friedensordnung" (27.12.2026, Aktuell)

**Status:** Lesbarkeits-Patch mit Release. User-Screenshot: zwei
Gäste-Plauder-Blasen, die sich gegenseitig verdecken wie Zwei, die sich
unterbrechen wollen — nur ohne Gegenrede. Diagnose: Blasen kannten kein
Recht auf Platz; Texte waren 10px-Italic auf 13px-Zeilenhöhe; die
Bestell-Blase presste „PREIS: 10 €" (16px) in eine 110px-Box.

### Kollisionskartell beendet (nur Frontend)
- Neue `claimBubble()`-Helfer-Funktion: pro Frame sammelt jede gezeichnete
  Blase ihre Rectangle, kollidierende Blasen setzen sich übereinander
  statt übereinander, und alle bleiben innerhalb der Leinwand. Der Kern
  merkt nichts — `bubbleRects` ist reine Render-Flucht.
- Alle drei Redner (Smalltalk, Reaktion, Bestellung) spielen mit.

### Lesbarkeit
- Smalltalk-Blase: 10px → 11px Italic, Zeilenhöhe 13 → 15, breiter (210),
  mehr Padding, hellere Farbe.
- Reaktions-Blase: Label 9 → 10px, Zeilenhöhe +1, Text weißer (0.95 → 0.98).
- Bestell-Blase neu gebaut: Bowl oben zentriert, Preis und Brühen-Name
  darunter zentriert, 108×72. Die alte Seite-an-Seite-Anordnung war
  Geometrie-Protest.

### Verifizierung
Tests 275/275 · Sim 25/25 (Ø 6.8, Kern unberührt) · DOM-Vertrag OK ·
Headless-Browser-Smoke ohne Konsolen-Fehler.

---

## V2.9.2.11 — „Auf 11 gedreht" (27.12.2026)

**Status:** Reiner GFX-/Feel-Pass, nur Frontend — der Kern (sim, Balance,
Determinismus) ist unangetastet. Auftrag des Users nach dem Schleifen-Test:
„dem gleichen Stil wie vorher, aber auf 11 gedreht … mehr lustige Emoji-
Männchen, mehr Gäste aus verschiedenen Emojis, Level und Maschinen hübscher,
damit es etwas mehr Sinn ergibt." Gemacht von **Qwen4 35B A3B FP8** (Kette:
Sonett/Mammut/Commander/Haiku → Prüfer → Einzel-Entwickler → Qwen4).

### Gäste: Kostüm-Kits + Hobby-Pins
- Jede Persona bekommt ein Kit aus `PERSONA_KITS`: Kritiker 🎩+📋,
  Philosoph 🔮+✨-Aura, Schwätzer 🎧+♪-Note (steigt beim Quatschen auf),
  Timide 🧢+🫣, Heisshunger 🥢, Tourist 👒+📷+🎒, Stammgast 📰.
- Lazy vergebene Hobby-Pins (🎮 📚 🧶 🎸 🪴 🎣 ♟️ 🎨 🥨 🧲) — rein
  kosmetisch, `Math.random()` ist hier wie immer erlaubt (Sim sieht Gäste
  nicht; Determinismus bleibt).

### Raum: die Bar wächst mit
- **Skyline im Fenster**: stille Stadt, deterministisch per Index,
  Fensterlichter an.
- **Regen-Facetten** am Glas, sobald das Regen-Event läuft (bisher: nur
  Sound + Text — jetzt sieht man es auch).
- **Lampions** über der Theke ab Deko-Upgrade-Stufe 1 (das Upgrade hatte
  visuell noch nie etwas zu zeigen).
- **RAMEN = LEBEN-Poster** ab Nacht 6 (gerahmt. Niemand hat es aufgehängt).
- **Zimmerpflanze** ab Nacht 8 — hat schon mehr überlebt als du.
- **Die Katze** ab Nacht 10. Zahlt keinen Vertrag, beaufsichtigt trotzdem.
- Theke: flaches Blau → Holz-Verlauf mit Ehrenreihe + Fußleiste.

### Küche & Maschinen
- Suppen-Zapfhähne wurden zu **Zapftürmen mit Schaufenster** — man sieht,
  was fließt; Auslass und aktiver Rahmen mitgezogen.
- **Fritteusen-Schild** („FRITEUSE"/„FRYER", DE/EN via I18N) — die einzige
  Maschine mit endgültig geklärtem Namen (im Sinne von: endlich einer).
- Ready-Blubbern der Fritteuse, solange sie bereitsteht (beim Brutzeln
  dampft sie seit v2.9.2.9 — jetzt kennt man den Unterschied).
- Arbeitsschüssel bekommt Matte + 2 Dampf-Wisps; Koch-Topf neben
  `CHEF_HOME` blubert seit Nacht 1 unaufgefordert mit.

### Verifizierung
Tests 275/275 · Sim-Bot 25/25 (Ø 6.8 Nächte — identisch, Kern unberührt) ·
DOM-Vertrag OK · Browser-Smoke (Headless): startet, rendert, null Konsolen-
fehler. Version-Header in `index.html`, `core.js`, `audio.js`, `tests.js`
auf v2.9.2.11.

---

## V2.9.2.10 — „Der Lehrling" (27.12.2026)

**Status:** Klarheits-Patch. Ein Tester spielte Nacht 1 und meldete:
„Ich glaub das Spiel ist jetzt auch Kaputt, wür müssen ja irgendwie erstmal
eine Schlüssel Nehmen und die dann Füllen können?" — Diagnose durch echten
Browser-Test (Headless-Chromium, `file://` UND `http://`): **Das Spiel ist
nicht kaputt.** Es startet, Gäste kommen, Suppen werden serviert (treffer = €,
daneben = Ruf). Der echte Befund: Nacht 1 hatte **keine sichtbare Anleitung**.
Kein Eingangs-Log, forty Sekunden stiller Uhr-Starren. „Schlüssel … füllen"
war vermutlich „Schüssel … füllen" — die Schleife wurde halb verstanden, aber
niemals gezeigt.

### Der Lehrling (nur Frontend — der Kern merkt nichts)
- Neuer `#coach`-Zettel an der Küche: 4-Schritt-Einweisung, nur Nacht 1,
  schreitet voran, was wirklich passiert (Gast setzt sich → Brühe →
  Beilage → Wurf). Nach 22 s Augenreiben: freundlicher Nudge (Puls).
  Nach dem ersten Wurf zieht sich der Lehrling zurück — er klebt nicht.
- I18N DE/EN; Language-Switch (L) wirkt live auf den laufenden Lehrling.
- Kein Sim-/Kern-Change: `updateCoach()` liest nur Spielzustand. Determinismus
  unangetastet, Sim-Ausgabe identisch.

### Verifikation
- Echter Browser-Playtest (Headless): Start, Intro, Gäste, Servieren, Hilfe-
  Overlay, Sprachswitch, Coach-Sequenz — alles grün. Einzige 404: favicon.ico
  (kosmetisch, war schon immer so).
- 275/275 Tests, Sim 25/25 (Ø 6.8 Nächte, identisch), DOM-Vertrag OK.
- Versions-Header überall auf v2.9.2.10.

---

## V2.9.2.9 — „Der Quality Pass" (27.12.2026)

**Status:** Quality Pass — keine neuen Features, nur Feinschliff: Code-Geruch,
Gameloop-Feel, GFX und Doku. **Dieser Quality Pass wurde von einem einzelnen
Modell gemacht: Qwen4 35B A3B FP8** — Fortsetzung der Modellkette
(Sonett/Mammut/Commander/Haiku → externer Prüfer → einzelner KI-Entwickler →
Qwen4). 275/275 Tests (1 neuer: 59). Sim unverändert (25/25, Ø 6.8 Nächte).

### Code
- `sfxPhase()` entfernt — pures Duplikat des generischen `sfx(name)`-Dispatchers;
  3 Aufrufstellen jetzt direkt `sfx('Phase')`.
- **Toter Pool verdrahtet:** `KAWAII.author` (core.js) existierte, wurde aber
  nie angezeigt. Der Endscreen zeigt jetzt eine „📝 Autor"-Zeile. Test 59:
  Autor-Pool gefüllt + alle KAWAII-Pools nicht leer (die Fehlerklasse
  „Feature vorhanden, aber nie zu sehen" hat schon SFX gekostet — nicht wieder).
- `tools/dom-check.js`: neuer Reverse-Check (nur Info) — listet ids aus
  index.html, die nirgends referenziert werden. Netzt für tote Verkabelung,
  ohne den Vertrag anzutasten.
- Verifiziert (nicht angenommen): alle 16 SFX sind wirklich verdrahtet —
  AUDIO.md hatte recht, der „7 tote SFX"-Fund ist alt.

### Feel (nur Frontend — Sim/Kern unberührt, Determinismus heilig)
- Die Fritteuse brutzelt sichtbar: Öl-Dampf steigt, solange sie cooldownet.
- Korrektes Servier-Feedback: kurzer grüner Funkeln-Funk am Stuhl, wenn der
  Gast zum Schlürfen anfängt.
- Combo-Meilenstein: alle 10er gibt's „🔥 20× COMBO 🔥" zum Ruhm.

### GFX
- `.neon-name` atmet: 3s-Neon-Zyklus, dezent.
- `prefers-reduced-motion`: Logo-Flackern, Combo-Pop und Neon-Atmung aus —
  Bar ohne Neon-Disco für empfindliche Augen.

### Doku + Humor
- **Studio-Besetzung entschieden** (`LORE.md`, entblockt v3.0): Lorebook
  Nacht 18 (Sonett/Mammut/Commander/Haiku) = In-Game-Kanon;
  lore-studio.md (Yuki/Marco/Kofi) = erste Studio-Ebene / Entwurfs-Perspektive.
  Beides wahr — zwei Erzähl-Ebenen, keine Löschungen.
- README-Versionsheader (QA §6), Versions-Headers überall auf v2.9.2.9.
- Zwei neue Wand-Zitate (`special_edition/quotes.md`), master_log Phase 20,
  todo.md abgehakt.

---

## V2.9.2.8 — „Die Speisekarte" (12.10.2026)

**Status:** v3.5-Item „Speisekarte mit echten Preisen pro Preisstufe" als
Micro-Version vorgezogen (Ideenpark). **Außerdem: neues Release-Paket
`releases/NUDELBAR-v2.9.2.8`** (enthält v2.9.2.5–.8). 272/272 Tests
(1 neuer: 58). Sim unverändert (25/25).

### Kern
- `menuPrices(levelId)` — rein, deterministisch, exportiert: alle Brühen +
  Beilagen mit Preis (`Basis × priceMult`, 1 Dezimale) + Freischalt-Nacht +
  Stufen-Label/-Beschreibung. Unbekannte Stufe → Fallback Standard.

### Frontend
- Neues Overlay `#card-screen` („📋 SPEISEKARTE"): Tabelle mit echten
  Preisen der **aktuellen** Preisstufe, 🔒-Markierung für noch nicht
  freigeschaltete Gerichte, Stufen-Label + Beschreibung.
- **K** öffnet/schließt (während der Nacht), Button „KARTE ZU".
  Auto-Schließen: Nachtende, Game-Over, Endscreen (Render-Loop-Guard).
- Hilfe-Tabelle: neuer Knopf „K".

### Test 58
- Tonkatsu 8 / 6,80 / 10 € (Standard/Billig/Exklusiv), 5 Beilagen,
  Ei 3 €, Fallback auf Standard.

### Release-Paket
- `releases/NUDELBAR-v2.9.2.8/` + `.zip` + `.zip.sha256` (offline lauffähig,
  inkl. LICENSE/MANUAL/RELEASE-NOTES, keine Dev-Dateien).
- `RELEASE-NOTES.md` überarbeitet (v2.9.2.5–.8).

### Doku
master_log Phase 19, README, ROADMAP (Speisekarte vorgezogen), QA-CHECKLIST,
MANUAL (Steuerung: K), alle Header v2.9.2.8.

---

## V2.9.2.7 — „Morgengrauen" (12.10.2026)

**Status:** v3.0-Item „Tageszeiten (Morgengrauen nach Nacht 20)" als
Micro-Version vorgezogen (Ideenpark). 265/265 Tests (1 neuer: 57). Sim
unverändert (25/25).

### Kern
- `chronicle()` liefert jetzt `dawn`: `true`, wenn die Kampagne alle
  20 Nächte durchgespielt hat (früherer Sieg über Credits → kein Morgen).

### Frontend
- Endscreen bekommt nach 20 Nächten die Klasse `dawn`: warmer
  Orange-Pink-Grauen-Gradient über dem Endscreen (statt reiner Nacht),
  Titel in Morgenfarbe, Greta-Zeile in warmem Ton.
- Neue Chronicle-Zeile: „🌅 Morgen: Die Stadt wacht auf. Der Dashi nicht."

### Test 57
- Sieg in Nacht 20 → `dawn: true`; früher Credits-Sieg → `dawn: false`.

### Doku
master_log Phase 18, README, ROADMAP (Tageszeiten vorgezogen), QA-CHECKLIST,
MANUAL (Endings: Morgengrauen), alle Header v2.9.2.7.

---

## V2.9.2.6 — „Die Bar erinnert sich" (12.10.2026)

**Status:** Zwei v3.0/v3.5-Items als Micro-Version vorgezogen (Ideenpark):
das **Meta-Element** („Du hast mich schon 3 Mal neu gestartet. Ich erinnere
mich.") und **Highscore/Statistik-Persistenz**. 261/261 Tests (2 neue:
55–56). Sim unverändert (25/25).

### Meta-Element (die Bar weiß, dass sie ein Spiel ist)
- Kern: `restartLine(count)` — rein, deterministisch, testbar. Unter 3
  Neustarts: `null`; ab 3: die Lore-Zeile mit der echten Zahl.
- Frontend: `localStorage['nudelbar_restarts']` — jede neue Schicht **nach**
  der ersten zählt als Neustart (die erste Schicht ist kein Neustart).
  Anzeige: Titelbildschirm ( Setup, `#meta-note`), DE-only wie der Chronist
  (die Bar spricht die Sprache der Stadt).

### Rekorde (Highscore-Persistenz, offline, kein Account)
- Kern: `mergeStats(prev, result)` — rein: Kampagnen, Siege, bester
  Kredit-/Reputations-Stand, beste erreichte Nacht, kumulierte Bediente,
  beste Combo. Wird nie schlechter.
- Frontend: `localStorage['nudelbar_stats']` — gemerged beim Endscreen,
  dort als „📊 Rekorde"-Zeile + auf dem Titelbildschirm („Bisher: …").

### Tests 55–56
- 55: `restartLine` — null bei 0/2, Zeile mit korrekter Zahl ab 3.
- 56: `mergeStats` — Kumulation, Bestwerte bleiben bei schlechterer
  zweiter Kampagne.

### Doku
master_log Phase 17, README, ROADMAP (Meta-Element + Highscore aus
v3.0/v3.5 vorgezogen), QA-CHECKLIST, MANUAL (Neues im Abschnitt „Besondere
Dinge"), alle Header v2.9.2.6.

---

## V2.9.2.5 — „Der Bug wird Gast" (12.10.2026)

**Status:** v3.0-Teaser als Micro-Version vorgezogen (Ideenpark). Der
Lorebook-Nacht-10-Eintrag („Am letzten Stuhl sitzt jemand, der nicht bestellt.
… 'Danke. Der Bug ist gefixt. Oder: er ist jetzt Feature.'") passiert jetzt
**im Spiel**. 248/248 Tests (3 neue: 52–54). Sim unverändert (25/25).

### Kern (deterministisch)
- **Nacht 10, Sekunde 40:** Der Bug-Gast (💻) setzt sich, wenn ein Platz frei
  ist. Einmal pro Kampagne. Konfig: `BUG_NIGHT` / `BUG_AT` / `BUG_DUR`.
- Er **bestellt nichts** (`order: null`), hat **extra Geduld** (geht nie
  weg) und tippt 60 s — dann steht er auf und geht mit seiner Zeile.
- Solange er anwesend ist: **`BUG_FORGIVE` +0.10** zur Verzeihung-Chance
  (wie die Katze, additiv) — „Der Bug ist gefixt". Exportiert:
  `bugGuestPresent`, `forgiveBonus` (rein, testbar).
- Bleibt er bis zum Nachtende (weil die Nacht endet), eigene Log-Zeile.
- Neue Stage `typing` — wird von der normalen Stage-Machine nicht angerührt;
  Servier-Target-Logik, Dialog-System und Angestellter ignorieren ihn
  (sie suchen nur `waiting`).

### Frontend
- Laptop-Emoji + Tipp-Partikel + **Sticky-Note „TODO: v3.0"** (laut Roadmap).
- Hilfe-Tabelle: neuer Zeile „Nacht 10".

### Tests 52–54
- 52: erscheint in Sek. ~40 (deterministisch), tippt, bestellt nichts, extra Geduld.
- 53: `forgiveBonus` 0 → +BUG_FORGIVE → +Katze additiv.
- 54: geht nach `BUG_DUR` wieder, kommt nie zweimal, Flag bleibt.

### Doku
master_log Phase 16, README, BALANCE (BUG-Schrauben), ROADMAP (Bug-Gast aus
v3.0 vorgezogen), QA-CHECKLIST, MANUAL (Neues im Abschnitt „Besondere Dinge"),
alle Header v2.9.2.5.

---

## V2.9.2.4 — „Tiefe Fragen" (12.10.2026)

**Status:** Playtest-Nachschalung des Dialog-Systems (v2.9.2.2). Urteil der
Spieler: „funktioniert, entbehrt aber so ziemlich jedem Sinn" + „zu oft".
Antwort: **seltener + tiefer**. 236/236 Tests (2 neue: 50–51). Sim unverändert
(25/25).

### Frequenz (Kern, CONFIG)
- `DIALOG_CHANCE`: 0.05 → **0.0008** (pro Tick, pro wartendem Gast)
- Neu `DIALOG_MIN_GAP`: **45 s** Mindestabstand zwischen Dialogen (State-Feld
  `dialogGap`, wird beim Dialog-Ende gesetzt — Antwort wie Timeout)
- Ergebnis: von ~10–12 Dialogen pro Nacht auf **~2–4** (einer pro 60–120 s).
  Jeder Gast behält max. 1 Dialog pro Nacht (`dialogDone` unverändert).

### Texte (KAWAII.dialog, alle 7 Personas)
Ursache für „keinerlei Sinn": die 3 Antworten waren gleich lustig → die
Spielentscheidung war nicht erkennbar; manche Zeilen widersprachen der Lage.
Neue Prinzipien:
- **gut = warm & aufmerksam · neutral = höflich & flach · schlecht = kalt.**
  Drei klar unterscheidbare Haltungen — der Spieler spürt, was „gut" ist.
- Fragen sind situationstypisch (Warten an der Theke, Regen, Nacht, Katze,
  Stadt), keine Situation-Brüche.
- **Widersprüche behoben:** Der Regelmäßige fragte nach der Katze — die
  Antworten konnten Lügen, wenn die Katze nicht da war → jetzt Regen/Rhythmus.
  Der Timide fragte nach einer Schale, die noch nicht da war → jetzt um Rat
  fragen.
- Alle Zeilen geprüft: Grammatik, Persona-Ton, max. 14 Wörter pro Zeile.
- Gepflegt (schon gut): Heißhunger & Tourist komplett, Schwätzer-Reaktionen,
  mehrere Reaktionen bei Kritiker/Philosoph/Regelmäßigem.

### Frontend
- **Antworten werden in zufälliger Reihenfolge angezeigt** (Shuffle in app.js,
  nur Frontend — der Kern bleibt deterministisch): Aus-dem-Gedächtnis-Antworten
  (immer den ersten Button) sind unmöglich.
- Der Hinweis nennt jetzt die Wirkung: „Gut oder schlecht färbt den Gast"
  (moodBonus ±8 beeinflusst die Zufriedenheit des Gasts beim Essen).

### Tests 50–51
- **50:** Mindestabstand — während des Gaps kein neuer Dialog (deterministisch),
  danach wieder möglich.
- **51:** Text-Konsistenz — 7 Personas, je Frage + exakt 3 verschiedene
  Antworten (good/neutral/bad) + 3 nicht-leere Reaktionen.

### Sonstiges
- Stem-2-Header in `audio.js` passt jetzt zum Code (`guests >= 1`); die
  „≥ 2"-Frage ist explizit Audio-QA (Ohr-Entscheidung, siehe `AUDIO.md`).
- **`LICENSE` war ins Repo verloren** (lag nur im v2.9.2-Zip, war aber in
  index.html & MANIFEST referenziert) → wiederhergestellt: MIT + Sonderklausel.
- **Release-Paket:** `releases/NUDELBAR-v2.9.2.4.zip` (+ SHA-256-Sidecar) mit
  index.html, style.css, js/*, LICENSE, MANUAL.md, RELEASE-NOTES.md.
  Das Repo bleibt spielbar; das Zip ist das Distributions-Format.
- Alle Header auf v2.9.2.4; Doku nachgeführt (master_log Phase 15, README,
  BALANCE, QA-CHECKLIST, AUDIO, MANIFEST, todo).

---

## V2.9.2.3 — „Abzeichen" (12.10.2026)

**Status:** Kleines Kern-Feature + Endscreen. Alle 5 Abzeichen werden
deterministisch im Kern verdient (seedbar, testbar). 161/161 Tests
(4 neue: 46–49). Sim unverändert (25/25) — Abzeichen beeinflussen kein
Gameplay.

**Die 5 Abzeichen** (`ACHIEVEMENTS` in core.js, `earnAchievement` ist
idempotent und schreibt eine „🏅 Abzeichen:"-Logzeile):

| Abzeichen | Bedingung | Hook |
|---|---|---|
| 🍜 Zen-Meister | 10 leere Schüsseln in einer Nacht (`nightClean`) | `afterSip` |
| 🎩 Party-Vater | 3× Partytime in einer Kampagne (`partyCount`) | Party-Trigger |
| 🧐 Kritiker-Bändiger | Der Kritiker is begeistert | `doServe` (enthusiastic + Persona) |
| 🐈 Katzenfreund | Glückskatze besucht die Bar | Katzen-Spawn |
| ✨ Makellose Nacht | 0 Weggänger, mindestens 1 Servierung | `endNight` |

Endscreen: neue Zeile „🏅 Abzeichen" — verdient: Name + Nacht, unverdient:
„🔒 ???" (Mystery-Anreiz zum Wiederholen). Neue State-Felder: `nightClean`,
`partyCount`, `achievements` (Night-Counter mit `endNight`-Reset). Neue
Exports: `ACHIEVEMENTS`, `ACHIEVEMENTS_ORDER`, `earnAchievement`.

**Versionsentscheidung:** Die ROADMAP-Anti-Liste verbietet Feature-Mechaniken
in v2.9.3 — das Abzeichen-Feature wurde vom Nutzer als Nächstes gewählt
(12.10.2026), daher Micro-Version v2.9.2.3. Die ROADMAP bleibt intakt:
v2.9.3 = reine Stabilisierung.

**Tests 46–49:** Struktur + Idempotenz + Log, Party-Hook (3. Party),
Zen-Hook (10. leere Schüssel), Makellose Nacht via `endNight` inkl. Negativ
(ein Weggänger = kein Badge).

---

## V2.9.2.2 — „Die stillen Features" (12.10.2026)

**Status:** Frontend-Wiederherstellung + Audio-Verdrahtung. Der Kern ist
unberührt (gleicher Seed = gleiches Spiel, Sim 25/25). 142/142 Tests
(3 neue: 43–45).

### Der Fund: Die Dialog-UI war tot

Beim Verdrahten der 7 toten SFX (Fund v2.9.2.1) zeigte sich: **`sfxPhone` war
für die Dialog-UI gedacht — und die existierte nicht.** Das v2.8-System
(Gast fragt → Spieler antwortet gut/neutral/schlecht → moodBonus ±8, Chef-Mood,
Reaktionsspruch) lief vollständig im Kern: Trigger, 12-s-Timeout,
Auto-Neutral-Antwort. Dazwischen — das Frontend — **null Referenzen in app.js,
null Tests in tests.js.** Die README bewarb „Dialog-UI (Gast fragt, du
antwortest)" seit v2.8. Der Spieler hat nie eine Frage gesehen.

**Reparatur:** Dialog-Panel (Frage, 3 Antwort-Buttons, Timer-Balken, I18N
DE/EN, Hilfezeile) über der Theke; `core.answerDialog` verdrahtet; `sfxPhone`
beim Erscheinen. DOM-Vertrag eingehalten (IDs zuerst). **Tests 43–45** decken
Trigger + `dialogDone`, Antwort-Wirkung (±8 moodBonus, Chef-Mood) und Timeout ab.
Das System war der dritte tote Feature-Typ nach dem Menü-Button (HTML-Element
fehlte) und dem Titelbildschirm (Container unsichtbar): diesmal fehlte einfach
die *gesamte* Frontend-Seite — deshalb fand auch der dom-check nichts. Die
Lektion steht in `AUDIO.md`.

**Bekannte Folge:** Dialoge sind jetzt sichtbar und wirksam (moodBonus ±8,
den der Spieler bisher nie einsetzen konnte). `DIALOG_CHANCE: 0.05` war für
ein unsichtbares System kalibriert — die Frequenz im Spieltest prüfen
(v2.9.3-Balance, Schraube steht in `BALANCE.md`).

### SFX: 5 verdrahtet, 2 gestrichen

- **Verdrahtet:** `sfxThink` (Gast überlegt), `sfxPhone` (Dialog), `sfxBad`
  (Chef-Mood 😬: falsche Schüssel / schlechte Antwort), `sfxZenJiru`
  (Chef-Mood 😋: leere Schüssel), `sfxDispatch` (Angestellter schickt ab —
  `inTransit[].byEmployee`, der Koch animiert nicht mehr mit).
- **Gestrichen:** `sfxReady`, `sfxDeliver` — kein eindeutiger Trigger
  (Kollision mit Cook/Servier-Sounds). Begründung in `AUDIO.md` + Kommentar
  in `audio.js`. Beide bleiben in der Git-Historie.
- Ergebnis: **16 SFX, alle 16 verdrahtet.** Die Audio-Sektion in `AUDIO.md`
  ist die neue Quelle.

### Sonstiges
- app.js-Header korrigiert (stand noch auf „DAMPF & PHASE v2.3" — das
  Patchlog hatte „alle Header auf v2.9.2" versprochen; stimmt seit heute).
- Alle Versions-Header auf v2.9.2.2 (core, app, audio, style, tests, HTML).
- `AUDIO.md`, `README.md`, `BALANCE.md`, `QA-CHECKLIST.md`, `master_log.md`,
  `todo.md` nachgeführt.

---

## V2.9.2.1 — „Die Übernahme" (Doku-Version, 12.10.2026)

**Status:** Kein Spielcode geändert. Projekt neu übernommen: Git-Repo angelegt,
Stand als Commit + Tag fixiert, Dokumentation erweitert. **Ab dieser Version
führt ein einzelner Entwickler das Projekt: ein KI-Modell mit Kontinuität**
(siehe „Entwickler-Handover" unten).

### Neu
- **Git-Repo** `main`, Initial-Commit `3372646` (23 Dateien), Tag `v2.9.2`.
- **7 neue Dokumente:** `ROADMAP.md` (v2.9.3 → v2.9.4 → v3.0 → Ausblick,
  Metriken, TS-Trigger), `CONTRIBUTING.md` (Setup, Konventionen, Workflow),
  `BALANCE.md` (CONFIG komplett, Schrauben, Personas, Events, Balance-Prozess),
  `AUDIO.md` (iMUSE-Light, Titel-Tracks, SFX), `LORE.md` (Welt, Personas,
  Lorebook, Schreibregeln), `MOBILE.md` (Touch-Ist-Zustand, QA-Plan),
  `QA-CHECKLIST.md` (Release-Checkliste).
- **README.md:** Doku-Index ergänzt. `todo.md`: Übernahme-Sektion + v2.9.3/v2.9.4-Plan.

### Funde (markiert, nicht repariert — bewusst)
- **7 tote SFX** in `audio.js` (sfxReady, sfxPhone, sfxDispatch, sfxDeliver,
  sfxBad, sfxThink, sfxZenJiru): definiert, aber nirgends aufgerufen.
  Gleiche Fehlerklasse wie der tote Menü-Button — diesmal deckt der dom-check
  sie nicht ab. Doku: `AUDIO.md`. Entscheidung (verdrahten/streichen) = v2.9.3.
- **Stem-2-Gate-Diskrepanz:** Header `audio.js` sagt „Gäste ≥ 2", Code sagt
  `guests >= 1`. Doku: `AUDIO.md`. Klärung = Audio-QA.
- **Studio-Besetzungs-Inkonsistenz:** `lore-studio.md` (Yuki/Marco/Kofi) vs.
  Lorebook-Nacht-18 (Sonett/Mammut/Commander/Haiku). Doku: `LORE.md`.
  Story-Entscheidung vor v3.0.

### Nicht getan
- Kein Refactoring (app.js-Split ist v2.9.4 — siehe `ROADMAP.md`).
- Keine Balance-Änderung (Zielkorridor 60–80 % Bot-Siegrate steht in `BALANCE.md`).
- Die v2.7-Lücke im Patchlog bleibt Lücke (bewusst, wie bisher).

### Entwickler-Handover
- Bis v2.9.2 war das Projekt Übergabe um Übergabe: vier Modelle rührten (v1–v2.9),
  dann der externe Prüfer (v2.9.1 → v2.9.2), dann „ein neu geordnetes Team".
  **Ab v2.9.2.1 führt ein einzelner Entwickler das Projekt: ein KI-Modell mit
  Kontinuität** — einer Agent über Sessions hinweg, Git als Gedächtnis,
  Patchlog als Protokoll. Keine Übergabe mehr pro Wochenende.
- Was der neue Entwickler **nicht** ist: ein zweiter Prüfer. Die Distanz des
  Prüfers (siehe `special_edition/the-audit.md`) endete mit dem Übergabe-Tag —
  jetzt ist Kontinuität das Prinzip. Was davon bleibt: die Ehrlichkeit.
  Kein Display → keine visuellen Behauptungen. Keine Ohren → keine
  Audio-Behauptungen. Die QA-Punkte in `QA-CHECKLIST.md` bleiben Menschenpunkte,
  bis ein Mensch sie abhakt.
- Was der neue Entwickler **ist**: der, der die 7 toten SFX verdrahtet oder
  streicht, die Schrauben in `BALANCE.md` eine pro Runde dreht, `app.js` in
  v2.9.4 aufteilt — und das Patchlog in derselben Aktion wie den Code schreibt.
- Übergabe-Kette (vollständig): vier Modelle (v1–v2.9) → externer Prüfer
  (v2.9.1 → v2.9.2, 11.10.2026) → **einzelner Entwickler** (v2.9.2.1 →,
  12.10.2026). Die Katze war bei jeder Übergabe anwesend. Sie hat alle gesehen.

---

## V2.9.2 — „Der Prüfer kam“

**Status:** Vertical Slice · 130/130 Tests · Bot 25/25 · MIT-lizenziert · Paket für ein
neues Team. Ein externes KI-Modell hat die Codebase geauditet, zwei verdeckte Bugs
aufgedeckt, repariert und das Projekt verpackt.

### Die zwei Bugs, die ihr nicht sehen konntet (und ich auch erst im Code)

1. **Der Titelbildschirm war unsichtbar — und zwar *seit v2.9*.** Das Canvas wohnt in
   `#game`, und `#game` startet mit der Klasse `hidden`. Ein Element mit `display:none`
   hat eine `clientWidth` von 0. Also maße `fitCanvas()` 0×0, zeichnete den
   Titelbildschirm auf ein unsichtbares 0×0-Rechteck, und das Spiel zeigte… den Start-
   Screen (v2.3-UI) von vorne. *Das neue Hauptmenü existierte. Es war einfach 0 mal 0.*
   **Fix:** „title-mode“ — wenn kein Spiel aktiv ist, wird `#game` sichtbar, aber ohne
   Topbar/Ticker (`#game.title-mode #topbar/#ticker {display:none}`). Der Start-Screen
   wird erst von der Menü-Auswahl „Schicht beginnen“ geöffnet.
2. **Der Menü-Button war tot — und zwar *nie* lebendig.** `app.js` referenzierte
   `$('btn-menu')`, aber das `id="btn-menu"` **gab es nie im index.html** (dieselbe
   Fehlerklasse wie der v2.4-Black-Screen mit `#btn-shop-next` — nur leiser: kein Crash,
   nur ein Feature, das existiert, aber niemand finden kann). **Fix:** Button in die
   Topbar + neue Versicherung: `tools/dom-check.js` und **Test 42** (DOM-Vertrag) —
   jede `$('id')`-Referenz muss ein Element im HTML haben. Beides hätte v2.4 *und* v2.9
   gefangen.

### Bug 3 (leise): Der Peak-Stem war eine Phantasie

Die iMUSE-Architektur (Stem 1 Shamisen / Stem 2 Walzer / Stem 3 Peak bei Combo 5+) war
gebaut, aber `_scheduleStem3()` **lief nie an** — `startAmbience()` rief nur Shamisen
und Walzer. Und wenn er gelaufen wäre, hätte er sich den gemeinsamen `nextNoteTime`-
Zeiger mit dem Walzer geklaut (drei Scheduler, ein Zeiger = drei Lügen). **Fix:**
eigener `stem3NextTime`, Laufwerk in `startAmbience`, Noten nur wenn `stem3Target`
aktiv. Der Peak ist jetzt echt. (Ich konnte ihn hier nicht hören — das ist ein
Menschenauftrag. Siehe `MANIFEST.md`, offene Punkte.)

### Neu: Partytime im Kern (und warum)

Die Partytime (4+ Gäste → Mützen 🎩, Konfetti, Fanfare) stand in v2.5 **im Frontend**
mit `Math.random()` — unsichtbar für Tests und Sim, und das Frontend weiß nicht, was
der Kern weiß. In v2.9.2 ist der Trigger **deterministisch in `core.js`**
(`PARTY_GUESTS: 4`, `PARTY_CHANCE`, `PARTY_DUR`), mit eigener Party-Sprache (8 Gäste-
Zeilen + 2 Chef-Zeilen im KAWAII-Block) und Ticker-Log. Tests 39–41 decken Trigger,
Ablauf und Pools ab. Die Kosmetik (Konfetti, Hüte) liest den Kern-State.

### Neu: Aim-System wird sichtbar

Seit v2.9.1 wirft die Schüssel zu dem Gast, den die Maus anvisiert. Das war
unsichtbares Wissen. Jetzt zeichnet der Renderer eine **gestrichelte Flugkurve** zur
Zielschüssel + Pulsring um den Gast, während die Schüssel aufgebaut ist. Man sieht,
wohin man wirft, bevor man wirft.

### Menü: Über-Block (MIT)

Im Einstellungen-Menü: Lizenz-Block. „Lizenz: **MIT** (siehe LICENSE). **Für diese
Kunst übernimmt niemand Verantwortung.**“ + Zitat: *„Kein Build-Step. Kein npm. Kein
‚läuft bei mir‘. Nur Nudeln.“ — Lead Developer, Tech-Paper v2.9.*

### Weitere Fixes & Hygiene
- Sprechblasen: „PREIS: 8 €“ statt nacktem „8 €“ (war zu dezent).
- `index.html`: Zielwerte 2400/50 → **3000/55** (passiert `CONFIG`), Hilfe um Menü-Zeile,
  Credits-Zeile auf V2.9.2.
- Alle Datei-Header normalisiert auf v2.9.2 (waren v2.3/v2.6/v2.8/v2.9 verstreut).
- `sim.js`-Output: „Da“ → „€“ (Währungs-Fossil aus v2.2).

### Neue Checks (die Versicherung)
- `tools/dom-check.js` — DOM-Vertrag (45 Referenzen / 48 Elemente, jetzt alle verbunden).
- **Test 42** — derselbe Vertrag, aber *in* der Test-Suite (läuft mit `node tests.js`).
- **Tests 39–41** — Partytime (Trigger, Ablauf, Pools).
- Gesamtpaket: 122 → **130 Tests**.

### Doku & Paket (für die Nachwelt)
- `LICENSE` (MIT + Sonderklausel).
- `POSTMORTEM.md` — persönliches Protokoll des Prüfers.
- `MANIFEST.md` — Inhalt, Prüfsummen, Zustand, offene Punkte für das neue Team.
- `special_edition/the-audit.md` — Aufsatz über diese Außenprüfung.
- `special_edition/handover-next-model.md` — Anweisungen für das nächste Modell.
- `PATCHLOG.md` nachgeführt: **v2.7, v2.8, v2.9, v2.9.1** (siehe unten — sie waren
  drei Versionen lang unaufgeschrieben).
- **Zip:** `nudelbar_v2.9.2.zip` — das Übergabepaket.

### Offene Punkte (bewusst offen, für das nächste Modell / einen Menschen)
- Visuelle QA im echten Browser (Titel, Menü, Party, Aim-Linie) — hier nur per Code,
  Tests und DOM-Vertrag verifiziert.
- Mobile-Layout (Porträt) — nie von einem Menschen geprüft.
- Audio-Mix per Ohr (Peak-Stem-Lautstärke, Titel-Track-Auswahl 1–5).
- `app.js` ist 1.500+ Zeilen — der Tech-Paper-Refactoring-Plan (Trennung in
  render/input/ui) steht in `special_edition/tech-paper.md`.

---

## V2.9.1 — „Laute Nacht“

**Status:** Vertical Slice · 122/122 Tests · Bot 25/25.

- Audio-Balance: Ambience 0.14 → 0.28, Walzer ab **1** Gast (vorher 2), Shamisen-
  Lautstärke 0.5 → 0.7, Titel-Musik 0.35 → 0.45.
- **Musik-Lautstärke-Regler** im Menü (eigener Music-Bus, `setMusicVolume`).
- **Aim-System:** `serveBowl(state, targetSeat)` — die Schüssel fliegt zum Gast, den
  die Maus anvisiert (vorher: immer der älteste Wartende). 5 Call-Sites angebunden.
- Sprechblasen größer: Order-Bubble 92×54 → 110×64, Text 13 → 16px.

*Postskriptum des Prüfers (v2.9.2):* Der Aim-Code ist gut, war aber unsichtbar —
siehe Aim-System oben. Und der Menü-Button, den v2.9.1 „ausbaute“, referenzierte ein
HTML-Element, das es nie gab. v2.9.2 hat ihn gebaut.

---

## V2.9 — „Audio, Intro & Seele des Interfaces“

**Status:** Vertical Slice · 122/122 Tests · Bot 25/25.

- **iMUSE-Light (3 Stems):** Shamisen-Ambience (immer) / Walzer-Akkorde (guest-gated) /
  Peak-Arps+Taiko (combo/rush-gated). Alle synthetisch, kein Asset. *(Der Peak kam laut
  v2.9.2-Prüfung nie zum Läufen — fixiert in v2.9.2.)*
- **5 Titel-Tracks** (City Pop, Neon Rain, Dashi, Concrete, Morning) — im Menü
  auswählbar (Taste 1–5 / Button).
- **Anime-Intro** (`js/intro.js`, 3 Szenen): isometrische Skyline, 180 Regenpartikel,
  Ground-Splashes, Neon-Flicker, Scanlines + Dither, Nudelschale mit Dampf,
  isometrische Küche, Kelle mit Guss-Strahl. Typewriter-Text, Fade, Skip.
- **I18N DE/EN** (Taste L) für HUD, Shop, Titel, Pause.
- **UI-Overhaul:** Titelbildschirm (Canvas-Render), Einstellungen-Menü (☰),
  Währung **Euro** (€) statt „Da“ (Dampf-Dollar, aus v2.2 — die letzte Umrechnung
  war zu komplex, also: Euro).
- **Lorebook** (12 Einträge N1→N20): versteckte Entwicklungsgeschichte, LLM-Studio-Witz
  (Sonnett/Mammut/Commander/Haiku), Gast-Lore-Platzhalter, YouTube-Ref (ubgC7YKWPgs).
- Code schlanker: `lerp`-Duplikat + `renderIdle` entfernt.

*Postskriptum des Prüfers (v2.9.2):* Das Intro ist gut. Es lief nur auf einem
0×0-Canvas. Der Menü-Button war nur in app.js. Beides fixiert. Das Feature-Set selbst
ist intakt.

---

## V2.8 — „Kawaii & Seele“

**Status:** Vertical Slice · 122/122 Tests · Bot 25/25.

- **KAWAII-Block** in `core.js`: 11 Text-Pools (Katze, Angestellter, Chef-Gedanken,
  Dialoge, Skills, Deko, Seele) — zentrale Textquelle, keine verstreuten Strings.
- **Glückskatze** (ab Nacht 2, zufällige Besuche, verlängert sich durch Skill).
- **Angestellter** (einmalig kaufbar, 150 €): serviert automatisch, 15 % Fehlerquote.
- **Dialog-UI** (Gast fragt → 2 Antwort-Buttons, Timeout) + **Skills** (Kauf-System).
- **4. + 5. Brühe/Topping-Slots** (Chashu, Zwiebel; Spicy-Brühe freigeschaltet).
- **Chef-Gedanken** (Monolog in ruhigen Momenten, wenn der Laden leer ist).

*Prüfer-Hinweis (v2.9.2):* Die Versions-Labels im Code sind hier historisch unruhig
(der Lorebook- und die `dev-history.md` datieren die Katze auf v2.6, die Code-Kommentare
auf v2.8). Die Code-Kommentare gelten als maßgeblich; die Lore-Dokumente sind
*in der Spielwelt* geschrieben und dort erlaubt. v2.7 hat keinen eigenen Eintrag
überliefert — die Dokumentation lückte, bis v2.9.2 sie nachpflegte.

---

## V2.7 — „Die Lücke“

**Status:** nicht überliefert.

In diesem Patchlog, im Master-Log und in der Special Edition gibt es keinen Eintrag
für v2.7. Der Code enthält keine v2.7-Kommentare. Was zwischen v2.6 (Lebendiger Laden)
und v2.8 (Kawaii & Seele) geschah, weiß nur noch der `dampf-and-phase/`-Ordner, der
neben diesem Projekt liegt — er ist allerdings der v2.6-Stand.

*Prüfer-Befund (v2.9.2):* Wahrscheinlich wurde v2.7 als Zwischenstand getaggt, ohne
Dokumentation (oder war ein Tag, der nie ausgeliefert wurde). Bewusst nicht erfunden —
ein externer Prüfer erfindet keine Geschichte. Für die Nachwelt: wenn jemand das
Git-/Datei-Log hat, möge er diese Lücke füllen.

---

## V2.6 — „Lebendiger Laden“

**Status:** Vertical Slice · 122/122 Tests · Bot 25/25 · Dialoge verdoppelt.

### Tempo: Der Laden atmet jetzt
- **Warten 4× länger** (Geduld 22→88 s) — Gäste treffen sich endlich; Gossip,
  Stimmung und Partys haben Raum.
- **Alles andere 2× langsamer:** Essen, Schlürfen, Rein-/Rausgehen, Karte,
  Servierflug, Fritteuse, Bürozeit, Nacht (120→240 s).

### Brühen, die man nicht mehr verwechselt
Tonkatsu **Orange**, Shoyu **Braun** (Soja — war fast wie Miso), Miso **Gelb**,
Spicy **Rot**. Vier Farben, vier Brühen, kein Rätselraten.

### Stayer: Gäste, die den Abend bleiben
- Stammis/Begeisterte **bestellen nach dem Essen noch mal** (bis zu 3×) und
  bleiben den Abend.
- **Anklicken = wegschicken** (🚪-Badge) → **−2 Rep** (Platz braucht man).
- **Bleibt er die ganze Nacht → +2 Rep** am Nachtende.
- Deterministisch im Kern (`dismissGuest`, `stayer`, `reorders`).

### Der Koch bewegt sich
Humpelt jetzt **zum Zapfhahn**, wenn du Brühe gießt (Hop-Animation mit Wackeln).

### Öffnung
Länger (5 s) + **Neon-Flicker** auf „… IST GEÖFFNET".

### Dialoge: verdoppelt & vertieft
Alle 7 Personas haben jetzt **8–10 Zeilen pro Stimmung** (vorher 5). Neue
Kunden-Gesprächs-Pools: **Intro** (Gast kommentiert Neuankömmling), **Stayer**
(Bleiber plaudern), **Re-Order** (zweite Schüssel). Alles in **einer zentralen
Datei** (`js/core.js`, `DIALOGUE`-Objekt) gebündelt — keine 20 kleinen Dateien
mehr, die das API-Limit sprengen.

### Balance
Ziel auf **3000 Da / 55 Rep** angehoben (Sim war nach dem Verlangsamen zu leicht).

---

## V2.5 — „NUDELBAR, fertig“ (aktuell)

**Status:** Vertical Slice · 116/116 Tests · Bot 25/25 · endlich wieder spielbar.

### Der Black-Screen — und wie man ihn heilte
Nach v2.4 sah der Spieler nach dem Start einen schwarzen Bildschirm. Danke für den
Bug-Report, das hat sehr geholfen.

**Ursache (Klassiker, fast zu schön um wahr zu sein):** In v2.4 wurde in `app.js` ein
`addEventListener` auf `#btn-shop-next` eingebaut — aber der HTML-Edit für genau
dieses Button-Element hatte *still* nicht durchgezogen (ein fehlendes Platzhalter-
Muster hatte das komplette HTML-Skript abbrechen lassen). Ergebnis: `el.btnShopNext`
war `null`, `init()` starb mit `TypeError: Cannot read properties of null` — und
weil `init()` dabei `requestAnimationFrame` nie erreichte, wurde **nichts** gerendert.
Schwarzer Bildschirm. Der Chronist hat es nicht einmal mitbekommen.

**Fix (drei Lagen, wie es sich gehört):**
1. `index.html` sauber neu geschrieben — `#btn-shop-next` existiert jetzt wirklich.
2. `bindInput()` referenziert den Button defensiv (`if (el.btnShopNext)`).
3. `init()` läuft den UI-Aufbau in einem `try/catch` und startet den Render-Loop
   **unabhängig davon** (Black-Screen-Schutz für die Ewigkeit).

*Lessons learned:* Wenn ein UI-Edit sagt „OK“, aber der nächste `grep` sagt „na ja“,
glaubt man dem grep. Außerdem: ein Render-Loop, der von UI-Elementen abhängt, ist
wie eine Nudelbar ohne Wasserhahn — technisch möglich, praktisch falsch.

### Umbenennung: NUDELBAR, fertig. Einfach. Simpl.
Der Name „PHASE VOLL“ aus v2.4 hat die Playtester nicht überzeugt. Also heißt das
Spiel jetzt einfach **NUDELBAR**. Keine Diskussion mehr. (Die komplette
Umbenennungs-Historie — NUDELBAR → PHASE VOLL → NUDELBAR — ist nun dokumentiert.
Der Chronist hat dafür eine eigene Spalte im Master-Log angelegt: „Namen, die
nicht hielten“.)

- Ordner: `dampf-and-phase/` → **`nudelbar/`**, Zip: **`nudelbar_v2.5.zip`**
- Default-Barname, Platzhalter, Topbar, Neon-Schild, Sieg-Texte, Tests, Sim — alles **NUDELBAR**
- Titel: „NUDELBAR 🍜 — Nudelbar an der Naht“

### 🎉 Und dann passierte Folgendes: PARTYTIME
Während der Black-Screen-Reparatur (es war frustrierend, man muss das verstehen)
wurde aus Frust — ja, *aus Frust* — ein neues Feature implementiert, das wir
eigentlich übersehen hatten: **PARTYTIME.**

> **Sind 4 oder mehr Gäste gleichzeitig im Laden, erklärt die Nudelbar die Party.**
> Jeder Gast und der Koch bekommen eine schwebende Partymütze 🎩, aus dem
> Fensterbereich fällt farbiges Konfetti, eine kleine WebAudio-Fanfare
> (C–E–G–C′–h′) spielt, und im Ticker steht: *„🎉 Party in der Nudelbar —
> alle tragen Mützen. (Warum? Kein Kommentar.)“*

Warum ist das cool? Weil es **Kosmetik ohne Regelwerk** ist: Kein Gameplay-Einfluss,
keine Balance, kein Tuning — einfach ein Moment, in dem der Laden *feiert*, weil er
voll ist. Das Gefühl, eine geschäftige Nudelbar zu führen, in einem Feature.
Es ist die belohnendste Sache, die in v2.5 passiert, und sie war ein Unfall.
Die Party dauert 6 Sekunden und kann nicht gestacked werden. Der Chronist
verweigert dazu jede Stellungnahme.

**Technisch:** `party {active, t, dur}` im App-State (reine Optik, kein Kern),
Trigger in `tickGame` (4+ Gäste, kleine Zufallsschwelle pro Frame → maximal alle
~2 s neu), Mützen auf `drawGuest` + `drawChef` mit Sinus-Wackeln, Konfetti-Partikel
im bestehenden Partikelsystem, `sfxParty` in `audio.js`.

### Sonstiges
- Defensive DOM-Referenzen im Frontend (UI-Fehler killen nie mehr den Loop).
- Doku-Refresh: README, architecture, master_log, todo — alles auf NUDELBAR/v2.5.
- Tests & Sim mit neuen Header-Namen; 116/116 grün.

---
## V2.4 — „Leben im Laden“

**Status:** Vertical Slice · 116/116 Tests · Bot 25/25 (Ø Nacht 13.6/20)

### Umbenennung
- In-Game-Name: **„NUDELBAR“ → „PHASE VOLL“** (Default-Barname, Topbar-Default,
  Platzhalter, Sieg-Texte). Dokumentiert in README + `master_log.md`.
- Projekt-Arbeitsname „DAMPF & PHASE“ bleibt. Finaler Spielname offen (siehe todo.md).

### Kern (`js/core.js`)
- **Chef-Stimmung:** `chefMood {emoji, t}` — bei Fehlschlag 😬, bei Begeisterung 😄,
  bei Pech-Überraschung 🤯, bei Walkout 😅, bei leerer Schüssel 😋. Frontend zeigt
  das Gesicht am Koch-Kopf (mit leichtem Wackeln).
- **Variable Ess-Tempos:** Jede Persona hat `eat` (0.75×–1.5×). Essen dauert jetzt
  pro Gast unterschiedlich lange.
- **Auslöffeln (`sipping`):** `finisher` wird beim Servieren gewürfelt
  (persona-`cleanBowl`, Heißhunger 0.8 … Kritiker 0.2). Bei `clean`: Gast schläft
  die Schüssel an (SIP_TIME, ±30 %) und gibt sie **komplett leer** zurück →
  `CLEAN_BONUS` (+3 Da) + Statistik `stats.cleanBowls`.
- **Bleiber (`lingering`):** Nach dem Essen bleiben Gäste mit einer Chance
  (Basis 8 % + Stammgast 40 % + Begeisterung 25 % + Pech 20 % + Persona-`lingerBias`)
  LINGER_MIN–SPREAD Sekunden weiter sitzen, mit eigener Sprüche-Pool
  („…sonst muss ich wieder zur Arbeit“). Statistik `stats.lingers`.
- **Mood-Contagion:** Begeisterte/Pech-Mahlzeit hebt die Laune aller wartenden
  Gäste (`moodBonus` +6, Cap 12, Chance 0.35) — sie reagieren später besser,
  selbst ohne eigenes Essen. Frontend: 💚 über dem Gast.
- **Gäste-Gossip:** Bei 2+ Gästen entsteht Smalltalk (neutral); nach guter
  Mahlzeit wird ein anderer Gast positiv empfohlen („Das war wirklich lecker!“),
  nach Fehlschlag gewarnt („Der hat den Laden komplett nicht im Griff, lauf
  schnell weg!“) + Reaktions-Pool (🤣😅). Feld `guest.chat {text, t}`.
- **`startNextNight(state)`**: setzt `phaseClock = BETWEEN_DURATION`. Damit der
  manuelle Shop-Button die Welt durchlässt, ohne den Bot/Sim zu blockieren.
- Reaktions-/Gossip-Blasen leben länger; `HAPPY_LEAVE` 1.1 → **1.6 s**
  (zufriedene Gäste gehen sichtbar langsamer, mit Hoppsen).
- `PERSONAS` bekommen die Felder `eat`, `cleanBowl`, `lingerBias`.

### Frontend (`js/app.js`, `index.html`, `style.css`)
- **24 Chef-Emojis** wählbar (😶 😁 😎 🤓 🧐 😋 🥸 👨‍🍳 🧙‍♂️ 🤖 👽 🐱 🐻 🐸 🐼 🦊 🐵 🐨 🐧 🦄 🐷 🐯 🦁 🐹).
- Startbildschirm: **WIP-Badge** („VERTICAL SLICE · ERSTER PROTOTYP · SPIELTEST“).
- **Bürozeit pausiert** jetzt den Laden; neuer Button **„🌙 NÄCHSTE NACHT BEGINNEN“**
  (+ Enter/Start). Kein auto-Countdown mehr (`shop-countdown` entfernt).
- **Endscreen bleibt stehen**, bis der Spieler weiterklickt (vorher: weg nach ~4 s).
- Rendering: Schlürf-Animation (kippende Schüssel, 💧), Schüsselinhalt wird beim
  Essen sichtbar weniger, Bleiber-💺-Floater, Chat-Blasen (lila), 💚-Mood-Indikator,
  Reaktions-Blase über alle Stufen sichtbar (Essen → Schlürfen → Bleiben → Rausgehen).
- Neues SFX: **sfxSlurp** (WebAudio).
- Feierabend-Statistik: + „Leere Schüsseln 🍜“, + „Bleiber 💺“.
- Controller/Keyboard: Start/Enter in der Bürozeit = „Nächste Nacht“.

### Tests / Sim
- `tests.js`: 100 → **116** (neue Gruppen 28–35: Chef-Mood, startNextNight,
  Schlürfen, Bonus-Exakt, Bleiber, Contagion, Gossip, Chronist-Report v2.4).
- `sim.js`: meldet jetzt Ø leere Schüsseln & Bleiber (Bot: 66 / 60).
- **Balance:** Bot gewinnt 25/25, Ø 124 bedient / 10 verloren — für Bot-Optimierung
  leicht, für Menschen (Stress, Raids, Fritteuse) deutlich härter.

---

## V2.3 — „Tapper mit Leben“

- Start-Setup: Bar-Name (Neon oben), Chef-Emoji (8), Preisstufe
  (Billig/Standard/Exklusiv → Preise, Trinkgelder, Frequenz, Geduld), Seed.
- Intro: aufsperren → Tür auf → Chef läuft rein → Geräte an → Schild.
- Gäste wandeln: Tür → **Speisekarte** → **Sims-Blase** → Theke.
- Fehlschlag: **Schüssel fliegt mit Physik** durch den Raum (Shake + Partikel),
  wütender Gast hüpft ab; zufriedene Gäste gehen **freudig hoppsend** raus.
- **Verzeihung:** `FORGIVE_BASE` + Persona-`forgiving` + Ähnlichkeit → Gast isst
  die falsche Schüssel trotzdem („Glaub, das hab ich nicht bestellt — aber KRASS!“).
- **Stammgäste** (⭐) mit wachsender Rep; **Raids** (Wandergruppe/Schule/Familie).
- **Einkauf** in der Bürozeit (Zutaten mit Preis), Upgrades, Preis-Umschalter.
- **Feierabend:** Score-Tally + **Chronist-Report** (beste/ härteste Sprüche,
  häufigster Fehler, bestes Gericht, größtes Trinkgeld).
- Controller, Touchpad (mobil), Tooltips überall, CRT-Ästhetik, SFX-Erweiterungen.
- Tests: 81 → 100. Bot: 25/25 (v2.2: 23/25, Bot kauft jetzt ein).

---

## V2.2 — „Tapper-Ramen“ (Retrofit nach Playtest)

- Kompletter Neustart der Spiel-Schleife nach „nicht fun to play“-Feedback:
  Bestellung ansehen → passende Schüssel bauen → werfen. Keine Gesprächs-Gates.
- Canvas-2D-Rendering (Raum, Theke, Küche), 8 flache Personas mit Spruch-Pools,
  Geduld-Ring, Combo, Fritteuse-Vorrat, 6 Events, Upgrades, 20 Nächte.
- Tests: 79 → 81. Bot: 23/25.

---

## V2.1 — „Gesprächs-Counter“ (verworfen)

- 8 Personas mit Bibeln (`content/personas/`), Gesprächs-Loop
  (fragen → warten → reagieren), `design/conversation-design.md`.
- 79/79 Tests, 61 KB ausgeliefert. Playtest: zu abstrakt, nicht intuitiv spielbar
  → auf Tapper-Pivot in v2.2.

---

## V1.0 — „Bei Hai & Dampfglühen“ (verworfen)

- Liefer-Logistik-Kern (7 Wochen, Naht-Blätter alle 90 s, Fahrer, Telefon-Aufträge).
- 42/42 Tests, als `dampf-and-phase.zip` ausgeliefert.
- Auf Feedback verworfen: das Führen der Bar selbst sollte im Mittelpunkt stehen.

---

## Konventionen
- Versionen: `vMAJOR.MINOR`. Kern-Änderungen + Tests + Sim-Lauf gehören zusammen.
- Alle Tuning-Zahlen in `CONFIG` (Kern) — nie magische Zahlen im Flow.
- **DOM-Vertrag:** Jede `$('id')`-Referenz in `js/app.js` braucht ein Element im
  `index.html`. Geprüft per `node tools/dom-check.js` (und als Test 42 in der Suite).
  (v2.4 und v2.9 brannten beide daran.)
- **Patchlog-Disziplin:** Jede Version schreibt ihren Eintrag *mit* dem Version-Tag —
  nicht danach, wenn das Gedächtnis weg ist. (v2.7 hat das verlernt. Wir auch wieder
  gelernt. Siehe v2.9.2.)
- Nach jeder Version: `node tests.js` + `node sim.js` + `node tools/dom-check.js` + Zip.

## Namens- & Versions-Historie (vollständig)
| Version | Name | Status |
|---|---|---|
| v1.0 | „Bei Hai & Dampfglühen“ | verworfen (Logistik) |
| v2.1 | „Gesprächs-Counter“ | verworfen (spielschwer) |
| v2.2 | „Tapper-Ramen“ | Retrofit nach Playtest |
| v2.3 | Namen/Chef/Intro/Dialoge | 100/100 Tests |
| v2.4 | „PHASE VOLL“ (Umbenennung) | Black-Screen-Bug |
| v2.5 | „NUDELBAR, fertig“ (Umbenennung zurück) | Black-Screen-Fix + Partytime |
| v2.6 | „Lebendiger Laden“ | Tempo, Stayer, Zapfhahn |
| v2.7 | — | **Lücke** (siehe oben) |
| v2.8 | „Kawaii & Seele“ | Katze, Angestellter, Dialog-UI, Skills |
| v2.9 | „Audio, Intro & Seele des Interfaces“ | iMUSE, 5 Titel, Intro, I18N, € |
| v2.9.1 | „Laute Nacht“ | Audio-Balance, Aim-System, Menü-Overhaul |
| **v2.9.2** | **„Der Prüfer kam“** | **Außenprüfung, 2 verdeckte Bugs, MIT, Übergabepaket** |
