# evisio-social-medien

Durchgangsstation für Instagram-Posts der e.viSio (seit 28.12.2026).

Instagram holt Bilder und Videos nur von öffentlichen Adressen. Der Ablauf `instagram.yml` im privaten Repo `evisio-brand` legt die Medien eines freigegebenen Posts **nur für die Dauer der Veröffentlichung** hier ab und löscht sie gleich danach wieder. Hier liegen nur Bilder, die ohnehin gleich auf Instagram öffentlich sind.

- Keine Kundendaten, keine Zugangsdaten, keine anderen Dateien in diesem Repo.
- Muss **öffentlich** bleiben, sonst kann Instagram die Bilder nicht abholen.
- Zugriff zum Schreiben nur über einen eigenen Fine-grained-Token (Secret `IG_MEDIEN_TOKEN` in `evisio-brand`).
- Ablauf und Einrichtung: `evisio-brand/social/README.md`.
