# Datenschutzerklärung

Stand: 2026-12-20 · https://shieldbot.tech/legal/privacy

## Verantwortlicher

Verantwortlich für die Datenverarbeitung ist Maximilian Günther, Agnesstraße 47, 97833 Frammersbach, Deutschland, E-Mail: info@shieldbot.tech.

## Worum es geht

Shield ist ein Discord-Bot mit Web-Dashboard. Welche Daten verarbeitet werden, hängt davon ab, welche Funktionen die Administration eines Servers einschaltet. Wir speichern grundsätzlich nur, was für die eingeschaltete Funktion nötig ist, und löschen automatisch nach festen Fristen. Die folgenden Abschnitte erklären je Bereich, was wir speichern, warum und wie lange.

## Login und Konto

Beim Login über Discord (OAuth2, Scopes identify, guilds, email) erhalten wir deine Discord-ID, Benutzername, Anzeigename, Avatar, E-Mail-Adresse und die Liste deiner Server mit deinen Berechtigungen dort. Damit stellen wir fest, welche Server du im Dashboard verwalten darfst. Die E-Mail nutzen wir für Rechnungen und wichtige Mitteilungen zu deinem Konto. Rechtsgrundlage: Vertragserfüllung (Art. 6 Abs. 1 lit. b DSGVO). Der Login setzt ein technisch notwendiges Sitzungs-Cookie, das nach 7 Tagen abläuft.

## Server-Struktur und Konfiguration

Für jeden Server, auf dem Shield installiert ist, speichern wir Server-ID, Name, Icon, Mitgliederzahl, Kanäle und Rollen (IDs, Namen, Berechtigungen) sowie alle Einstellungen, die die Administration im Dashboard vornimmt. Server-Backups enthalten Struktur und Einstellungen, auf Wunsch der Administration auch Nachrichten. Zweck: Bereitstellung des Bots und Wiederherstellung nach Vorfällen. Rechtsgrundlage: Vertragserfüllung (Art. 6 Abs. 1 lit. b DSGVO).

## Mitglieder und Ereignisse

Der Bot verarbeitet Mitglieds-IDs, Benutzernamen, Beitritts- und Austrittszeitpunkte, Rollenänderungen, Sprachkanal-Wechsel und Nachrichten-Ereignisse (gesendet, bearbeitet, gelöscht). Das Ereignis-Protokoll wird nur geführt, wenn die Administration Logging aktiviert, und nach 180 Tagen automatisch gelöscht. Nachrichteninhalte werden nur gespeichert, wenn das Chat-Log eingeschaltet ist; sie werden je nach Plan nach spätestens 7, 90 oder 365 Tagen gelöscht (die Administration kann die Frist kürzer einstellen). Zweck: Nachvollziehbarkeit für die Moderation. Rechtsgrundlage: berechtigtes Interesse der Server-Betreiber und Mitglieder an einem sicheren Server (Art. 6 Abs. 1 lit. f DSGVO).

## Moderation und Schutz

Verwarnungen, Timeouts, Kicks, Banns und Notizen werden mit Grund, Zeitpunkt und ausführender Person gespeichert, damit Moderationsteams Entscheidungen nachvollziehen und Mitglieder sie anfechten können. Der Automod prüft Nachrichten lokal auf Spam, Links, Erwähnungen und Wortfilter; dabei werden keine Inhalte gespeichert, nur die Entscheidung. Die Beitritts-Prüfung (Screening) bewertet Kontoalter, Avatar und Namensmuster neuer Mitglieder. Anti-Nuke speichert, welche Kanäle und Rollen gelöscht wurden, um sie wiederherstellen zu können. Rechtsgrundlage: berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO).

## KI-gestützte Funktionen (optional)

Wenn die Administration die KI-Moderation, KI-Profile, Briefings oder KI-Werkzeuge (Embed-Texte, Zusammenfassungen, Server-Builder) einschaltet, werden die dafür nötigen Texte an Anthropic, PBC (USA) übermittelt und dort durch ein Sprachmodell ausgewertet. Die KI-Moderation prüft nur Nachrichten, bei denen eine lokale Vorprüfung anschlägt; sehr kurze Nachrichten werden nie übermittelt. KI-Profile fassen das Verhalten eines Mitglieds auf diesem Server für das Moderationsteam zusammen; das Modell ist angewiesen, keine Rückschlüsse auf Alter, Herkunft, Gesundheit, Religion, Sexualität oder andere besondere Kategorien zu ziehen. Profile sind nur für Moderatoren des jeweiligen Servers sichtbar. Die Übermittlung erfolgt auf Grundlage eines Auftragsverarbeitungsvertrags mit EU-Standardvertragsklauseln; Anthropic nutzt die Daten laut Vertrag nicht zum Training von Modellen und speichert sie nur kurzzeitig zur Missbrauchsprüfung. Rechtsgrundlage: berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO); die Administration kann jede KI-Funktion jederzeit abschalten.

## Statistiken und Präsenz

Für Server-Statistiken zählen wir Nachrichten, Sprachchat-Minuten, Beitritte und Austritte je Tag, Kanal und Mitglied (Zahlen, keine Inhalte). Diese Tageswerte werden nach 400 Tagen gelöscht. Schaltet die Administration den Präsenz-Tracker ein, erfasst der Bot alle 5 Minuten den Online-Status und das angezeigte Spiel der Mitglieder; diese Stichproben werden je nach Plan nach 7, 30 oder 90 Tagen gelöscht. Rechtsgrundlage: berechtigtes Interesse an der Auswertung der Server-Aktivität (Art. 6 Abs. 1 lit. f DSGVO).

## Community-Funktionen

Level und XP, Geburtstage (nur Tag und Monat, auf Wunsch Jahr), AFK-Status, Einladungs-Zuordnung (wer wen eingeladen hat), Giveaway-Teilnahmen, Abstimmungen, Vorschläge, Starboard-Einträge, Erinnerungen, Temp-Voice-Kanäle und gespeicherte Rollen werden nur erfasst, wenn das jeweilige Modul aktiv ist, und mit dem Server oder dem Konto gelöscht. Tickets speichern den Verlauf des Ticket-Kanals als Transkript, damit Support-Teams Anfragen nachvollziehen können. Rechtsgrundlage: Vertragserfüllung bzw. berechtigtes Interesse (Art. 6 Abs. 1 lit. b und f DSGVO).

## Verifizierung

Bei aktivierter Verifizierung speichern wir, wann ein Mitglied den Button oder das Captcha gelöst hat und ob der Versuch erfolgreich war. Zweck: Schutz vor Bots und Raids. Rechtsgrundlage: berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO).

## Shield-weite Sperrliste und Einsprüche

Wir führen eine Liste von Discord-IDs, die auf mehreren Servern durch schweren Missbrauch (z. B. Raids, Scam, Nuke-Angriffe) aufgefallen sind, mit Grund und Beleg. Server können diese Liste freiwillig aktivieren; Treffer werden gemeldet, gekickt oder gebannt – je nach Einstellung. Betroffene erhalten beim Treffer per Direktnachricht einen Link zum Einspruch. Einsprüche gegen Server-Banns und gegen die Sperrliste speichern wir mit deinen Antworten, dem Zeitpunkt und der Entscheidung; der Server bzw. wir sehen dabei nur, was du im Formular eingibst. Rechtsgrundlage: berechtigtes Interesse am Schutz der Server vor bekannten Störern (Art. 6 Abs. 1 lit. f DSGVO). Einträge werden entfernt, wenn ein Einspruch angenommen wird oder der Grund entfällt.

## Zahlungen und Abrechnung

Abos und Token-Pakete werden über Stripe Payments Europe Ltd. (Irland) oder PayPal (Europe) S.à r.l. et Cie, S.C.A. (Luxemburg) abgewickelt. Wir erhalten keine vollständigen Zahlungsdaten, sondern eine Kundenkennung, den Status des Abos, Rechnungsbeträge und -nummern. Für das Empfehlungsprogramm speichern wir, welcher Nutzer wen geworben hat und welche Gutschrift daraus entstanden ist. Rechnungen und Zahlungsbelege bewahren wir nach den gesetzlichen Fristen 10 Jahre auf (§ 147 AO, § 14b UStG); bei einer Kontolöschung werden sie von deinem Namen getrennt. Rechtsgrundlage: Vertragserfüllung und rechtliche Verpflichtung (Art. 6 Abs. 1 lit. b und c DSGVO).

## Direktnachrichten des Bots

Der Bot schickt dir Direktnachrichten nur in diesen Fällen: Moderationsmaßnahmen gegen dich (mit Grund und ggf. Einspruchslink), Entscheidungen über deine Einsprüche, Erinnerungen, die du selbst gesetzt hast, Antworten auf Nachrichten, die du dem Bot schickst, sowie Briefings, die ein Server-Admin für sich abonniert hat. Nachrichten, die du dem Bot schreibst, werden im Posteingang des Betreibers gespeichert, um sie beantworten zu können.

## Website, Hosting und Besucherstatistik

Die Anwendung läuft auf Servern von Hostinger International Ltd. im Rechenzentrum Düsseldorf, Deutschland; Datenbank und Backups liegen ebenfalls dort. Beim Aufruf verarbeitet der Server Verbindungsdaten (IP-Adresse, Zeitpunkt, aufgerufene Adresse, Browser), um die Seite auszuliefern und missbräuchliche Anfrageraten zu begrenzen; die IP-Adresse wird für das Ratenlimit wenige Minuten vorgehalten und nicht in unseren Anwendungs-Logs gespeichert. Für die Besucherstatistik der öffentlichen Seiten speichern wir eine gekürzte, nicht rückführbare Kennung für 40 Tage sowie Tageszahlen für 90 Tage; es werden keine Drittanbieter-Cookies, kein Fingerprinting und keine Werbenetzwerke eingesetzt. Sprache und Design-Einstellung werden nur in deinem Browser gespeichert.

## Empfänger und Drittländer

Empfänger deiner Daten sind Discord Inc. (USA, als Plattform; es gelten die Datenschutzbestimmungen von Discord), Anthropic, PBC (USA, nur bei aktivierten KI-Funktionen), Stripe und PayPal (nur bei Zahlungen) sowie unser Hosting-Anbieter. Übermittlungen in die USA stützen sich auf das EU-US Data Privacy Framework bzw. EU-Standardvertragsklauseln. Wir verkaufen keine Daten und geben sie nicht zu Werbezwecken weiter.

## Speicherdauer im Überblick

Sitzung: 7 Tage. Konto- und Server-Daten: bis zur Löschung des Kontos bzw. bis der Bot den Server verlässt (Server-Daten werden dann innerhalb von 30 Tagen gelöscht). Nachrichten-Protokoll: 7/90/365 Tage je nach Plan. Ereignis-Protokoll: 180 Tage. Statistik-Tageswerte: 400 Tage. Präsenz-Stichproben: 7/30/90 Tage je nach Plan. Besucherstatistik: 40 bzw. 90 Tage. IP-Adressen: Minuten (nur Ratenlimit). Rechnungsbelege: 10 Jahre. Sperrlisten-Einträge: bis zur Aufhebung.

## Deine Rechte

Du hast das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch (Art. 15–21 DSGVO) sowie das Recht auf Beschwerde bei einer Aufsichtsbehörde, z. B. dem Bayerischen Landesamt für Datenschutzaufsicht (BayLDA). Unter „Datenschutz & Daten“ im Dashboard kannst du jederzeit selbst alle über dich gespeicherten Daten als Datei exportieren und dein Konto löschen oder anonymisieren – auch ohne eigenen Server. Für Moderationsentscheidungen eines Servers wende dich zusätzlich an dessen Administration; für Banns und die Sperrliste gibt es das Einspruchsformular. Anfragen per E-Mail an info@shieldbot.tech beantworten wir innerhalb eines Monats.

## Sicherheit

Alle Verbindungen sind TLS-verschlüsselt. Zugangsdaten zu Discord, Zahlungsanbietern und KI werden nur serverseitig gespeichert. Der Zugriff auf die Administrationskonsole ist auf den Betreiber beschränkt und zusätzlich mit Zwei-Faktor-Authentifizierung gesichert.

## Änderungen

Wir passen diese Erklärung an, wenn sich Funktionen oder Rechtslage ändern. Die jeweils aktuelle Fassung mit Datum findest du auf dieser Seite.


---

# Privacy policy

Last updated: 2026-12-20 · https://shieldbot.tech/legal/privacy

## Controller

The controller for data processing is Maximilian Günther, Agnesstraße 47, 97833 Frammersbach, Germany, email: info@shieldbot.tech.

## What this is about

Shield is a Discord bot with a web dashboard. Which data is processed depends on the features a server's administration enables. We only store what the enabled feature needs and delete automatically after fixed periods. The sections below explain, per area, what we store, why and for how long.

## Sign-in and account

When you sign in with Discord (OAuth2, scopes identify, guilds, email) we receive your Discord ID, username, display name, avatar, email address and the list of your servers with your permissions there. We use this to determine which servers you may manage in the dashboard. Your email is used for invoices and important notices about your account. Legal basis: performance of a contract (Art. 6(1)(b) GDPR). Signing in sets one technically necessary session cookie that expires after 7 days.

## Server structure and configuration

For every server Shield is installed on we store the server ID, name, icon, member count, channels and roles (IDs, names, permissions) and all settings the administration makes in the dashboard. Server backups contain structure and settings and, if the administration chooses, messages. Purpose: providing the bot and restoring after incidents. Legal basis: performance of a contract (Art. 6(1)(b) GDPR).

## Members and events

The bot processes member IDs, usernames, join and leave times, role changes, voice channel moves and message events (sent, edited, deleted). The event log is only kept if the administration enables logging and is deleted automatically after 180 days. Message contents are only stored if the chat log is switched on; they are deleted after at most 7, 90 or 365 days depending on the plan (the administration can set a shorter period). Purpose: traceability for moderation. Legal basis: legitimate interest of server operators and members in a safe server (Art. 6(1)(f) GDPR).

## Moderation and protection

Warnings, timeouts, kicks, bans and notes are stored with reason, time and acting person so that moderation teams can trace decisions and members can contest them. The automod checks messages locally for spam, links, mentions and word filters; no contents are stored, only the decision. Member screening evaluates account age, avatar and name patterns of new members. Anti-nuke records which channels and roles were deleted so they can be restored. Legal basis: legitimate interest (Art. 6(1)(f) GDPR).

## AI-assisted features (optional)

If the administration enables AI moderation, AI profiles, briefings or AI tools (embed texts, summaries, server builder), the texts required for that are sent to Anthropic, PBC (USA) and evaluated there by a language model. AI moderation only checks messages flagged by a local pre-check; very short messages are never sent. AI profiles summarise a member's behaviour on this server for the moderation team; the model is instructed not to infer age, origin, health, religion, sexuality or other special categories. Profiles are only visible to moderators of that server. The transfer is based on a data processing agreement with EU standard contractual clauses; under its contract Anthropic does not use the data to train models and keeps it only briefly for abuse checks. Legal basis: legitimate interest (Art. 6(1)(f) GDPR); the administration can switch off every AI feature at any time.

## Statistics and presence

For server statistics we count messages, voice minutes, joins and leaves per day, channel and member (numbers, no contents). These daily values are deleted after 400 days. If the administration enables the presence tracker, the bot samples members' online status and displayed game every 5 minutes; these samples are deleted after 7, 30 or 90 days depending on the plan. Legal basis: legitimate interest in evaluating server activity (Art. 6(1)(f) GDPR).

## Community features

Levels and XP, birthdays (day and month only, year optional), AFK status, invite attribution (who invited whom), giveaway entries, poll votes, suggestions, starboard entries, reminders, temp voice channels and saved roles are only recorded when the respective module is active and are deleted with the server or the account. Tickets store the ticket channel's history as a transcript so support teams can follow up. Legal basis: performance of a contract or legitimate interest (Art. 6(1)(b) and (f) GDPR).

## Verification

With verification enabled we store when a member solved the button or captcha and whether the attempt succeeded. Purpose: protection against bots and raids. Legal basis: legitimate interest (Art. 6(1)(f) GDPR).

## Shield-wide ban list and appeals

We maintain a list of Discord IDs that committed severe abuse on several servers (e.g. raids, scams, nuke attacks), with reason and evidence. Servers can opt in to this list; matches are reported, kicked or banned depending on the setting. Affected users receive a direct message with a link to appeal. Appeals against server bans and against the list are stored with your answers, the time and the decision; the server or we only see what you enter in the form. Legal basis: legitimate interest in protecting servers from known offenders (Art. 6(1)(f) GDPR). Entries are removed when an appeal is accepted or the reason no longer applies.

## Payments and billing

Subscriptions and token packs are processed by Stripe Payments Europe Ltd. (Ireland) or PayPal (Europe) S.à r.l. et Cie, S.C.A. (Luxembourg). We do not receive full payment details, only a customer reference, the subscription status, invoice amounts and numbers. For the referral programme we store which user referred whom and the resulting credit. Invoices and payment records are retained for 10 years as required by law (§ 147 AO, § 14b UStG); when an account is deleted they are detached from your name. Legal basis: performance of a contract and legal obligation (Art. 6(1)(b) and (c) GDPR).

## Direct messages from the bot

The bot only sends you direct messages in these cases: moderation actions against you (with reason and, where applicable, an appeal link), decisions on your appeals, reminders you set yourself, replies to messages you send the bot, and briefings a server admin subscribed to. Messages you write to the bot are stored in the operator's inbox so they can be answered.

## Website, hosting and visitor statistics

The application runs on servers of Hostinger International Ltd. in the Düsseldorf, Germany data centre; the database and backups are stored there as well. When you visit, the server processes connection data (IP address, time, requested address, browser) to deliver the page and to limit abusive request rates; the IP address is kept for a few minutes for the rate limit and is not stored in our application logs. For the visitor statistics of the public pages we store a truncated, non-reversible identifier for 40 days and daily counts for 90 days; no third-party cookies, fingerprinting or ad networks are used. Language and theme settings are stored only in your browser.

## Recipients and third countries

Recipients of your data are Discord Inc. (USA, as the platform; Discord's privacy policy applies), Anthropic, PBC (USA, only with AI features enabled), Stripe and PayPal (only for payments) and our hosting provider. Transfers to the USA rely on the EU-US Data Privacy Framework or EU standard contractual clauses. We do not sell data and do not share it for advertising.

## Retention at a glance

Session: 7 days. Account and server data: until the account is deleted or the bot leaves the server (server data is then deleted within 30 days). Message log: 7/90/365 days depending on the plan. Event log: 180 days. Daily statistics: 400 days. Presence samples: 7/30/90 days depending on the plan. Visitor statistics: 40 or 90 days. IP addresses: minutes (rate limit only). Invoices: 10 years. Ban list entries: until lifted.

## Your rights

You have the right of access, rectification, erasure, restriction of processing, data portability and objection (Art. 15–21 GDPR) and the right to lodge a complaint with a supervisory authority, e.g. the Bavarian State Office for Data Protection Supervision (BayLDA). Under “Privacy & data” in the dashboard you can export all data stored about you as a file and delete or anonymise your account at any time, even without owning a server. For a server's moderation decisions also contact its administration; for bans and the ban list there is the appeal form. We answer requests sent to info@shieldbot.tech within one month.

## Security

All connections are TLS-encrypted. Credentials for Discord, payment providers and AI are stored server-side only. Access to the administration console is limited to the operator and additionally protected by two-factor authentication.

## Changes

We update this policy when features or the legal situation change. The current dated version is always available on this page.

