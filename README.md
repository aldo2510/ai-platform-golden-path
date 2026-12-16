# Golden Path de plataforma de IA — Plantilla de API de clientes

Este repositorio ofrece un **Golden Path** reutilizable para crear un microservicio REST con prácticas de ingeniería consistentes. Está diseñado para un laboratorio práctico de Platform Engineering y desarrollo asistido por IA: los desarrolladores parten de un servicio funcional, ejecutan controles repetibles de integración continua y análisis estático, usan instrucciones de GitHub Copilot específicas del repositorio y miden la experiencia con indicadores de experiencia del desarrollador (DevEx).

> **Estado y alcance:** es una plantilla educativa inicial, no una plataforma lista para producción. La API utiliza datos de ejemplo en memoria. Antes de usarla en producción, revisa los controles de seguridad, fija las acciones de GitHub a SHA completos de confirmación e incorpora responsables, reglas del repositorio, autenticación, persistencia, observabilidad y despliegue.

## ¿Qué incluye esta plantilla?

### 1. API REST de ejemplo

El servicio utiliza **Node.js 22 o superior, TypeScript en modo estricto y Express**.

| Endpoint | Propósito | Ejemplo de respuesta |
|---|---|---|
| `GET /health` | Consulta básica del estado de la aplicación | `{"status":"ok","service":"customer-api"}` |
| `GET /customers` | Devuelve dos clientes de ejemplo guardados en memoria | `{"data":[...]}` |
| Cualquier ruta desconocida | Devuelve una respuesta uniforme de recurso no encontrado | `{"error":{"code":"NOT_FOUND","message":"Resource not found"}}` |

Los datos son ilustrativos y se reinician cuando el proceso vuelve a iniciarse. No se incluyen base de datos, autenticación, autorización, escritura de datos mediante la API, limitación de solicitudes ni comprobaciones de disponibilidad listas para producción.

### 2. Controles de calidad automatizados

- **Vitest** ejecuta las pruebas automatizadas.
- **Supertest** prueba los endpoints HTTP sin necesidad de iniciar un servidor por separado.
- Las pruebas cubren el endpoint de salud, la lista de clientes y las rutas desconocidas.
- **TypeScript** compila la aplicación con verificaciones estrictas.

Comandos útiles:

```bash
npm install        # instalar dependencias
npm test           # ejecutar las pruebas una vez
npm run test:watch # ejecutar las pruebas en modo de observación
npm run build      # compilar TypeScript en dist/
npm start          # iniciar el servicio compilado
npm run dev        # iniciar el entorno de desarrollo con recarga
```

### 3. Integración continua con GitHub Actions

Flujo de trabajo: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

Se ejecuta al enviar cambios a `main`, al abrir o actualizar solicitudes de cambios (*pull requests*) y de forma manual. Prepara el repositorio, configura Node.js 22, instala dependencias, ejecuta pruebas y compila la aplicación. El flujo utiliza permisos de solo lectura para el repositorio y cancela ejecuciones redundantes de la misma referencia.

### 4. Análisis estático con CodeQL

Flujo de trabajo: [`.github/workflows/codeql.yml`](.github/workflows/codeql.yml)

Analiza JavaScript y TypeScript al enviar cambios a `main`, en solicitudes de cambios, semanalmente y de forma manual. La disponibilidad y los resultados dependen de la configuración del repositorio, los permisos y las políticas del plan o de la organización de GitHub. Un análisis correcto es una señal de seguridad, no una garantía de que la aplicación sea segura.

### 5. Guía para el desarrollo asistido por IA

Archivo: [`.github/copilot-instructions.md`](.github/copilot-instructions.md)

Incluye pautas para GitHub Copilot y otras herramientas de programación asistida por IA: mantener TypeScript en modo estricto y un diseño modular; añadir pruebas cuando cambie el comportamiento; mantener las pruebas y la compilación funcionando; proteger secretos y datos personales; explicar decisiones sensibles para la seguridad; actualizar la documentación e informar con precisión qué validaciones se realizaron. Estas pautas orientan a la IA, pero no reemplazan los controles automatizados ni la revisión humana.

### 6. Plantillas para solicitudes de cambios e incidencias

- [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) pide documentar los cambios, las validaciones, los riesgos, la puesta en marcha y las tareas pendientes.
- [`.github/ISSUE_TEMPLATE/feature_request.md`](.github/ISSUE_TEMPLATE/feature_request.md) recoge el problema, el resultado esperado, los criterios de aceptación y las consideraciones de seguridad y operación.

### 7. Arquitectura y configuración

- [`docs/architecture.md`](docs/architecture.md) describe los componentes, el flujo de solicitudes y las limitaciones operativas.
- [`tsconfig.json`](tsconfig.json) define la compilación estricta de TypeScript y el directorio de salida.
- [`.env.example`](.env.example) documenta la variable configurable `PORT` sin incluir secretos reales.
- [`.gitignore`](.gitignore) excluye de Git las dependencias, los archivos compilados, los informes de cobertura y los archivos de entorno.

### 8. Indicadores de experiencia del desarrollador (DevEx)

Definiciones y guía de medición: [`docs/metrics.md`](docs/metrics.md). Archivos CSV para registrar resultados: [`metrics/metrics.csv`](metrics/metrics.csv) y [`metrics/metrics-data-dictionary.csv`](metrics/metrics-data-dictionary.csv).

| Indicador | Definición | Objetivo inicial sugerido para el piloto |
|---|---|---:|
| Tiempo para crear un servicio | Desde la solicitud hasta tener el repositorio y el código inicial listos | Mediana ≤ 15 min |
| Tiempo hasta la primera integración continua exitosa | Desde la creación del repositorio hasta la primera ejecución exitosa de CI después del primer envío de código | Mediana ≤ 10 min después del primer envío |
| Cumplimiento de estándares del Golden Path | Controles obligatorios aprobados / total de controles obligatorios × 100 | ≥ 90 % en el piloto; 100 % de controles obligatorios antes de producción |
| Calidad en el primer intento | Servicios cuyas pruebas y compilación pasan en la primera ejecución de CI / servicios creados × 100 | ≥ 80 % en el piloto |
| Adopción del Golden Path | Servicios nuevos elegibles creados desde la plantilla / total de servicios nuevos elegibles × 100 | ≥ 70 % cuando se estabilice el despliegue |

**Estos objetivos son hipótesis para un piloto educativo; no son resultados medidos ni referencias universales del sector.** Establece una línea base con el proceso manual actual, compara ejecuciones equivalentes, registra los intentos fallidos e informa el tamaño de la muestra y la mediana o el percentil 90 cuando sea posible. Los CSV sirven para registrar mediciones; no recopilan indicadores automáticamente.

## Estructura del repositorio

```text
.
├── .github/
│   ├── copilot-instructions.md       # pautas para la asistencia de IA
│   ├── PULL_REQUEST_TEMPLATE.md      # lista de verificación de cambios
│   ├── ISSUE_TEMPLATE/feature_request.md
│   └── workflows/
│       ├── ci.yml                    # pruebas y compilación
│       └── codeql.yml                # análisis estático de seguridad
├── docs/
│   ├── architecture.md               # arquitectura y limitaciones
│   └── metrics.md                    # definición y método de medición de indicadores
├── metrics/
│   ├── metrics.csv                   # hoja de registro de mediciones
│   └── metrics-data-dictionary.csv   # definición de campos del CSV
├── src/
│   ├── app.ts                        # aplicación Express y rutas
│   └── server.ts                     # punto de entrada del proceso
├── tests/app.test.ts                 # pruebas HTTP
├── .env.example                      # configuración de ejemplo
├── .gitignore
├── package.json                      # scripts y dependencias
├── tsconfig.json                     # configuración de TypeScript
└── README.md
```

## Ejecutar el Golden Path en local

### Requisitos previos

- Node.js 22 o superior y npm
- Git
- Opcional: VS Code y GitHub Copilot

### Instalar y validar

```bash
git clone https://github.com/aldo2510/ai-platform-golden-path.git
cd ai-platform-golden-path
npm install
npm test
npm run build
npm start
```

Por defecto, la API escucha en el puerto `3000`. Prueba los endpoints desde otra terminal:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/customers
```

Para desarrollar con recarga automática, ejecuta `npm run dev`. Puedes cambiar el puerto con `PORT=3001 npm run dev`.

## Usar este repositorio como plantilla de GitHub

1. Abre **Settings** (Configuración) del repositorio.
2. Activa **Template repository** (Repositorio de plantilla).
3. Para crear un servicio, pulsa **Use this template** (Usar esta plantilla) y crea un repositorio nuevo.
4. Actualiza el nombre del servicio, las rutas de la API, los responsables, la documentación y las pruebas.
5. Configura la protección de ramas o las reglas de la organización para exigir solicitudes de cambios, revisiones y controles de CI exitosos.
6. Verifica los permisos de GitHub Actions y la disponibilidad de CodeQL según las políticas de tu organización.
7. Añade los controles de seguridad, observabilidad, despliegue y ejecución necesarios para producción.

## Ejercicio de laboratorio sugerido

1. Ejecuta la API localmente y corre las pruebas y la compilación.
2. Crea un repositorio a partir de la plantilla.
3. Añade un endpoint y sus pruebas, usando las instrucciones de Copilot como guía.
4. Abre una solicitud de cambios y revisa la lista de verificación y el resultado de CI.
5. Inspecciona CodeQL y debate qué detecta y qué no puede garantizar.
6. Mide la creación manual de un servicio y la creación mediante la plantilla usando los archivos CSV.
7. Compara los cinco indicadores de DevEx y presenta los resultados, indicando el tamaño de la muestra y sus limitaciones.

## Limitaciones conocidas y lista de preparación para producción

Esta plantilla se mantiene intencionalmente sencilla. Antes de usarla en producción, considera añadir persistencia y validación de datos; autenticación, autorización, limitación de solicitudes y modelado de amenazas; registros estructurados, métricas, trazas, comprobaciones de salud y alertas; análisis de dependencias, secretos, contenedores e infraestructura; acciones de GitHub fijadas a SHA completos y controles de cadena de suministro; protección de ramas, CODEOWNERS, revisiones y privilegios mínimos; entornos de despliegue, aprobaciones, reversión y estrategia de liberación; además de manuales operativos, objetivos de nivel de servicio (SLO) y responsables del servicio.

Que la compilación, las pruebas o el análisis de CodeQL finalicen correctamente no certifica por sí solo que el servicio esté listo para producción.

## Licencia

Esta plantilla no incluye una licencia. Añade la licencia aprobada para tu proyecto antes de redistribuirla.
