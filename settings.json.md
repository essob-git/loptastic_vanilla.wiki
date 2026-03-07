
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
