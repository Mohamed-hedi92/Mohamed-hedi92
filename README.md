<h1 align="center">
  <img src="assets/banner.svg" width="100%" alt="Mohamed Bouasida, Java-Backend-Entwickler">
</h1>

<div align="center">

Java-Backend-Entwickler aus Bonn mit über 3 Jahren Erfahrung in Projekten für den öffentlichen Sektor.

**Aktuell:** Weiterbildung im AI Software Engineering, voraussichtlich bis Januar 2027.

[🚀 Ausprobieren](#-direkt-ausprobieren) · [📂 Alle Projekte](#-alle-projekte) · [🧰 Technik](#-technik) · [💼 LinkedIn](https://linkedin.com/in/mohamed-bouasida)

</div>

## Ausgewählte Projekte

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/careerai-cv-analyzer"><img src="assets/careerai.svg" alt="CareerAI: Lebenslauf und Stellenanzeige abgleichen"></a><br>
      <a href="https://github.com/Mohamed-hedi92/careerai-cv-analyzer"><sub><b>CareerAI</b></sub></a>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/filmregal"><img src="assets/filmregal.svg" alt="Filmregal: Filme sammeln und suchen"></a><br>
      <a href="https://github.com/Mohamed-hedi92/filmregal"><sub><b>Filmregal</b></sub></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/chess-app"><img src="assets/chess.svg" alt="Schach gegen den Computer"></a><br>
      <a href="https://github.com/Mohamed-hedi92/chess-app"><sub><b>Schach</b></sub></a>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/hotel-projekt"><img src="assets/hotel.svg" alt="Royal Hotel: Zimmer online buchen"></a><br>
      <a href="https://github.com/Mohamed-hedi92/hotel-projekt"><sub><b>Royal Hotel</b></sub></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/lunch-break-organizer"><img src="assets/lunch-break.svg" alt="Mittag: Lunch-Break-Organizer für gemeinsame Mittagspausen"></a><br>
      <a href="https://github.com/Mohamed-hedi92/lunch-break-organizer"><sub><b>Lunch-Break-Organizer</b></sub></a>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="https://github.com/Mohamed-hedi92/tagwerk-todo-app"><img src="assets/tagwerk.svg" alt="Tagwerk: Todo-App mit eigener Liste pro Besucher"></a><br>
      <a href="https://github.com/Mohamed-hedi92/tagwerk-todo-app"><sub><b>Tagwerk</b></sub></a>
    </td>
  </tr>
</table>

## 🚀 Direkt ausprobieren

- **[♜ Schach live spielen](https://chess-app-ue6y.onrender.com/)**
- **[🏨 Hotel-Demo ansehen](https://royal-hotel-demo.onrender.com)**
- **[🎬 Filmregal ansehen](https://filmregal-demo.onrender.com/)**
- **[🥗 Mittagspause planen](https://mohamed-hedi92.github.io/lunch-break-organizer/)**
- **[✅ Aufgaben mit Tagwerk planen](https://tagwerk-demo.onrender.com/)**

Außer bei der Mittagspause kann der erste Aufruf etwas dauern, bis der Server wach ist.

Das Schachspiel läuft auch lokal mit Docker, ohne Datenbank und ohne API-Schlüssel:

```bash
git clone https://github.com/Mohamed-hedi92/chess-app.git
cd chess-app
docker build -t chess-app .
docker run --rm -p 8080:8080 chess-app
```

Danach <http://localhost:8080> öffnen und gegen den Computer spielen.

## 📂 Alle Projekte

### 🤖 KI-Anwendungen

*Sprachmodelle in einer Spring-Boot-Anwendung, mit festen Regeln rund um die KI.*

- [📄 CareerAI](https://github.com/Mohamed-hedi92/careerai-cv-analyzer) - Vergleicht einen Lebenslauf mit einer Stellenanzeige und schreibt ein Anschreiben aus dem bestätigten Profil. Den Score berechnet Java, nicht die KI. Entwickelt mit KI-Unterstützung (Claude Code).

### 🌐 Full-Stack

*Von der Datenbank bis zur Oberfläche.*

- [🎬 Filmregal](https://github.com/Mohamed-hedi92/filmregal) - Filmsammlung mit eigenem Regal pro Besucher: Filme anlegen, bearbeiten und suchen. Quarkus und MongoDB im Backend, React mit TypeScript im Frontend, Tests und Builds mit GitHub Actions. 2026 mit KI-Unterstützung (Claude Code) überarbeitet. [Live-Demo](https://filmregal-demo.onrender.com/)
- [🏨 Royal Hotel](https://github.com/Mohamed-hedi92/hotel-projekt) - Website für ein erfundenes Hotel mit Zimmerbuchung und Admin-Bereich. PHP 8 ohne Framework, MariaDB, PHPUnit und Docker. Das letzte freie Zimmer kann nicht doppelt gebucht werden. Lernprojekt von 2021, 2026 mit KI-Unterstützung (Claude Code) modernisiert. [Live-Demo](https://royal-hotel-demo.onrender.com)
- [✅ Tagwerk](https://github.com/Mohamed-hedi92/tagwerk-todo-app) - Todo-App mit eigener Liste pro Besucher. Spring Boot und JPA im Backend, React im Frontend. Aus der OpenAPI-Beschreibung wird das Java-Interface erzeugt. Tests mit JUnit, Jest und Playwright. 2025 bei meinem damaligen Arbeitgeber entstanden, aufbauend auf einem kleinen Java-Programm eines Kollegen. 2026 mit KI-Unterstützung (Claude Code) überarbeitet. [Live-Demo](https://tagwerk-demo.onrender.com/)

### 🎨 Frontend

*Oberfläche und Regeln sauber getrennt, ohne Server.*

- [🥗 Lunch-Break-Organizer](https://github.com/Mohamed-hedi92/lunch-break-organizer) - Findet für 100 erfundene Personen passende Mittagspausen: mit wem, wann und in welchem Restaurant. Berücksichtigt Termine, Homeoffice, Allergien, Budget und Öffnungszeiten. React 19 mit TypeScript, automatische Tests mit GitHub Actions. [Live-Demo](https://mohamed-hedi92.github.io/lunch-break-organizer/)

### ♟️ Spiele und Algorithmen

*Spielregeln und Suche in reinem Java.*

- [♜ Schach](https://github.com/Mohamed-hedi92/chess-app) - Mit Rochade, En passant und Bauernumwandlung. Der Computergegner sucht mit Negamax und Alpha-Beta-Schnitt. [Live spielen](https://chess-app-ue6y.onrender.com/)

## 🧰 Technik

| Bereich | Werkzeuge |
| --- | --- |
| **Backend** | Java, Spring Boot, REST, Maven, PHP |
| **Datenbanken** | PostgreSQL, Oracle SQL und PL/SQL, MySQL |
| **Tests** | JUnit, Mockito, Cucumber |
| **CI/CD** | GitHub Actions, GitLab CI, Jenkins, Docker, SonarQube |
| **Frontend** | React, TypeScript, JavaScript |

## 🎓 Zertifikate

- Oracle Certified Associate, Java SE 8 Programmer
- ISTQB Certified Tester, Foundation Level
- ITIL Foundation

## 📬 Kontakt

Ich freue mich über eine Nachricht auf [LinkedIn](https://linkedin.com/in/mohamed-bouasida).
