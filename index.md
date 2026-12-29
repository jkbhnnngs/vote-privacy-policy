# Datenschutzerklärung für Vote

> **Entwurf – nicht zur Veröffentlichung freigegeben.** Platzhalter und
> tatsächliche Datenverarbeitung der bereitgestellten Testumgebung müssen
> durch den Betreiber ergänzt und rechtlich geprüft werden. Der Text beschreibt
> den bekannten Stand der Anwendung, nicht automatisch jede Bereitstellung.

## 1. Verantwortliche Stelle und Kontakt

Verantwortlich für die Verarbeitung personenbezogener Daten bei Vote ist:

- **[Name beziehungsweise Organisation ergänzen]**
- **[Postanschrift ergänzen]**
- **[Kontakt-E-Mail ergänzen]**

Datenschutzbeauftragte Stelle, sofern bestellt:
**[Kontaktdaten ergänzen oder diesen Absatz entfernen]**.

## 2. Zweck und verarbeitete Daten

Vote ermöglicht private Abstimmungen, Gastabstimmungen und Diskussionen. Je
nach Nutzung können insbesondere folgende Daten verarbeitet werden:

- **Konto:** E-Mail-Adresse, Authentifizierungsdaten, Konto- und
  Sitzungskennungen sowie optional ein Anzeigename.
- **Abstimmungen:** Fragen, Antwortoptionen, Fristen, Abstimmungszeitpunkte,
  eingeladene E-Mail-Adressen, Stimmabgaben und Ergebnisse. Bei privaten
  Abstimmungen kann das Backend eine Stimme einem Konto zuordnen, damit
  Stimmen geändert oder zurückgezogen und die eigene Auswahl angezeigt
  werden können. Andere Anwendungsnutzende sollen fremde Stimmen keiner
  Person zuordnen können. Aus aggregierten Ergebnissen können insbesondere
  in kleinen Gruppen trotzdem Rückschlüsse möglich sein.
- **Diskussionen und Teams:** Beitragsinhalte, Bewertungen, Lesestatus,
  Anzeigename und gegebenenfalls E-Mail-Adresse der beitragenden Person
  sowie Teamnamen und vom Team-Eigentümer eingegebene E-Mail-Adressen.
- **Profilbild:** Ein gewähltes Porträt und gegebenenfalls ein freiwillig
  hochgeladenes Bild. Hochgeladene Profilbilder sind über ihre Adresse
  öffentlich abrufbar, auch außerhalb einer Diskussion. Bitte keine
  sensiblen Bilder hochladen, die nicht öffentlich zugänglich sein sollen.
- **Gastnutzung:** Stimmabgaben und technische Angaben zur Verarbeitung der
  Abstimmung. Ein Vote-Konto ist nicht erforderlich; der gemeinsame Raumcode
  überprüft die Identität nicht und verhindert Mehrfachabstimmungen nicht
  zuverlässig.
- **Technischer Betrieb:** Bei Verbindungen können IP-Adresse, Zeitpunkt,
  Geräte- beziehungsweise Browserinformationen und technische
  Zugriffsdaten an die verwendeten Infrastruktur- und Hostingdienste
  übermittelt und dort abhängig von deren Konfiguration verarbeitet werden.
  **[Tatsächlich erhobene Betriebs- und Fehlerprotokolle ergänzen.]**

Fragen, Antwortoptionen und Diskussionsbeiträge können personenbezogene oder
vertrauliche Angaben enthalten. Wer andere Personen einlädt oder Teams
anlegt, gibt deren E-Mail-Adressen ein. Die teilnehmenden Personen und die
erstellende Person können Inhalte entsprechend ihren Zugriffsrechten sehen.
Ist kein Anzeigename gesetzt, kann in Diskussionen die E-Mail-Adresse
angezeigt werden.

## 3. Rechtsgrundlagen

**[Für jeden tatsächlich verwendeten Zweck – insbesondere Konto,
Abstimmungen, Diskussion, Einladungsdaten, technischer Betrieb und
Kontaktanfragen – die zutreffende Rechtsgrundlage nach Art. 6 DSGVO und
gegebenenfalls weitere einschlägige Grundlagen ergänzen.]**

Sofern eine Verarbeitung auf einer Einwilligung beruht, kann diese
Einwilligung jederzeit für die Zukunft widerrufen werden. Die Rechtmäßigkeit
der bis zum Widerruf erfolgten Verarbeitung bleibt unberührt.

## 4. Technische Dienste und Empfänger

Der vorliegende App-Code verwendet **Supabase** für Authentifizierung,
Datenbank, Serverfunktionen und Bildspeicherung. Dazu werden die für die
jeweilige Funktion erforderlichen Daten an das konfigurierte
Supabase-Projekt übermittelt. Für Registrierung und Passwortwiederherstellung
können Authentifizierungs-E-Mails versendet werden; der dabei tatsächlich
eingesetzte E-Mail-Dienst hängt von der Projektkonfiguration ab.

**[Betreibergesellschaft, konkrete Hosting- und E-Mail-Dienste, deren Rollen,
weitere Empfänger und gegebenenfalls Unterauftragnehmer der tatsächlichen
Umgebung ergänzen. Verträge und erforderliche Vereinbarungen prüfen.]**

**[Verarbeitungsorte und etwaige Übermittlungen außerhalb des EWR sowie
deren Rechtsgrundlage und Schutzmaßnahmen ergänzen.]**

Für den App-Build wird Expo verwendet. Ob und welche Expo-Dienste im
laufenden Betrieb der konkret veröffentlichten App Daten erhalten, ist
vor Veröffentlichung zu prüfen und hier entsprechend zu beschreiben.

## 5. Kamera und Bildauswahl

Die Kamera kann zum Scannen eines QR-Codes für den Abstimmungszugang genutzt
werden. Ein Zugriff erfolgt nur nach der jeweiligen Geräteberechtigung.
Alternativ kann ein Raumcode manuell eingegeben werden.

Für ein eigenes Profilbild kann ein Bild ausgewählt und hochgeladen werden.
Das Bild wird bearbeitet und im konfigurierten Speicher abgelegt; es ist
öffentlich abrufbar. Die jeweiligen Geräteberechtigungen können in den
Systemeinstellungen verwaltet werden.

## 6. Speicherdauer und Löschung

**[Konkrete Fristen oder nachvollziehbare Kriterien für Konten,
Abstimmungen, Einladungsdaten, Bilder, Protokolle und Sicherungen ergänzen;
gesetzliche Aufbewahrungspflichten und den tatsächlichen Löschprozess
prüfen.]**

Der aktuelle App-Code enthält eine Funktion zur Beantragung der Löschung
des eigenen Kontos. Ob diese Funktion in der genutzten Bereitstellung
verfügbar ist und welche Daten einschließlich Sicherungen wann gelöscht
werden, muss vor Veröffentlichung bestätigt werden. Anfragen zur Löschung
können auch an den oben genannten Kontakt gerichtet werden.

## 7. Benachrichtigungen

Automatische Einladungs-E-Mails sowie Push- und Ereignis-E-Mail-
Benachrichtigungen sind im hier betrachteten App-Code derzeit nicht
implementiert. E-Mails zur Kontobestätigung oder Passwortwiederherstellung
sind davon zu unterscheiden.

Vor Einführung weiterer Benachrichtigungen muss diese Erklärung um die
tatsächlich eingesetzten Dienste, Daten, Zwecke, Rechtsgrundlagen,
Einstellungen, Empfänger und Aufbewahrungsfristen ergänzt werden.

## 8. Rechte betroffener Personen

Je nach den gesetzlichen Voraussetzungen bestehen insbesondere Rechte auf
Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung,
Datenübertragbarkeit und Widerspruch. Bei einer Verarbeitung aufgrund einer
Einwilligung besteht das oben beschriebene Widerrufsrecht.

Anfragen können an die oben genannte verantwortliche Stelle gerichtet
werden. Darüber hinaus besteht ein Beschwerderecht bei einer
Datenschutzaufsichtsbehörde, insbesondere am gewöhnlichen Aufenthaltsort,
Arbeitsplatz oder Ort des vermuteten Verstoßes.

## 9. Stand und weitere Prüfung

**[Datum ergänzen.]** Vor Freigabe sind insbesondere die tatsächliche
Bereitstellung, Rechtsgrundlagen, Dienstleister, Drittlandtransfers,
Speicherfristen, Kinder- und Schulnutzung sowie die Angaben in App-Stores
zu prüfen. Diese Vorlage ersetzt keine rechtliche Prüfung.
