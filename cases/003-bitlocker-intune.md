# Fall 003 – BitLocker mit Microsoft Intune einrichten

| Feld | Angabe |
|---|---|
| GLPI-Ticket | #5 – BitLocker-Verschlüsselung für WIN11-CL01 einrichten |
| Typ | Service Request |
| Kategorie | Software |
| Priorität | Niedrig |
| Status | Geschlossen am 08.12.2026 |
| Umgebung | Windows 11 auf Proxmox VE, Microsoft Entra Hybrid Join, Microsoft Intune |

## Hintergrund

Ich sollte das Systemlaufwerk `C:` auf der Test-VM `WIN11-CL01` über Microsoft Intune mit BitLocker verschlüsseln. Der Wiederherstellungsschlüssel sollte in Microsoft Entra ID gespeichert sein. Ich erfasste den Auftrag in GLPI.

![GLPI-Ticket mit dem BitLocker-Auftrag und dem Status New](../assets/case-003/01-ticket-created.webp)

## 1. Ausgangszustand prüfen

Ich prüfte den Status mit `manage-bde -status C:`. Windows meldete **0,0 % verschlüsselt** und **Schutz deaktiviert**. Das TPM war laut Windows einsatzbereit.

![Ausgabe von manage-bde vor der Einrichtung mit 0 Prozent Verschlüsselung](../assets/case-003/02-bitlocker-off.webp)

## 2. BitLocker-Richtlinie in Intune einrichten

Unter **Endpoint security → Disk encryption** erstellte ich die Richtlinie `LAB - BitLocker - WIN11-CL01`. Ich wählte unter **Assignments** die Gruppe `LAB-BitLocker-WIN11-CL01` mit **Include** aus. Die Gruppe enthielt nur die Test-VM.

| Bereich | Einstellung im Lab |
|---|---|
| Require Device Encryption | Enabled |
| Allow Warning For Other Disk Encryption | Disabled |
| Allow Standard User Encryption | Enabled |
| Startschutz | TPM erforderlich. Keine Start-PIN, kein USB-Startschlüssel und keine Kombination aus beiden. |
| Wiederherstellung des Systemlaufwerks | 48-stelliges Wiederherstellungskennwort erforderlich. Den separaten 256-Bit-Wiederherstellungsschlüssel, den Data Recovery Agent und die Auswahl der Wiederherstellungsoptionen im Assistenten deaktivierte ich. |
| AD DS | Sicherung von Wiederherstellungskennwörtern und Schlüsselpaketen aktiviert. Die Richtlinie verlangte die Sicherung vor der Aktivierung. |
| Scope tag | Default |

## 3. Synchronisierung und Gerätezuordnung prüfen

Die Richtlinie stand zunächst auf **Pending**. Die manuelle Synchronisierung in Windows zeigte zeitweise `0x80190190` (HTTP 400). Ich verglich die Entra-Geräte-ID aus Intune mit der Geräte-ID in Microsoft Entra und prüfte den MDM-Benutzerbereich sowie die Gruppenrichtlinie für die automatische Registrierung.

In Entra gab es drei Einträge mit dem Namen `WIN11-CL01`. Ich ließ den verwalteten Hybrid-Join-Eintrag aktiv und deaktivierte die beiden Einträge vom Typ **Microsoft Entra registered** ohne MDM. Bei einem späteren Versuch meldete Intune eine erfolgreiche Synchronisierung und für die BitLocker-Richtlinie **Succeeded: 1**. Welchen Einfluss die beiden deaktivierten Einträge auf die Synchronisierung hatten, blieb offen.

![Intune meldet eine erfolgreiche Anwendung der BitLocker-Richtlinie](../assets/case-003/03-intune-policy-succeeded.webp)

## 4. Fehler bei der Verschlüsselung beheben

Trotz des Erfolgsstatus in Intune zeigte Windows für `C:` weiterhin **BitLocker deaktiviert**. In der Windows-Ereignisanzeige fand ich unter **Anwendungs- und Dienstprotokolle → Microsoft → Windows → BitLocker → BitLocker Management** die Ereignis-ID **853** mit dem Fehlercode `0x80310030`. Die Fehlermeldung wies auf ein startfähiges CD- oder DVD-Medium hin.

In Proxmox waren noch zwei ISO-Dateien aus der Windows-Installation in den virtuellen IDE-CD/DVD-Laufwerken der VM eingebunden. Ich warf beide ISO-Dateien aus und startete die VM neu. Danach zeigte die Windows-Systemsteuerung **C: BitLocker verschlüsselt**.

![Windows-Systemsteuerung zeigt das verschlüsselte Systemlaufwerk C](../assets/case-003/04-bitlocker-encrypted.webp)

## 5. Wiederherstellungsschlüssel prüfen und Ticket schließen

Ich öffnete in Intune den Geräteeintrag für `WIN11-CL01` und prüfte, dass der BitLocker-Wiederherstellungsschlüssel in Microsoft Entra ID vorhanden war. Die Sicherung in AD DS war in der Richtlinie aktiviert. Meine Prüfung bezog sich auf den Eintrag in Entra ID.

Ich dokumentierte die Ursache, die Lösung und das Ergebnis in GLPI. Die Lösung wurde akzeptiert und Ticket #5 erhielt den Status **Closed**.

![Geschlossenes GLPI-Ticket mit akzeptierter Lösung](../assets/case-003/05-ticket-closed.webp)

## Was ich gelernt habe

- Ich prüfe nach der Zuweisung den Richtlinienstatus in Intune und den Verschlüsselungsstatus direkt in Windows.
- Bei einer VM kontrolliere ich bei Fehler `0x80310030` die virtuellen CD/DVD-Laufwerke auf eingebundene Installationsmedien.
- Bei mehreren gleichnamigen Geräten vergleiche ich die Entra-Geräte-ID und den MDM-Status, bevor ich einen Eintrag ändere.

## Microsoft Learn

- [BitLocker in Intune konfigurieren und die Verschlüsselung ohne Benutzerinteraktion einrichten](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/encrypt-bitlocker-windows#configure-silent-bitlocker-encryption)
- [BitLocker CSP mit den einzelnen Richtlinieneinstellungen](https://learn.microsoft.com/en-us/windows/client-management/mdm/bitlocker-csp)
- [Bekannte BitLocker-Probleme und Ereignis-ID 853 bei startfähigen Medien](https://learn.microsoft.com/de-de/troubleshoot/windows-client/windows-security/enforcing-bitlocker-policies-by-using-intune-known-issues#ereignis-id-853-fehler-bitlocker-laufwerkverschlüsselung-erkannte-startbare-medien-cd-oder-dvd-auf-dem-computer)
- [Übersicht zur BitLocker-Wiederherstellung](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-overview)

🏠 [Zurück zu IT Support & Troubleshooting](../README.md)
