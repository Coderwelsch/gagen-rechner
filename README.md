# Gagen-Abrechnung

![Gagen-Abrechnung](docs/teaser.png)

Ein kleines Werkzeug, um eine gemeinsame Gage (z. B. für einen Jonglage-Auftritt) fair
auf mehrere Personen aufzuteilen — auch wenn nicht alle eine Rechnung stellen können.

Läuft komplett offline im Browser. Kein Server, keine Konten, keine Tracker. Eine einzelne
HTML-Datei mit inline-CSS und -JavaScript.

## Warum das Ganze

Typische Situation: eine große Rechnung geht auf **eine Person** — die Kohle muss aber
auf mehrere Beteiligte aufgeteilt werden. Manche stellen selbst eine Rechnung
(unproblematisch), andere werden „bar" bezahlt. Bar bedeutet: aus Sicht des Finanzamts
sind diese Beträge **Einkommen der rechnungsstellenden Person** — und müssen versteuert
werden. Also: pro bar bezahltem Anteil eine Steuer-Rücklage einbehalten, damit am
Jahresende genug Geld für die Einkommensteuer da ist.

Zusätzlich kann ein Anteil in eine **Vereinskasse** wandern (fest oder prozentual).

## Features

- **Beteiligte** frei anlegen mit drei Rollen:
  - `Du` — deine eigene Person, das Geld bleibt bei dir (Steuer wird trotzdem
    zurückgelegt, weil es dein Einkommen ist).
  - `Rechnung` — die Person stellt selbst eine Rechnung, bekommt den vollen Anteil
    ausgezahlt und versteuert selbst.
  - `Bar` — die Person wird bar bezahlt, du behältst die Steuer-Rücklage ein.
- **Anteil pro Person in %** frei einstellbar. Standard: gleichmäßig. Personen mit
  `0 %` bekommen nichts (z. B. Ehrenamtliche).
- **Vereinskasse**: fixer Euro-Betrag ODER Prozentsatz vom Gesamt — wird vor der
  Aufteilung abgezweigt.
- **Steuer-Rücklage** in % vom Gagen-Anteil (Default 42 % — siehe [Steuersatz-Hinweis](#zum-steuersatz)).
- **Kontrollsumme** — prüft live, dass alle Töpfe zusammen wieder den Gesamtbetrag ergeben.
- **URL-Sharing**: der komplette Zustand wird im URL-Hash kodiert, ein Klick auf
  „Link kopieren" macht die Abrechnung teilbar.
- **LocalStorage**: letzte Eingaben bleiben beim nächsten Öffnen erhalten.
- **Drucken / PDF-Export** über die Browser-Druckfunktion.

## Benutzung

1. `index.html` mit einem Browser öffnen (Doppelklick reicht).
2. Auftritt, Gesamtbetrag und Steuer-Rücklage eintragen.
3. Beteiligte anlegen, Rolle und Anteil einstellen.
4. Ergebnis in „Zusammenfassung" und „Aufschlüsselung" ablesen.
5. Zum Teilen: **Link kopieren** — die URL enthält den gesamten State.

Es gibt keine Installation, keine Abhängigkeiten, keinen Build-Schritt.

## Rechenweg

```
Vereinskasse    = mode == 'pct'  ? Gesamt × Vereinsprozent
                                 : fixer Vereins-€-Betrag
Zu verteilen    = Gesamt − Vereinskasse
Anteil[i]       = Zu verteilen × (Prozent[i] / 100)

für jede Person i:
  wenn Rolle == Rechnung → Auszahlung = Anteil[i]        Steuer = 0
  sonst (Du / Bar)       → Auszahlung = Anteil[i] × (1 − Steuersatz)
                           Rücklage   = Anteil[i] × Steuersatz
```

Kontrollsumme:
`Rechnungen + Bar-Netto + Du-Netto + Steuer-Rücklage + Vereinskasse == Gesamt`

## Zum Steuersatz

Der Default von **42 %** ist der deutsche **Spitzensteuersatz** und greift erst ab ca.
68.000 € zu versteuerndem Jahreseinkommen. Für die meisten ist das zu konservativ.
Grobe Orientierung:

| Situation                                          | Rücklage sinnvoll |
|----------------------------------------------------|-------------------|
| Nebeneinkünfte, sonst kleines Haupteinkommen       | 20–25 %           |
| Freiberuflich, mittleres Einkommen (30–50 k)       | 28–33 %           |
| Höheres Einkommen (50–68 k)                        | 35–40 %           |
| Über 68 k, ggf. + Kirchensteuer/Soli               | 40–45 %           |

Wer KSK-versichert ist, sollte den KV/RV-Eigenanteil (~19 % vom Gewinn) mitbedenken.

**Das ist keine Steuerberatung.** Für die tatsächliche Grenzbelastung im letzten
Steuerbescheid nachsehen oder mit einer Steuerberatung sprechen.

## Anpassen

Alles steckt in einer einzigen Datei. Häufige Anpassungen:

- **Default-Steuersatz** ändern: in `defaultState()` das `taxrate: 42` anpassen.
- **Standard-Beteiligte** ändern: das `people`-Array in `defaultState()` bearbeiten.
- **Farben / Design**: die CSS-Custom-Properties ganz oben im `:root` (Palette:
  Pink = Du, Teal = Rechnung, Amber = Bar, Violet = Steuer, Mint = Verein).

## Datenschutz

Nichts verlässt den Browser. Weder Server-Requests noch Analytics. Der `localStorage`
speichert deine letzte Eingabe lokal; wenn du einen Link teilst, steht der State
in der URL — teile ihn also nur mit Personen, denen du die Zahlen anvertrauen möchtest.

## Lizenz

Bau's um wie du magst.
