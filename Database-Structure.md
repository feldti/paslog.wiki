## Persistenz der Meldungen

Die LOG-Meldungen werden in einer partitionierten Tabelle in PostgreSQL abgelegt.

<table>
  <tr>
    <td>Spaltenname</td>
    <td>Daten-Typ</td>
    <td>nullable</td>
    <td>Anmerkung</td>
  </tr>
  <tr>
    <td>msgText</td>
    <td>text</td>
    <td>true</td>
    <td>Text der Meldung. Kann nullable sein, wenn z.B. die Nachrichtennummer gesetzt ist</td>
  </tr>

  <tr>
    <td>msgLevel</td>
    <td>int</td>
    <td>false</td>
    <td>Level der Nachricht. Definiert sind: 10 = debug, 20 = info, 30 = log, 40 = warn, 50 = error, 60 = critical error</td>
  </tr>

  <tr>
    <td>msgLevelInfo</td>
    <td>text</td>
    <td>true</td>
    <td>Textuelle Beschreibung des Levels. Dieser Wert wird nicht mitgeliefert, sondern erst beim INSERT lokal ausgefüllt</td>
  </tr>

  <tr>
    <td>msgClientNr</td>
    <td>int</td>
    <td>true</td>
    <td>Optionale laufende Nummer des Clients, von dem die Nachricht stammt. für diese Log-Message</td>
  </tr>

  <tr>
    <td>msgClientTS</td>
    <td>timestamptz</td>
    <td>false</td>
    <td> Zeitstempel des Clients für diese Nachricht in UTC</td>
  </tr>

  <tr>
    <td>msgAppNr</td>
    <td>int</td>
    <td>true</td>
    <td>Eine Anwendung kann bestimmte Nummern für Meldungen definieren. Dann kann man weitere Auswertungen machen bzw. die Meldung schneller finden</td>
  </tr>

  <tr>
    <td>msgImportTS</td>
    <td>timestampz</td>
    <td>false</td>
    <td>Zeitstempel der den Import in die Datenbank markeiert</td>
  </tr>

  <tr>
    <td>msgData</td>
    <td>bjson</td>
    <td>true</td>
    <td>Optionale Daten in JSON-Struktur</td>
  </tr>

  <tr>
    <td>appStackName</td>
    <td>text</td>
    <td>true</td>
    <td>Optionaler Name des ApplicationStack (z.B. cati, cis, ctm) </td>
  </tr>

  <tr>
    <td>appLocation</td>
    <td>text</td>
    <td>true</td>
    <td>Optionaler Location der Anwendung - wenn bekannt. IP-Nummer z.B.</td>
  </tr>

  <tr>
    <td>appName</td>
    <td>text</td>
    <td>true</td>
    <td>Optionaler Name der Anwendung</td>
  </tr>


  <tr>
    <td>appProcessID</td>
    <td>int</td>
    <td>true</td>
    <td>Optionale ID des Prozesses</td>
  </tr>

  <tr>
    <td>appThreadName</td>
    <td>text</td>
    <td>true</td>
    <td>Optionale Name des Ausführungsthreads</td>
  </tr>

  <tr>
    <td>userName</td>
    <td>text</td>
    <td>true</td>
    <td>Optionale Name des Benutzers</td>
  </tr>

  <tr>
    <td>userSessionID</td>
    <td>text</td>
    <td>true</td>
    <td>Optionale ID der Session des Benutzers</td>
  </tr>

  <tr>
    <td>userConnectionID</td>
    <td>text</td>
    <td>true</td>
    <td>Optionale ID der Connection des Benutzers</td>
  </tr>

  <tr>
    <td>msgTopic</td>
    <td>text</td>
    <td>true</td>
    <td>Feld, um die Meldung zu strukturieren</td>
  </tr>

  <tr>
    <td>msgSubTopic</td>
    <td>text</td>
    <td>true</td>
    <td>Feld, um die Meldung zu strukturieren</td>
  </tr>

  <tr>
    <td>msgIntVal</td>
    <td>integer</td>
    <td>true</td>
    <td>Explizites Feld um einen Code zu hinterlegen</td>
  </tr>

  <tr>
    <td>customerID</td>
    <td>text</td>
    <td>true</td>
    <td>Hier kann der Name des Kunden abgelegt werden</td>
  </tr>
</table>

## Partitionierung

Die Partitionierung hilft, die Performance des Systems konstant zu halten. 

Die Tabelle hat den Namen "paslog", die Partitionen den Namen "paslog_YYYYMMD", wobei "YYYY" die Jahreszahl ist, "MM" der 1-basierende Index des Monats und "D" die Unterteilung innerhalb des Monats.

Für die Unterteilung ("D") der Tage im Monat gilt:

- "0", 1 bis 8
- "1", 8 bis 15
- "2", 15 bis 22
- "3", 22 bis 31

