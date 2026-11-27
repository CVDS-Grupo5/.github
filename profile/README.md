<div align="center">

# Organización Académica: CVDS Grupo 5
### Duoc UC — Escuela de Informática y Telecomunicaciones

![Asignatura](https://img.shields.io/badge/Asignatura-AUY1102_Ciclo_de_Vida_del_Software_I-002855?style=for-the-badge)
![Equipo](https://img.shields.io/badge/Equipo-Grupo_5-FFB800?style=for-the-badge)
![Enfoque](https://img.shields.io/badge/Prácticas-CI%2FCD_y_Seguridad-1E8449?style=for-the-badge)

</div>

---

> [!NOTE]
> Espacio oficial del **Grupo 5** para el desarrollo y documentación de las entregas prácticas de **Ciclo de Vida del Software I (`AUY1102`)**, integrando pruebas automatizadas, contenerización y controles continuos de calidad y seguridad.

---

## Integrantes y Roles Funcionales

| Integrante | Usuario GitHub | Rol Funcional en el Equipo |
| :--- | :--- | :--- |
| **Christian Reyes** | [`@ChRiStIaNo0O`](https://github.com/ChRiStIaNo0O) | Diseño del flujo de integración continua, contenerización multi-etapa en Docker, automatización de pruebas unitarias y documentación de arquitectura |
| **Danilo Romero G.** | [`@DMROMEROG`](https://github.com/DMROMEROG) | Integración de controles estáticos y de seguridad (SonarCloud, Snyk, GitHub Advanced Security y Docker Scout), reglas de bloqueo y remediación |

---

## Repositorios y Entregas del Grupo

| Entrega | Repositorio | Visibilidad | Alcance Técnico Principal |
| :--- | :--- | :---: | :--- |
| **Evaluación Parcial N° 2** | [`AUY1102-Pipeline`](https://github.com/CVDS-Grupo5/AUY1102-Pipeline) | Público | Pruebas unitarias con Jest e Istanbul, análisis estático con SonarCloud, auditoría de dependencias con Snyk y remediación inicial de vulnerabilidades |
| **Evaluación Parcial N° 3** | `AUY1102-EP3-Pipeline` | **Privado** | Flujo automatizado en GitHub Actions (`develop` y `main`), ejecución de pruebas dentro de contenedor `Dockerfile` multi-etapa endurecido, publicación condicionada en Docker Hub y compuertas de bloqueo |

---

## Controles de Calidad y Seguridad Integrados

| Área de Control | Herramientas Aplicadas | Resultado Verificado |
| :--- | :--- | :--- |
| **Contenerización y Registro** | `Docker` multi-etapa (`node:20-alpine`), `Docker Hub` y `Docker Scout` | Imagen endurecida sin gestores en ejecución y `0` CVEs críticos o altos |
| **Calidad Estática y Cobertura** | `SonarCloud` (sobre solicitudes hacia `main`) | Umbral de calidad aprobado: `87,88 %` de cobertura, `0,0 %` de duplicación y `0` incidencias nuevas |
| **Seguridad de Código y Dependencias** | `Snyk` (`snyk code test` y `snyk test --prod`) y `GitHub Advanced Security` (`CodeQL` y revisión de dependencias) | Bloqueo automático ante hallazgos altos o críticos y protección de secretos |

---

> [!IMPORTANT]
> Todos los secretos operativos (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SONAR_TOKEN`, `SNYK_TOKEN`) se gestionan exclusivamente de forma cifrada mediante GitHub Actions Secrets, manteniendo `AUY1102-EP3-Pipeline` en estado **Privado**.
