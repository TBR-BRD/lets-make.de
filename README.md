# lets-make.de

Source of [www.lets-make.de](https://www.lets-make.de) – an overview of my open-source maker projects around Home Assistant, solar power, internet radio, ESP32 and Raspberry Pi.

Static HTML, served via GitHub Pages. No build step, no cookies, no tracking.

## Projekte unterstützen (Stripe / Apple Pay)

*English: The "Projekte unterstützen" section on the homepage links to four Stripe Payment Links (3 €, 5 €, 10 €, custom amount). Apple Pay and Google Pay are offered automatically on Stripe's hosted page.*

Die Startseite hat einen Abschnitt **„Projekte unterstützen“** (`index.html`, `id="unterstuetzen"`) mit vier Beträgen. Jeder Betrag ist ein **Stripe Payment Link**; Apple Pay, Google Pay und Karte zeigt Stripe auf seiner Bezahlseite automatisch an. Auf GitHub Pages ist dafür **kein Server und keine Domain-Verifizierung** nötig.

### Einrichten

1. Im [Stripe-Dashboard](https://dashboard.stripe.com/payment-links) vier Payment Links anlegen:
   - Produkt „Unterstützung lets-make.de“, Festpreis **3 €**
   - dasselbe mit **5 €** und **10 €**
   - ein Link mit **„Kunden wählen den Preis selbst“** (Vorschlag z. B. 5 €, Minimum 1 €)
2. Bei jedem Link unter *Nach der Zahlung* → *Nicht die Stripe-Bestätigungsseite anzeigen* → Weiterleitung auf `https://www.lets-make.de/danke.html` eintragen.
3. Unter *Einstellungen → Zahlungsmethoden* prüfen, dass **Apple Pay** und **Google Pay** aktiv sind.
4. Die Links in `index.html` eintragen. Aktuell verwendet:

   | Betrag | Stripe Payment Link |
   |---|---|
   | 3 € | https://buy.stripe.com/9B65kw78r0EMcNqf8gd7q00 |
   | 5 € | https://buy.stripe.com/4gM3co50jdry28Me4cd7q01 |
   | 10 € | https://buy.stripe.com/9B68wIakD9bi4gU5xGd7q02 |
   | eigener Betrag | https://buy.stripe.com/14A7sE50jdry3cQ9NWd7q03 |

   Wichtig: Das Stripe-Konto für diese Links ist ein **eigenes Konto**, nicht das Buy-Me-a-Coffee-Konto, das bei der Stripe-Anmeldung ebenfalls zur Auswahl steht.

### Hinweise

- Bewusst „Unterstützung“ statt „Spende“: Spenden im steuerlichen Sinn sind gemeinnützigen Organisationen vorbehalten. Einnahmen ggf. in der Steuererklärung angeben.
- Die Datenschutzerklärung (`datenschutz.html`, Abschnitt 6) beschreibt Stripe bereits.
- `danke.html` ist die Seite nach erfolgreicher Zahlung (`noindex`, nicht in der Sitemap).
- Buy Me a Coffee bleibt als Alternative im Abschnitt verlinkt.
