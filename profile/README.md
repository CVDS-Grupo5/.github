# Organización Académica: CVDS Grupo 5
### Duoc UC — Escuela de Informática y Telecomunicaciones
### Asignatura: Ciclo de Vida del Software I (AUY1102)

---

## Integrantes del Equipo (Grupo 5)

| Nombre del Estudiante | Usuario GitHub | Rol Funcional en el Proyecto |
| :--- | :--- | :--- |
| **Christian Reyes** | [\@ChRiStIaNo0O\](https://github.com/ChRiStIaNo0O) | Diseño de pipeline CI/CD, contenerización Docker y pruebas automatizadas |
| **Danilo Romero G.** | [\@DMROMEROG\](https://github.com/DMROMEROG) | Integración de análisis estático, seguridad de dependencias y contenedores |

---

## Propósito y Entregas de la Organización

Esta organización agrupa las entregas prácticas y evidencias técnicas del **Grupo 5** en la asignatura **Ciclo de Vida del Software I (AUY1102)**:

1. **Evaluación Parcial N° 2 — Pruebas Unitarias y Análisis de Seguridad II:** instrumentación con Jest e Istanbul, análisis estático con SonarCloud, auditoría de dependencias con Snyk y pm audit\, y remediación de vulnerabilidades.
2. **Evaluación Parcial N° 3 — Aseguramiento de la Calidad con GitHub y GitHub Actions:** automatización integral mediante \Dockerfile\ multi-etapa (ode:20-alpine\), ejecución de pruebas unitarias dentro del contenedor, publicación condicionada en Docker Hub y compuertas de bloqueo con SonarCloud, Snyk, GitHub Advanced Security (\CodeQL\ y revisión de dependencias) y Docker Scout sobre eventos \push\ a \develop\ y \pull_request\ hacia \main\.

---

## Repositorios y Entregas del Grupo

* **[\AUY1102-Pipeline\](https://github.com/CVDS-Grupo5/AUY1102-Pipeline):** repositorio correspondiente a la Evaluación Parcial N° 2 (código fuente TypeScript, pruebas unitarias Jest, script de cobertura y remediaciones iniciales).
* **\AUY1102-EP3-Pipeline\ (repositorio privado de evaluación):** repositorio de la Evaluación Parcial N° 3 con pipeline CI/CD completo en GitHub Actions, contenerización multi-etapa, endurecimiento de imagen productiva y compuertas de bloqueo ante fallos críticos de calidad o seguridad.

---

## Herramientas Integradas en el Ciclo de Vida

* **Docker y Docker Scout:** construcción multi-etapa, pruebas unitarias en contenedor y bloqueo por vulnerabilidades CVE críticas o altas.
* **SonarCloud:** análisis estático continuo y verificación de *Quality Gate* sobre Pull Requests hacia \main\.
* **Snyk (Code y Open Source):** análisis estático de código fuente y dependencias productivas con umbral de bloqueo alto/crítico.
* **GitHub Advanced Security:** revisión de dependencias en Pull Requests, análisis semántico con \CodeQL\ y alertas de seguridad.
