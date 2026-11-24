<div align="center">

# Bench Studio

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

### Deja de alquilar el envoltorio. SÃ© dueÃ±o de la capa creativa.

Un estudio creativo local primero para imÃ¡genes, videos, sitios web, PDFs diseÃ±ados y flujos de trabajo con agentes de IA.

[![Licencia MIT](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![73 rutas de modelos](https://img.shields.io/badge/model_routes-73-6D7CFF.svg)
![5 proveedores](https://img.shields.io/badge/providers-5-6D7CFF.svg)
![MCP listo](https://img.shields.io/badge/MCP-ready-171A21.svg)

**[Inicio rÃ¡pido](#run-it-in-three-minutes)** Â· **[Consejos](#tips-that-save-you-time-and-money)** Â· **[CÃ³mo funciona en detalle](docs/COMO-FUNCIONA.md)** Â· **[QuÃ© cambiÃ³ y por quÃ©](docs/HISTORICO.md)** Â· **[Seguridad](#security-and-privacy)**

</div>

![CatÃ¡logo de modelos de Bench Studio](docs/bench-studio-models.png)

Bench Studio reÃºne **73 rutas seleccionadas de imÃ¡genes y videos en 5 proveedores**, refinamiento de prompts,
controles adaptados a las capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. El mismo sistema estÃ¡ disponible para Claude, Codex, Cursor
y otros clientes compatibles mediante MCP.

Tus claves permanecen en el servidor de tu mÃ¡quina. Puedes editar tus prompts antes de
gastar. Tus resultados se replican localmente. Tus costos se registran en unidades reales,
en lugar de desaparecer en crÃ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciÃ³n pÃºblica sanitizada. No incluye historial de generaciones,
> cargas, bases de datos privadas, rutas personales, credenciales ni artefactos de
> compilaciÃ³n locales. Tu archivo comienza vacÃ­o.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (pÃ¡gina de presentaciÃ³n + paso a paso): **https://linnoff88-dev.github.io/

## Por quÃ© existe

La mayorÃ­a de los productos de IA creativa combinan cinco elementos Ãºtiles â€”acceso a modelos,
mejora de prompts, enrutamiento, almacenamiento y facturaciÃ³nâ€” y luego ocultan las conexiones
entre ellos detrÃ¡s de un plan mensual. Bench mantiene la comodidad y hace que cada conexiÃ³n
se pueda inspeccionar.

| En lugar deâ€¦ | Bench te ofreceâ€¦ |
| --- | --- |
| La hoja de ruta de modelos de un proveedor | Un registro seleccionado que puedes ampliar o reemplazar |
| Un cuadro de carga genÃ©rico | Controles derivados de las entradas aceptadas por cada endpoint |
| Una reescritura de prompt invisible | Un borrador editable y especÃ­fico para cada modelo antes del envÃ­o |
| CrÃ©ditos abstractos | Una estimaciÃ³n previa y metadatos del gasto registrado |
| Resultados atrapados en la galerÃ­a de una cuenta | Archivos replicados localmente y metadatos persistentes |
| Un flujo de trabajo solo desde la interfaz | Las mismas capacidades desde la interfaz y MCP |
| Esperar a la prÃ³xima funciÃ³n | CÃ³digo fuente que puedes inspeccionar, cambiar y ampliar |

Bench **no** es dueÃ±o de los modelos subyacentes. Te da control sobre la capa portÃ¡til
que conecta tus ideas, herramientas, proveedores, archivos y costos.

## EjecÃºtalo en tres minutos

### Lo que necesitas

**Obligatorio**

- Node.js **22.5+**; se recomienda Node 24, porque Bench usa `node:sqlite`.
- npm.

**Eso es todo lo que necesitas.** Todos los proveedores son opcionales y funcionan de forma
independiente: si falta una clave, esos modelos aparecen como no disponibles, junto con el motivo
y cÃ³mo solucionarlo; el estudio sigue iniciÃ¡ndose. Para generar cualquier cosa, configura al
menos uno de estos:

| Proveedor | Modelos | Costo | Lo que necesitas |
|---|---|---|---|
| [fal.ai](https://fal.ai/dashboard/keys) | 37 | dÃ³lares, precios vigentes | `FAL_KEY` |
| [Kling](https://klingai.com) | 26 | crÃ©ditos del plan | `npm i -g @klingai/cli-global && kling login` |
| [Agnes AI](https://apihub.agnes-ai.com) | 4 | cero | `AGNES_API_KEY` |
| [kie.ai](https://kie.ai/api-key) | 4 | crÃ©ditos | `KIE_API_KEY` |
| [ARCKHÉimg](https://github.com/linnoff88-dev/ARCKHÉimg) | 2 | cero (tu GPU) | un servidor local en ejecuciÃ³n |

**Opcional, pero recomendable**

- Una clave de [Google AI Studio](https://aistudio.google.com/apikey) o
  [OpenRouter](https://openrouter.ai/keys) para refinar prompts. Sin ningÃºn refinador,
  el prompt se envÃ­a tal cual â€” Agnes lo rechaza porque requiere inglÃ©s.
- Google Chrome, para imprimir PDFs y hacer una revisiÃ³n visual previa.
- Una sesiÃ³n iniciada en Codex o Claude Code, para crear sitios web y documentos con agentes.

### 1. Clona e instala

```bash
git clone https://github.com/linnoff88-dev/bench-studio-en.git
cd bench-studio-en
npm install
```

### 2. Agrega las credenciales del servidor

```bash
cp .env.example .env
```

Completa lo que tengas. `.env.example` documenta las 19 variables: quÃ© habilita cada una,
cÃ³mo se factura y dÃ³nde crear la clave. Las claves permanecen en el servidor y nunca se envÃ­an
al navegador; `.env` estÃ¡ excluido de Git y se crea con permisos exclusivos para el propietario.

Orden de lectura, de mayor a menor prioridad:

```
exportada en tu shell  >  .env en el proyecto  >  ~/.env
```

**O sÃ¡ltate el archivo por completo:** inicia el estudio y usa el botÃ³n **Config** de la
esquina superior derecha. Muestra cada ajuste â€”presente o ausente, el origen del valor y sus
Ãºltimos 4 caracteresâ€”, te permite probar cada proveedor y escribe `.env` por ti. Por seguridad,
solo acepta escrituras desde la mÃ¡quina que ejecuta el estudio.

### 3. Inicia el estudio

```bash
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**.

| Servicio | DirecciÃ³n |
| --- | --- |
| Estudio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de estado y capacidades | `http://localhost:8787/api/health` |

Si alguno de los puertos estÃ¡ ocupado:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

## Accede desde otra mÃ¡quina

Ambos puertos estÃ¡n vinculados a loopback, asÃ­ que una instalaciÃ³n nueva solo te responde a ti.
Abrir el acceso implica tres cosas: que la interfaz escuche en todas las interfaces, una regla de
firewall y recordar deshacer ambas. Un comando hace las tres:

```bash
./scripts/remote.sh open      # publica la interfaz en la IP de esta mÃ¡quina
./scripts/remote.sh status    # indica si estÃ¡ abierto o cerrado, y con quÃ© protecciÃ³n
./scripts/remote.sh close     # vuelve a permitir solo el acceso local
```

`open` muestra la direcciÃ³n que puedes compartir y luego te indica que reinicies con
`npm run dev`. `close` revierte exactamente lo que hizo `open`: lee un archivo de estado
escrito al abrir, en lugar de hacer suposiciones, y deja intacta la regla de SSH, porque
eliminarla es una forma de bloquearse el acceso a tu propio servidor.

Dos opciones que conviene conocer:

```bash
./scripts/remote.sh open --ip 203.0.113.7   # solo esa direcciÃ³n, no Internet
./scripts/remote.sh open --firewall         # tambiÃ©n habilita ufw (primero permite SSH)
```

**`open` ofrece configurar una contraseÃ±a antes de abrir nada.** Si dices que sÃ­, ejecuta
`npm run set-password`; pulsa Enter â€”o responde `n`â€” y el estudio se abre sin contraseÃ±a,
que es el valor predeterminado documentado. La oferta existe por la asimetrÃ­a siguiente: este
es el Ãºltimo momento en el que configurar una contraseÃ±a requiere solo pulsar una tecla.

**La contraseÃ±a no se puede configurar ni cambiar desde la otra mÃ¡quina, ni siquiera despuÃ©s
de iniciar sesiÃ³n.** `POST /api/config/password` responde 403 a cualquier solicitud que no
provenga de loopback, tenga o no sesiÃ³n, y la pantalla Config lo indica en lugar de mostrar
un campo inactivo. Esa regla impide que quien encuentre un puerto abierto configure su propia
contraseÃ±a y te bloquee el acceso a tu propio estudio. Por eso:

```bash
npm run set-password    # en la mÃ¡quina que ejecuta el estudio, por SSH o frente al teclado
```

Lo que `open` deliberadamente **no** hace: publicar la API. El puerto 8787 permanece en
loopback (`BENCH_API_HOST`), asÃ­ que el endpoint que escribe archivos y gasta dinero solo es
accesible mediante la interfaz, desde la propia mÃ¡quina.

Esta es una configuraciÃ³n de prueba, no un despliegue. El trÃ¡fico es HTTP simple y se puede
leer durante la transmisiÃ³n. Para mantenerlo en ejecuciÃ³n, lee la secciÃ³n siguiente.

## DÃ©jalo en ejecuciÃ³n de forma segura

A grandes rasgos, en orden de lo que realmente te protege:

1. **Configura una contraseÃ±a al instalar.** En una mÃ¡quina accesible desde la red, inclÃºyela
   como parte de la configuraciÃ³n: `npm install`, luego `npm run set-password`, luego
   `./scripts/remote.sh open`. En ese orden, el estudio nunca queda abierto sin contraseÃ±a y
   no necesitas usar por la red la pantalla de contraseÃ±a, que de todas formas no estÃ¡ disponible.
2. **MantÃ©n la API en loopback.** Es el valor predeterminado. `BENCH_API_HOST=0.0.0.0` es una
   opciÃ³n de exclusiÃ³n que deberÃ­as usar solo si tienes un motivo.
3. **Limita quiÃ©n puede acceder.** `./scripts/remote.sh open --ip <your-ip>` es mejor que dejar
   un puerto abierto. Una direcciÃ³n de Tailscale es mejor que ambas opciones y no requiere
   ningÃºn puerto.
4. **Activa el firewall.** `./scripts/remote.sh open --firewall` permite primero SSH y luego
   habilita ufw. Revisa tambiÃ©n el panel de firewall de tu proveedor de VPS: estÃ¡ delante de
   ufw y no depende de nadie en la mÃ¡quina.
5. **Termina HTTPS delante.** Apunta un dominio a la mÃ¡quina y coloca nginx o Caddy delante
   con un certificado de Let's Encrypt, enrutando `/api`, `/media`, `/previews`, `/inputs`
   y `/projects` a `127.0.0.1:8787` y sirviendo `dist/` de `npm run build` como sitio.
   Luego cierra por completo el puerto 5200. Si haces esto, configura el proxy para que envÃ­e
   `X-Forwarded-For`: la regla de acceso solo desde la mÃ¡quina que aparece abajo depende de ello.
6. **EjecÃºtalo con su propio usuario, no como root**, bajo una unidad de systemd, con `.env`
   en `600`, que es como lo escribe el estudio.
7. **CiÃ©rralo al terminar la prueba.** `./scripts/remote.sh close`. La exposiciÃ³n que olvidaste
   es la que te cuesta crÃ©ditos del proveedor.

## Consejos que te ahorran tiempo y dinero

**Empieza con las rutas gratuitas.** Agnes (4 modelos) e ARCKHÉimg (2, en tu propia GPU) no
cuestan nada. En el catÃ¡logo de modelos, activa exactamente ese grupo con el interruptor
**No cost**. Ãšsalas para encontrar el prompt que funciona y luego gasta en el modelo que mejor
lo genere.

**Selecciona el catÃ¡logo una sola vez.** 73 modelos son muchos para recorrer. Filtra por
proveedor y luego usa Â«Disable those NÂ» para ocultar lo que no vayas a usar. La selecciÃ³n
es una preferencia, no un bloqueo: oculta modelos en los selectores, pero **Redo** de un
resultado anterior sigue funcionando. Al eliminar `data/catalog-prefs.json` restauras el
estado de fÃ¡brica.

**Refina antes de gastar.** Puedes editar el prompt refinado antes de enviarlo.
LÃ©elo. Es el momento mÃ¡s barato para detectar un malentendido: despuÃ©s de enviarlo,
la correcciÃ³n cuesta otra ejecuciÃ³n.

**Configura dos refinadores.** La cadena es Gemini â†’ OpenRouter â†’ Codex local.
Con uno solo, si se agota la cuota, todo el estudio se queda sin refinamiento: el prompt
se envÃ­a tal cual y Agnes rechaza los que no estÃ¡n en inglÃ©s con un error que parece un
problema de Agnes, pero no lo es.

**Vuelve a ejecutar en lugar de volver a escribir.** Cada resultado conserva el modelo,
los controles, el prompt refinado, la idea original y los archivos adjuntos. Redo restaura
todo, asÃ­ puedes ajustar una cosa sin pagar por una reescritura.

**Un mismo modelo puede aparecer en dos rutas.** Veo, Nano Banana, gpt-image y
gemini-image estÃ¡n disponibles a travÃ©s de mÃ¡s de un proveedor, con distintos costos
(dÃ³lares en fal, crÃ©ditos del plan en Kling). El proveedor aparece junto al nombre en
el selector; es una elecciÃ³n real, no un duplicado.

**Kling nunca reintenta automÃ¡ticamente, a propÃ³sito.** Todos los trabajos de Kling se
cobran, incluso los fallidos. No se vuelve a enviar nada a tus espaldas.

**Vigila el disco, no la CPU.** Cada archivo se replica localmente porque las URL de los
proveedores caducan: 24h en Kling y temporales en Agnes. Aproximadamente 1.3 MB por imagen
y 0.7â€“5 MB por video. El estudio en reposo usa 274 MB de RAM.

**Â¿EstÃ¡s creando un sitio web? Prefiere un agente.** Codex y Claude Code escriben los archivos
y corrigen sus propios errores. Los motores de modelos (Qwen local, OpenRouter) solo devuelven
texto, asÃ­ que no necesitan un entorno aislado y no cuestan nada, pero requieren mÃ¡s supervisiÃ³n.

**IndÃ­cale al creador una referencia propia.** Configura uno de tus sitios o PDFs en Config y
el creador calibra el acabado con respecto a Ã©l: tokens, fuentes, paleta y radios. Nunca copia
la marca, los textos, la estructura ni los archivos.

## QuÃ© puedes crear

| Espacio de trabajo | QuÃ© ofrece |
| --- | --- |
| **Create** | ImÃ¡genes y videos con referencias adaptadas al modelo, controles, borradores de prompts editables, cotizaciones, progreso y resultados integrados. |
| **Model catalog** | Rutas seleccionadas de texto a imagen, ediciÃ³n de imÃ¡genes, texto a video, imagen a video y video de referencia. |
| **Results** | Un archivo local que contiene el prompt enviado, el modelo, la URL del proveedor, el archivo local y el costo registrado. |
| **Websites** | Sitios estÃ¡ticos originales con cÃ³digo fuente editable, una vista previa local y un paquete descargable. |
| **Documents** | PDFs diseÃ±ados respaldados por HTML editable, impresiÃ³n con Chromium y revisiÃ³n previa de desbordamientos. |
| **Connect** | ConfiguraciÃ³n de MCP adaptada a la mÃ¡quina y una skill portÃ¡til para agentes compatibles. |

![Espacio de trabajo de creaciÃ³n de Bench Studio](docs/bench-studio-create.png)

## El sistema en 30 segundos

```mermaid
flowchart LR
    Idea["Tu idea"] --> Client{"Â¿CÃ³mo quieres trabajar?"}
    Client -->|Crear manualmente| UI["Estudio React"]
    Client -->|Delegar a un agente| MCP["Servidor MCP"]

    UI --> API["API local"]
    MCP --> API

    API --> Prompt["Refinamiento de prompt editable"]
    API --> Router["Enrutador adaptado a capacidades"]
    API --> Quote["Motor de cotizaciÃ³n y precios"]

    Prompt --> Router
    Router --> Prov["fal Â· Kling Â· Agnes Â· kie Â· ARCKHÉimg"]
    Prov --> Mirror["Copia local de medios"]

    API --> Projects["Ejecutor de sitios web y PDFs"]
    Projects --> Archive["CÃ³digo fuente del proyecto, inspeccionable"]

    Quote --> Ledger[("Registro local SQLite")]
    Mirror --> Ledger
    Archive --> Ledger
```

El navegador nunca recibe secretos de proveedores. Se comunica con un servicio local que
valida los datos especÃ­ficos de cada modelo, administra credenciales, transmite el progreso,
replica los artefactos y registra metadatos persistentes.

## Elige la estrategia de conexiÃ³n adecuada

Bench usa un agregador porque una sola autenticaciÃ³n y un Ãºnico modelo de cola son la forma
prÃ¡ctica de ofrecer un catÃ¡logo amplio e intercambiable. No es la Ãºnica arquitectura vÃ¡lida.

```mermaid
flowchart TB
    Need{"Â¿QuÃ© necesitas realmente?"}
    Need -->|Un modelo estable| Direct["Usa su API oficial"]
    Need -->|Muchos modelos intercambiables| Bench["Usa Bench + un agregador"]

    Direct --> D1["Posiblemente el precio mÃ¡s bajo por ruta"]
    Direct --> D2["Una integraciÃ³n por proveedor"]
    Direct --> D3["Ideal para un flujo de trabajo acotado"]

    Bench --> B1["Un modelo de autenticaciÃ³n y cola"]
    Bench --> B2["Controles y registros coherentes"]
    Bench --> B3["Ideal para un estudio flexible"]
```

Puede que un agregador no siempre sea la ruta mÃ¡s barata. Bench deja explÃ­cita esa
compensaciÃ³n en lugar de llamarla Â«sin recargoÂ».

## Una solicitud, de la idea al comprobante

```mermaid
sequenceDiagram
    participant U as Usuario o agente
    participant B as Bench
    participant R as Enrutador de capacidades
    participant F as fal.ai
    participant L as Archivo local

    U->>B: Describe el resultado
    B->>R: Selecciona un modelo y revisa las entradas aceptadas
    R-->>B: Controles, lÃ­mites y unidad de precio
    B-->>U: Prompt editable y estimaciÃ³n previa
    U->>B: Aprueba la generaciÃ³n
    B->>F: Datos validados especÃ­ficos del modelo
    F-->>B: Progreso de la cola y URL del resultado
    B->>L: Replica los medios y escribe los metadatos
    B-->>U: Resultado local, resultado del proveedor y costo registrado
```

Bench registra lo que se enviÃ³. Nunca afirma que una referencia adjunta influyÃ³ en un resultado
solo porque una API aceptÃ³ el campo; la fidelidad creativa aÃºn requiere revisiÃ³n humana.

## Inteligencia sobre modelos, no un menÃº desplegable lleno de URL

Cada endpoint tiene supuestos distintos. Algunos aceptan una imagen, otros una lista, otros
requieren un fotograma inicial y otros no aceptan referencias. Bench separa el descubrimiento
de la admisiÃ³n para producciÃ³n:

```mermaid
flowchart LR
    Catalog["CatÃ¡logo activo del proveedor"] --> Discover["InstantÃ¡nea de descubrimiento"]
    Discover --> Evidence["Evidencia de esquemas y precios"]
    Evidence --> Review{"Â¿Es seguro para producciÃ³n?"}
    Review -->|TodavÃ­a no| Observe["Mantenerlo observable"]
    Review -->|SÃ­| Registry["Registro seleccionado"]
    Registry --> UI["Controles pertinentes en la interfaz"]
    Registry --> MCP["Entradas MCP validadas"]
```

Esto evita que un modelo reciÃ©n publicado, renombrado o con especificaciones incompletas
rompa en silencio un flujo de trabajo de pago.

## El refinamiento de prompts permanece visible

1. Escribe una solicitud creativa normal.
2. Bench agrega la estructura que probablemente entenderÃ¡ el modelo seleccionado.
3. Revisa el prompt reescrito como borrador editable.
4. CÃ¡mbialo o rechÃ¡zalo antes de gastar nada.
5. Guarda el prompt final enviado junto con el resultado.

Si no hay una clave de Google configurada, el prompt original se envÃ­a sin cambios y la
interfaz indica que el refinamiento estÃ¡ deshabilitado.

## Transparencia de costos sin cÃ¡lculos de marketing

Antes del envÃ­o, Bench estima el costo a partir de la unidad de precio del modelo y de los
parÃ¡metros solicitados. DespuÃ©s de completar la tarea, registra el monto cobrado cuando el
proveedor ofrece suficientes datos del comprobante.

```mermaid
flowchart LR
    Params["Modelo + duraciÃ³n + resoluciÃ³n + cantidad"] --> Estimate["EstimaciÃ³n previa"]
    Estimate --> Approval["AprobaciÃ³n explÃ­cita"]
    Approval --> Run["EjecuciÃ³n del proveedor"]
    Run --> Record["Costo registrado + nivel de confianza"]
```

Los precios cambian. Las estimaciones no son garantÃ­as. Bench distingue entre valores
estimados, medidos y registrados, en lugar de presentarlos todos como el mismo dato.

## El lÃ­mite de tus datos locales

El repositorio comienza sin un directorio `data/`. Bench lo crea la primera vez que se ejecuta:

```text
data/
â”œâ”€â”€ bench.db              # generaciones, recursos, gastos y proyectos
â”œâ”€â”€ inputs/               # cargas replicadas
â”œâ”€â”€ outputs/              # generaciones replicadas
â”œâ”€â”€ previews/             # miniaturas locales de videos
â””â”€â”€ projects/             # archivos fuente de sitios web y documentos
```

Todo el directorio estÃ¡ excluido de Git. Al eliminar un resultado, se elimina su registro de la
base de datos local y sus archivos replicados. No se afirma que tambiÃ©n se eliminen las copias
que conserve un proveedor externo de modelos.

```mermaid
flowchart LR
    Browser["Interfaz del navegador\nsin claves de proveedores"] --> Local["API loopback\nclaves + validaciÃ³n"]
    Agent["Cliente MCP local"] --> Local
    Local --> Provider["Proveedor externo de modelos"]
    Local --> Disk["SQLite + archivos locales"]
```

## Ãšsalo desde Claude, Codex o Cursor

Inicia Bench, abre **Connect**, elige tu cliente y copia la configuraciÃ³n generada. Bench inserta
la ruta absoluta correcta para la mÃ¡quina actual; el repositorio no incluye el directorio personal
de ningÃºn usuario.

El servidor MCP ofrece once herramientas especializadas para:

- descubrir modelos e inspeccionar contratos de capacidades;
- cargar medios de referencia locales;
- generar imÃ¡genes y videos;
- consultar resultados, vistas previas y gastos;
- crear y consultar el estado de proyectos de sitios web o documentos;
- recuperar artefactos locales de proyectos.

La skill incluida en `integrations/skills/bench-studio/` ofrece orientaciÃ³n y criterios para
los flujos de trabajo. MCP proporciona la capa de ejecuciÃ³n en vivo.

## Mapa del proyecto

```text
bench-studio-public/
â”œâ”€â”€ src/                     # interfaz React
â”œâ”€â”€ server/
â”‚   â”œâ”€â”€ server.mjs           # API loopback y orquestaciÃ³n
â”‚   â”œâ”€â”€ mcp.mjs              # servidor MCP stdio
â”‚   â”œâ”€â”€ registry.json        # lista seleccionada para producciÃ³n
â”‚   â”œâ”€â”€ capabilities.json    # contratos de entradas aceptadas
â”‚   â”œâ”€â”€ profiles/            # inteligencia de prompts y precios
â”‚   â””â”€â”€ mcp-app/             # interfaz MCP integrada
â”œâ”€â”€ integrations/
â”‚   â”œâ”€â”€ skills/bench-studio/ # skill portÃ¡til de flujo de trabajo para agentes
â”‚   â””â”€â”€ macos/               # plantillas opcionales de agente de lanzamiento
â”œâ”€â”€ tests/                   # contratos, persistencia, API, a11y y E2E
â”œâ”€â”€ docs/                    # recursos multimedia del README pÃºblico
â”œâ”€â”€ .env.example             # solo valores de ejemplo
â””â”€â”€ package.json
```

## DocumentaciÃ³n

| Documento | QuÃ© incluye |
|---|---|
| [`docs/COMO-FUNCIONA.md`](docs/COMO-FUNCIONA.md) | CÃ³mo funciona el sistema internamente: el contrato de proveedores, las particularidades medidas por proveedor, las categorÃ­as de costos, la disponibilidad frente a la selecciÃ³n, la cadena de refinamiento, el creador y el modelo de seguridad |
| [`docs/ACESSO-REMOTO.md`](docs/ACESSO-REMOTO.md) | Acceso remoto y configuraciÃ³n de VPS: por quÃ© la contraseÃ±a va antes del puerto, quÃ© modifica `remote.sh`, el orden de endurecimiento y quÃ© sigue expuesto |
| [`docs/HISTORICO.md`](docs/HISTORICO.md) | Todo lo que se construyÃ³ sobre el kit original y cada error encontrado, distinguiendo los que ya existÃ­an de los introducidos durante el proceso |
| [`CHANGELOG.md`](CHANGELOG.md) | VersiÃ³n por versiÃ³n |
| [`.env.example`](.env.example) | Los 19 ajustes, quÃ© habilita cada uno y dÃ³nde obtener la clave |
| [`SECURITY.md`](SECURITY.md) | Modelo de amenazas y cÃ³mo informar problemas |

## Comandos Ãºtiles

| Comando | PropÃ³sito |
| --- | --- |
| `npm run dev` | Inicia la API local y la interfaz web. |
| `npm run build` | Compila la aplicaciÃ³n web para producciÃ³n. |
| `npm run registry` | Reconstruye el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruye el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualiza la informaciÃ³n de descubrimiento y precios de los proveedores. |
| `npm run mcp` | Inicia el servidor MCP stdio. |
| `npm run set-password` | Configura o cambia la contraseÃ±a del estudio (`-- --remove` la elimina). |
| `./scripts/remote.sh open` | Publica la interfaz en la IP de esta mÃ¡quina, incluida la regla de firewall. |
| `./scripts/remote.sh close` | Revierte los cambios y vuelve a permitir solo el acceso local. |
| `./scripts/remote.sh status` | Indica si estÃ¡ abierto o cerrado, en quÃ© puerto y si tiene contraseÃ±a. |
| `npm run test:contracts` | Ejecuta las pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Prueba el descubrimiento MCP y el comportamiento de los medios. |
| `npm run test:e2e` | Ejecuta recorridos en el navegador y comprobaciones de accesibilidad (requiere ejecutar una vez `npx playwright install chromium`). |
| `npm run test:release` | Ejecuta la verificaciÃ³n completa de lanzamiento. |

## Seguridad y privacidad

**ConfiguraciÃ³n predeterminada.** Ambos puertos estÃ¡n vinculados a loopback y **no hay contraseÃ±a**:
hablar con tu propia mÃ¡quina no deberÃ­a requerir una. Nada sale de tu mÃ¡quina excepto las
llamadas que haces a los proveedores que configuraste.

**Claves.** Se leen en el servidor y nunca se devuelven a la interfaz. La pantalla Config muestra
si estÃ¡n presentes, su origen y los Ãºltimos 4 caracteres, nunca el valor. `.env` se escribe con
permisos exclusivos para el propietario (`600`) y estÃ¡ excluido de Git.

**ContraseÃ±a opcional.** Configura `BENCH_PASSWORD` y la API exigirÃ¡ una sesiÃ³n:

```bash
npm run set-password              # la solicita sin mostrarla
npm run set-password -- --remove
```

Se almacena como un hash scrypt, asÃ­ que nadie puede leer la contraseÃ±a desde el archivo.
Al configurarla o cambiarla, se cierra la sesiÃ³n de los demÃ¡s de inmediato. Â¿La olvidaste?
Elimina la lÃ­nea de `.env` y reinicia: ese es el mÃ©todo de recuperaciÃ³n, a propÃ³sito, porque
quien tenga ese archivo ya tiene las claves que contiene.

La contraseÃ±a protege la API y tus archivos generados. La estructura de la interfaz se sigue
sirviendo a cualquiera que acceda al puerto, pero sin sesiÃ³n no muestra nada. Ocultar tambiÃ©n
esa estructura es tarea de un proxy inverso, no de este proceso.

**La escritura de ajustes solo se permite desde la mÃ¡quina.** Incluso con una sesiÃ³n vÃ¡lida,
las solicitudes `POST` a los endpoints de configuraciÃ³n se rechazan desde la red: para cambiar
claves hay que estar en la mÃ¡quina. Esto tambiÃ©n funciona a travÃ©s del proxy de desarrollo:
la API solo confÃ­a en un origen reenviado cuando el socket ya estÃ¡ en loopback, por lo que una
solicitud desde la red no puede falsificarlo.

**Exponerlo.** `./scripts/remote.sh open` publica la interfaz y abre el puerto; `close` revierte
ambos cambios. Consulta [Accede desde otra mÃ¡quina](#reaching-it-from-another-machine) y
[DÃ©jalo en ejecuciÃ³n de forma segura](#leaving-it-up-safely). Es mejor usar Tailscale o un
proxy inverso protegido por contraseÃ±a que dejar un puerto abierto.

- Un proveedor externo puede conservar los medios generados segÃºn sus tÃ©rminos.
- La creaciÃ³n de sitios web y documentos puede invocar un agente de programaciÃ³n autenticado
  localmente. Revisa el cÃ³digo fuente generado antes de desplegarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir el servicio.

## LÃ­mites claros

- Bench es una herramienta local para un solo usuario, no un producto SaaS alojado para varios usuarios.
- El registro se selecciona deliberadamente; la presencia en el catÃ¡logo no garantiza la admisiÃ³n para producciÃ³n.
- Las entradas aceptadas no garantizan la fidelidad creativa.
- La salida de sitios web es estÃ¡tica por diseÃ±o.
- La creaciÃ³n de PDFs depende de una instalaciÃ³n local de Chrome.
- La disponibilidad y los precios de los modelos pueden cambiar despuÃ©s de sincronizar el catÃ¡logo.
- Ser dueÃ±o de esta capa implica mantener un pequeÃ±o componente de software.

## Confianza en el lanzamiento

La verificaciÃ³n de lanzamiento cubre compilaciones de producciÃ³n, contratos de API y base de
datos, descubrimiento MCP, recorridos en el navegador, accesibilidad, contenciÃ³n adaptable,
estados de error, transiciones de modelos y capturas visuales.

```bash
npm run test:release
```

## Licencia

Bench Studio Public estÃ¡ disponible bajo la [Licencia MIT](LICENSE).

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible â€”y tuyaâ€” la capa que los rodea.**

</div>
