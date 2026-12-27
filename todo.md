# NUDELBAR — Todo (Stand: v2.9.2.12)

## v2.9.2.12 — „Die Blasen-Friedensordnung" (27.12.2026, erledigt)
- [x] Blasen-Kollisionsvermeidung (`claimBubble`): Stacking statt Ueberlappen,
      Canvas-Clamp, pro Frame zurueckgesetzt
- [x] Lesbarkeit: Smalltalk/Reaktion groesser + luftiger, Bestell-Blase
      zentriert neu gebaut
- [x] Release: RELEASE-NOTES (mit Witzen), MANIFEST, Tag v2.9.2.12,
      Zip + SHA-256-Sidecar

## v2.9.2.11 — „Auf 11 gedreht" (27.12.2026, erledigt)
- [x] Gäste-Kits pro Persona (Hut/Hand/Attrappe/Aura) + lazy Hobby-Pins
- [x] Raum: Skyline + Regen im Fenster, Lampions (Deko-Upgrade), Poster ab
      Nacht 6, Pflanze ab Nacht 8, Katze ab Nacht 10; Theke in Holz (Verlauf,
      Ehrenreihe, Fußleiste)
- [x] Küche: Zapftürme mit Schaufenster, Fritteusen-Schild (DE/EN), Ready-
      Blubbern, Schüsselmatte + Dampf, Koch-Topf
- [x] Nur Frontend: Kern unverändert, Sim 25/25 (Ø 6.8), Tests 275, DOM OK

## Übernahme 12.10.2026 (neuer Entwickler)
- [x] **Git-Repo initialisiert** + erster Commit (`3372646`, Branch `main`, 23 Dateien)
- [x] **Tag `v2.9.2`** auf dem Initial-Commit gesetzt
- [x] **Erweiterte Dokumentation** angelegt: `ROADMAP.md`, `CONTRIBUTING.md`,
      `BALANCE.md`, `AUDIO.md`, `LORE.md`, `MOBILE.md`, `QA-CHECKLIST.md`
      (alle Fakten am Code verifiziert; Funde: 7 tote SFX, Stem-2-Gate-Diskrepanz,
      Studio-Besetzungs-Inkonsistenz — jeweils in der Doku markiert, nicht erfunden)
- [x] README/PATCHLOG/MANIFEST/`todo.md` auf den neuen Dokumentationsstand gebracht
- [x] **Entwickler-Handover dokumentiert:** ab v2.9.2.1 führt **ein einzelner
      Entwickler** (KI-Modell mit Kontinuität) das Projekt — Einträge in PATCHLOG
      (v2.9.2.1 „Entwickler-Handover"), master_log (Phase 12), POSTMORTEM
      (Nachtrag), MANIFEST (Nachtrag), `special_edition/quotes.md` (Wand)

## v2.9.2.10 — Erledigt (27.12.2026, „Der Lehrling")
- [x] **Echter Browser-Playtest** (Headless-Chromium, `file://` + `http://`):
      Das Spiel ist NICHT kaputt — Nacht 1 hatte nur keine Anleitung
      (Diagnose + Wortlaut des Fundes in PATCHLOG v2.9.2.10)
- [x] **Der Lehrling:** `#coach` — 4-Schritt-Einweisung nur Nacht 1,
      schreitet per echtem Spielzustand voran, Nudge nach 22 s, nur
      Frontend (Kern wird gelesen, nie geschrieben), DE/EN
- [x] Test 275, Sim 25/25 (Ø 6.8, identisch), DOM OK, Header v2.9.2.10

## v2.9.2.9 — Erledigt (27.12.2026, „Der Quality Pass")
- [x] **Code:** `sfxPhase()`-Duplikat entfernt; `KAWAII.author` verdrahtet
      (Endscreen „📝 Autor"), Test 59 (KAWAII-Pools gefüllt); dom-check
      Reverse-Info; 16 SFX verifiziert (alle lebendig)
- [x] **Feel + GFX:** Fritteusen-Dampf, Servier-Funkeln, Combo-Meilenstein;
      Neon-Atem + `prefers-reduced-motion` (nur Frontend, Sim unberührt)
- [x] **Studio-Besetzung entschieden** (`LORE.md`): Lorebook = In-Game-Kanon,
      lore-studio.md = erste Studio-Ebene — v3.0-Blocker weg
- [x] Test 59 (275 gesamt), Sim 25/25, DOM OK, Doku + Header auf v2.9.2.9
      (Modell: Qwen4 35B A3B FP8)

## v2.9.2.8 — Erledigt (12.10.2026, „Die Speisekarte")
- [x] **Speisekarte:** `menuPrices(levelId)` (Kern, rein) + Overlay
      `#card-screen` (Taste K, während der Nacht) — echte Preise pro
      Preisstufe, 🔒 für gesperrte Gerichte, Auto-Schließen
- [x] **Release-Paket:** `releases/NUDELBAR-v2.9.2.8/` + zip + SHA-256
      (enthält v2.9.2.5–.8), RELEASE-NOTES überarbeitet
- [x] Test 58 (272 gesamt), Sim 25/25, DOM OK, Doku + Header nachgeführt

## v2.9.2.7 — Erledigt (12.10.2026, „Morgengrauen")
- [x] **Morgengrauen:** `chronicle().dawn` (Kern, rein) — true nach allen
      20 Nächten; Endscreen-Klasse `dawn` (Morgenlicht-Gradient + warme
      Farben) + Chronicle-Zeile „Die Stadt wacht auf. Der Dashi nicht."
- [x] Test 57 (265 gesamt), Sim 25/25, DOM OK, Doku + Header nachgeführt

## v2.9.2.6 — Erledigt (12.10.2026, „Die Bar erinnert sich")
- [x] **Meta-Element:** `restartLine` (Kern, rein) + Neustart-Zähler in
      localStorage — ab 3 Neustarts: „Du hast mich schon N Mal neu
      gestartet. Ich erinnere mich." (Titelbildschirm)
- [x] **Rekorde:** `mergeStats` (Kern, rein) + `localStorage['nudelbar_stats']`
      — Kampagnen/Siege/beste Nacht/Bediente/Combo; Endscreen-Zeile + Titel
- [x] Tests 55–56 (261 gesamt), Sim 25/25, DOM OK, Doku + Header nachgeführt

## v2.9.2.5 — Erledigt (12.10.2026, „Der Bug wird Gast")
- [x] **Bug-Gast (Nacht 10):** deterministisch Sek. 40, bestellt nichts,
      extra Geduld, tippt 60 s; solange anwesend +`BUG_FORGIVE` 0.10
      (additiv mit Katze) — Lorebook-Eintrag passiert jetzt im Spiel
- [x] Frontend: Laptop + Tipp-Partikel + Sticky-Note „TODO: v3.0",
      Hilfe-Zeile „Nacht 10"
- [x] Tests 52–54 (248 gesamt), Sim 25/25, DOM OK, Doku + Header nachgeführt

## v2.9.2.4 — Erledigt (12.10.2026, „Tiefe Fragen")
- [x] **Dialog-Frequenz:** `DIALOG_CHANCE` 0.05 → 0.0008 + neues
      `DIALOG_MIN_GAP` 45 s → ~2–4 Dialoge pro Nacht (Playtest-Feedback:
      „zu oft, ohne Sinn")
- [x] **Dialog-Texte neu:** alle 7 Personas (gut = warm & aufmerksam,
      neutral = höflich & flach, schlecht = kalt), Widersprüche behoben
      (Katzen-Lüge, Schale-bevor-sie-da-war), alle Zeilen geprüft
- [x] **Antworten zufällig angeordnet** (nur Frontend, Kern deterministisch)
- [x] **Stem-2-Header** in audio.js passt zum Code (≥ 1); Ohr-Entscheidung
      1-oder-2 bleibt Audio-QA
- [x] Tests 50–51 (236 gesamt), Sim 25/25, DOM OK, Doku + Header nachgeführt

## v2.9.2.3 — Erledigt (12.10.2026, „Abzeichen")
- [x] **5 Kampagnen-Abzeichen im Kern** (Zen-Meister, Party-Vater,
      Kritiker-Bändiger, Katzenfreund, Makellose Nacht) — deterministisch,
      idempotent, mit „🏅"-Logzeile
- [x] **Endscreen:** „🏅 Abzeichen"-Zeile (verdient: Name + Nacht,
      unverdient: „🔒 ???")
- [x] Tests 46–49 (161 gesamt), Sim 25/25, DOM-Vertrag OK
- [x] Alle Header auf v2.9.2.3, Doku nachgeführt, ROADMAP-Notiz (Feature
      vorgezogen, v2.9.3 bleibt reine Stabilisierung)

## v2.9.2.2 — Erledigt (12.10.2026, „Die stillen Features")
- [x] **Dialog-UI wiederhergestellt** (drittes totes Feature: v2.8-System lief
      im Kern, 0 Referenzen in app.js, 0 Tests) — Panel, Timer, 3 Antworten,
      I18N, `sfxPhone`. Tests 43–45 (142 gesamt). DOM-Vertrag OK.
- [x] **7 tote SFX entschärft:** 5 verdrahtet (Think, Phone, Bad, ZenJiru,
      Dispatch), 2 gestrichen (Ready, Deliver — kein eindeutiger Trigger).
      Alle 16 SFX aktiv. Doku: `AUDIO.md`.
- [x] app.js-Header korrigiert („DAMPF & PHASE v2.3" → v2.9.2.2)
- [x] Alle Header auf v2.9.2.2, PATCHLOG/MANIFEST-Freund: Doku nachgeführt

## v2.9.3 — Stabilisierung (siehe `ROADMAP.md`)
- [ ] **Visuelle Browser-QA** (Punkt 2 der `QA-CHECKLIST.md`) — Titel, Menü,
      Aim-Linie, Party, Intro, Endscreen
- [ ] **Audio-QA** (Punkt 3): Peak-Stem, Titel-Tracks 1–5 → Default-Entscheidung,
      Stem-2-Gate klären (Header passt jetzt zum Code: ab 1 Gast — 1 oder 2
      anhören = Ohr-Entscheidung), neu verdrahtete SFX anhören
      (Think/Phone/Bad/ZenJiru/Dispatch)
- [ ] **Mobile-QA** (Punkt 4) + Porträt/Landscape-Entscheidung in `MOBILE.md`
- [ ] **Balance-Turn:** Bot-Siegrate 100 % → 60–80 %, Prozess in `BALANCE.md`
      (eine Variable pro Runde, Log der Entscheidungen führen)
- [x] **Dialog-Frequenz prüfen** (v2.9.2.4 erledigt, nach Playtest-Feedback):
      `DIALOG_CHANCE` 0.0008 + `DIALOG_MIN_GAP` 45 s. Beim nächsten Play
      noch mal fühlen — Schrauben stehen in `BALANCE.md`
- [ ] **Persona-Bibeln v2.1 portieren** (Alt-Ordner `dampf-and-phase/content/personas/`)
- [ ] **v2.7-Lücke im Patchlog füllen** (Git-/Datei-Log konsultieren — nicht erfinden)
- [x] **Studio-Besetzung geklärt** (v2.9.2.9, `LORE.md`): Lorebook Nacht 18
      (Sonett/Mammut/Commander/Haiku) = In-Game-Kanon, lore-studio.md
      (Yuki/Marco/Kofi) = erste Studio-Ebene. Zwei Erzähl-Ebenen, keine
      Löschungen — v3.0 kann das Studio betreten

## v2.9.4 — Struktur (Refactoring, siehe `ROADMAP.md`)
- [ ] `app.js` (1.550 Zeilen) aufteilen: `app-render.js` / `app-input.js` / `app-ui.js`
      (je < 500 Zeilen; sequenziell, nach jedem Schritt alle drei Checks grün;
      Plan: `special_edition/tech-paper.md`)
- [ ] `CONFIG` → `js/config.js` (Balance-Tuning ohne core.js)
- [ ] KAWAII/LOREBOOK → `js/lore.js` (reine Daten)
- [ ] DOM-Check um Audio-Vertrag erweitern? (tote SFX hätten ein „Audio-Check"
      verdient — Entscheidung mit dem SFX-Task)

## Sofort (nächster Spieltest — von einem Menschen, mit Ohren)
- [ ] **Visuelle QA im Browser:** Titelbildschirm sichtbar? (war 0×0 bis v2.9.2)
      Menü-Button (☰) klickbar? (existierte bis v2.9.2 nicht) Aim-Linie bei
      aufgebauter Schüssel? Partytime (4+ Gäste)? Intro (3 Szenen) vollständig?
- [ ] **Audio-QA:** Peak-Stem (Combo 5+) hörbar? Titel-Tracks 1–5 durchhören und
      entscheiden, welcher Default bleibt. Ambience/Mix-Ohrtest.
- [ ] Touch auf dem Handy: Touchpad-Größe, Canvas-Skalierung bei Porträt.
- [ ] Tempo-Feintuning, falls nötig: Essen (EAT_TIME, persona.eat), Schlürfen
      (SIP_TIME), Verlassen (HAPPY_LEAVE), Bleiben (LINGER_*). → `CONFIG`.

## Erledigt in v2.9.2 (Außenprüfung)
- [x] **Bug: Titelbildschirm unsichtbar** (Canvas in `#game.hidden` → 0×0) → title-mode.
- [x] **Bug: Menü-Button fehlte im HTML** (totes Feature) → Button gebaut + DOM-Check.
- [x] **Bug: Peak-Stem-3 lief nie an** (kein Aufruf, geteilter Zeiger) → fixiert.
- [x] Partytime in den Kern (deterministisch) + 8 Party-Sprüche + 2 Chef-Zeilen, Tests 39–41.
- [x] Aim-Linie (gestrichelte Kurve + Pulsring) — man sieht, wohin man wirft.
- [x] MIT-Lizenz + About-Block im Menü (Zitat: Lead Developer, Tech-Paper v2.9).
- [x] `tools/dom-check.js` + **Test 42** (DOM-Vertrag) — die Versicherung.
- [x] Sprechblasen „PREIS: X €"; Zielwerte 3000/55 überall; alle Header auf v2.9.2.
- [x] Patchlog nachgeführt (v2.7–v2.9.1), POSTMORTEM.md, MANIFEST.md,
      Special-Edition-Aufsatz, Übergabe für das nächste Modell.
- [x] **Zip: `nudelbar_v2.9.2.zip`** (Übergabepaket, SHA-256 im MANIFEST).

## Später (in Reihenfolge nach Aufwand, nicht nach Dringlichkeit)
- [ ] `app.js` (1.500+ Zeilen) aufteilen in render/input/ui — Plan:
      `special_edition/tech-paper.md`. Vorausetzung: 130 Tests halten die Brücke.
- [ ] KAWAII-Block → `js/lore.js`; `CONFIG` → `js/config.js` (Tech-Paper-Vorschlag).
- [ ] Balance: schwerer machen? Sim-Bot gewinnt 25/25 in Ø 6.5 Nächten.
      Schrauben: `WIN_CREDITS` ↑, `CLEAN_BONUS` ↓, `FORGIVE_BASE` ↓, `BASE_SPAWN` ↓.
- [ ] v2.1-Persona-Bibeln portieren (Alt-Ordner `dampf-and-phase/content/personas/`).
- [ ] v2.7-Lücke im Patchlog füllen (Git-/Datei-Log konsultieren — nicht erfinden).
- [ ] Highscore/Statistik-Persistenz (localStorage) — optional, bleibt offline.
- [ ] Speisekarte mit echten Preisen pro Preisstufe rendern (Alt-Todo).
- [ ] Sound: Gossip-Flüsterungen, Bleiber-Seufzer, Tür-Klingel beim Spawn (Alt-Todo).

## Erledigt in v2.5 (Historie)
- [x] **Finaler Name: NUDELBAR.** Einfach, simpel, endgültig. Ordner `nudelbar/`,
      Default-Barname, Neon-Schild. (Umbenennungs-Vita: NUDELBAR → PHASE VOLL → NUDELBAR.)

## Parked (bewusst raus)
- [ ] Echtzeit-Multiplayer, Co-op
- [ ] Mikro-Transaktionen (Prinzipien-Entscheidung: nein)
