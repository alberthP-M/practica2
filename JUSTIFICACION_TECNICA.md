# Justificación Técnica — Pipeline CI/CD DevSecOps

**Proyecto:** Práctica 2 — Sistema de Gestión Académica  
**Arquitectura:** Microservicios (Frontend React · users-service · academic-service · api-gateway)  
**Pipeline:** GitHub Actions (`.github/workflows/devesecops-python.yml`)  
**Fecha:** Febrero 2026

---

## 1. Visión general del sistema

El sistema está compuesto por cuatro componentes desplegados como contenedores Docker y orquestables mediante Kubernetes:

| Componente | Tecnología | Puerto |
|---|---|---|
| `frontend` | React + Vite, servido por Nginx (Alpine) | 80 / 5173 |
| `api-gateway` | Node.js + Express | 3000 |
| `users-service` | Node.js + Express + bcrypt + JWT | 3001 |
| `academic-service` | Node.js + Express + JWT | 3002 |

El flujo de autenticación es: el frontend envía credenciales al `users-service` a través del `api-gateway`, recibe un JWT y lo reenvía en cada petición posterior al `academic-service`. Este diseño eleva la superficie de ataque en aspectos críticos: manejo de secretos, validación de inputs y exposición de tokens, razón por la cual cada etapa del pipeline tiene una justificación de seguridad específica.

---

## 2. Etapas del pipeline y justificación técnica

### 2.1 Instalación reproducible

**Herramientas:** `npm ci` (Node.js) · `pip install -r requirements.txt` (Python)  
**Fase DevSecOps:** Plan / Code  
**Riesgo que mitiga:** Inconsistencias de dependencias entre entornos (desarrollo, CI, producción) que pueden introducir versiones vulnerables sin que el equipo lo advierta.

`npm ci` a diferencia de `npm install` lee exclusivamente el `package-lock.json` e instala las versiones exactas declaradas, bloqueando actualizaciones implícitas. Esto garantiza que una versión de librería aprobada en revisión sea exactamente la que se ejecuta en producción. Sin instalación reproducible, un atacante podría envenenar el registro de paquetes (*dependency confusion*) y una versión superior maliciosa se instalaría silenciosamente.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Un sistema funcional no implica que sus dependencias sean reproducibles. Sin este control, el mismo código puede comportarse diferente en distintos entornos, haciendo inútil cualquier análisis de seguridad efectuado en CI.

---

### 2.2 Análisis de calidad de código — ESLint

**Herramienta:** ESLint v9 (`eslint.config.js`, plugins `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`)  
**Fase DevSecOps:** Code  
**Riesgo que mitiga:** Errores lógicos, uso inseguro de hooks de React, código muerto y malas prácticas que pueden derivar en comportamientos inesperados en el frontend.

El frontend maneja tokens JWT en memoria y realiza peticiones autenticadas mediante Axios. Un hook mal implementado podría filtrar el token en un re-render involuntario o enviar peticiones sin autenticación. ESLint detecta estos patrones antes de que el código llegue a revisión.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** La calidad del código se degrada con el tiempo. El análisis estático de estilo actúa como una barrera continua que impide que deuda técnica acumulada abra vectores de ataque futuros.

---

### 2.3 Testing automático — Jest + Cypress

**Herramientas:** Jest v30 (unitario/integración, todos los servicios) · Cypress v15 (E2E, frontend)  
**Fase DevSecOps:** Code / Build  
**Riesgo que mitiga:** Regresiones funcionales y rotura del flujo de autenticación o de consulta de cursos que podrían exponer endpoints sin las validaciones correspondientes.

Cada servicio dispone de su directorio `__tests__/` con pruebas de salud (`health.test.js`). El pipeline se detiene ante cualquier fallo, evitando que código roto avance a las siguientes etapas de seguridad. Cypress valida el flujo completo de login desde el navegador, verificando que el JWT se transmite correctamente y que rutas protegidas no son accesibles sin autenticación.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Los tests validan el contrato entre componentes. Si una refactorización silenciosa elimina la verificación del JWT en el `api-gateway`, solo los tests automatizados lo detectarán antes de producción.

---

### 2.4 Seguridad del código — SAST con Semgrep

**Herramienta:** Semgrep (reglas propias en `backend/semgrep-rules/` + `--config=auto`)  
**Fase DevSecOps:** Code / Verify  
**Riesgo que mitiga:** Vulnerabilidades introducidas por el desarrollador: secretos hardcodeados, uso de `eval()` e inputs de usuario no validados.

Se implementaron tres reglas personalizadas:

| Regla | Archivo | Vulnerabilidad detectada | Severidad |
|---|---|---|---|
| `hardcoded-secret` | `hardcoded-secret.yaml` | Contraseñas, tokens o API keys escritas literalmente en el código fuente | ERROR |
| `no-eval-usage` | `no-eval.yaml` | Uso de `eval()`, que permite ejecución de código arbitrario (RCE) | ERROR |
| `unvalidated-user-input` | `unvalidated-input.yaml` | Acceso directo a `req.body`, `req.query` o `req.params` sin validación (SQLi, XSS, NoSQLi) | ERROR |

Estas reglas son especialmente relevantes dado que `users-service` y `academic-service` reciben inputs del usuario y generan/verifican JWTs. Un secreto hardcodeado en el código de firma del token comprometería toda la capa de autenticación.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Una auditoría manual no es escalable ni repetible. Semgrep analiza el 100% del código en cada commit en segundos, algo imposible de lograr con revisión humana.

---

### 2.5 Seguridad de dependencias — SCA

**Herramientas:** `pip-audit` (Python) · `npm audit` (Node.js)  
**Fase DevSecOps:** Code / Build  
**Riesgo que mitiga:** Vulnerabilidades conocidas (CVEs) en librerías de terceros utilizadas por los servicios.

Los servicios Node.js usan librerías con historial de CVEs relevantes:

- **`jsonwebtoken`**: CVEs históricos relacionados con verificación incorrecta de firma (p. ej. CVE-2022-23529). Un fallo aquí permite falsificar tokens y saltarse toda la autenticación.
- **`express`**: vulnerabilidades de denegación de servicio en versiones no parcheadas.
- **`axios`** (frontend + api-gateway): CVEs de SSRF en versiones antiguas.

`pip-audit` escanea el entorno Python contra la base de datos de vulnerabilidades de PyPI/OSV. El pipeline falla ante cualquier CVE crítico, impidiendo el despliegue de código con dependencias inseguras conocidas.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Las vulnerabilidades en dependencias aparecen retrospectivamente: una librería segura hoy puede tener un CVE publicado mañana. El SCA automatizado en cada ejecución del pipeline garantiza que estas vulnerabilidades se detecten antes de llegar a producción.

---

### 2.6 Build de contenedores — Docker multi-stage

**Herramienta:** Docker (multi-stage build para frontend, single-stage `node:20-alpine` para backend)  
**Fase DevSecOps:** Build  
**Riesgo que mitiga:** Imágenes sobredimensionadas que incluyen herramientas de desarrollo, cachés de npm o código fuente innecesario que amplían la superficie de ataque.

El `Dockerfile` del frontend utiliza una construcción en dos etapas:
1. **Build stage** (`node:20-alpine`): compila los assets estáticos con Vite.
2. **Serve stage** (`nginx:alpine`): sirve únicamente los archivos compilados.

Esto garantiza que el contenedor final no contiene Node.js, npm ni el código fuente React, reduciendo drásticamente los binarios disponibles para un atacante que comprometa el contenedor. Los servicios de backend usan `node:20-alpine`, la variante mínima de la imagen oficial con menor número de paquetes del sistema operativo.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Un contenedor funcional no es necesariamente seguro. Las imágenes base completas (`node:20`) incluyen cientos de paquetes adicionales, muchos con vulnerabilidades conocidas, que no aportan valor funcional pero sí superficie de ataque.

---

### 2.7 Seguridad de contenedores — Trivy

**Herramienta:** Trivy (escáner de imágenes Docker)  
**Fase DevSecOps:** Build / Release  
**Riesgo que mitiga:** Vulnerabilidades a nivel de sistema operativo y librerías del sistema dentro de la imagen Docker, invisibles para el análisis de código fuente.

Trivy analiza la imagen Docker construida y detecta CVEs en:
- Paquetes del sistema operativo Alpine Linux.
- Binarios incluidos en la imagen base (`node`, `npm`, `nginx`).
- Librerías de Node.js instaladas en la imagen (complementando `npm audit`).

A diferencia del SCA de código fuente, Trivy opera sobre el artefacto final desplegable, capturando vulnerabilidades que solo existen en la imagen compilada y no en el `package.json`.

**Por qué es necesaria incluso cuando el sistema ya es funcional:** Los CVEs del sistema operativo no aparecen en el código fuente ni en las dependencias npm. Sin este escaneo, una imagen basada en `alpine:3.18` con una vulnerabilidad de kernel pasaría todos los controles anteriores sin ser detectada.

---

## 3. Arquitectura DevSecOps — Resumen de la cadena de seguridad

```
Commit / Pull Request
        │
        ▼
┌─────────────────────────────┐
│  1. Instalación reproducible │ ← npm ci / pip install  (bloquea dependency confusion)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  2. Calidad de código        │ ← ESLint              (errores lógicos, hooks inseguros)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  3. Tests automáticos        │ ← Jest + Cypress       (regresiones, flujo de auth)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  4. SAST                     │ ← Semgrep             (RCE, secretos, inputs sin validar)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  5. SCA                      │ ← pip-audit/npm audit  (CVEs en dependencias)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  6. Build Docker             │ ← Multi-stage build    (superficie de ataque mínima)
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│  7. Escaneo de imagen        │ ← Trivy                (CVEs en OS y binarios)
└─────────────────────────────┘
        │
        ▼
   Deploy (K8s / Docker Compose)
```

Cada etapa actúa como una compuerta de calidad (*quality gate*): si falla, el pipeline se detiene y el artefacto no avanza al siguiente estadio. Esto implementa el principio **"shift-left security"**: los problemas de seguridad se detectan lo más cerca posible del momento en que se introducen, cuando su coste de corrección es mínimo.

---

## 4. Relación etapa ↔ fase ↔ riesgo mitigado

| # | Etapa | Herramienta | Fase DevSecOps | Riesgo mitigado |
|---|---|---|---|---|
| 1 | Instalación reproducible | `npm ci`, `pip install -r` | Plan / Code | Dependency confusion, versiones inesperadas |
| 2 | Calidad de código | ESLint v9 | Code | Bugs lógicos, hooks inseguros en React |
| 3 | Testing automático | Jest v30 + Cypress v15 | Code / Build | Regresiones, bypass de autenticación |
| 4 | SAST | Semgrep + reglas custom | Code / Verify | RCE via eval, secretos hardcodeados, inyección |
| 5 | SCA | pip-audit + npm audit | Build | CVEs en librerías (jsonwebtoken, axios, express) |
| 6 | Build de contenedores | Docker multi-stage | Build | Superficie de ataque, exposición de código fuente |
| 7 | Escaneo de imagen | Trivy | Build / Release | CVEs en OS Alpine, nginx y binarios del sistema |

---

## 5. Conclusión

La seguridad de un sistema no se puede verificar como un paso final: debe estar integrada en cada commit. Este pipeline implementa una cadena de controles de distintas naturalezas (estilo, funcionalidad, análisis estático, análisis de dependencias y análisis de artefactos) que se complementan entre sí porque cada herramienta cubre un espacio de riesgo diferente.

Un sistema funcional sin pipeline DevSecOps puede ser comprometido por un CVE publicado en una dependencia, un secreto accidentalmente commiteado o una imagen base desactualizada. El pipeline implementado en este proyecto convierte la seguridad en un proceso continuo, auditable y automatizado, alineado con las prácticas recomendadas de la industria (OWASP CI/CD Security Risks, NIST SSDF).
