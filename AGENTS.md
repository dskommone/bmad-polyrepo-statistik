<!-- bmad:context -->
<!-- Verified 2026-12-06 against 8623566. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## bmad-polyrepo-statistik

Spring-Boot-Anwendung: nimmt Statistik-Events von RabbitMQ entgegen und schreibt sie in PostgreSQL. Java 21, Spring Boot 4, Maven. Noch kein Code im Repo. Dieses Repo ist ein Submodul von `bmad-polyrepo`; Planung liegt im Workspace unter `../_bmad-output/`.

## Policy

- Spring Data JDBC, nie JPA oder Hibernate.
- Das Schema ändert sich nur durch Liquibase-Changelogs im YAML-Format, nie durch manuelles DDL. Das Haupt-Changelog heißt `src/main/resources/db/changelog/db.changelog-master.yaml`.
- Ein Event, das sich nicht verarbeiten lässt, geht in die Dead-Letter-Queue. Nie verwerfen und nie endlos wiederholen.

## Where things are

- Architekturentscheidungen AD-1 bis AD-6: `../_bmad-output/initiative-statistik-qlik/arch-spine-statistik-qlik/arch-spine-statistik-qlik.md`. Vor Änderungen an Schema, Paketstruktur oder Messaging lesen.

## Running and verifying

- Vorgaben: Java 21, Spring Boot 4, Maven. Gegen `pom.xml` prüfen, sobald sie existiert.
- TODO nach dem ersten Code: Build- und Testbefehle eintragen und klären, ob `./mvnw` oder `mvn` gilt. Keine Befehle raten.
- TODO nach dem ersten Code: ArchUnit-Test mit `jmolecules-archunit` anlegen, der die Ringe Domain, Application und Infrastructure prüft.

## Conventions that differ from defaults

- `statistik.domain` importiert nichts aus `statistik.application`, `statistik.infrastructure` oder RabbitMQ. `statistik.application` hat pro Use Case einen Application Service. `statistik.infrastructure.event` ruft nur Application Services auf, nie die Domäne direkt.
- Die Repository-Schnittstelle liegt in `statistik.domain`, die Spring-Data-JDBC-Umsetzung in `statistik.infrastructure.persistence`.
- Der Tabellenname ist der Klassenname der Entity, klein geschrieben und deutsch. Ein zusammengesetztes Nomen bleibt ein Wort: `Statistikereignis` wird `statistikereignis`. Kein `@Table` mit abweichendem Namen. Die Namensstrategie so einstellen, dass keine Anführungszeichen nötig sind, sonst müsste Qlik groß schreiben.
- Zeitstempel sind `timestamptz`.
- `../qlik/` liest direkt aus der PostgreSQL-Datenbank. Das Umbenennen oder Löschen von Tabellen und Spalten und das Ändern von Typen bricht die Qlik-App. Solche Schemaänderungen vorher im Repo `qlik` prüfen und gemeinsam planen.

<!-- /bmad:context -->
