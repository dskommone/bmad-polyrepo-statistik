<!-- bmad:context -->
<!-- Verified 2026-12-06 against d06e3f4. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## bmad-polyrepo-statistik

Spring-Boot-Anwendung: nimmt Statistik-Events von RabbitMQ entgegen und schreibt sie in PostgreSQL. Java 21, Spring Boot 4, Maven. Noch kein Code im Repo. Dieses Repo ist ein Submodul von `bmad-polyrepo`; Planung liegt im Workspace unter `../_bmad-output/`.

## Running and verifying

- Vorgaben: Java 21, Spring Boot 4, Maven. Gegen `pom.xml` prüfen, sobald sie existiert.
- TODO nach dem ersten Code: Build- und Testbefehle eintragen und klären, ob `./mvnw` oder `mvn` gilt. Keine Befehle raten.

## Conventions that differ from defaults

- `../qlik/` liest direkt aus der PostgreSQL-Datenbank. Das Umbenennen oder Löschen von Tabellen und Spalten und das Ändern von Typen bricht die Qlik-App. Solche Schemaänderungen vorher im Repo `qlik` prüfen und gemeinsam planen.

<!-- /bmad:context -->
