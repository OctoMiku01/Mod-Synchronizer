# Mod Synchronizer

Fabric-Mod (`modsync`, Paket `io.github.octomiku01.modsync`) für Minecraft 26.3 und 26.2, die den `mods/`-Ordner sowie ausgewählte Konfig-/Pack-Dateien gegen ein geteiltes Manifest (`modpack.json`) abgleicht. Jars werden direkt von Modrinth oder GitHub-Releases geladen, per Hash geprüft und nach Spielende eingespielt. Öffentliches Eigenprojekt (`OctoMiku01/Mod-Synchronizer`, MIT-Lizenz).

## Tech-Stack & Architektur

- **Sprache & Build**: Java 25, Gradle (Kotlin DSL: `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`), nicht-remappendes Fabric Loom (`net.fabricmc.fabric-loom`, da MC 26.x unobfuscated ist), Fabric API, optional Mod Menu (`compileOnly`).
- **Paketstruktur (`src/main/java/io/github/octomiku01/modsync/`)**:
  - `ModSync.java`, `ModSyncConfig.java` – Einstiegspunkt-Koordination (FabricLoader, `config/modsync.json`, `.modsync/`, `~/.modsync/github-token`, öffentliche GitHub-App-Client-ID `GITHUB_CLIENT_ID`).
  - `core/` – **strikt Minecraft-freier Kern**: `Manifest`, `SyncPlan`, `FilePlan`, `SyncState`, `LocalMods`, `Hashes`, `Http`, `ListLocation`, `ModSource`, `ModrinthSource`, `GitHubSource`, `GitHubAuth`, `TokenStore`, `Stager`, `ApplyHelper` (separater Helper-Prozess zum Austausch nach Spielende).
  - `client/` – Client-Entrypoint (`ModSyncClient`), Mod-Menu-Anbindung (`ModSyncModMenu`) und UI-Screens (`ModSyncScreen`, `PlanScreen`, `ExportScreen`, `FileBrowserScreen`, `IgnoredModsScreen`, `SyncScreens`).
  - `server/` – Dedicated-Server-Entrypoint (`ModSyncServer`: headless Sync über Log, Windows-Helper vs. Linux-Shutdown-Hook).
- **Ressourcen (`src/main/resources/`)**: `fabric.mod.json`, `assets/modsync/icon.png`, Lokalisierung `assets/modsync/lang/en_us.json` und `de_de.json`.

## Build, Test & Ausführung

- **Build (Windows/PowerShell)** – erzeugt Mod-Jar und Sources-Jar unter `build/libs/` (`mod-synchronizer-<mod_version>+<minecraft_version>.jar`):
  ```powershell
  .\gradlew.bat build
  ```
- **Dev-Client / Dev-Server starten**:
  ```powershell
  .\gradlew.bat runClient
  .\gradlew.bat runServer
  ```
- **Sauberer Rebuild**: `.\gradlew.bat clean build`
- **Testen**: Keine automatisierte Unit-Test-Suite vorhanden. Nach `.\gradlew.bat build` immer in einer echten Instanz testen (Export, Sync, Austausch nach Spielende). Das Ergebnis des Dateiaustauschs steht **nicht** im Spiel-Log, sondern in `.modsync/apply.log` und `.modsync/state.json` der jeweiligen Instanz.

## Branches, Versionierung & Deployment

- **Zwei aktiv gepflegte Branches** (kein Stonecutter):
  - `main` – **Minecraft 26.3** (`gradle.properties`: `minecraft_version=26.3`, Fabric Loom `1.19.2`, zuletzt `v0.1.19-26.3`, GitHub Latest).
  - `mc/26.2` – **Minecraft 26.2** (`gradle.properties`: `minecraft_version=26.2`, Fabric Loom `1.18.3`, zuletzt `v0.1.19-26.2`). **Hohe Priorität**, da der Nutzer aktiv auf 26.2 spielt.
- **Multi-Version-Pflege**: Features und Bugfixes auf beiden Branches pflegen (Backport zwischen `main` und `mc/26.2`). `mc/26.2` nicht einfrieren oder als veraltet markieren.
- **Releases**: Kein automatischer Release-Workflow im Repo; Releases erfolgen manuell/per GitHub-API mit Tag `v<mod_version>-26.3` (Latest) bzw. `v<mod_version>-26.2` (nicht als Latest markieren) samt Jar und Sources-Jar.

## Wichtige Konventionen & Besonderheiten

- **`AGENTS.md` immer mitpflegen:** Sie ist die geräteübergreifende Erinnerung für dieses Projekt. Bei jeder Änderung an Architektur, Befehlen, Versionen, Branches, Entscheidungen oder Stolperfallen im selben Commit aktualisieren und Veraltetes ersetzen statt nur anzuhängen; keine Secrets oder privaten Daten eintragen. Gepusht wird nur nach Freigabe des Nutzers.
- **`core/` Minecraft-frei halten**: Keine `net.minecraft.*`- oder Fabric-Client-Imports in `core/`, weil `ApplyHelper` nach dem Beenden des Spiels als eigenständiger Java-Prozess läuft.
- **26.3 vs. 26.2 bei Ordnerdialogen**: MC 26.3 enthält kein `tinyfd` mehr – `ExportScreen` auf `main` nutzt `org.lwjgl.sdl.SDLDialog` (mit statischem Callback). Beim Portieren/Backporten zwischen `main` und `mc/26.2` diesen Unterschied beachten.
- **Schutz bestehender Installationen**: Nur selbst verwaltete Jars (`.modsync/state.json`) oder andere Versionen derselben `modId` ersetzen/löschen; lokal geänderte Nutzer-Dateien nicht ungefragt überschreiben; `files` aus Listen dürfen niemals nach `mods/`, `saves/`, `logs/` oder `.modsync/` schreiben.
- **Ein Manifest = eine Minecraft-Version**: Jede Modliste gilt für genau eine MC-Version (26.3 braucht eine eigene Liste, nicht mit 26.2 mischen).
- **Auto-Update eigener Mods (`"latest": true`)**: Gilt nur für `source: "github"`; `GitHubSource` respektiert MC-Versionsmarker in Tag/Dateiname, erkennt das Ziel-Asset über das Dateinamen-Muster (ohne Ziffern), liest den SHA-256 aus GitHubs `digest`-Feld und fällt bei Fehlern auf den gepinnten Eintrag zurück (beim Export gesteuert über `exportFollowLatest`, Default `true`).
- **Auth & Sicherheit**: Device-Flow nutzt die öffentliche Client-ID der GitHub App (`GITHUB_CLIENT_ID` in `ModSync.java`, nur `Contents: read`, kein Client Secret / kein Private Key). Die App muss auf jedem privaten Ziel-Repo installiert sein, erneuert ablaufende Tokens ohne Secret und verwirft abgelehnte `401`-Tokens; für Spieler ohne GitHub-Konto dient ein geteilter Zugangscode (Fine-grained PAT mit `Contents: read`) als Fallback. Tokens liegen ausschließlich lokal in `~/.modsync/github-token` (Windows: DPAPI-verschlüsselt). Keine Tokens oder Secrets loggen/committen.
- **Zurückgestellte Ideen (nicht ungefragt starten)**: CurseForge-Quelle ist vorerst zurückgestellt (benötigt später CurseForge-API-Key und muss `allowModDistribution=false` beachten); ein Cloudflare-Worker-Relay mit Einladungscodes ist archiviert (GitHub App erhält bewusst keinen Private Key, solange das Relay nicht gebaut wird).
- **Übersetzungen & Git-Regel**: Neue UI-Texte immer in `en_us.json` **und** `de_de.json` pflegen. Erst lokal bauen und testen; erst nach ausdrücklicher Freigabe pushen oder releasen.
