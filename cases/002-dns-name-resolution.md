# Fall 002 – Server über Hostname nicht erreichbar

| Punkt | Details |
|---|---|
| GLPI-Ticket | #4 |
| Typ | Störung / Incident |
| Kategorie | Network |
| Priorität | Mittel |
| Status | Geschlossen |
| Umgebung | Windows-Domäne im HomeLab, DNS, DHCP, GLPI |

## Hintergrund

Für meinen zweiten Supportfall habe ich ein Problem mit der Namensauflösung simuliert. Ich habe das Ticket als Benutzer erstellt und als Techniker übernommen. Eine echte Störung habe ich nicht verursacht und keine Netzwerkeinstellungen geändert.

## 1. Die Meldung

Ein Benutzer meldete, dass er den Server über die IP-Adresse erreichen konnte, aber nicht über den Hostnamen.

## 2. Die erste Prüfung

Zuerst habe ich den Server von einem anderen Client in derselben Domäne mit `ping` geprüft. Der Server war sowohl über die IP-Adresse als auch über den Hostnamen erreichbar. Es gab keinen Paketverlust.

![Ping-Test vom anderen Client](../assets/case-002/02-ping-test.png)

Ich habe das Ergebnis als private Notiz in GLPI gespeichert. Danach habe ich den Benutzer nach dem Servernamen, dem Beginn der Störung und der Fehlermeldung gefragt.

![Ticket und erste Fehleranalyse in GLPI](../assets/case-002/01-ticket-investigation.png)

## 3. DNS- und DHCP-Einstellungen

Mit `nslookup WIN-SRV01` habe ich die Namensauflösung geprüft. Im HomeLab hat die Abfrage funktioniert.

Für die weitere Fehlersuche habe ich folgende Punkte betrachtet:

- `ipconfig /all`: Welchen DHCP-Server und welchen DNS-Server nutzt der Client?
- IPv4-Einstellungen: Bezieht der Client seine IP- und DNS-Einstellungen automatisch?
- DHCP-Konfiguration: Gibt es einen zusätzlichen DHCP-Server im Netzwerk?

## 4. Die angenommene Ursache

Im Szenario erhält der Client falsche DNS-Einstellungen vom DHCP-Server des Routers statt vom Domain Controller. Deshalb kann er interne Servernamen nicht auflösen.

## 5. Mein Lösungsweg

Zuerst würde ich prüfen, ob andere Geräte den DHCP-Dienst des Routers benötigen. Danach würde ich den zusätzlichen DHCP-Dienst deaktivieren und die IP-Konfiguration des Clients erneuern:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

## 6. Die Überprüfung

Nach der Änderung würde ich mit `ipconfig /all` prüfen, ob der Client die richtigen DHCP- und DNS-Einstellungen erhält. Danach würde ich die Namensauflösung mit `nslookup WIN-SRV01` und die Erreichbarkeit mit `ping WIN-SRV01` testen.

Diese Änderungen und die abschließenden Tests habe ich in der Simulation nur geplant.

## 7. Der Abschluss

Ich habe die Fehleranalyse, den Lösungsweg und die geplanten Prüfungen in GLPI dokumentiert. Danach habe ich die Lösung in der Benutzerrolle akzeptiert. Das Ticket wurde geschlossen.

![Geschlossenes GLPI-Ticket Nummer 4](../assets/case-002/03-ticket-closed.png)

## Was ich gelernt habe

Mit einem Vergleichstest von einem anderen Client kann ich den Umfang einer Störung besser einschätzen. Ein falscher DHCP-Server kann auch falsche DNS-Einstellungen verteilen.

Außerdem habe ich den Unterschied zwischen dem Erneuern der IP-Konfiguration und dem Leeren des DNS-Caches wiederholt.

---

🏠 [Zurück zu IT Support & Troubleshooting](../README.md)
