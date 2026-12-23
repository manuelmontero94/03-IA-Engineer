# SPEC 02 — CD del proyecto final y flujo de git por etapas

> **Status:** Draft
> **Depends on:** SPEC 01
> **Date:** 2026-12-23
> **Objective:** Añadir a la guía una etapa opcional que publica la web en GitHub Pages en modo demo y las imágenes de api y ml en ghcr.io, construyendo el proyecto con un flujo de git por etapas.

## Por qué existe este spec

El proyecto final de SPEC 01 tiene CI pero no CD. El usuario lo va a construir y quiere asegurar cada paso con git. Ambas cosas se pueden hacer gratis con un repositorio público.

## Alcance

**Incluye:**

- Una sección nueva `#git-por-etapas` en `guia/index.html`, antes de la etapa 1:
  - Crear el repositorio público, el `.gitignore` y el primer commit.
  - Por cada etapa: rama `etapa-N-nombre`, commits, pull request, merge a `main` y tag `etapa-N`.
  - Cómo volver a una etapa anterior sin perder trabajo.
  - Una tabla con la rama y el tag de las 8 etapas.
- Una sección nueva `#etapa-8` ("CD: publicar web e imágenes"), marcada como opcional, con la misma estructura que las otras etapas.
- Modo demo de la web:
  - Se activa en el build con `VITE_DEMO=true`.
  - Responde a clasificar y a sugerir con ejemplos fijos e inventados.
  - Muestra un aviso visible que dice que es una demo sin modelo.
  - Ante un texto que no es un ejemplo, pide revisión humana y ofrece los ejemplos disponibles.
- Dos jobs nuevos en `.github/workflows/ci.yml`, que solo corren con un push a `main` y después de `ml`, `api` y `web`:
  - `publicar-web`: publica `web/dist` en GitHub Pages.
  - `publicar-imagenes`: publica las imágenes de `api` y `ml` en ghcr.io, públicas, con las etiquetas del commit (sha) y `latest`.
- Actualizar las partes de la guía que hablan de 7 etapas o de "no se despliega": índice, introducción del proyecto, tabla de módulos por etapa y plan de 7 días.
- Ejecutar los workflows en un repositorio público de prueba y corregir en la guía lo que falle, incluida la etapa 7.

**Fuera de alcance (para futuros specs):**

- Desplegar la API, el servicio de ML o PostgreSQL en un servidor.
- Construir el proyecto del usuario. Lo construye el usuario siguiendo la guía.
- Modo demo para los casos similares y los picos.
- Versionado con tags `v*`, releases y changelog.
- Entornos de staging y aprobaciones manuales.

## Modelo de datos

La demo no guarda nada. Sus ejemplos viven en `web/src/demo.ts` y reutilizan las formas que la web ya recibe:

```ts
type Ejemplo = {
  texto: string;
  prediccion: { category: string; confidence: number; source: "model" | "fallback" };
  sugerencia: { texto: string; accion: "responder" | "escalar"; fuentes: string[] };
};
```

Hay tres ejemplos: uno con confianza alta, uno con confianza baja y uno que se escala.

Nombres de las imágenes, en minúsculas:

- `ghcr.io/<usuario>/<repositorio>-api`
- `ghcr.io/<usuario>/<repositorio>-ml`

## Plan de implementación

1. Agregar la sección `#git-por-etapas` y su enlace en el índice.
2. Agregar la etapa 8 con el modo demo: código clave y pruebas. Probar el build en una carpeta temporal.
3. Agregar a la etapa 8 el job `publicar-web` y los ajustes de GitHub Pages, incluida la ruta base `/<repositorio>/`.
4. Agregar a la etapa 8 el job `publicar-imagenes`, que genera `modelo.joblib` antes de construir la imagen de `ml`.
5. Actualizar el índice, la introducción del proyecto, la tabla de módulos por etapa y el plan de 7 días.
6. Armar el proyecto en una carpeta temporal y ejecutarlo en un repositorio público de prueba. Se pide permiso antes de publicar nada.
7. Corregir la guía según la ejecución y actualizar las líneas "Estado" de las etapas 7 y 8.

En cada paso se consulta la documentación oficial de GitHub y se enlaza en las fuentes del proyecto.

## Criterios de aceptación

- [ ] El índice enlaza a `#git-por-etapas` y a `#etapa-8`, y ambos enlaces funcionan.
- [ ] La sección de git muestra la rama y el tag de las 8 etapas.
- [ ] La etapa 8 aparece como opcional en la propia etapa y en el plan de 7 días.
- [ ] En el repositorio de prueba, los jobs `ml`, `api` y `web` pasan en un pull request y no publican nada.
- [ ] Un push a `main` ejecuta `publicar-web` y `publicar-imagenes`, y ambos pasan.
- [ ] Si falla `ml`, `api` o `web`, no se publica nada.
- [ ] La URL de GitHub Pages carga sin errores en la consola, muestra el aviso de demo y responde a los tres ejemplos.
- [ ] Las dos imágenes se descargan con `docker pull` sin iniciar sesión, con la etiqueta `latest` y con la del commit.
- [ ] Sin `VITE_DEMO`, la web llama a `/api` como antes y sus pruebas pasan.
- [ ] Los jobs de CI siguen con permiso de solo lectura, y solo los jobs de publicación tienen permisos de escritura.
- [ ] Las acciones de los workflows van fijadas a un commit.
- [ ] La etapa 8 no requiere pagar ni tener una API key.
- [ ] La guía se lee sin desplazamiento horizontal a 375 px, salvo en bloques de código y tablas.

## Decisiones

- **Sí:** el CD se explica en la guía. El proyecto lo construye el usuario.
- **Sí:** rama y pull request por etapa. Practica el flujo de un equipo.
- **Sí:** en las etapas 1 a 6 el pull request se comprueba en local, porque el workflow de CI no existe hasta la etapa 7.
- **Sí:** respuestas fijas en la demo. No añaden dependencias ni duplican la lógica del modelo.
- **No:** reglas por palabras clave ni Mock Service Worker en la demo.
- **Sí:** publicar con cada push a `main` que pase el CI.
- **Sí:** los jobs de publicación van en `ci.yml` con `needs`, para que no publiquen si el CI falla.
- **No:** publicar con tags `v*` o a mano.
- **Sí:** imágenes públicas con sha y `latest`. El sha permite volver a una versión.
- **Sí:** etapa opcional. No quita tiempo a los temas principales del puesto.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Un secreto o un archivo generado acaba en el repositorio público | Crear `.gitignore` antes del primer commit y revisar `git status` en cada etapa |
| El correo personal queda visible en los commits públicos | Indicar en la guía cómo usar el correo `noreply` de GitHub |
| Un paquete nuevo de ghcr.io queda privado | Explicar cómo cambiar su visibilidad y avisar de que un paquete público no vuelve a ser privado |
| La demo parece el modelo real | Aviso visible en la web y texto claro en la guía |
| La imagen de `ml` con PyTorch es grande y el job tarda | Medir el tiempo en la prueba y anotarlo en la guía |
| La etapa 7 nunca se ejecutó y puede fallar | El paso 7 corrige la guía con los errores reales |
| SPEC 01 aún no está terminado y ambos specs cambian `guia/index.html` | Terminar y fusionar SPEC 01 antes de implementar este |

## Qué **no** incluye este spec

- Despliegue de los servicios de backend ni de la base de datos.
- El código completo del proyecto.
- Releases, staging ni aprobaciones manuales.

Cada uno, si se hace, va en su propio spec.
