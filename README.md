# 🤖 Timer Anfrage-Agent – KI-Assistent fürs Handwerk (n8n)

**Kein Kundenanruf, keine Anfrage geht mehr verloren.**
Dieser n8n-Workflow nimmt Kundenanfragen an, versteht sie mit KI, erkennt Notfälle und alarmiert sofort den Meister.

## So funktioniert es
1. **Anfrage kommt rein** – über Website-Formular, Chatbot oder WhatsApp (Webhook)
2. **KI versteht die Anfrage** – Art (Rohrbruch, Heizungsausfall, Gasgeruch, Wärmepumpe, Bad, Wartung …) und Dringlichkeit
3. **Notfall?**
   - 🚨 **Ja:** Sofort-Alarm „bitte SOFORT zurückrufen“ mit allen Kundendaten
   - ✅ **Nein:** saubere Zusammenfassung per Mail
4. **Kunde bekommt sofort eine freundliche Antwort** – inkl. Sicherheitstipp bei Notfällen

## Sicherheit & Ehrlichkeit eingebaut
- Bei **Gasgeruch**: Haus verlassen, keine Schalter, von draußen 112 bzw. Gas-Notruf
- Bei **Rohrbruch**: Hauptwasserhahn zudrehen
- Keine Preise, keine Garantien, nichts erfunden – der Mensch entscheidet
- Ehrlicher KI-Hinweis

## Einrichtung (ca. 15 Minuten)
1. Inhalt von `timer-anfrage-agent.json` kopieren und in n8n mit **Strg+V** einfügen
2. Zugangsdaten eintragen: KI-Anbieter (OpenAI) und SMTP für den Mailversand
3. Im Baustein **„Einstellungen“** Betriebsname, E-Mail und Prompt anpassen
4. Testen, dann aktivieren

> Hinweis Datenschutz: Kundendaten werden an den KI-Anbieter übermittelt – im Datenschutztext erwähnen und AVV abschließen. Keine Rechtsberatung.

## Für Ihren Betrieb einrichten lassen
Sie wollen den Agenten fertig eingerichtet – angepasst an Ihren Betrieb, Ihre Leistungen und Ihr Einzugsgebiet?

👉 **[Kostenloses 30-Min-Gespräch buchen](https://calendly.com/45s-news/30min)** · 🌐 **[omairb.com](https://omairb.com)**

*Marcus Ronneberger · CCBMR LLC · Singen am Bodensee*
