# Canva Content Provider für B1 Church / ChurchApps

## Stand dieses Pakets

Dies ist ein **Integrationsentwurf (MVP)** auf Basis der bereitgestellten
Dokumentation „Creating Custom Content Providers“. Er ist noch nicht als
produktionsreif oder erfolgreich gegen eine laufende B1-Installation getestet
zu betrachten.

Enthaltene Funktionen:
- Canva OAuth 2.0 Authorization Code + PKCE Konfiguration
- Browsen von Canva-Projektordnern und Designs über die Canva REST API
- Anzeige des Design-Thumbnails
- Link zum Öffnen des Designs in Canva

Noch nicht enthalten:
- Export-Job starten und asynchrones Ergebnis abrufen (PDF/PNG/PPTX/MP4 usw.)
- Anzeige von Video-Assets (die Canva Folder-Items API listet derzeit keine Video-Assets)
- Vollständige Pagination über mehr als 100 Ordner-Einträge
- Nachweis der Laufzeitkompatibilität der OAuth-Token-Authentifizierung mit dem
  konkreten installierten `@churchapps/content-providers`-Build

## Einrichtung in Canva

1. Im Canva Developer Portal eine **Public oder Private App** anlegen
   (nicht Service App: `/designs` und `/folders/{id}/items` arbeiten für den
   Canva-Benutzer per OAuth).
2. Redirect-URL exakt so eintragen, wie sie von der B1/ChurchApps-Provider-
   Oberfläche für diesen Provider erzeugt wird. Diese URL ist installations-
   bzw. appabhängig und darf nicht geraten werden.
3. Scopes freigeben:
   - `folder:read`
   - `design:meta:read`
4. `YOUR_CANVA_CLIENT_ID` in `canva.json` durch die Client-ID ersetzen.
5. Das Client-Secret **nicht** in die JSON-Datei schreiben. Es muss in der
   Provider-Laufzeit als Secret `canva-client-secret` hinterlegt werden.

## Wichtiger OAuth-Prüfpunkt

Canva verlangt beim Token-Endpunkt Client-Authentifizierung (empfohlen:
HTTP Basic mit Client-ID und Client-Secret) sowie `code_verifier`.
Die Manifest-Dokumentation beschreibt `clientSecret` als Secret-Referenz,
legt in dem bereitgestellten Auszug aber nicht eindeutig fest, ob der konkrete
Runtime-Build das Canva-kompatible Basic-Auth-Headerformat sendet. Vor Live-
Einsatz muss dies mit der installierten Provider-Engine geprüft werden.

Canva rotiert Refresh-Tokens: jedes Refresh-Token ist nur einmal verwendbar.
Die Provider-Laufzeit muss das jeweils neu zurückgegebene Refresh-Token
dauerhaft speichern und beim nächsten Refresh verwenden.

## Export-Hinweis

Die Canva Export API arbeitet asynchron:
1. `POST /rest/v1/exports`
2. Export-Job pollen über `GET /rest/v1/exports/{exportId}`
3. Ergebnis-URL herunterladen (zeitlich begrenzt)

Der hier vorliegende Manifest-Entwurf startet diese Jobs noch nicht. Die
bereitgestellte Content-Provider-Spezifikation beschreibt zwar `fetch`,
`procedures` und `methods`, aber im vorliegenden Auszug keine verlässliche
Sleep-/Polling-Funktion. Deshalb wird Export nicht als bereits funktionierend
ausgegeben.

## Validierung

Nach Einbindung in eine passende ChurchApps-Umgebung mit dem tatsächlich
verwendeten Paketstand gemäß Dokumentation prüfen:

```bash
npx tsx -e '
import { readFileSync } from "node:fs";
import { validateManifest, createProvider } from "@churchapps/content-providers";

const raw = JSON.parse(readFileSync("./canva.json", "utf8"));
const manifest = validateManifest(raw);
const provider = createProvider(manifest);
console.log(await provider.browse("/"));
'
```

Zusätzlich ist ein echter OAuth-Test mit einem Canva-Testkonto erforderlich.
