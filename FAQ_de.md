🇺🇸 [English](FAQ.md) | 🇩🇪 **Deutsch** | 🇪🇸 [Español](FAQ_es.md) | 🇫🇷 [Français](FAQ_fr.md) | 🇮🇹 [Italiano](FAQ_it.md) | 🇯🇵 [日本語](FAQ_ja.md) | 🇰🇷 [한국어](FAQ_ko.md) | 🇨🇳 [简体中文](FAQ_zh-Hans.md) | 🇹🇼 [繁體中文](FAQ_zh-Hant.md)

# Trackless Links FAQ

**Häufig gestellte Fragen und Benutzerhandbuch**

Willkommen! Diese Anleitung hilft dir, Trackless Links optimal zu nutzen und beantwortet häufige Fragen.

---

## Hintergrund: Warum saubere URLs wichtig sind

Als Tim Berners-Lee 1989 das World Wide Web erfand, waren URLs als einfache Adressen gedacht: ein Weg, ein Dokument auf einem Server zu finden. Eine URL wie `shop.de/schuhe` zeigte dir genau, wohin du gehst.

Heute sind URLs zu Überwachungswerkzeugen geworden.

### Die verborgene Ökonomie deiner Klicks

Jedes Mal, wenn du einen Link in einer E-Mail anklickst, einen Beitrag in sozialen Medien antippst oder einem Suchergebnis folgst, wird zusätzlicher Code an die URL angehängt. Diese Tracking-Parameter verwandeln eine einfache Adresse in einen detaillierten Bericht über dich:

```
shop.de/schuhe?utm_source=newsletter&utm_campaign=fruehjahrsverkauf&utm_medium=email&fbclid=IwAR3x...&mc_eid=abc123
```

Diese einzelne URL verrät mehreren Unternehmen:
- Du kamst von einem E-Mail-Newsletter (nicht direkt von der Website)
- Du hast auf die Kampagne "Frühjahrsverkauf" reagiert
- Facebook weiß, dass du genau diesen Link angeklickt hast
- Die E-Mail-Marketing-Plattform hat deine eindeutige Abonnenten-ID protokolliert

Nichts davon beeinflusst, welche Seite du siehst. Es beeinflusst nur, was Unternehmen über dich erfahren.

### Wie Tracking-Parameter funktionieren

Das Fragezeichen (?) in einer URL trennt die Seitenadresse von ihren Parametern. Alles nach dem Fragezeichen sind Metadaten, und Unternehmen haben dies zu einem Überwachungssystem standardisiert:

| Parameter | Wer nutzt ihn | Was er verrät |
|-----------|---------------|---------------|
| `utm_source` | Marketer überall | Welche Website oder Plattform dich geschickt hat |
| `utm_campaign` | Marketer überall | Auf welche Anzeige oder E-Mail du geklickt hast |
| `fbclid` | Facebook/Meta | Deine Facebook-Nutzer-ID und dein Klickverhalten |
| `gclid` | Google | Dein Google-Werbeprofil |
| `mc_eid` | Mailchimp | Deine E-Mail-Abonnenten-Identität |
| `ttclid` | TikTok | Dein TikTok-Werbeprofil |
| `msclkid` | Microsoft/Bing | Dein Microsoft-Werbeprofil |

Wenn du einen Link mit Freunden teilst, teilst du oft auch diese Parameter mit. Das ermöglicht es Unternehmen, nicht nur dich zu tracken, sondern auch jeden, der den weitergeleiteten Link anklickt.

### Die Kosten für deine Privatsphäre

Dieses Tracking geschieht unsichtbar, aber die Folgen sind real:

**Websiteübergreifende Profilerstellung**: Unternehmen wie Facebook und Google sehen deine Aktivitäten auf Millionen von Websites und erstellen detaillierte Profile deiner Interessen, Käufe und Gewohnheiten.

**Preisdiskriminierung**: Einige Händler nutzen Tracking-Daten, um verschiedenen Nutzern unterschiedliche Preise anzuzeigen, basierend auf ihrer vermuteten Zahlungsbereitschaft.

**Filterblasen**: Werbeplattformen nutzen deine Klickhistorie, um zu entscheiden, welche Inhalte du siehst. Das kann deine Exposition gegenüber vielfältigen Standpunkten einschränken.

**Datenlecks**: Jedes Unternehmen, das deine Tracking-Daten speichert, ist ein potenzielles Ziel für Datenlecks. Je weniger Daten gesammelt werden, desto weniger können gestohlen werden.

### Was Trackless Links macht

Trackless Links fängt URLs ab, bevor sie geladen werden, und entfernt Tracking-Parameter. Die bereinigte URL führt dich zur selben Seite, aber ohne deinen digitalen Fingerabdruck zu übertragen.

Vorher: `amazon.de/dp/1119737281?tag=influencer-20&ref=pd_sl_abc&utm_source=instagram`

Nachher: `amazon.de/dp/1119737281`

Das passiert automatisch für jeden Link in Safari und stellt URLs wieder so her, wie sie gedacht waren: einfache Adressen, mehr nicht.

---

## Erste Schritte

### Welche Version brauche ich?

**Trackless Links Pro** läuft auf iPhone, iPad und Mac. Ein Kauf deckt alle drei ab.

**Trackless Links** läuft nur auf iPhone und iPad. Im Alltag reicht eine der beiden Apps.

Wenn du Trackless Links schon gekauft hast und für deinen Mac zu Pro wechseln möchtest, öffne das [Upgrade-Bundle](https://apps.apple.com/app-bundle/id1850924833) im App Store. Apple berechnet deinen persönlichen Preis und berücksichtigt dabei frühere Käufe, die angerechnet werden können. Prüfe den angezeigten Betrag, bevor du den Kauf bestätigst.

Bevor du Trackless Links von deinem iPhone oder iPad löschst, öffne Pro auf demselben Gerät und prüfe deine Einstellungen und die ausgewählten Archivdienste.

Sind beide installiert, öffnet **App öffnen** in der Safari-Erweiterung jeder App die jeweils eigene App.

### Wie aktiviere ich die Safari-Erweiterung?

Öffne die installierte App einmal. Jede App hat eine eigene Safari-Erweiterung. Hast du beide Apps installiert, aktiviere nur die Erweiterung der App, die du nutzen möchtest.

- **iPhone oder iPad:** Öffne **Einstellungen → Apps → Safari → Erweiterungen** und aktiviere je nach App **Trackless Links** oder **Trackless Links Pro**. Unter iOS oder iPadOS 17 und älter findest du die Erweiterung unter **Einstellungen → Safari → Erweiterungen**.
- **Mac:** Wähle **Safari → Einstellungen → Erweiterungen** und setze das Häkchen bei **Trackless Links Pro**.

Erlaube den Zugriff auf Seiteninhalte für die Websites, auf denen die Erweiterung Links bereinigen soll.

### Warum funktioniert die Erweiterung nicht?

Prüfe, ob die Erweiterung deiner App aktiviert ist und auf diese Website zugreifen darf. Wenn du eine der Einstellungen gerade geändert hast, lade die Seite in Safari neu.

### Muss ich etwas konfigurieren, um zu starten?

Nein. Trackless Links funktioniert sofort mit sinnvollen Standardeinstellungen:
- Tracking-Parameter werden automatisch entfernt
- Über 20 vordefinierte Weiterleitungen sind einsatzbereit (du kannst die aktivieren, die du möchtest)
- Alle Tweaks sind optional, aktiviere also nur, was du brauchst

---

## Datenschutz und Tracking-Filter

### Welche Tracking-Parameter werden entfernt?

Trackless Links entfernt gängige Tracking-Codes wie:
- `utm_source`, `utm_medium`, `utm_campaign` (Marketing-Attribution)
- `fbclid` (Facebook-Klick-Identifier)
- `gclid` (Google-Klick-Identifier)
- `msclkid` (Microsoft/Bing-Klick-Identifier)
- Und dutzende weitere

Du kannst die vollständige Liste im **Filter**-Tab einsehen und eigene Parameter hinzufügen.

### Wie füge ich einen eigenen Tracking-Parameter hinzu?

1. Öffne die Trackless Links App
2. Gehe zum **Filter**-Tab
3. Tippe auf die **+**-Schaltfläche
4. Gib den Parameternamen ein (z.B. `mein_tracker`)
5. Tippe auf **Sichern**

Beim nächsten Besuch einer URL mit diesem Parameter wird er automatisch entfernt.

### Kann ich die Tracking-Entfernung vorübergehend deaktivieren?

Ja. Im **Filter**-Tab kannst du einzelne Filter ein- oder ausschalten. Du kannst auch die gesamte Tracking-Entfernung deaktivieren, indem du alle Filter ausschaltest.

Am schnellsten schaltest du Trackless Links für eine einzelne Website mit **Auf dieser Website pausieren** im Trackless-Links-Menü in Safari aus. Siehe **Eine Website funktioniert mit Trackless Links nicht richtig**.

### Warum bleibt `si=` in YouTube-Links stehen?

Parameter wie `si` (YouTube, Spotify), `igsh` (Instagram) oder `s`, `t` und `a` (X) sind Teilen-IDs: Die Plattform hängt sie an, wenn jemand einen Link teilt, und sieht so, aus welchem Teilen ein Klick stammt. Andere Websites nutzen dieselben kurzen Namen für ganz andere Zwecke, deshalb entfernt Trackless Links sie nicht überall. Schalte in der App unter **Anpassungen** → **Datenschutz & Bereinigung** den Schalter **Teilen-IDs entfernen** ein, um sie auf YouTube, Spotify, Instagram, TikTok und X zu entfernen.

---

## Weiterleitungen

### Was sind Weiterleitungen und warum sollte ich sie nutzen?

Viele beliebte Websites sammeln umfangreiche Daten über ihre Nutzer. Weiterleitungen ermöglichen es dir, dich automatisch zu datenschutzfreundlichen Alternativen umzuleiten, die dieselben Inhalte ohne Überwachung bieten.

**Datenschutzfreundliche Frontends**: Projekte wie Nitter (für Twitter/X), Invidious (für YouTube) und Libreddit (für Reddit) zeigen Inhalte großer Plattformen an, ohne dich einzuloggen oder dein Verhalten zu verfolgen. Du bekommst die Inhalte, sie bekommen nicht deine Daten.

**Interface-Präferenzen**: Reddits old.reddit.com bietet die klassische Oberfläche, die viele Nutzer bevorzugen. Einige Nachrichtenseiten haben übersichtlichere mobile Versionen. Mit Weiterleitungen landest du immer auf deiner bevorzugten Version.

**Regionale Umleitung**: Internationale Domains automatisch zu deiner lokalen Version umleiten oder umgekehrt.

### Wie aktiviere ich eine vordefinierte Weiterleitung?

1. Öffne die App und gehe zu **Weiterleitungen**
2. Durchsuche die Liste der vordefinierten Regeln
3. Schalte den Schalter neben einer Regel ein, um sie zu aktivieren
4. Die Weiterleitung ist sofort aktiv, kein Neustart erforderlich

### Wie erstelle ich eine eigene Weiterleitung?

1. Gehe zum **Weiterleitungen**-Tab
2. Tippe auf die **+**-Schaltfläche
3. Gib ein:
   - **Muster**: Die URL, VON der du weiterleiten möchtest (z.B. `reddit.com`)
   - **Ersetzung**: Wohin du weiterleiten möchtest (z.B. `old.reddit.com`)
   - **Titel** (optional): Ein freundlicher Name für diese Regel
4. Tippe auf **Sichern**

Du kannst exakte Übereinstimmungen oder reguläre Ausdrücke (Regex) für erweiterte Muster verwenden.

### Kann ich Regex-Capture-Gruppen und Variablen verwenden?

Ja. Setze den Teil des Musters, den du behalten willst, in runde Klammern `()` und referenziere ihn in der Ersetzung mit `$1`, `$2` usw.

**Beispiel: Arbeitslinks in Microsoft Edge öffnen**

- Muster: `(https?://.*meinarbeitsdomain.*)`
- Ersetzung: `microsoft-edge:$1`

Das erfasst die komplette übereinstimmende URL in Gruppe 1 und fügt sie nach `microsoft-edge:` ein, damit der Link in Edge statt in Safari öffnet.

**Beispiel: deutsche Amazon-Domain erzwingen**

- Muster: `https://www\.amazon\.com/(.*)`
- Ersetzung: `https://www.amazon.de/$1`

Du kannst mehrere Capture-Gruppen in einer Regel verwenden (`$1`, `$2`, ...). So funktioniert Trackless Links wie Velja für domainspezifisches Browser-/App-Routing.

### Kann ich die Reihenfolge meiner Weiterleitungsregeln ändern?

Ja. Die Reihenfolge ist wichtig, da die erste passende Regel gewinnt. So änderst du die Reihenfolge:

1. Gehe zu **Weiterleitungen**
2. Halte eine Regel gedrückt und ziehe sie, um sie neu anzuordnen
3. Deine Priorität wird automatisch gespeichert

### Meine Weiterleitung funktioniert nicht. Was ist falsch?

Überprüfe diese häufigen Probleme:

- Ist die Regel **aktiviert**? (Schalter ist an)
- Ist das Muster korrekt? (teste zuerst mit einer einfachen exakten Übereinstimmung)
- Passt eine andere Regel zuerst? (überprüfe die Regelreihenfolge)
- Testest du in Safari? (die Erweiterung funktioniert nur in Safari, nicht in anderen Browsern)

---

## Tweaks

### Was sind Tweaks?

Moderne Websites schränken oft ein, was du in deinem eigenen Browser tun kannst. Sie deaktivieren die Textauswahl, um das Kopieren zu verhindern, spielen Videos automatisch ab, um Engagement-Metriken zu steigern, und zeigen aufdringliche Popups, um dich am Verlassen zu hindern.

Tweaks geben dir die Kontrolle zurück. Trackless Links enthält über 20 ausgeklügelte Browser-Modifikationen, organisiert in sechs Kategorien.

Alle Tweaks sind optional, du entscheidest also, welche du aktivierst.

### Vollständige Liste der Tweaks

#### Lesen & Interaktion

| Tweak | Was er bewirkt |
|-------|----------------|
| **"Möchten Sie diese Seite wirklich verlassen?"-Dialoge deaktivieren** | Verhindert nervige "Möchtest du diese Seite wirklich verlassen?"-Abfragen beim Navigieren oder Schließen eines Tabs. |
| **Erzwungene neue Tabs deaktivieren (target=_blank)** | Stoppt Seiten dabei, Links zwangsweise in neuen Tabs zu öffnen (target="_blank"). Links öffnen standardmäßig im selben Tab. |
| **#:~:text-Fragmente ignorieren** | Entfernt Chrome-artige #:~:text=-Fragmente aus URLs, damit Seiten nicht automatisch zu markiertem Text scrollen. |

#### Cookie- & Consent-Banner-Blockierung

Ausführliche Informationen zu den Modi, der Funktionsweise und Fehlerbehebung findest du im eigenen Abschnitt [Cookie- & Consent-Banner-Blockierung](#cookie---consent-banner-blockierung) weiter unten.

| Tweak | Was er bewirkt |
|-------|----------------|
| **Browser- & App-Hinweise blockieren** | Blendet Banner wie „Chrome laden“, „Zu Edge wechseln“ und „In App öffnen“ aus, auch die „App öffnen“-Buttons auf Reddit, YouTube, Instagram, LinkedIn und Google. |

#### Mediensteuerung

| Tweak | Was er bewirkt |
|-------|----------------|
| **Wiedergabe-/Pause-Steuerelemente immer anzeigen** | Erzwingt native Browser-Steuerelemente bei Audio- und Videoplayern, auch wenn Seiten sie verstecken. |
| **Autoplay blockieren** | Stoppt Videos und Audio, die ohne dein Zutun starten, auch wenn eine Seite den Player per Skript startet. Was du selbst startest, läuft normal. |
| **Standardgeschwindigkeit anwenden** | Setzt alle Medien auf deine bevorzugte Wiedergabegeschwindigkeit (0,5x bis 3,0x). |
| **Geschwindigkeit während der Sitzung beibehalten** | Ändert die Seite oder der Player die Geschwindigkeit, setzt Trackless Links sie auf deinen Standard zurück. |
| **Alle Medien beim Seitenladen pausieren** | Pausiert jedes Audio- und Videoelement, wenn eine Seite lädt. |
| **Bild-in-Bild aktivieren** | Stellt Bild-in-Bild auf Websites wieder her, die es blockieren. Fügt eine direkte 1-Tipp-PiP-Taste im YouTube-Player sowie eine universelle **Bild-in-Bild**-Aktion im Trackless-Safari-Popover auf jeder Videoseite hinzu. Auf YouTube funktionieren weiterhin Hochwischen, Sperren und langes Drücken. |

#### Datenschutz & Bereinigung

| Tweak | Was er bewirkt |
|-------|----------------|
| **Kopierte URLs bereinigen** | Entfernt Tracking-Parameter aus Links in Text, den du auf einer Webseite markierst und kopierst. Safaris eigenes **Link kopieren** im Kontextmenü ist davon nicht erfasst, dafür gibt es **Bereinigen & kopieren** im Share Sheet. |
| **Gängige Weiterleitungen umgehen** | Löst Links auf, die ihr Ziel in der URL mitführen (Facebook, Reddit, Google, Outlook Safe Links, AWS-Klicktracking inkl. `/L0/` und `/CL0/`), und geht direkt dorthin - in Safari, im Teilen-Menü und in Kurzbefehlen. Undurchsichtige Kurzlinks wie t.co oder bit.ly werden nicht automatisch aufgelöst, denn dafür müsste der Kurzlink-Dienst vor dir kontaktiert werden; im Teilen-Menü kannst du sie mit **Auflösen** prüfen. |
| **Teilen-IDs entfernen** | Entfernt die Teilen-IDs, die YouTube, Spotify, Instagram, TikTok und X beim Teilen an Links anhängen, etwa `si` oder `igsh`. Gilt nur für diese Seiten, weil dieselben kurzen Namen anderswo etwas anderes bedeuten. Standardmäßig aus. Wirkt in Safari, im Share Sheet und in Kurzbefehlen. |
| **Links in Safari behalten** | Erzwingt, dass Links von den konfigurierten Domains in Safari geöffnet werden, statt in die installierte App zu springen. Enthält eine Domain-Liste mit Instagram, X (Twitter), YouTube, TikTok, Reddit, LinkedIn, Pinterest und Spotify. Alle Einträge sind standardmäßig deaktiviert. Eigene Domains lassen sich hinzufügen. |

#### Zusätzliche Anpassungen

| Tweak | Was er bewirkt |
|-------|----------------|
| **Seitenzoom-Einschränkungen deaktivieren** | Entfernt Einschränkungen beim Hinein- und Herauszoomen auf mobilunfreundlichen Seiten. |
| **Dunkelmodus erzwingen** | Wendet intelligente Farbinversion an, um dunkle Themes auf jeder Website zu erstellen. Bewahrt Bilder und Videos, während Text und Hintergründe transformiert werden. |
| **Animationen deaktivieren** | Reduziert oder entfernt CSS-Animationen und Übergänge. Hilfreich für Barrierefreiheit und Fokus. |

#### Erweitert (kann manche Websites beeinträchtigen)

In der App ist dieser Bereich eingeklappt. Ist einer seiner Schalter an, zeigt er an, wie viele es sind.

| Tweak | Was er bewirkt |
|-------|----------------|
| **Textauswahl & Kopieren erlauben (Website-Blockaden umgehen)** | Aktiviert Auswahl, Kopieren, Einfügen und das Kontextmenü auf Seiten wieder, die sie blockieren. Verhalten sich die Menüs einer Web-App damit seltsam, pausiere Trackless Links auf dieser Website. |
| **Ziehen & Ablegen / Textziehen erlauben** | Stellt Standard-Textziehen und Drag-and-Drop-Verhalten auf Seiten wieder her, die es blockieren. |
| **Scrollleisten sichtbar erzwingen** | Macht Scrollbalken immer sichtbar statt automatisch auszublenden. Kann mit einigen Layouts in Konflikt geraten. |
| **window.close() blockieren** | Verhindert, dass Websites deinen Tab oder dein Fenster per JavaScript schließen. |

### Wie aktiviere ich Tweaks?

1. Gehe zum Tab **Anpassungen**
2. Durchsuche die verfügbaren Optionen
3. Schalte jeden Tweak ein oder aus
4. Änderungen werden sofort wirksam

Die Schalter, die manche Websites beeinträchtigen können, liegen weiter unten im Bereich **Erweitert (kann manche Websites beeinträchtigen)**. Er ist eingeklappt; tippe darauf, um ihn aufzuklappen. **Standards wiederherstellen** ganz unten setzt alle Anpassungen zurück (siehe **Wie setze ich alle Anpassungen zurück?**).

### Wie setze ich alle Anpassungen zurück?

Tippe ganz unten im Tab **Anpassungen** auf **Standards wiederherstellen** und bestätige. Damit werden alle Anpassungen ausgeschaltet, auch die Cookie-Banner-Behandlung, und die Standardgeschwindigkeit wird auf 1,0× gesetzt. Die Archivsuche wird wieder eingeschaltet. Filter, Weiterleitungen, Archivdienste und die Domains für „In Safari öffnen“ bleiben unverändert.

### Warum funktioniert ein Tweak auf einer bestimmten Seite nicht?

Einige Websites wehren sich aktiv gegen Modifikationen. Wenn ein Tweak nicht funktioniert:

- Die Seite verwendet möglicherweise aggressive Anti-Modifikations-Techniken
- Versuche, andere Erweiterungen zu deaktivieren, um Konflikte auszuschließen
- Stört Trackless Links die Seite, pausiere es dort (siehe **Eine Website funktioniert mit Trackless Links nicht richtig** unter Problembehandlung)
- Melde das Problem auf GitHub. Wir verbessern ständig die Kompatibilität.

### Was ist der Unterschied zwischen "Wiedergabe-/Pause-Steuerelemente immer anzeigen" und "Autoplay blockieren"?

- **Wiedergabe-/Pause-Steuerelemente immer anzeigen**: Zeigt die Standard-Steuerelemente für Video und Audio an, auch wenn die Seite sie versteckt
- **Autoplay blockieren**: Stoppt Videos und Audio, die ohne dein Zutun starten

Du kannst beide zusammen verwenden für maximale Kontrolle.

### Wie nutze ich Bild-in-Bild auf YouTube und in Safari?

Ist **Anpassungen** → **Mediensteuerung** → **Bild-in-Bild aktivieren** eingeschaltet (standardmäßig aus), bietet Trackless Links Bild-in-Bild mit einem Tipp auf YouTube und auf jeder Videoseite in Safari:

- **Direkte Taste im YouTube-Player**: Tippe auf iPhone, iPad oder Mac direkt auf die neue Bild-in-Bild-Taste in den Steuerelementen des YouTube-Players.
- **Universelle Taste im Safari-Popover**: Öffne auf jeder Webseite mit einem Video das Trackless-Links-Popover in Safari und tippe auf **Bild-in-Bild** (oder **Bild-in-Bild beenden**).

Auf YouTube kannst du außerdem zum Home-Bildschirm wischen oder das Gerät sperren, damit Bild-in-Bild automatisch startet, oder das Video etwa eine halbe Sekunde lang gedrückt halten.

---

## Quellen-Glaubwürdigkeit

### Was ist Quellen-Glaubwürdigkeit?

Quellen-Glaubwürdigkeit ist ein optionales Warnsystem, das dir hilft, Websites zu erkennen, die für Falschinformationen, Fake News oder Verschwörungstheorien bekannt sind, bevor du Zeit auf ihnen verbringst.

Trackless Links nutzt dafür **[CRED-1](https://github.com/aloth/cred-1)**, einen offenen Forschungsdatensatz markierter Domains aus der Forschung zu Desinformation ([Paper](https://doi.org/10.2139/ssrn.6448466)). Wenn die Funktion aktiviert ist, kann Safari vor oder während des Besuchs solcher Seiten ein Warnbanner anzeigen.

### Ist Quellen-Glaubwürdigkeit standardmäßig aktiviert?

Nein. Quellen-Glaubwürdigkeit ist **standardmäßig deaktiviert**.

Du kannst die Funktion jederzeit im Tab **Glaubwürdigkeit** aktivieren. Die optionale Funktion **CRED-1 Auto-Update** ist ebenfalls standardmäßig aus und muss separat aktiviert werden.

### Wie funktionieren CRED-1 Auto-Updates?

Wenn du CRED-1 Auto-Updates aktivierst, prüft Trackless Links regelmäßig, ob es eine neue veröffentlichte CRED-1-Version gibt, und aktualisiert den Datensatz auf deinem Gerät.

Wichtige Details:
- Auto-Updates sind **opt-in**
- Die App enthält weiterhin einen gebündelten CRED-1-Datensatz, damit Quellen-Glaubwürdigkeit auch ohne ersten Download funktioniert
- Prüfungen und Abfragen bleiben beim normalen Surfen **auf dem Gerät**; Trackless Links sendet keinen Browserverlauf irgendwohin
- Du kannst Auto-Updates jederzeit im Tab **Glaubwürdigkeit** wieder deaktivieren

## Archivsuche

### Was ist die Archivsuche?

Das Web ist nicht dauerhaft. Seiten werden gelöscht, Artikel werden bearbeitet und ganze Websites verschwinden. Die Wayback Machine des Internet Archive und ähnliche Dienste bewahren Schnappschüsse des Webs auf und schaffen so eine historische Aufzeichnung dessen, was zu einem bestimmten Zeitpunkt existierte.

Die Archivsuche gibt dir sofortigen Zugang zu diesen gespeicherten Versionen:

- Gelöschte Inhalte finden oder sehen, wie eine Seite aussah, bevor sie geändert wurde
- Auf Seiten zugreifen, wenn eine Website vorübergehend nicht erreichbar ist
- Recherchieren, wie sich Websites und ihre Behauptungen im Laufe der Zeit entwickelt haben
- Zitate und Quellenangaben überprüfen, die möglicherweise verändert wurden

### Wie durchsuche ich ein Archiv?

**Von Safari aus:**
1. Öffne das Seitenmenü in der Adressleiste von Safari. Auf dem Mac verwendest du die Symbolleiste von Safari.
2. Wähle **Trackless Links** oder **Trackless Links Pro**.
3. Tippe auf den gewünschten Archivdienst (z.B. Wayback Machine)
4. Die aktuelle Seite wird in diesem Archiv gesucht

**Von jeder App aus (Share Sheet):**
1. Teile einen Link aus einer beliebigen App
2. Tippe auf **Trackless Links**
3. Tippe auf **Mit Wayback Machine öffnen** oder einen anderen aktivierten Archivdienst

### Kann ich weitere Archivdienste hinzufügen?

Ja. Du kannst eigene Archivdienste hinzufügen:

1. Gehe zu **Tweaks**, dann **Archivsuche**, dann **Dienste konfigurieren**
2. Tippe auf **+**, um einen Dienst hinzuzufügen
3. Gib das URL-Muster des Archivdienstes ein
4. Der Dienst ist jetzt im Popup verfügbar

### Sollte ich "Query-Parameter entfernen" aktivieren?

Empfohlen: Ja. Diese Option entfernt Tracking-Codes und andere Parameter vor der Archivsuche, was oft zu besseren Treffern führt. Deaktiviere sie nur, wenn du nach einer URL mit bestimmten Parametern suchen musst.

---

## Siri-Kurzbefehle & Aktionstaste

### Welche Siri-Kurzbefehle gibt es?

Trackless Links enthält fünf sofort einsatzbereite Kurzbefehl-Aktionen:

| Aktion | Was sie tut |
|--------|-------------|
| **URL bereinigen** | Entfernt Tracking-Parameter aus einer URL |
| **Glaubwürdigkeit prüfen** | Schlägt eine Domain im CRED-1-Datensatz nach |
| **Bereinigen & Prüfen** | Bereinigt die URL und prüft die Glaubwürdigkeit in einem Schritt |
| **Alle Links bereinigen** | Bereinigt mehrere URLs auf einmal |
| **Im Archiv öffnen** | Sucht die aktuelle Seite in einem Webarchiv-Dienst |

Für Automationen in der App „Kurzbefehle“ gibt es **Alle Links im Text bereinigen**. Die Aktion gibt den Text mit den bereinigten Links zurück.

### Wie öffne ich die Linkprüfung oder den QR-Scanner schneller?

Auf unterstützten Geräten ab iOS oder iPadOS 18 kannst du **Link prüfen** oder **Sicherer QR-Scanner** zum Kontrollzentrum oder zum Sperrbildschirm hinzufügen oder auf die Aktionstaste legen.

### Wie richte ich die Aktionstaste ein?

So startest du einen Kurzbefehl auf einem iPhone mit Aktionstaste:

1. Öffne **Einstellungen → Aktionstaste**
2. Scrolle zu **Kurzbefehl**
3. Wähle eine beliebige Trackless Links-Aktion (z. B. „URL bereinigen“)
4. Drücke die Aktionstaste, um sie sofort auszulösen

### Kann ich eigene Workflows mit Kurzbefehlen erstellen?

Ja. Alle fünf Aktionen sind in Apples Kurzbefehle-App verfügbar. Du kannst sie mit anderen Apps kombinieren, um Automatisierungen zu erstellen – zum Beispiel eine URL bereinigen und dann per Nachrichten verschicken oder jeden Morgen die Zwischenablage automatisch bereinigen.

### Funktionieren Kurzbefehle ohne die App zu öffnen?

Ein Kurzbefehl kann eine URL im Hintergrund bereinigen. Die Steuerelemente **Link prüfen** und **Sicherer QR-Scanner** öffnen die App, damit du das Ergebnis selbst prüfen kannst.

---

## Cookie- & Consent-Banner-Blockierung

### Wie funktioniert die Cookie-Banner-Blockierung?

Trackless Links verwendet einen zweischichtigen Ansatz:

1. **Nativer Content Blocker** - Safari blendet Banner auf der Rendering-Ebene aus, bevor die Seite fertig geladen ist. Kein JavaScript-Overhead.
2. **JavaScript-Fallback** - Für Banner, die der Content Blocker übersieht, erkennt ein leichtgewichtiges Skript diese nach dem Laden der Seite und entfernt sie.

Diese Kombination deckt Hunderte von Cookie- und Consent-Bannern im Web ab.

### Welche drei Modi gibt es?

| Modus | Verhalten |
|-------|----------|
| **Aus** | Keine Einmischung bei Cookie-Bannern |
| **Nur ausblenden** | Blendet Cookie-Banner visuell aus, ohne etwas anzuklicken |
| **Automatisch ablehnen** | Klickt automatisch auf „Alle ablehnen“ oder „Nur essenzielle“, dann werden verbleibende Banner ausgeblendet |

### Verlangsamt das den Seitenaufbau?

Nein. Der native Content Blocker arbeitet auf der Rendering-Ebene von Safari – er ist schneller als JavaScript-basierte Lösungen, weil Banner ausgeblendet werden, bevor sie erscheinen. Es gibt keinen Leistungsverlust.

### Ein Cookie-Banner wird nicht blockiert. Was kann ich tun?

Manche Banner haben ungewöhnliche Implementierungen. Du kannst:

- Sicherstellen, dass die Cookie-Banner-Behandlung **aktiviert** ist (Tweaks-Tab prüfen)
- Auf den Modus **Automatisch ablehnen** wechseln, wenn du „Nur ausblenden“ verwendest
- Die Seite auf GitHub melden – wir aktualisieren die Blockierregeln regelmäßig

### Ist das dasselbe wie die „Experimentelle“ Cookie-Blockierung aus älteren Versionen?

Diese Funktion war in früheren Versionen als „Experimentell“ gekennzeichnet. Seitdem wurde sie mit einem nativen Content-Blocker-Engine deutlich verbessert und ist nun eine stabile, vollständig unterstützte Funktion.

---

## Link-Sicherheit & sichere QR-Codes

### Wie prüfe ich einen Link, ohne ihn zu öffnen?

Gehe auf dem iPhone oder iPad zu **Übersicht** → **Link prüfen**. Kopiere eine Webadresse, eine Nachricht mit Links oder ein Bild mit einem QR-Code und tippe auf **Einfügen & prüfen**. Prüfe die Adresse, bevor du sie öffnest.

Linkbereinigung und Phishing-Prüfung laufen auf deinem Gerät. Auf dem iPhone und iPad liest **Link prüfen** die Zwischenablage nur, wenn du etwas einfügst.

### Wie behalte ich einen Parameter nur für diesen einen Link?

Vergleiche auf dem iPhone oder iPad den ursprünglichen mit dem bereinigten Link. Unter **Linkdetails** siehst du, was entfernt wurde und was erhalten bleibt, etwa die Startzeit eines Videos. Tippe neben einem entfernten Parameter auf **Einmal behalten**, um ihn nur für diesen Link wiederherzustellen. Deine Filter bleiben unverändert.

### Kann ich mehrere Links bereinigen, ohne die Nachricht neu zu schreiben?

Ja. Füge auf dem iPhone oder iPad die ganze Nachricht unter **Link prüfen** ein. Prüfe jeden Link einzeln und tippe auf **Text kopieren**. Der übrige Text und die Zeilenumbrüche bleiben erhalten.

### Wie funktioniert die lokale Link-Sicherheitsprüfung?

Immer wenn du einen Link im Share Sheet prüfst, einen QR-Code scannst oder eine URL in Trackless Links testest (auf iPhone, iPad oder Mac), analysiert die App das Ziel automatisch direkt auf deinem Gerät auf typische Phishing-Signale:

- **Markenimitation** auf fremden Domains
- **Täuschende Nachahmer-/Punycode-Domains** (`xn--...`), während echte internationale Webadressen zuverlässig zugelassen werden
- **Direkte IP-Adress-URLs** statt normaler Domainnamen
- **Login-Präfix-Tricks** (`https://trusted.com@evil.example`)
- **Verdächtige Top-Level-Domains**, die häufig in Phishing-Kampagnen missbraucht werden
- **Unverschlüsselte HTTP**-Verbindungen

Eine Warnung weist auf mögliche Phishing-Merkmale hin. Auch ohne Warnung kann ein Link gefährlich sein. Die Prüfung läuft lokal. Bei einem einzelnen Kurzlink fragt **Auflösen** den Kurzlinkdienst ohne Cookies ab. Kurzlinks in einer Nachricht werden nicht abgefragt.

### Wie scanne ich einen QR-Code oder Screenshot sicher?

Um QR-Phishing („Quishing“) zu verhindern, lässt dich Trackless Links jeden QR-Code prüfen, bevor Safari ihn öffnet:

1. **Kamera (iPhone & iPad):** Öffne **Übersicht** und tippe auf **Sicherer QR-Scanner**, um einen QR-Code direkt zu scannen
2. **Fotos oder Screenshots (iPhone & iPad):** Tippe bei einem Foto oder Screenshot mit QR-Code auf **Teilen** und wähle **Trackless Links**
3. **Mac (Trackless Links Pro):** Ziehe einen QR-Screenshot direkt auf **Übersicht** oder öffne ihn dort

Trackless Links dekodiert den QR-Code auf dem Gerät, zeigt das echte Ziel an, führt die Link-Sicherheitsprüfung aus, lässt dich Kurzlinks per Tipp auflösen und entfernt Tracking-Parameter, bevor du **Bereinigen & kopieren** oder **Bereinigen & in Safari öffnen** wählst.

### Wie teile ich einen Link als sauberen QR-Code?

Wenn du einen Link aus einer beliebigen App auf iPhone, iPad oder Mac (Trackless Links Pro) teilst, öffne das Teilen-Menü, wähle **Trackless Links** und tippe auf **Als sauberen QR-Code teilen**. Auf dem Mac kannst du saubere QR-Codes auch direkt über **Übersicht** erstellen. Trackless Links erzeugt lokal auf deinem Gerät einen statischen, trackerfreien QR-Code, den du anzeigen oder mit einem Tipp als Bild kopieren kannst.

---

## Share Sheet-Integration

### Wie nutze ich das Share Sheet zum Bereinigen von Links?

Wenn du Links aus anderen Apps teilst, sind Tracking-Parameter mit dabei. Die Share Sheet-Erweiterung ermöglicht es dir, Links vor dem Teilen zu bereinigen:

1. Tippe in einer beliebigen App (Safari, Reddit, X usw.) auf den **Teilen**-Button
2. Tippe in der Reihe der Apps auf **Trackless Links** (oder **Trackless Links Pro**). Fehlt der Eintrag, tippe auf **Mehr** und aktiviere ihn
3. Tippe auf **Bereinigen & kopieren**, um den bereinigten Link in die Zwischenablage zu legen, oder auf **Bereinigen & in Safari öffnen**, um ihn ohne Tracker zu öffnen

Über den Buttons zeigt eine Zeile, was Trackless Links gefunden hat: welche Tracker entfernt werden, dass der Link schon sauber ist oder dass ein Kurzlink wie t.co oder bit.ly sein Ziel verbirgt. Enthält der Link nur eine Teilen-ID und ist **Teilen-IDs entfernen** aus, steht auch das dort. Zu Kurzlinks siehe **Kann Trackless Links zeigen, wohin ein Kurzlink führt?**

Teilst du Text mit mehreren Links, etwa eine Nachricht oder Notiz, tippe auf **Bereinigen & Text kopieren**. Alle Links darin werden bereinigt, der Text selbst bleibt genau so, wie er war.

Jetzt kannst du einen sauberen Link teilen, der nicht verrät, wo du ihn gefunden hast, und nicht jeden trackt, der ihn anklickt. Ist **Teilen-IDs entfernen** eingeschaltet, verschwinden auch IDs wie `si` oder `igsh`.

Die Teilen-Erweiterung gibt es auf iPhone, iPad und Mac (mit Trackless Links Pro direkt aus Mail, Nachrichten, Notizen und anderen Mac-Apps). Auf dem Mac aktivierst du sie bei Bedarf einmal unter **Systemeinstellungen → Anmeldeobjekte & Erweiterungen → Teilen**.

### Kann Trackless Links zeigen, wohin ein Kurzlink führt?

Ja, im Teilen-Menü auf iPhone, iPad und Mac sowie auf Wunsch direkt im Link-Inspektor auf dem Mac (Trackless Links Pro). Teile einen t.co-, bit.ly-, TikTok- (vm.tiktok.com) oder Reddit-Link mit Trackless Links und tippe auf **Auflösen**. Trackless Links fragt den Kurzlink-Dienst einmal, wohin der Link führt, ohne Cookies, und zeigt das Ziel ohne Tracker. Die Zielseite wird erst kontaktiert, wenn du sie öffnest. **Bereinigen & kopieren** und **Bereinigen & in Safari öffnen** verwenden danach das Ziel.

Ohne Verbindung bleibt der Kurzlink, wie er ist, und du kannst auf **Erneut versuchen** tippen.

Nach dem ersten Mal fragt Trackless Links, ob Kurzlinks künftig automatisch aufgelöst werden sollen. Das kannst du später unter **Anpassungen** → **Datenschutz & Bereinigung** → **Kurzlinks** ändern. Es gilt nur im Teilen-Menü und in Kurzbefehlen.

Die Safari-Erweiterung löst Kurzlinks nie auf. Würde sie alle Kurzlinks auf einer Seite im Voraus abfragen, erführe der Kurzlink-Dienst von Links, die du nie öffnest.

### Kann ich von anderen Apps aus in Archiven suchen?

Ja. Verwende dasselbe Share Sheet:

1. Tippe bei einem beliebigen Link auf **Teilen**
2. Tippe auf **Trackless Links**
3. Tippe unter **Oder öffnen in** auf **Mit Wayback Machine öffnen** oder einen anderen aktivierten Archivdienst
4. Safari öffnet die Ergebnisse des Archivs für diesen Link

---

## iCloud-Synchronisierung

### Wie funktioniert die iCloud-Synchronisierung?

Deine Datenschutz-Einstellungen begleiten dich überall. Wenn du die iCloud-Synchronisierung aktivierst, wird deine Konfiguration automatisch über deinen persönlichen iCloud-Account auf iPhone, iPad und Mac synchronisiert:

- **Filter** (Tracking-Parameter)
- **Weiterleitungen** (eigene Regeln und Aktivierungsstatus)
- **Tweaks** (alle Einstellungen)
- **Archivdienste** (deine konfigurierten Dienste)

Datenschutz-Statistiken (wie die Anzahl blockierter Tracker) bleiben gerätespezifisch und werden nicht synchronisiert. Pausierte Websites bleiben ebenfalls auf dem Gerät, auf dem du sie pausiert hast.

### Muss ich die iCloud-Synchronisierung aktivieren?

Sie ist optional. Die iCloud-Synchronisierung ist standardmäßig deaktiviert. So aktivierst du sie:

1. Gehe in der App zu **Einstellungen**
2. Finde **iCloud-Synchronisierung**
3. Schalte sie **ein**

Deine Einstellungen werden jetzt auf allen Geräten synchronisiert, die mit demselben iCloud-Account angemeldet sind.

### Meine Änderungen werden nicht zwischen Geräten synchronisiert. Was ist falsch?

Überprüfe Folgendes:

- Ist die iCloud-Synchronisierung auf beiden Geräten **aktiviert**?
- Sind beide Geräte mit **demselben iCloud-Account** angemeldet?
- Ist iCloud Drive in den **Systemeinstellungen** (Mac) oder **Einstellungen** (iOS) aktiviert?
- Sind beide Geräte mit dem Internet verbunden?
- Versuche, die App zu beenden und neu zu öffnen

Wenn die Synchronisierung immer noch nicht funktioniert, versuche, die iCloud-Synchronisierung aus- und wieder einzuschalten.

### Kann ich Trackless Links ohne iCloud verwenden?

Ja. Die iCloud-Synchronisierung ist vollständig optional. Die App funktioniert einwandfrei mit lokal auf jedem Gerät gespeicherten Einstellungen.

---

## Tipps und Tricks

### Wie kann ich sehen, welche Tracking-Parameter entfernt wurden?

Schau dir die **Statistiken** auf dem Haupt-Dashboard an. Sie zeigen:
- Insgesamt bereinigte URLs
- Angewendete Weiterleitungen

Wenn du einen Link mit Trackless Links teilst, nennt die Zeile über den Buttons die Tracker, die entfernt werden.

Öffne in Safari auf dem iPhone oder iPad das Menü von Trackless Links. Dort siehst du, wie viele Parameter deinen Filtern entsprechen. Wurde der Link bereinigt, tippe auf **Bereinigten Link kopieren**.

### Kann ich meine Einstellungen exportieren?

Deine Einstellungen bleiben auf deinem Gerät, sofern du nicht die Synchronisierung über dein persönliches iCloud-Konto aktivierst.

### Verlangsamt Trackless Links das Surfen?

Nein. Die Erweiterung ist extrem leichtgewichtig und verarbeitet URLs in Millisekunden, bevor Seiten fertig geladen werden. Du wirst keinen Leistungsunterschied bemerken.

### Kann ich Trackless Links mit anderen Safari-Erweiterungen verwenden?

Ja. Trackless Links ist so konzipiert, dass es mit anderen Erweiterungen zusammenarbeitet. Bei Konflikten versuche, die Ausführungsreihenfolge in den Safari-Erweiterungseinstellungen anzupassen.

### Was ist der Unterschied zwischen Trackless Links und Trackless Links Pro?

| Funktion | Trackless Links | Trackless Links Pro |
|----------|----------------|---------------------|
| iPhone und iPad | Ja | Ja |
| Mac-App | Nein | Ja |
| iCloud-Synchronisierung | Ja | Ja |
| Preis | Einmalkauf (nur iOS) | Universalkauf (alle Plattformen) |

Trackless Links Pro ist ein Universalkauf. Einmal kaufen und auf iPhone, iPad und Mac nutzen.

---

## Problembehandlung

### Ich kann die Erweiterung in Safari nicht finden

Stelle sicher:
- Du hast die App aus dem App Store installiert
- Du hast die App mindestens einmal geöffnet
- Du suchst nach dem Namen der installierten App: **Trackless Links** oder **Trackless Links Pro**

### Links werden nicht bereinigt

Überprüfe:
- Ist die Erweiterung in Safari **aktiviert**?
- Hast du die erforderlichen Berechtigungen erteilt?
- Sind Filter im Filter-Tab **aktiviert**?
- Ist Trackless Links auf dieser Website pausiert? Öffne Trackless Links in Safari und tippe auf **Auf dieser Website fortsetzen**, oder tippe in der App unter **Einstellungen** → **Pausierte Websites** auf **Fortsetzen**

### Meine eigene Weiterleitung funktioniert nicht

- Überprüfe die Mustersyntax (versuche zuerst eine exakte Übereinstimmung)
- Stelle sicher, dass die Regel **aktiviert** ist
- Überprüfe, ob keine andere Regel zuerst passt (Regelreihenfolge beachten)

### Eine Website funktioniert mit Trackless Links nicht richtig

Pausiere Trackless Links auf dieser Website:

1. Öffne die Website in Safari
2. Öffne das Seitenmenü in der Adressleiste von Safari. Auf dem Mac verwendest du die Symbolleiste von Safari. Wähle **Trackless Links** oder **Trackless Links Pro**.
3. Tippe auf **Auf dieser Website pausieren**. Die Seite wird neu geladen

Auf einer pausierten Website bereinigt Trackless Links keine Links, wendet keine Anpassungen an und blendet keine Banner aus. Die Pause gilt auch für die Subdomains der Website. Aufheben kannst du sie an derselben Stelle mit **Auf dieser Website fortsetzen** oder in der App unter **Einstellungen** → **Pausierte Websites** mit **Fortsetzen**.

Pausierte Websites werden pro Gerät gespeichert und nicht über iCloud synchronisiert. Die Warnung zur Quellen-Glaubwürdigkeit erscheint auch auf pausierten Websites, weil sie nur warnt und die Seite nicht verändert.

Weißt du, welche Anpassung das Problem verursacht, kannst du auch nur diese im Tab **Anpassungen** ausschalten.
