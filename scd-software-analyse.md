# Analyse: Software-Landschaft Scottish Country Dance (SCD)

**Modus:** Live-Recherche durchgeführt (Webzugriff verfügbar). Alle Aussagen sind quellenbasiert; Hypothesen sind explizit als solche markiert. Kontextstand: Mai 2026.

**Methode:** Kombination aus offiziellen Quellen (RSCDS, Strathspey Server), Community-Ressourcen (SCD Dictionary, MiniCrib), App-Stores (iOS/Android) und Branchenanalysen.

---

## 1. Erste Einordnung der Softwareprodukte

Die SCD-Software-Landschaft ist klein, fragmentiert und stark von einigen wenigen, ehrenamtlich gepflegten Datenbeständen abhängig. Die wichtigsten Bausteine:

| Produkt | Typ | Zweck | Gelöstes Problem | Chancen |
|---|---|---|---|---|
| **Strathspey Server / SCDDB** (my.strathspey.org) | Web-Datenbank + Mailingliste | Zentrale Referenzdatenbank: ~23.500 Tänze, 16.600 Cribs, 7.600 Pilling-Diagramme, Formationen, Musik, Tunes, Personen | Wissensfragmentierung, "Welchen Tanz gab es da nochmal?", Programmaufbau | Modernes UI/Mobile-Erlebnis, kommerzielle Premium-Schicht, API-Lizenzierung, KI-Suche nach Figurenkombinationen |
| **Mobile SCD Cribs** (mobcrib.ca, Charles Inglis) | iOS/Android-App | Cribs/Diagramme/Videos als Listen für Bälle & Klassen, Audio-Player mit variabler Geschwindigkeit, Offline-fähig | Papier-Cribs am Ball, Tempo-Anpassung beim Üben | Set-Sharing-Community, Social-Layer, Tanzpartner-Matching, Recap-Funktion nach dem Tanz |
| **Mobile MiniCrib** (Ottawa-/MiniCrib-Verbund) | iOS/Android-App | Wie oben, mit Verlinkung der lokal gespeicherten Musikdatei | Verknüpfung Tanz⇄Musikdatei | Vereinheitlichung mit SCDDB-Daten, bessere UX |
| **MiniCrib** (minicrib.org.uk) | Web/PDF-Datenbank | ~7.400 Kurz-Cribs (Charles Upton, Nachfolger) | Knapp-formatierte Gedächtnisstützen | In moderne Plattform überführen, derzeit redundant zu SCDDB |
| **Scottish Country Dancing Dictionary** | Inhaltsschwere Website | ~9.000 Tänze, Begriffslexikon, Video-Verzeichnis, Crib-Diagramme | Einstieg für Laien, Suchportal | SEO-stark, monetarisierbar, didaktischer Ausbau, Kurse |
| **SCD Tools Project** (scottishdance.ru) | Windows/Mac-Desktop-App | Lehrer-Tool: Klassen-/Programmplanung, Musiksteuerung, Datenbank | Lehrer brauchten ein "Stundenplaner-Cockpit" | UI-Modernisierung, Web-/Tablet-Version, kommerzielle SaaS-Variante |
| **Scottish Dancing App** (scottishdancing.app) | Web-App | Event-Finder + Lernhilfen | Wo & wann tanzt man wo? | Marktplatzpositionierung, Lehrer-Profile, Kalender-Aggregation |
| **RSCDS-Website + Eventportal** (rscds.org) | Verbandsplattform | Mitgliedschaft, Eventregistrierung, Online-Klassen, Branch-Finder | Verbandsverwaltung, Mitgliedernutzen | Eigene Mobile-App, integrierter Lernpfad, Branch-Toolkit |
| **Keith Rose Diagram-Archiv** | Bibliothek | >6.000 maschinenlesbare Pilling-Diagramme, kontinuierlich gepflegt | Visuelle Tanznotation | In Apps eingebettet; Lizenz-/Erhaltungsthema |
| **JC's ABC-Archiv** (trillian.mit.edu) | ABC-Notation-Sammlung | Tunes in ABC-Notation für Musiker | Notenmaterial digital verfügbar | Moderner Tune-Manager für Bands |
| **Generische Tools** (Music Speed Changer, Audipo, Amazing Slow Downer, Eventbrite, Meetup, YouTube, Spotify-Playlists) | Drittanbieter | Tempo, Eventbuchung, Reichweite | Fehlen spezialisierter SCD-Tools | Vertikale Ablösung mit SCD-Kontext (Bar-Count, Tanztyp, Set-Logik) |

**Gemeinsame Charakteristika der Landschaft:**

1. **Datenmonopol bei Strathspey/SCDDB** — fast alle Apps konsumieren dieselbe Quelle. Single Point of Failure, da von Anselm Lingnau privat gehostet.
2. **Ehrenamtlich getragen** — kein kommerzielles SaaS, kein nennenswerter Marktdruck auf UX.
3. **Tanz-Lookup & Cribs dominieren** — andere Use-Cases (Üben, Musik, Verwaltung, Onboarding, Community) sind kaum bedient.
4. **Desktop-Erbe** — viele Tools stammen aus der CD-Player-Ära; das veränderte mobile Nutzungsverhalten ist nur teilweise abgebildet.
5. **Keine offizielle RSCDS-App**, obwohl der Verband 11.000 Mitglieder, 159 Branches und über 300 affiliierte Gruppen in 50+ Ländern hat.

---

## 2. Zielgruppenanalyse — 7 Segmente

Nachfolgend sieben relevante Segmente. Bewertungspotential 1–10 berücksichtigt: Größe, Zahlungsbereitschaft, ungedeckter Bedarf, Erreichbarkeit über Online-Kanäle.

### Segment 1: Der erfahrene Sozialtänzer (50–75 Jahre)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Tanzt seit 10+ Jahren regelmäßig, besucht Bälle, kennt das Repertoire grob, will Cribs schnell nachschlagen |
| **Lebenssituation** | Berufstätig oder Ruhestand, mittlere/höhere Kaufkraft, mehrere Tanzabende/Monat, oft RSCDS-Mitglied |
| **Hauptproblem** | "Wie geht der Tanz nochmal?" am Abend des Balls; vergessene Sequenzen; schwere Cribs auf Papier mit sich tragen |
| **Kaufmotive** | Bequemlichkeit, Vollständigkeit, Offline-Verfügbarkeit, Druck-/Teilen-Funktion |
| **Einwände** | "Ich nutze schon Mobile SCD Cribs und das ist gratis"; Datenschutz; Akku-/Bildschirmblendung am Tanzboden |
| **Suchbegriffe** | "scottish country dance app", "crib download", "Pilling diagram <Tanzname>", "ball programme" |
| **Geeignete Produktarten** | Premium-Crib-App mit besseren Diagrammen, smarte Set-Listen, Ball-Programmübersicht, Apple-Watch-Glanceable-Hilfe |
| **Content-Ideen** | "5 versteckte Funktionen in den Cribs", Reviews von Apps, "Die 20 meistgetanzten Bälle weltweit", Tutorial zu Diagramm-Symbolen |
| **Potenzial** | **7/10** |
| **Begründung** | Zahlungsbereitschaft vorhanden, klar adressierbar, aber kostenlose Alternativen drücken Margen |

### Segment 2: Der/die SCD-Lehrer/in (RSCDS-zertifiziert oder Branch-Lehrer)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Unterrichtet wöchentlich 1–3 Klassen, baut Programme, wählt Musik, plant Workshops, prüft Tanzfortschritt |
| **Lebenssituation** | Mid-Career, oft auch Verwaltungsrolle in der Branch, RSCDS Teaching Certificate, mäßige Tech-Affinität |
| **Hauptproblem** | Programmplanung dauert lange; Musik-Synchronisation zur Klasse; Tracking, was eine Klasse schon gelernt hat |
| **Kaufmotive** | Zeitersparnis, Professionalität, Wiederverwendbarkeit alter Pläne, gutes Auftreten vor der Klasse |
| **Einwände** | "Ich nutze SCD Tools / Word + Spotify"; Lernkurve; ggf. Kosten gegenüber unbezahltem Ehrenamt |
| **Suchbegriffe** | "scd lesson plan software", "scottish country dance teaching tool", "class programme builder" |
| **Geeignete Produktarten** | SaaS-Lehrer-Cockpit (Web + Tablet), Drag-and-drop-Programmbuilder mit eingebautem Musikplayer, Klassen-Logbuch, Print-Export, Schüler-Sharing |
| **Content-Ideen** | "Programmplanung in 15 Minuten", Pädagogik-Reihe, Vergleich mit klassischer Methode, Lehrer-Interviews |
| **Potenzial** | **9/10** |
| **Begründung** | Hoher Schmerz, schwer ersetzbarer Nutzen, vertretbare Zahlungsbereitschaft (z.B. 60–120 €/Jahr), klein aber adressierbar (ca. 2.000–4.000 aktive Lehrer weltweit — Schätzung Hypothese) |

### Segment 3: Der/die SCD-Musiker/in & Band-Leader/in

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Akkordeon/Geige/Piano, spielt für Klassen und Bälle, kennt Tempi und Tunes, baut Sets aus Medleys |
| **Lebenssituation** | Semi-professionell oder ambitionierter Amateur, Mobilität (Reisen zu Events), oft solo oder kleines Ensemble |
| **Hauptproblem** | Sets passend zum Tanz (Bars, Tempo, Charakter), ABC-Notenpflege, Tempo halten in Live-Situationen |
| **Kaufmotive** | Verlässlichkeit, schnelle Set-Zusammenstellung, druckfähige Stimmen, Tempo-/Click-Funktion |
| **Einwände** | "Ich nutze ABC-Tools + iReal Pro + meinen Ordner"; Spezifität nötig (60 bpm Strathspey vs. 112 bpm Reel) |
| **Suchbegriffe** | "scd musician app", "ABC notation set builder", "scottish dance band metronome" |
| **Geeignete Produktarten** | Musiker-App mit Set-Builder nach Tanz/Bars, ABC-Editor mit SCD-spezifischen Templates, Click-Track-Generator |
| **Content-Ideen** | Tutorials zu Set-Konstruktion, Interviews mit bekannten SCD-Bands, ABC-Bibliothek-Hacks |
| **Potenzial** | **6/10** |
| **Begründung** | Klar definierter Schmerz und Zahlungsbereitschaft, aber sehr kleine absolute Zielgruppe (Schätzung Hypothese: <1.000 aktive SCD-Musiker weltweit) |

### Segment 4: Die Branch-/Group-Verwaltung (Sekretär/in, Schatzmeister/in)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Verwaltet Mitgliederliste, kassiert Beiträge, organisiert Events, kommuniziert mit dem RSCDS-HQ |
| **Lebenssituation** | Ehrenamtlich, oft 60+, geringe Tech-Affinität, Übergaben sind problematisch |
| **Hauptproblem** | Excel-Chaos, Übergaben zwischen Vorständen, doppelte Datenpflege RSCDS-HQ ↔ Branch, Eventregistrierungen über Klick-Mosaik |
| **Kaufmotive** | Compliance, Übergabefähigkeit, weniger Arbeit, Datenschutz/DSGVO |
| **Einwände** | Budget der Branch begrenzt, alte Mitglieder ablehnend gegenüber neuen Tools |
| **Suchbegriffe** | "scd branch admin", "dance club management software", "RSCDS membership tracker" |
| **Geeignete Produktarten** | Verschlanktes Vereinsverwaltungs-SaaS mit SCD-Modulen (Branch-Compliance, RSCDS-Sync), günstig (≤300 €/Jahr/Branch) |
| **Content-Ideen** | "DSGVO für Branches", "Ein Übergabe-Playbook", "Mitgliederwachstum messen" |
| **Potenzial** | **6/10** |
| **Begründung** | 159 Branches + 300+ Gruppen = ~460 potenzielle B2B-Kunden, aber knappe Budgets und konservative Entscheidungswege |

### Segment 5: Der/die SCD-Anfänger/in (Erwachsen, neugierig)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Hat einmal eine Ceilidh besucht, googelt nach Kursen, fühlt sich von 23.500 Tänzen überfordert |
| **Lebenssituation** | 25–55, oft urban, sucht Bewegung + Sozialkontakt, evtl. schottischer Bezug (Familie, Reise) |
| **Hauptproblem** | Einstiegsangst ("zu viele Tänze, zu komplex"), Mangel an wohnortnahen Klassen, Unklarheit über Dresscode/Etikette |
| **Kaufmotive** | Selbstvertrauen vor erstem Tanzabend, Zugehörigkeit, schneller "Aha-Effekt" |
| **Einwände** | "Ich tanze nicht gut", "zu altmodisch", "nichts in meiner Stadt" |
| **Suchbegriffe** | "scottish country dance beginner", "how to start scottish dance", "first ceilidh tips" |
| **Geeignete Produktarten** | Onboarding-App mit kuratiertem 10-Tänze-Kanon, kurzen Videos, lokalem Klassen-Finder, Glossar |
| **Content-Ideen** | "Deine ersten 5 Tänze", "Was du an deinem ersten Ball erwarten kannst", TikTok-Shorts mit Schrittnamen |
| **Potenzial** | **8/10** |
| **Begründung** | Größtes potenzielles Wachstumssegment; Verbandsstrategie identifiziert "Recruitment & Retention" als Priorität; aber niedrige sofortige Zahlungsbereitschaft — Funnel-Eingang, nicht Hauptmonetarisierung |

### Segment 6: Junge Tänzer/innen (12–24, Spring Fling-Zielgruppe)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | Über Familie oder Schule eingestiegen, schätzt das soziale Element, nutzt Social Media intensiv |
| **Lebenssituation** | Schüler/Studierende, geringes Budget, "Spring Fling" als Hauptevent |
| **Hauptproblem** | Wenige Gleichaltrige in lokalen Klassen, Bilder-/Video-Sharing-Kultur fehlt im Verband, Image "Tanz für Senioren" |
| **Kaufmotive** | Community, Identität, Reisen zu Events |
| **Einwände** | Kein Geld, "uncool" gegenüber Peers |
| **Suchbegriffe** | TikTok, Instagram, "spring fling rscds", "young scottish dancers" |
| **Geeignete Produktarten** | Social-First-Plattform/App für junge SCD-Community (Buddy-Matching, Event-Discovery, Reels), kostenlos mit Premium-Layer |
| **Content-Ideen** | Tänzer-Portraits, Backstage-Reels von Spring Fling, "Skill-of-the-week"-Challenges |
| **Potenzial** | **6/10** |
| **Begründung** | Hochstrategisch für die Zukunft des Verbands, aber niedrige Monetarisierung; eher Markenbildungs-Kanal als Direktumsatz |

### Segment 7: Internationale Gruppen außerhalb des englischsprachigen Kerns (DACH, Japan, Russland, USA-Mehrsprachige)

| Feld | Inhalt |
|---|---|
| **Beschreibung** | SCD-Gruppen in nicht-englischsprachigen Märkten — z.B. Deutschland, Frankreich, Japan |
| **Lebenssituation** | Oft kleinere Gruppen, hohe Reisebereitschaft (Summer School, internationale Bälle), Lokalisierungsbedürfnis |
| **Hauptproblem** | Englische Crib-Sprache als Barriere für Einsteiger; lokale Sichtbarkeit; mehrsprachige Lehrmaterialien fehlen |
| **Kaufmotive** | Lokalisierung, Stolz auf lokale Szene, Verbindung zum globalen Netzwerk |
| **Einwände** | Kleine Märkte, Übersetzungs-Qualitätsbedenken |
| **Suchbegriffe** | "Schottische Tänze lernen", "Scottish country dance Deutschland", lokalsprachige Begriffe |
| **Geeignete Produktarten** | Mehrsprachige Crib-App, lokalisierte Lernpfade, regionale Event-Aggregation |
| **Content-Ideen** | Lokale Tänzerportraits, übersetzte Glossare, "Wie wir in München tanzen"-Reihe |
| **Potenzial** | **5/10** |
| **Begründung** | Strategisch wichtig für Reichweite, aber kleinteilig; lohnt sich als Modul auf einer bestehenden Plattform, nicht als eigenständiges Produkt |

---

## 17. Strukturierte Endauswertung

### Executive Summary

Die SCD-Software-Landschaft ist tief, aber schmal: Eine ehrenamtlich betriebene Kerndatenbank (**Strathspey/SCDDB**) versorgt fast alle Apps mit Tanzdaten. Auf dieser Schicht existieren Crib-Apps (Mobile SCD Cribs, MiniCrib), ein Lehrer-Desktop-Tool (SCD Tools Project) sowie statische Inhaltsseiten (SCD Dictionary). Es gibt **keine kommerzielle SaaS-Schicht**, **keine offizielle RSCDS-App**, **keinen modernen Lehrer-Webdienst**, **keine Onboarding-/Anfängerplattform** und **kein spezialisiertes Musiker-Tool**. Die größte Marktchance liegt in einem **Lehrer-Cockpit** (klarer Schmerz, Zahlungsbereitschaft, geringer Wettbewerb) sowie in einem **Anfänger-Funnel** (strategisch wichtig, Verband sucht aktiv nach Lösungen). Das größte Risiko ist die **Abhängigkeit aller Anwendungen vom Strathspey-Server**, der von einer Einzelperson gehostet wird.

### Beste Zielgruppe

**SCD-Lehrer/innen (Segment 2, Potenzial 9/10).** Begründung: klar definierter, wiederkehrender Schmerz (Programmplanung + Musik + Klassen-Logbuch), bestehende Lösung (SCD Tools) ist alt und plattformlimitiert, Zielgruppe ist über RSCDS-Verzeichnisse direkt adressierbar, Zahlungsbereitschaft realistisch bei 60–120 €/Jahr.

### Beste Positionierung

**"Das digitale Lehrerpult für Scottish Country Dance — Programmplanung, Musik und Klassenführung in einem."**
Web-first, Tablet-optimiert, Strathspey-Daten integriert, mit eindeutigem "Bühnenmodus" für die Klasse selbst. USP: Zeitersparnis pro Klasse plus professionelles Auftreten. Brücke zu Segment 4 (Branch-Admin) via Programm-/Mitglieder-Export.

### Top 5 wichtigste vorhandene Softwareprodukte

1. **Strathspey Server / SCDDB** — Daten-Rückgrat der gesamten Szene.
2. **Mobile SCD Cribs** — verbreitetste Crib-App, plattformübergreifend, aktiv gepflegt.
3. **MiniCrib** (Web + Mobile MiniCrib) — alternative, kompakte Crib-Sammlung mit Audio-Verlinkung.
4. **Scottish Country Dancing Dictionary** — wichtigste öffentliche Wissensquelle für Begriffe und Diagramme, hohe SEO-Reichweite.
5. **RSCDS-Website + Events-/Mitgliederportal** — institutioneller Hub, Eventregistrierung, Online-Klassen.

### Top 5 am meisten fehlende Softwareprodukte

1. **SaaS-Lehrer-Cockpit** (Programmbuilder, Musik-Steuerung, Klassen-Logbuch, Schüler-Sharing). SCD Tools Project ist Desktop-Erbe; eine moderne Web-/Tablet-Lösung fehlt.
2. **Anfänger-Onboarding-App** mit kuratiertem Kern-Kanon, Glossar, Lokal-Klassen-Finder, Etikette-Guide — adressiert "Überforderung durch 23.500 Tänze".
3. **Vereins-/Branch-Management-Plattform** mit RSCDS-Sync, Mitgliederverwaltung, Beiträgen, DSGVO-Compliance, einfacher Eventregistrierung.
4. **Musiker-Tool** für Bands: Set-Builder nach Tanz/Bars, ABC-Bibliothek mit SCD-Metadaten, Click-Track in SCD-Tempi, druckfähige Stimmen.
5. **Soziale Community-Plattform** (Buddy-Matching, Event-Aggregation, Reise-Begleitung zu Bällen, Reels) — speziell für junge Tänzer (Spring-Fling-Demographie); ersetzt fragmentiertes Facebook-Gruppen-Universum.

**Bonus-Kandidaten:** AI-/Motion-Capture-Übungstool, mehrsprachiger Crib-Übersetzer, integrierte Spotify/Apple-Music-SCD-Metadaten-Schicht (bpm, bars, Tanztyp).

### Größte Risiken

1. **Single-Person-Datenabhängigkeit** — Strathspey Server wird privat gehostet; Ausfall/Übergabe würde ganzes Ökosystem destabilisieren.
2. **Lizenzunsicherheit** — Keith-Rose-Diagramme und MiniCrib-Texte sind unter wechselnden Bedingungen verfügbar; kommerzielle Nutzung braucht saubere Klärung.
3. **RSCDS-Wettbewerb** — Verband könnte eine eigene App lancieren und kommerzielle Anbieter delegitimieren.
4. **Demografisches Risiko** — Mitgliederschwund/Überalterung trifft Markt potenziell schneller als Produktentwicklung; "Run-out-the-clock"-Szenario.
5. **Sehr kleiner Gesamtmarkt** — 11.000 RSCDS-Mitglieder + Affiliated Groups; selbst hohe Marktanteile ergeben begrenzten Umsatz.
6. **Free-Tier-Erwartung** — Bestehende Tools sind kostenlos; Zahlungsbereitschaft muss durch klaren Mehrwert erkauft werden.
7. **DSGVO/Datenschutz** bei Branch-Verwaltungstools (Mitgliederdaten, Beiträge).
8. **Konservative Kultur** — Wechselbereitschaft gerade älterer Tänzer ist niedrig; Produkt-Adoption langsam.

### Wichtigste offene Fragen

1. Wie viele aktive SCD-Lehrer/innen gibt es weltweit tatsächlich (nicht nur RSCDS-zertifizierte)?
2. Welche Lizenzbedingungen gelten konkret für Strathspey-Daten und Keith-Rose-Diagramme bei kommerzieller Nutzung?
3. Gibt es offizielle Pläne der RSCDS für eine eigene App oder Lehrer-Plattform?
4. Wie groß ist der jährliche Software-Spend pro Branch im Durchschnitt?
5. Welche Apps werden in den Top-5-Branches (Edinburgh, Glasgow, London, Boston, Toronto — Hypothese) tatsächlich genutzt? Welche Marktanteile?
6. Wie hoch ist die App-Store-Penetration von Mobile SCD Cribs und Mobile MiniCrib heute (Downloadzahlen)?
7. Gibt es belastbare Nutzerumfragen zu "größtem Schmerz im Alltag von Lehrern/Musikern/Sozialtänzern"?
8. Wie monetarisierbar ist die junge Zielgruppe — direkt oder nur über Verband/Sponsoring?

### Punkte zur manuellen Prüfung

1. **Lizenz-Checks**: Strathspey-Daten-Dump-CC-Lizenz konkret lesen; Keith-Rose-Nutzungsbedingungen direkt anfragen; MiniCrib-Rechte klären.
2. **Direkte Gespräche**: 5–10 Interviews mit aktiven SCD-Lehrern in 2–3 Ländern (DE, UK, US), bevor ein Lehrer-Tool gebaut wird.
3. **RSCDS-Kontakt**: Anfrage beim HQ in Edinburgh zu offiziellen Digitalstrategien und möglichen Kooperationen.
4. **App-Store-Recherche**: Reviews und Bewertungen von Mobile SCD Cribs, Mobile MiniCrib, Scottish Dancing App systematisch lesen (Pain Points!).
5. **Wettbewerbs-Beobachtung**: Bestehende Anbieter auf eigene Roadmaps prüfen, ob bereits an Lehrer-/Branch-Tools gearbeitet wird.
6. **Mailingliste Strathspey** (lists/strathspey@strathspey.org): aktive Diskussionsthemen mitlesen — der direkte Draht zur Power-User-Community.
7. **Facebook-Gruppen / r/scottishcountrydance**: qualitative Recherche zu Frustration und ungedecktem Bedarf.
8. **DSGVO-Beratung** vor Branch-Management-Produkt einholen.
9. **Inhaltlich**: prüfen, was Vertrauen schafft — RSCDS-Endorsement? Bekannte Lehrer als Beirat? Open-Source-Komponenten?
10. **Rechtliche/strategische Risiken**: Markenrechte ("Scottish Country Dance", RSCDS-Logo), Datenschutz bei Mitgliederverwaltung, Lizenzkosten für Apple-Music-/Spotify-Integration.

### Inhalte, die Vertrauen schaffen (Hypothese, Punkt 6 aus §20)

- Endorsement durch bekannte Lehrer/innen und Bands
- Transparente Quellenangaben zu Tanzdaten (CC-Attribution für Strathspey)
- Saubere Datenschutz-/DSGVO-Kommunikation
- Beta-Programm mit echten Branches
- Open-Source-Komponenten dort, wo es Vertrauen erzeugt (z.B. Datenformate, Export)
- Kostenloser Funnel-Eingang für Anfänger; Premium nur für Lehrer/Branches

### Rechtliche & strategische Risiken (Punkt 8 aus §20)

- **Datenlizenzen** (Strathspey, Keith Rose, MiniCrib) — vor Markteintritt klären
- **Markenrechte** RSCDS, "Royal Scottish Country Dance Society"
- **DSGVO** für Mitgliederdaten in Branch-Tools
- **Musik-Lizenzen** für eingebettete Streams (Spotify-/Apple-Music-APIs haben restriktive ToS für Klassennutzung)
- **Verbandspolitik** — RSCDS kann ein Drittprodukt durch eigene Initiative entwerten

---

## Quellen

- [Mobile SCD Cribs auf dem App Store](https://apps.apple.com/gb/app/mobile-scd-cribs/id1569432915)
- [Mobile SCD Cribs auf Google Play](https://play.google.com/store/apps/details?id=ca.rscdsottawa.mobile_cribs)
- [Mobile SCD Cribs Webseite](https://mobcrib.ca/)
- [Mobile MiniCrib](https://www.minicrib.org.uk/minicrib-app.html)
- [MiniCrib Home](https://minicrib.org.uk/)
- [Strathspey Server](https://www.strathspey.org/)
- [SCDDB / My Strathspey](https://my.strathspey.org/dd/)
- [Scottish Country Dancing Dictionary](https://www.scottish-country-dancing-dictionary.com/)
- [SCD Tools Project](https://www.scottishdance.ru/en/dances/scd-tools-project)
- [Scottish Dancing App](https://www.scottishdancing.app/)
- [RSCDS — Royal Scottish Country Dance Society](https://rscds.org/)
- [RSCDS Go Digital — Ratgeber für Branches](https://rscds.org/get-involved/ready-set-dance-scottish/resources-branches-groups/go-digital)
- [RSCDS Membership](https://rscds.org/get-involved/membership)
- [RSCDS Resources for SCD teachers](https://rscds.org/learn/teaching-scottish-country-dance/resources-scd-teachers)
- [RSCDS Online Classes](https://rscds.org/get-involved/dance-scottish-home/online-classes)
- [Keith Rose's Crib Diagrams](https://www.scottish-country-dancing-dictionary.com/crib-diagrams.html)
- [JC's Music for Scottish Country Dance (ABC-Archiv)](https://trillian.mit.edu/~jc/music/abc/Scotland/SCDmusic.html)
- [Playing for Scottish Country Dancing (Tempi, Musiker-Hinweise)](https://trillian.mit.edu/~jc/music/abc/Scotland/PlayingForSCD.html)
- [RSCDS Popular sets of music](https://rscds.org/learn/music-resources/popular-sets-music)
- [Variable speed CD player Diskussion auf Strathspey-Liste](https://www.strathspey.org/lists/strathspey@strathspey.org/t/9939/)
- [Music Speed Changer (Android)](https://play.google.com/store/apps/details?id=com.smp.musicspeed)
- [Audipo Music Speed Changer](https://play.google.com/store/apps/details?id=jp.ne.sakura.ccice.audipo)
