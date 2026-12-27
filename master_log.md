# NUDELBAR (ehem. DAMPF & PHASE) — Master-Log

Laufendes Protokoll: was gebaut, was verworfen, was noch offen.

## Phasen
1. **v1 (verworfen):** Liefer-Logistik-Kern (7 Wochen, Naht-Blätter, Fahrer).
   42/42 Tests, ausgeliefert — dann auf Spieler-Feedback komplett verworfen.
2. **v2.1 (verworfen):** Gesprächs-gated Counter (8 Personas mit Bibeln,
   fragen → warten → reagieren). 79/79 Tests. Playtest: „spielschwer“.
3. **v2.2:** Tapper-Loop (Bestellung sehen → passende Schüssel → werfen).
   Canvas-Rendering, 81/81 Tests, Bot 23/25. Playtest: „viel viel besser“ —
   aber noch zu schnell, zu wenig Leben im Laden, Endscreen flattert weg.
4. **v2.3:** Namen/Chef/Preis im Start, Intro-Animation, wandelnde Gäste mit
   Karte+Sims-Blase, Schüssel-Flug bei Fehlschlag, Verzeihungs-Chance, Stammgäste,
   Raids, Einkauf, Chronist-Ende, Controller, Touch, Tooltips. 100/100 Tests.
5. **v2.4:** Umbenennung „NUDELBAR“ → „PHASE VOLL“, 24 Chef-Emojis, Chef mit
   Stimmungs-Gesichtern, variable Ess-Tempos, Auslöffeln (leere Schüssel = Bonus),
   Bleiber (Stammis bleiben sitzen), Mood-Contagion (💚), Gäste-Gossip, manueller
   „Nächste Nacht“-Button (Endscreen & Bürozeit blockieren nicht mehr), WIP-Badge.
   116/116 Tests, Bot 25/25. **Bug:** Schwarzer Bildschirm nach dem Start —
   fehlendes HTML-Element (`#btn-shop-next`) tötete `init()` vor dem Render-Loop.
6. **v2.5 (aktuell):** „NUDELBAR, fertig“ — Black-Screen-Fix (defensive DOM +
   try/catch-Init + HTML-Neuschreib), Umbenennung zurück auf **NUDELBAR** (endgültig),
   Ordner/Zip auf `nudelbar/` umgestellt, und aus Frust über den Bug das
   **Partytime-Feature**: 4+ Gäste im Laden → alle tragen Partymützen 🎩 +
   Konfetti + Fanfare. 116/116 Tests, Bot 25/25.

8. **v2.8:** „Kawaii & Seele" — KAWAII-Block (11 Text-Pools), Glückskatze,
   Angestellter (auto-serve), Dialog-UI, Skills, 5. Topping/Brühe-Slot,
   Chef-Gedanken. 122/122 Tests, Bot 25/25.
9. **v2.9:** „Audio, Intro & Seele des Interfaces" — iMUSE-Light (3 Stems),
   5 Titel-Tracks, Anime-Intro (3 Szenen), I18N DE/EN, UI-Overhaul (Titelbildschirm
   Canvas, Menü), Währung € statt „Da", Lorebook (12 Einträge). 122/122, Bot 25/25.
10. **v2.9.1:** „Laute Nacht" — Audio-Balance (Ambience/Walzer/Shamisen/Titel),
   Musik-Regler, Aim-System (serveBowl(targetSeat)), Sprechblasen größer.
11. **v2.9.2:** „Der Prüfer kam" — Außenprüfung: Titelbildschirm war
   unsichtbar (Canvas in `hidden`-Container → 0×0), Menü-Button fehlte im HTML
   (totes Feature), Peak-Stem-3 lief nie an. Alle drei fixiert. Partytime in den
   Kern (deterministisch), Aim-Linie sichtbar, MIT-Lizenz + About-Block, DOM-
   Verträge-Check (tools/dom-check.js + Test 42), 8 neue Tests (130 gesamt),
   Patchlog nachgeführt (v2.7–v2.9.1), POSTMORTEM + MANIFEST + Übergabe-Dokumente,
   `nudelbar_v2.9.2.zip`. 130/130 Tests, Bot 25/25.
12. **v2.9.2.1:** „Die Übernahme" — Git-Repo (Branch `main`, Initial-
    Commit, Tag `v2.9.2`), 7 neue Dokumente (ROADMAP, CONTRIBUTING, BALANCE,
    AUDIO, LORE, MOBILE, QA-CHECKLIST), Patchlog/README/MANIFEST/todo auf den
    Doku-Stand. Funde markiert (nicht repariert): 7 tote SFX, Stem-2-Gate-
    Diskrepanz (Header ≥ 2, Code ≥ 1), Studio-Besetzung (lore-studio vs.
    Lorebook-Nacht-18). Kein Spielcode geändert. 130/130 Tests, Bot 25/25.
    **Ab dieser Phase: ein einzelner Entwickler (KI, mit Kontinuität)** —
    keine Übergabe mehr pro Session; v2.9.3 (Stabilisierung) geplant,
    v2.9.4 (Struktur/Refactoring) hinterher.
13. **v2.9.2.2:** „Die stillen Features" — Dialog-UI wiederhergestellt:
    das v2.8-Kern-System (Gast fragt, Spieler antwortet, moodBonus ±8) hatte
    kein Frontend (0 Referenzen in app.js, 0 Tests) — der Kern antwortete nach
    12 s selbst neutral. Jetzt: Panel mit Timer + 3 Antworten + I18N + sfxPhone.
    5 SFX verdrahtet (Think/Phone/Bad/ZenJiru/Dispatch), 2 gestrichen
    (Ready/Deliver — kein eindeutiger Trigger). 3 neue Tests (43–45, 142 gesamt).
    Kern unangetastet. 142/142 Tests, Bot 25/25.
14. **v2.9.2.3:** „Abzeichen" — 5 deterministische Kampagnen-Badges
    im Kern (Zen-Meister, Party-Vater, Kritiker-Bändiger, Katzenfreund,
    Makellose Nacht), im Endscreen sichtbar (unverdient = „???",
    Replay-Anreiz). Hooks: afterSip / Party-Trigger / doServe / Katzen-Spawn /
    endNight. 4 neue Tests (46–49, 161 gesamt). Kein Gameplay-Einfluss —
    Sim 25/25. Versionsentscheidung: ROADMAP-Anti-Liste verbietet Features
    in v2.9.3, daher Micro-Version v2.9.2.3.
15. **v2.9.2.4:** „Tiefe Fragen" — Dialog-Playtest-Nachschalung
    (Spieler: „funktioniert, entbehrt aber jedem Sinn" + „zu oft"):
    DIALOG_CHANCE 0.05 → 0.0008 + neues DIALOG_MIN_GAP 45 s (~2–4 Dialoge
    pro Nacht statt ~10–12), KAWAII.dialog komplett neu (7 Personas; gut =
    warm, neutral = flach, schlecht = kalt — die Wahl ist jetzt erkennbar;
    Widersprüche behoben, alle Zeilen geprüft), Antworten in zufälliger
    Reihenfolge (nur Frontend). Tests 50–51 (236 gesamt). Stem-2-Header
    passt jetzt zum Code (≥ 1; „1 oder 2" = Audio-QA).
16. **v2.9.2.5:** „Der Bug wird Gast" — v3.0-Teaser vorgezogen:
    Lorebook-Nacht-10-Eintrag passiert jetzt im Spiel. Nacht 10, Sek. 40:
    Bug-Gast (💻) setzt sich (deterministisch, einmalig), bestellt nichts,
    extra Geduld, tippt 60 s; solange anwesend: +BUG_FORGIVE 0.10
    Verzeihung (additiv mit Katze). Stage `typing`, Sticky-Note „TODO: v3.0".
    Tests 52–54 (248 gesamt).
17. **v2.9.2.6:** „Die Bar erinnert sich" — Meta-Element
    (v3.0) + Rekorde (v3.5) vorgezogen. `restartLine(count)`: ab 3 Neustarts
    sagt die Bar „Ich erinnere mich" (Titelbildschirm). `mergeStats`:
    Rekorde (Kampagnen/Siege/beste Nacht/Bediente/Combo) in localStorage,
    Endscreen-Zeile + Titel. Beide rein im Kern, testsbar (Tests 55–56,
    261 gesamt).
18. **v2.9.2.7:** „Morgengrauen" — v3.0-Item „Tageszeiten"
    vorgezogen: Endscreen nach allen 20 Nächten bekommt Morgenlicht
    (CSS-Grauen-Gradient + warme Titel/Greta-Farben) + Chronicle-Zeile
    „Die Stadt wacht auf. Der Dashi nicht." Kern: `chronicle().dawn`
    (true nur bei kompletter Kampagne). Test 57 (265 gesamt).
19. **v2.9.2.8:** „Die Speisekarte" — v3.5-Item vorgezogen:
    `menuPrices(levelId)` rein im Kern (Basis × priceMult, Freischalt-Nacht);
    neues Overlay #card-screen (K / Button), echte Preise der aktuellen
    Stufe, 🔒 für gesperrte, Auto-Schließen außerhalb der Nacht. Test 58
    (272 gesamt). Zusätzlich neues Release-Paket v2.9.2.8 (enthält
    v2.9.2.5–.8) inkl. SHA-256-Sidecar.
20. **v2.9.2.9:** „Der Quality Pass" — kein Feature, nur Feinschliff,
    gemacht von einem einzelnen Modell: **Qwen4 35B A3B FP8** (Kette:
    Sonett/Mammut/Commander/Haiku → Prüfer → Einzel-Entwickler → Qwen4).
    Code: `sfxPhase`-Duplikat entfernt; toter `KAWAII.author`-Pool in den
    Endscreen verdrahtet („📝 Autor") + Test 59 (alle KAWAII-Pools gefüllt);
    dom-check um Reverse-Info-Check erweitert; 16 SFX verifiziert (alle
    verdrahtet, AUDIO.md hatte recht). Feel (nur Frontend): Fritteusen-Dampf,
    Servier-Funkeln am Stuhl, Combo-Meilenstein alle 10er. GFX: Neon-Atem
    (`.neon-name`) + `prefers-reduced-motion`. Doku: Studio-Besetzung
    entschieden (LORE.md: zwei Erzähl-Ebenen, v3.0 entblockt), README-Header,
    zwei Wand-Zitate. Tests 59 (275 gesamt), Sim 25/25 unverändert (Ø 6.8).
21. **v2.9.2.10:** „Der Lehrling" — Klarheits-Patch. Echter
    Browser-Playtest (Headless, `file://` + `http://`) bewies: Das Spiel ist
    nicht kaputt (Servieren funktioniert, 404 nur favicon) — Nacht 1 hatte
    nur keine sichtbare Anleitung („Schlüssel nehmen und füllen" war
    vermutlich „Schüssel"). Neu: `#coach` — 4-Schritt-Einweisung für Nacht 1,
    schreitet per echtem Spielzustand voran, Nudge nach 22 s, Reinfall nach
    erstem Wurf. Nur Frontend (liest den Kern, schreibt ihn nie), DE/EN live
    schaltbar. Tests 275, Sim 25/25 unverändert (Ø 6.8), DOM OK.
22. **v2.9.2.11:** „Auf 11 gedreht" — Reiner GFX-/Feel-Pass
    (nur Frontend; Kern byte-identisch im Verhalten). Gäste bekommen
    Kostüm-Kits pro Persona (🎩 Kritiker, 🔮 Philosoph, 🎧 Schwätzer,
    🧢 Timide, 🥢 Heisshunger, 👒+📷 Tourist, 📰 Stammgast) plus lazy
    vergebene Hobby-Pins (🎮 📚 🧶 🎸 🪴 🎣 ♟️ 🎨 🥨 🧲). Raum:
    Skyline im Fenster, Regen-Facetten bei Regen-Event, Lampions ab
    Deko-Level 1, RAMEN = LEBEN-Poster ab Nacht 6, Zimmerpflanze ab
    Nacht 8, die Katze ab Nacht 10 (zahlt keinen Vertrag). Theke: Holz-
    Verlauf + Ehrenreihe + Fußleiste. Küche: Zapftürme mit Schaufenster,
    Fritteusen-Schild (FRITEUSE/FRYER, DE/EN), Ready-Blubbern, Schüssel-
    matte + Dampf, Koch-Topf. Tests 275, Sim 25/25 unverändert (Ø 6.8),
    DOM OK, Browser-Smoke (Headless): startet, rendert, null Fehler.
23. **v2.9.2.12 (aktuell):** „Die Blasen-Friedensordnung" — Lesbarkeits-Patch
    + Release. User-Screenshot zeigte überlappende Plauder-Blasen. Neu:
    `claimBubble()` — pro Frame Reserve-Schema für alle guest bubbles
    (Kollisions-Stacking + Canvas-Clamp), Smalltalk/Reaktion 11px + mehr
    Zeilenhöhe, Bestell-Blase zentriert neu gebaut (108×72). Nur Frontend.
    Tests 275, Sim 25/25 unverändert (Ø 6.8), DOM OK. Release-Paket
    `releases/NUDELBAR-v2.9.2.12.zip` + SHA-256-Sidecar, Tag `v2.9.2.12`,
    RELEASE-NOTES mit Witzen (Pflichtprogramm seit v2.9.2).

## Offene Fragen / nächste Schritte
- [ ] **Visuelle QA im Browser** (Mensch): Titelbildschirm, Menü, Party, Aim-Linie,
      Intro — der Prüfer hat nur per Code/Tests/DOM-Vertrag verifiziert.
- [ ] **Audio-QA (Ohr):** Peak-Stem-Lautstärke, Titel-Track-Auswahl (1–5), Mix.
- [ ] Mobile-Layout (Porträt) — nie von einem Menschen geprüft.
- [ ] `app.js` (1.500+ Zeilen) aufteilen — Plan steht in `special_edition/tech-paper.md`.
- [ ] v2.7-Lücke im Patchlog: wer das Git-/Datei-Log hat, möge sie füllen.
- [ ] Content: v2.1-Persona-Bibeln (`content/personas/` im Alt-Ordner) nachportieren?
- [ ] Balance: Sim-Bot gewinnt 25/25 in Ø 6.8 Nächten (Stand v2.9.2.10) — `CONFIG` ist der Drehknopf
      (`WIN_CREDITS`, `CLEAN_BONUS`, `FORGIVE_BASE`, `BASE_SPAWN`).

> **Stand 12.10.2026:** Diese Punkte sind weitergedacht in `todo.md`
> (v2.9.3/v2.9.4-Plan) und `ROADMAP.md`. Der Master-Log bleibt das
> Phasen-Protokoll — die Arbeitsliste wohnt jetzt woanders.
