# Wiederverwendbare OWASP-Sicherheits-Prüfliste (TypeScript / React / Node.js)

Generische Prüfliste für einmalige Audits und laufende PR-Reviews in TypeScript-/React-/Node.js-Projekten. Alle Formulierungen sind eigenständig; Details stehen in den verlinkten offiziellen Leitfäden der [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) (CC BY-SA 4.0).

> **Grundregel:** Kein Tool-Treffer ungeprüft melden. Jeden Fund gegen den echten Datenfluss verifizieren, Local-First vs. öffentliches Hosting berücksichtigen und alle Schweregrade (inkl. Niedrig/Info) sichtbar halten.

---

## 1. Authentifizierung, Passwörter & Sessions
- **Referenzen:** [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [Cookie Theft Mitigation](https://cheatsheetseries.owasp.org/cheatsheets/Cookie_Theft_Mitigation_Cheat_Sheet.html)
- **Prüffragen:**
  - Sind Passwörter mit starkem KDF (Argon2id/scrypt/bcrypt) gehasht und ausreichend lang (>= 12 Zeichen)?
  - Gibt es Rate-Limiting pro IP **und** pro Konto/E-Mail auf Login, Passwort-Reset und Registrierung?
  - Haben Session-Cookies `HttpOnly`, `SameSite=Lax/Strict`, `Secure` (bei HTTPS) und möglichst `__Host-`-Präfix?
  - Sind Dev-/Demo-Auth-Abkürzungen im Produktionsmodus fail-closed gesperrt?
- **Such-Patterns:**
  ```bash
  rg -n 'httpOnly|sameSite|secure:|minPassword|DEMO_PASSWORD|jwt|bearer' src/ server/
  ```

## 2. Autorisierung, IDOR & Mass Assignment
- **Referenzen:** [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) · [Mass Assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- **Prüffragen:**
  - Gilt überall Deny-by-Default? Prüft jeder Endpunkt explizit Besitz/Rolle auf dem Zielobjekt (nicht nur „eingeloggt“)?
  - Werden Rollen, Owner-IDs oder interne Flags niemals ungeprüft aus dem Request-Body übernommen?
  - Prüfen Verknüpfungen (Foreign Keys) auch die Zugehörigkeit zum selben Mandanten/Projekt?
- **Such-Patterns:**
  ```bash
  rg -n 'Object\.assign\(|\.\.\.body|\.\.\.req\.body|role|isAdmin|ownerId' server/
  ```

## 3. CSRF, CORS, CSP & Security-Header
- **Referenzen:** [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · [CORS Security](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html) · [CSP](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) · [HTTP Headers](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) · [Clickjacking](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
- **Prüffragen:**
  - Wird bei Cookie-Auth auf jeder Mutation (POST/PUT/PATCH/DELETE) Origin/Referer oder ein CSRF-Token geprüft?
  - Vermeidet CORS `Access-Control-Allow-Origin: *` in Kombination mit `Credentials: true` und ungeprüftes Origin-Spiegeln?
  - Ist die Produktions-CSP frei von `'unsafe-inline'`/`'unsafe-eval'` in `script-src` und setzt `frame-ancestors 'none'`?
  - Sind `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` und (bei HTTPS) `HSTS` gesetzt?
- **Such-Patterns:**
  ```bash
  rg -n 'Access-Control-Allow|Content-Security-Policy|unsafe-inline|unsafe-eval|X-Frame-Options' index.html server/ deployment/
  ```

## 4. XSS, DOM-XSS, React & Redirects
- **Referenzen:** [XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) · [DOM-based XSS](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) · [React Security](https://cheatsheetseries.owasp.org/cheatsheets/React_Security_Cheat_Sheet.html) · [Unvalidated Redirects](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- **Prüffragen:**
  - Gibt es `dangerouslySetInnerHTML`, `.innerHTML`, `insertAdjacentHTML`, `document.write`, `eval` oder `new Function`?
  - Blockieren dynamische `href`/`src`/`window.open`/`location.href`-Ziele `javascript:`- und `data:`-Schemas?
  - Nutzen externe Links `noopener,noreferrer`?
- **Such-Patterns:**
  ```bash
  rg -n 'dangerouslySetInnerHTML|\.innerHTML\b|\.outerHTML\b|insertAdjacentHTML|document\.write|\beval\(|new Function\(|javascript:|window\.open\(' src/
  ```

## 5. Injection (SQL, OS-Command), Pfad-Traversal & Prototype Pollution
- **Referenzen:** [SQL Injection](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [OS Command Injection](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) · [Path Traversal](https://cheatsheetseries.owasp.org/cheatsheets/Path_Traversal_Prevention_Cheat_Sheet.html) · [Prototype Pollution](https://cheatsheetseries.owasp.org/cheatsheets/Prototype_Pollution_Prevention_Cheat_Sheet.html)
- **Prüffragen:**
  - Nutzen alle DB-Queries Parameter-Platzhalter (`?`/`$1`) ohne String-Interpolation von Eingaben?
  - Vermeiden Shell-/Prozessaufrufe `shell: true` und unescaped User-Argumente?
  - Prüfen Dateizugriffe per `realpath` + Prefix-Check gegen `..` und Symlink-Ausbrüche?
  - Filtern rekursive Merges `__proto__`, `constructor` und `prototype`?
- **Such-Patterns:**
  ```bash
  rg -n '\.prepare\(`.*\$\{|\.exec\(`.*\$\{|sql\.raw\(|child_process|execSync|spawn\(|__proto__|path\.join\(' server/
  ```

## 6. File Uploads & Deserialisierung
- **Referenzen:** [File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) · [Deserialization](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- **Prüffragen:**
  - Werden Request-Bodies als Stream mit hartem Byte-Limit gelesen (auch ohne `Content-Length`)?
  - Sind aktive Typen (`image/svg+xml`, `text/html`, JS) blockiert und werden Magic Bytes statt nur Header/Dateiendung geprüft?
  - Werden gespeicherte Dateien mit zufälliger ID außerhalb des Webroots abgelegt und mit `nosniff` / `Content-Disposition: attachment` ausgeliefert?
  - Gibt es Rate-Limits und Speicher-Quotas gegen Disk-Full-DoS? Bei ZIP/Archiven: Schutz vor ZIP-Slip und ZIP-Bomben?
- **Such-Patterns:**
  ```bash
  rg -n 'parseBody\(|formData\(|arrayBuffer\(|image/svg|Content-Disposition|unzip|extract' server/
  ```

## 7. SSRF, DoS, Rate-Limiting & WebSockets/SSE
- **Referenzen:** [SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [DoS](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) · [REST Security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) · [WebSocket Security](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html)
- **Prüffragen:**
  - Validieren serverseitige `fetch()`-Aufrufe Schema, Host, Redirects (`redirect: 'error'`) **und** die per DNS aufgelöste Ziel-IP (gegen Cloud-Metadata, Loopback, Link-Local, DNS-Rebinding)?
  - Sind Rate-Limits auf Auth, Uploads, teuren Endpunkten und Mutationen tatsächlich zur Laufzeit aktiv (nicht nur dokumentiert)?
  - Sind gleichzeitige SSE-/WebSocket-Verbindungen begrenzt und prüfen WS-Upgrades Session + `Origin`?
  - Sind HTTP-Server-Timeouts (`headersTimeout`, `requestTimeout`, `keepAliveTimeout`) gesetzt und dynamische RegExps gegen ReDoS geschützt?
- **Such-Patterns:**
  ```bash
  rg -n '\bfetch\(|https?\.request\(|text/event-stream|WebSocket|new RegExp\(|headersTimeout|requestTimeout' server/
  ```

## 8. Error Handling, Logging, Secrets & Kryptografie
- **Referenzen:** [Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) · [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- **Prüffragen:**
  - Geben `catch`-Blöcke niemals rohe Stacktraces oder ungefilterte interne `err.message`-Texte an Clients aus?
  - Werden Sicherheitsereignisse (Login-Fehler, AuthZ-Denies, Rate-Limits) strukturiert geloggt — mit Secret-Redaction und ohne Log-Injection (CRLF)?
  - Landen keine Secrets in Frontend-Env-Variablen (`VITE_*`, `NEXT_PUBLIC_*`) oder im Git-Verlauf?
  - Nutzen Tokens/Keys `crypto.randomBytes`/`randomUUID` (nie `Math.random`), authentifizierte Verschlüsselung (AES-GCM) und `timingSafeEqual`?
- **Such-Patterns:**
  ```bash
  rg -n '\.stack\b|err\.message|error\.message|Math\.random\(|VITE_.*(SECRET|KEY|TOKEN|PASSWORD)' src/ server/
  ```

## 9. KI / LLM & MCP-Integrationen
- **Referenzen:** [LLM Prompt Injection](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) · [AI Agent Security](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) · [MCP Security](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html)
- **Prüffragen:**
  - Werden alle untrusted Eingaben (User-Text, DB-Inhalte, Dokumente, Tool-Outputs) vor dem Prompt bereinigt und klar als Daten markiert?
  - Laufen schreibende Agenten-Tools nach Least Privilege mit serverseitiger Autorisierung und Human-in-the-Loop-Freigabe?
  - Werden MCP-Tokens gehasht gespeichert, zeitkonstant verglichen und nicht über unsichere Kanäle geleakt?
- **Such-Patterns:**
  ```bash
  rg -n 'role:\s*.system.|systemPrompt|mcp|tool_call' server/
  ```

## 10. Abhängigkeiten, Docker, CI/CD & Desktop-Shell
- **Referenzen:** [NPM Security](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html) · [Vulnerable Dependencies](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html) · [Docker Security](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) · [GitHub Actions Security](https://cheatsheetseries.owasp.org/cheatsheets/GitHub_Actions_Security_Cheat_Sheet.html)
- **Prüffragen:**
  - Meldet `npm audit --omit=dev` 0 High/Critical-Lücken? Sind Lockfiles committed und Dependabot/Audit-Gates aktiv?
  - Läuft der Docker-Container als Non-Root (`USER node`), mit gepinntem Base-Image-Digest, `cap_drop: [ALL]`, `no-new-privileges` und Ressourcenlimits?
  - Sind GitHub Actions per Commit-SHA gepinnt, nutzen minimale `permissions:` und prüfen per `curl` geladene Binaries per SHA-256?
  - Bei Tauri/Electron: minimale Capabilities, strikte CSP, kein globales Bridge-Expose, signierte Updates?
- **Such-Patterns & Befehle:**
  ```bash
  npm audit --omit=dev
  rg -n '^FROM |^USER |cap_drop|no-new-privileges|read_only' Dockerfile* docker-compose* deployment/
  rg -n 'uses:|curl |pull_request_target|permissions:' .github/workflows/
  ```
