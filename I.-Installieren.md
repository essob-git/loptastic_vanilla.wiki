# 🧭 Installation von **LopTastic**

Diese Anleitung beschreibt die Installation von **LopTastic** auf einem eigenen Webserver (Apache mit PHP).

---

## ⚙️ Voraussetzungen

- **Apache Webserver** (mit aktiviertem ES6-Support)  
- **PHP** – aktuelle Version (z. B. PHP 8.2 oder höher)  
- Schreibrechte im Verzeichnis `app/data/`

---

## 📦 Installation

1. **Projektdateien hochladen**

   Lade alle Dateien und Ordner des LopTastic-Projekts auf deinen Apache-Server.  
   Beispielziel:  /var/www/html/LopTastic/


2. **PHP aktivieren**

Stelle sicher, dass dein Apache PHP ausführt.  
Die Standardkonfiguration sollte eine Datei wie `index.php` automatisch erkennen.

3. **Konfigurationsdateien anpassen**

Im Ordner `app/data/` befinden sich Vorlagen-Dateien (Templates), die du aktivieren musst:

| Datei-Vorlage                | Ziel-Datei              | Beschreibung |
|------------------------------|-------------------------|---------------|
| `settings.template.json`     | `settings.json`         | Konfiguration (Systemeinstellungen) |
| `users.template.json`        | `users.json`            | Benutzerverwaltung / Login-Daten |

👉 Entferne jeweils das Suffix `.template` aus dem Dateinamen, sodass die finalen Dateien lauten:

app/data/settings.json
app/data/users.json



3.1. **settings.json**

Beispiel:

````json
{
  "registration_mode": "approval",
  "departments": [
     "Abteilung A",
     "Abteilung B"
      ],
  "password_policy": {
    "min_length": 10,
    "max_length": 128,
    "require_uppercase": false,
    "require_lowercase": false,
    "require_number": false,
    "require_special": false
  },
  "bot_protection": {
    "enabled": false,
    "min_form_fill_seconds": 3,
    "honeypot_field": "company_website"
  }
}
````

Erklärung:

**registration_mode** = open, approval, closed

**departments** = departments muss ein Array sein

**password_policy** Regelt die Vorgaben für Passwörter

**bot_protection** Sicherheitsfunktion für Login und Regist



3.2. ** Users.json

````json
[
    {
        "id": "adminadmin000001",
        "first_name": "System",
        "last_name": "Admin",
        "userid": "admin",
        "email": "admin@example.com",
        "role": "admin",
        "locked": false,
        "created_at": "2025-09-20T00:00:00Z",
        "updated_at": "2025-09-20T00:00:00Z",
        "last_login_at": "2026-03-01T22:12:07+01:00",
        "failed_login_attempts": 0,
        "locked_until": null,
        "password_hash": "$2y$10$89cENx\/soSa5sfM7bSH25utwkvvuIAbfcNZyDOwWWFBBeLb9kmmh6"
    }
]
````


4. **Dateiberechtigungen prüfen**

Stelle sicher, dass der Webserver Schreibrechte für folgende Dateien hat:


app/data/settings.json
app/data/users.json
app/data/auth.log


---

## 🔑 Standard-Zugangsdaten

| Benutzername | Passwort |
|---------------|-----------|
| `admin` | `123456` |

Nach dem ersten Login kannst (und solltest) du das Passwort im Bereich **Einstellungen → Benutzerverwaltung** ändern.

---

## 🚀 Start

Rufe im Browser deine Installation auf, z. B.:

http://localhost/LopTastic/


Wenn alles korrekt eingerichtet ist, erscheint der Login-Dialog von **LopTastic**.

---

## 🧾 Hinweise

- Alle Bibliotheken von Drittanbietern behalten ihre eigenen Lizenzen.  
- Dieses Projekt steht unter der **AGPL v3 -Lizenz**.  
- Für produktive Nutzung sollte der `app/data/`-Ordner gegen externen Zugriff geschützt werden (z. B. per `.htaccess`).

---



