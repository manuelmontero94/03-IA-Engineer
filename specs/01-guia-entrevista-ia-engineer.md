# SPEC 01 — Guía de preparación para entrevista de IA Engineer

> **Status:** Implementada
> **Depends on:** ninguno
> **Date:** 2026-12-23
> **Objective:** Crear una guía HTML en español que explique y haga practicar los conceptos del puesto de IA Engineer, y los una en un proyecto final.

## Por qué existe este spec

La entrevista es en cerca de una semana. El puesto pide Python sólido y el usuario viene de TypeScript, así que la guía debe cubrir esa brecha sin asumir bases.

## Alcance

**Incluye:**

- Un archivo `guia/index.html`, con CSS mínimo integrado, índice con enlaces y sin dependencias externas.
- 13 módulos con la misma estructura (ver "Modelo de datos").
- Un proyecto final guiado: plataforma de tickets de soporte.
- Un plan de estudio de 7 días que da prioridad a los 6 temas principales.
- Una sección de entrevista: preguntas frecuentes, cómo resolver problemas en voz alta y cómo usar IA durante la prueba. Indica que hay que preguntar antes si la IA está permitida.
- Un glosario y una tabla que relaciona cada requisito del puesto con su módulo.

**Módulos** (★ = tema principal del puesto):

| # | Módulo | Práctica |
| --- | --- | --- |
| 1 | Python para quien viene de TypeScript | Limpiar una lista de tickets con funciones, tipos, entorno virtual y `pytest` |
| 2 | Machine learning: clasificación, anomalías, recomendación y métricas; cuándo usar scikit-learn, PyTorch o TensorFlow | Entrenar y evaluar un clasificador de tickets con scikit-learn |
| 3 | APIs REST y modelos como servicio | Exponer el clasificador con FastAPI y consumirlo desde TypeScript |
| 4 | Docker y nociones de Kubernetes | Instalar Docker y ejecutar la API en un contenedor |
| 5 | SQL y NoSQL | Modelar tickets en PostgreSQL y MongoDB, y comparar consultas |
| 6 | ★ LLMs, embeddings y RAG | Buscar tickets similares con embeddings locales |
| 7 | ★ Funciones de IA en producción: evaluación, fallback, costo, latencia y prompt injection | Agregar validación, timeout y fallback a una respuesta de LLM simulada |
| 8 | ★ MLOps: ciclo de vida, versionado, monitoreo y drift | Registrar y comparar dos versiones del modelo con MLflow |
| 9 | ★ ETL, data warehouses, Databricks y BI | Crear tablas bronze, silver y gold en Databricks Free Edition |
| 10 | ★ Plataformas analíticas y de datos intensivos: OLTP y OLAP, particiones, batch y streaming | Comparar una consulta analítica sobre CSV y sobre Parquet |
| 11 | ★ Microservicios | Conectar la API en Node con el servicio de ML, con timeout, reintentos y health checks |
| 12 | CI/CD con GitHub Actions | Crear con Claude Code un workflow que ejecute lint, pruebas y build |
| 13 | Nube, seguridad, observabilidad y React para funciones de IA | Crear una vista React con estados de carga, error y confianza baja |

**Proyecto final: plataforma de tickets de soporte**

- UI en React con TypeScript, API en Node con TypeScript y servicio de ML en Python con FastAPI.
- PostgreSQL con pgvector guarda tickets y embeddings.
- Funciones: clasificar tickets, detectar picos anómalos, buscar casos similares y sugerir una respuesta.
- Incluye un ETL de datos de ejemplo, registro de modelos con MLflow, Docker Compose y GitHub Actions.
- Cada etapa trae objetivo, módulos que aplica, prompt para Claude Code, código clave, resultado esperado y preguntas para defenderla en la entrevista.

**Fuera de alcance (para futuros specs):**

- El código completo del proyecto final.
- Despliegue en una nube de pago.
- Uso obligatorio de una API de LLM de pago.
- Entrenamiento de redes neuronales o fine-tuning.
- Versión en inglés y simulador interactivo de entrevistas.

## Modelo de datos

La guía no guarda datos. Cada módulo es un `<section id="modulo-NN">` con estos bloques, en este orden:

1. Qué es, en palabras simples.
2. Ejemplo de la vida real.
3. Cómo funciona técnicamente.
4. Errores y confusiones comunes.
5. Práctica: requisitos, prompt para Claude Code, pasos, código y resultado esperado.
6. Preguntas de entrevista con respuesta modelo en español.
7. Fuentes oficiales.

Las prácticas y el proyecto comparten esta estructura de ticket:

```ts
type Ticket = {
  id: string;
  subject: string;
  body: string;
  category: "billing" | "technical" | "account" | "other";
  createdAt: string; // ISO 8601
};
```

## Plan de implementación

1. Crear `guia/index.html` con estilos, índice, introducción y tabla de requisitos.
2. Agregar los módulos 1 y 2.
3. Agregar los módulos 3 y 4.
4. Agregar los módulos 5 y 6.
5. Agregar los módulos 7 y 8.
6. Agregar los módulos 9 y 10.
7. Agregar los módulos 11, 12 y 13.
8. Agregar el proyecto final, etapa por etapa.
9. Agregar el plan de 7 días, la sección de entrevista y el glosario.
10. Actualizar `CLAUDE.md` con la estructura del proyecto y cómo abrir la guía.

En cada paso con contenido técnico se consultan las fuentes oficiales y se ejecuta el código que el equipo permita. Las pruebas se hacen en una carpeta temporal, fuera del repositorio.

## Criterios de aceptación

- [x] `guia/index.html` abre con doble clic, sin servidor, sin internet y sin errores en la consola.
- [x] Existen los 13 módulos y cada uno contiene los 7 bloques en orden.
- [x] Todos los enlaces del índice llevan a una sección existente.
- [x] Cada requisito técnico del puesto aparece en la tabla con al menos un módulo.
- [x] Cada módulo cita al menos una fuente oficial consultada durante la implementación.
- [x] Cada práctica incluye un prompt para Claude Code y un resultado esperado.
- [x] Cada práctica indica si su código se ejecutó o si no se pudo probar, y por qué.
- [x] Ninguna práctica obligatoria requiere pago ni API key.
- [x] Cada módulo se usa en al menos una etapa del proyecto final o indica por qué no.
- [x] El plan de 7 días cubre los 6 temas principales antes del día 6.
- [x] El texto se lee sin desplazamiento horizontal en una pantalla de 375 px; solo los bloques de código y las tablas pueden desplazarse.

## Decisiones

- **Sí:** un solo archivo HTML. Es sencillo, portátil y funciona sin internet.
- **Sí:** TypeScript para UI y API, y Python para ML. El puesto pide ambos, y el ecosistema de ML está centrado en Python.
- **Sí:** el proyecto se entrega como guía. Construirlo es la práctica principal.
- **Sí:** embeddings reales y locales con `sentence-transformers` y `paraphrase-multilingual-MiniLM-L12-v2`. Son gratuitos y admiten español.
- **Sí:** respuestas de LLM simuladas detrás de una interfaz. Permite cambiar a una API real sin rehacer el proyecto.
- **Sí:** guía completa en español, por decisión del usuario, con los términos técnicos habituales en inglés.
- **No:** proyecto en una nube de pago. Puede generar costos y no es necesario para entender los conceptos.
- **No:** Kubernetes práctico. El puesto lo marca como un plus; se explica solo el concepto.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Conceptos incorrectos o desactualizados | Contrastar cada módulo con documentación oficial y enlazarla |
| Docker no está instalado en este equipo | Incluir la instalación y marcar como no probadas las prácticas que no se puedan ejecutar |
| Alguna librería de ML no admite Python 3.14, la versión instalada | Comprobarlo al implementar e indicar en la guía una versión compatible |
| Databricks requiere una cuenta del usuario | Marcar la práctica como no probada y ofrecer una alternativa local |
| Es mucho contenido para una semana | Marcar cada módulo como esencial o de repaso en el plan de 7 días |
| El puesto pide inglés fluido y la guía está en español | Recordar en la sección de entrevista que conviene practicar las respuestas en inglés |

## Qué **no** incluye este spec

- Código completo del proyecto final.
- Despliegue en nube de pago.
- Fine-tuning ni entrenamiento de redes neuronales.
- Versión en inglés ni simulador interactivo.

Cada uno, si se hace, va en su propio spec.
