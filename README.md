# minehost-
easy server localhost for minecraft java editon
MineHost

Desktop application (Electron + React + TypeScript) for creating and
managing local Minecraft servers.

Running in development

Requirements: Node.js 20+.

    npm install
    npm run dev

Check TypeScript types:

    npm run typecheck

Building the Windows installer

    npm install
    npm run dist

The installer (MineHost Setup x.y.z.exe) is generated in the release/
folder.

For a custom icon, add build/icon.ico (256×256) before running the
command. Building on Windows is recommended for reliable results.

Features

-   Server Software: Vanilla, Paper (Fill v3 API), Purpur, Fabric
    (official JARs verified by file size/SHA-256 when available), Quilt,
    Forge and NeoForge (official installers), Spigot (compiled using
    BuildTools; a JDK is automatically installed if needed).
-   Versions: Live version lists; automatic detection of new Minecraft
    versions every 10 minutes (banner, notification, one-click server
    creation); optional snapshots for Vanilla.
-   Servers: Real Java processes (-Xms/-Xmx), live console, commands,
    players, actual RAM usage, uptime, available RAM checks, graceful
    shutdown when closing the application, optional automatic startup
    when MineHost launches.
-   Automatic Java Management: If a server is started (or installed:
    Forge, NeoForge, Quilt, Spigot) without the required Java version,
    MineHost automatically downloads it (Temurin).
    MINEHOST_IGNORE_SYSTEM_JAVA=1 forces MineHost to use only its own
    Java installations.
-   Java: Installation tab (JRE or JDK, Temurin/Adoptium), showing the
    Minecraft versions supported by each Java version:
    -   Java 8 → 1.16.5
    -   Java 16 → 1.17
    -   Java 17 → 1.18–1.20.4
    -   Java 21 → 1.20.5–1.21.11
    -   Java 25 → 26.1+

    Verified downloads (SHA-256), extraction through PowerShell on
    Windows, automatic selection of the correct version.
-   Playit.gg: You launch Playit yourself; MineHost detects the process,
    reads the agent key from playit.toml and displays tunnels and public
    addresses retrieved from the Playit API (never fabricated).
    One-click address copying. It can also download the official client
    or launch it like a regular application.
-   Modrinth & CurseForge Catalog: Search for mods, plugins, modpacks
    (and maps on CurseForge), filtered according to the selected server
    (Minecraft version + loader). Installation with required
    dependencies and checksum verification. A modpack creates a complete
    server (exact loader + mods + configuration). CurseForge requires a
    free API key (console.curseforge.com), stored encrypted. Mods whose
    authors prohibit third-party applications are listed with a link and
    are never bypassed.
-   Maps: Import from a .zip file, a folder, an HTTPS link or
    CurseForge; the previous world is automatically backed up.
-   Appearance: Custom colors, dark/OLED/light themes, fonts, corner
    radius, UI size, compact mode, glow effects and animations.
-   Java Management: Uninstallation (MineHost installations, remnants of
    interrupted installations, access to the Windows uninstaller).
-   Minecraft Settings: Written to server.properties.
-   File Management: File editor, plugin/mod installation, downloads,
    deletion and folder access.
-   Backups: Manual and automatic backups (configurable frequency and
    retention), backups on shutdown, restoration with an additional
    safety backup. Server duplication and deletion.
-   History: Server startup/shutdown/crash history, crash detection with
    the latest log lines and reports, in-app and system notifications.

User-Agent Contact Information

PaperMC requires a User-Agent containing contact information.

In src/main/download.ts, replace the URL in the UA constant with your
own.

Troubleshooting

-   Unexpected errors are written to minehost.log (Settings → “Open
    Error Log”).
-   No error will close the application: errors are displayed as
    notifications, and the interface automatically reloads if it
    crashes. Minecraft servers continue running during this time.
-   servers.json is backed up (.bak) every time it is written. An
    unreadable file is preserved and never overwritten.

Data Storage

All data is stored in Electron’s user data directory (Settings → “Open
Data Folder”):

    servers/
    backups/
    runtimes/ (Java)
    playit/
    servers.json
    settings.json
    history.json
