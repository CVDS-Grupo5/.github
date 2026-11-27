# Organización Académica: CVDS Grupo 5

**Duoc UC — Escuela de Informática y Telecomunicaciones**  
**Asignatura:** Ciclo de Vida del Software I (`AUY1102`)

---

## Integrantes del Equipo y Roles Funcionales

| Integrante | Usuario GitHub | Rol Funcional en el Equipo |
| :--- | :--- | :--- |
| **Christian Reyes** | [@ChRiStIaNo0O](https://github.com/ChRiStIaNo0O) | Diseño del flujo de integración continua, contenerización multi-etapa en Docker, automatización de pruebas unitarias y documentación de arquitectura |
| **Danilo Romero G.** | [@DMROMEROG](https://github.com/DMROMEROG) | Integración de controles estáticos y de seguridad (SonarCloud, Snyk, GitHub Advanced Security y Docker Scout), reglas de bloqueo y remediación |

---

## Entregas y Repositorios del Grupo

| Proyecto | Visibilidad | Alcance Técnico Principal |
| :--- | :--- | :--- |
| [AUY1102-Pipeline](https://github.com/CVDS-Grupo5/AUY1102-Pipeline) | Público | Evaluación Parcial N° 2: pruebas unitarias con Jest e Istanbul, análisis estático con SonarCloud, auditoría de dependencias con Snyk y remediación inicial de código |
| `AUY1102-EP3-Pipeline` | **Privado** | Evaluación Parcial N° 3: flujo automatizado en GitHub Actions (`develop` y `main`), ejecución de pruebas dentro de contenedor `Dockerfile` multi-etapa endurecido, publicación condicionada en Docker Hub y bloqueo ante hallazgos críticos |

---

## Tecnologías y Controles de Calidad Aplicados

- **Contenerización y Registro:** `Docker` multi-etapa (`node:20-alpine` con usuario sin privilegios `node`), `Docker Hub` y `Docker Scout` (bloqueo ante vulnerabilidades críticas o altas).
- **Calidad Estática y Cobertura:** `SonarCloud` sobre solicitudes de cambio hacia `main` con verificación de umbral de calidad (`87,88 %` de cobertura, `0,0 %` de duplicación y `0` incidencias nuevas).
- **Seguridad de Código y Dependencias:** `Snyk` (`snyk code test` y `snyk test --prod`) y `GitHub Advanced Security` (revisión de dependencias, análisis semántico `CodeQL` y alertas de seguridad).
- **Gobernanza y Privacidad:** almacenamiento cifrado de credenciales en secretos de GitHub Actions y resguardo privado del repositorio de entrega.
