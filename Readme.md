# EXAM SEATING / ARRANGEMENT API

<p align="center"><strong>STRUCTURED INPUT. SEATING LOGIC. GENERATED OUTPUT.</strong></p>
<p align="center"><code>JAVA</code> · <code>SPRING BOOT</code> · <code>MAVEN</code> · <code>PDF / EXCEL</code></p>

A Java backend project for generating examination seating arrangements from student and room data. It belongs to a wider project set that includes a [React frontend](https://github.com/01neelesh/Seat-Chart-Generator-) and a [Java seating application](https://github.com/01neelesh/Exam-Seating-Arrangement-).

## Project scope

The project is intended to accept student and room information, apply an allocation strategy, and produce a seating-plan document. The repository description references CSV/XLSX inputs and PDF output. Check the current controller and service implementations for the exact endpoint paths and accepted file formats.

## Related repositories

- [Seat Chart Generator — frontend](https://github.com/01neelesh/Seat-Chart-Generator-)
- [Exam Seating Arrangement — Java application](https://github.com/01neelesh/Exam-Seating-Arrangement-)

## Technology

- Java 17 (as specified in the existing project documentation)
- Spring Boot
- Maven
- Apache POI / iText are listed in the existing project documentation for spreadsheet/PDF handling; verify the current dependency configuration before relying on a specific feature.
- MySQL is mentioned in the existing documentation; configure only if required by the current application profile.

## Run locally

**Prerequisites:** JDK 17+ and Maven.

```bash
git clone https://github.com/01neelesh/Exam-Seating-Arrangement-api.git
cd Exam-Seating-Arrangement-api
mvn clean install
mvn spring-boot:run
```

The existing documentation uses port `8080`; confirm the active value in the Spring Boot configuration. Once started, inspect the API routes or OpenAPI configuration (if enabled) for the current endpoints.

## Build a JAR

```bash
mvn clean package
```

The packaged artifact is normally written under `target/`.

## Engineering notes

- Validate uploaded file type, size, and required columns before processing.
- Keep allocation rules separate from controller and PDF-rendering code.
- Make the generated seating plan reproducible for the same input and configuration.
- Add tests for capacity constraints, duplicate student identifiers, and incomplete room matrices.
- Document API request/response examples once the endpoints are confirmed.

---

Part of an evolving exam-administration toolset.