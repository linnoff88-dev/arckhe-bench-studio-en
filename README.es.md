<div align="center">

# Bench Studio

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

### Deja de alquilar el envoltorio. SêÂ© dueêÂ±o de la capa creativa.

Un estudio creativo local primero para imêÂ¡genes, videos, sitios web, PDFs diseêÂ±ados y flujos de trabajo con agentes de IA.

[![Licencia MIT](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![73 rutas de modelos](https://img.shields.io/badge/model_routes-73-6D7CFF.svg)
![5 proveedores](https://img.shields.io/badge/providers-5-6D7CFF.svg)
![MCP listo](https://img.shields.io/badge/MCP-ready-171A21.svg)

**[Inicio rêÂ¡pido](#run-it-in-three-minutes)** êÂ· **[Consejos](#tips-that-save-you-time-and-money)** êÂ· **[CêÂ³mo funciona en detalle](docs/COMO-FUNCIONA.md)** êÂ· **[QuêÂ© cambiêÂ³ y por quêÂ©](docs/HISTORICO.md)** êÂ· **[Seguridad](#security-and-privacy)**

</div>

![CatêÂ¡logo de modelos de Bench Studio](docs/bench-studio-models.png)

Bench Studio reêÂºne **73 rutas seleccionadas de imêÂ¡genes y videos en 5 proveedores**, refinamiento de prompts,
controles adaptados a las capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. El mismo sistema estêÂ¡ disponible para Claude, Codex, Cursor
y otros clientes compatibles mediante MCP.

Tus claves permanecen en el servidor de tu mêÂ¡quina. Puedes editar tus prompts antes de
gastar. Tus resultados se replican localmente. Tus costos se registran en unidades reales,
en lugar de desaparecer en crêÂ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciêÂ³n pêÂºblica sanitizada. No incluye historial de generaciones,
> cargas, bases de datos privadas, rutas personales, credenciales ni artefactos de
> compilaciêÂ³n locales. Tu archivo comienza vacêÂ­o.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (pêÂ¡gina de presentaciêÂ³n + paso a paso): **https://linnoff88-dev.github.io/arckhe-bench-studio-en/

## Por quêÂ© existe

La mayorêÂ­a de los productos de IA creativa combinan cinco elementos êÂºtiles ê¢â¬âacceso a modelos,
mejora de prompts, enrutamiento, almacenamiento y facturaciêÂ³nê¢â¬â y luego ocultan las conexiones
entre ellos detrêÂ¡s de un plan mensual. Bench mantiene la comodidad y hace que cada conexiêÂ³n
se pueda inspeccionar.

| En lugar deê¢â¬Â¦ | Bench te ofreceê¢â¬Â¦ |
| --- | --- |
| La hoja de ruta de modelos de un proveedor | Un registro seleccionado que puedes ampliar o reemplazar |
| Un cuadro de carga genêÂ©rico | Controles derivados de las entradas aceptadas por cada endpoint |
| Una reescritura de prompt invisible | Un borrador editable y especêÂ­fico para cada modelo antes del envêÂ­o |
| CrêÂ©ditos abstractos | Una estimaciêÂ³n previa y metadatos del gasto registrado |
| Resultados atrapados en la galerêÂ­a de una cuenta | Archivos replicados localmente y metadatos persistentes |
| Un flujo de trabajo solo desde la interfaz | Las mismas capacidades desde la interfaz y MCP |
| Esperar a la prêÂ³xima funciêÂ³n | CêÂ³digo fuente que puedes inspeccionar, cambiar y ampliar |

Bench **no** es dueêÂ±o de los modelos subyacentes. Te da control sobre la capa portêÂ¡til
que conecta tus ideas, herramientas, proveedores, archivos y costos.

## EjecêÂºtalo en tres minutos

### Lo que necesitas

**Obligatorio**

- Node.js **22.5+**; se recomienda Node 24, porque Bench usa `node:sqlite`.
- npm.

**Eso es todo lo que necesitas.** Todos los proveedores son opcionales y funcionan de forma
independiente: si falta una clave, esos modelos aparecen como no disponibles, junto con el motivo
y cêÂ³mo solucionarlo; el estudio sigue iniciêÂ¡ndose. Para generar cualquier cosa, configura al
menos uno de estos:

| Proveedor | Modelos | Costo | Lo que necesitas |
|---|---|---|---|
| [fal.ai](https://fal.ai/dashboard/keys) | 37 | dêÂ³lares, precios vigentes | `FAL_KEY` |
| [Kling](https://klingai.com) | 26 | crêÂ©ditos del plan | `npm i -g @klingai/cli-global && kling login` |
| [Agnes AI](https://apihub.agnes-ai.com) | 4 | cero | `AGNES_API_KEY` |
| [kie.ai](https://kie.ai/api-key) | 4 | crêÂ©ditos | `KIE_API_KEY` |
| [ARCKHêimg](https://github.com/linnoff88-dev/ARCKHêimg) | 2 | cero (tu GPU) | un servidor local en ejecuciêÂ³n |

**Opcional, pero recomendable**

- Una clave de [Google AI Studio](https://aistudio.google.com/apikey) o
  [OpenRouter](https://openrouter.ai/keys) para refinar prompts. Sin ningêÂºn refinador,
  el prompt se envêÂ­a tal cual ê¢â¬â Agnes lo rechaza porque requiere inglêÂ©s.
- Google Chrome, para imprimir PDFs y hacer una revisiêÂ³n visual previa.
- Una sesiêÂ³n iniciada en Codex o Claude Code, para crear sitios web y documentos con agentes.

### 1. Clona e instala

```bash
git clone https://github.com/linnoff88-dev/arckhe-bench-studio-en.git
cd bench-studio-en
npm install
```

### 2. Agrega las credenciales del servidor

```bash
cp .env.example .env
```

Completa lo que tengas. `.env.example` documenta las 19 variables: quêÂ© habilita cada una,
cêÂ³mo se factura y dêÂ³nde crear la clave. Las claves permanecen en el servidor y nunca se envêÂ­an
al navegador; `.env` estêÂ¡ excluido de Git y se crea con permisos exclusivos para el propietario.

Orden de lectura, de mayor a menor prioridad:

```
exportada en tu shell  >  .env en el proyecto  >  ~/.env
```

**O sêÂ¡ltate el archivo por completo:** inicia el estudio y usa el botêÂ³n **Config** de la
esquina superior derecha. Muestra cada ajuste ê¢â¬âpresente o ausente, el origen del valor y sus
êÂºltimos 4 caracteresê¢â¬â, te permite probar cada proveedor y escribe `.env` por ti. Por seguridad,
solo acepta escrituras desde la mêÂ¡quina que ejecuta el estudio.

### 3. Inicia el estudio

```bash
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**.

| Servicio | DirecciêÂ³n |
| --- | --- |
| Estudio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de estado y capacidades | `http://localhost:8787/api/health` |

Si alguno de los puertos estêÂ¡ ocupado:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

## Accede desde otra mêÂ¡quina

Ambos puertos estêÂ¡n vinculados a loopback, asêÂ­ que una instalaciêÂ³n nueva solo te responde a ti.
Abrir el acceso implica tres cosas: que la interfaz escuche en todas las interfaces, una regla de
firewall y recordar deshacer ambas. Un comando hace las tres:

```bash
./scripts/remote.sh open      # publica la interfaz en la IP de esta mêÂ¡quina
./scripts/remote.sh status    # indica si estêÂ¡ abierto o cerrado, y con quêÂ© protecciêÂ³n
./scripts/remote.sh close     # vuelve a permitir solo el acceso local
```

`open` muestra la direcciêÂ³n que puedes compartir y luego te indica que reinicies con
`npm run dev`. `close` revierte exactamente lo que hizo `open`: lee un archivo de estado
escrito al abrir, en lugar de hacer suposiciones, y deja intacta la regla de SSH, porque
eliminarla es una forma de bloquearse el acceso a tu propio servidor.

Dos opciones que conviene conocer:

```bash
./scripts/remote.sh open --ip 203.0.113.7   # solo esa direcciêÂ³n, no Internet
./scripts/remote.sh open --firewall         # tambiêÂ©n habilita ufw (primero permite SSH)
```

**`open` ofrece configurar una contraseêÂ±a antes de abrir nada.** Si dices que sêÂ­, ejecuta
`npm run set-password`; pulsa Enter ê¢â¬âo responde `n`ê¢â¬â y el estudio se abre sin contraseêÂ±a,
que es el valor predeterminado documentado. La oferta existe por la asimetrêÂ­a siguiente: este
es el êÂºltimo momento en el que configurar una contraseêÂ±a requiere solo pulsar una tecla.

**La contraseêÂ±a no se puede configurar ni cambiar desde la otra mêÂ¡quina, ni siquiera despuêÂ©s
de iniciar sesiêÂ³n.** `POST /api/config/password` responde 403 a cualquier solicitud que no
provenga de loopback, tenga o no sesiêÂ³n, y la pantalla Config lo indica en lugar de mostrar
un campo inactivo. Esa regla impide que quien encuentre un puerto abierto configure su propia
contraseêÂ±a y te bloquee el acceso a tu propio estudio. Por eso:

```bash
npm run set-password    # en la mêÂ¡quina que ejecuta el estudio, por SSH o frente al teclado
```

Lo que `open` deliberadamente **no** hace: publicar la API. El puerto 8787 permanece en
loopback (`BENCH_API_HOST`), asêÂ­ que el endpoint que escribe archivos y gasta dinero solo es
accesible mediante la interfaz, desde la propia mêÂ¡quina.

Esta es una configuraciêÂ³n de prueba, no un despliegue. El trêÂ¡fico es HTTP simple y se puede
leer durante la transmisiêÂ³n. Para mantenerlo en ejecuciêÂ³n, lee la secciêÂ³n siguiente.

## DêÂ©jalo en ejecuciêÂ³n de forma segura

A grandes rasgos, en orden de lo que realmente te protege:

1. **Configura una contraseêÂ±a al instalar.** En una mêÂ¡quina accesible desde la red, inclêÂºyela
   como parte de la configuraciêÂ³n: `npm install`, luego `npm run set-password`, luego
   `./scripts/remote.sh open`. En ese orden, el estudio nunca queda abierto sin contraseêÂ±a y
   no necesitas usar por la red la pantalla de contraseêÂ±a, que de todas formas no estêÂ¡ disponible.
2. **MantêÂ©n la API en loopback.** Es el valor predeterminado. `BENCH_API_HOST=0.0.0.0` es una
   opciêÂ³n de exclusiêÂ³n que deberêÂ­as usar solo si tienes un motivo.
3. **Limita quiêÂ©n puede acceder.** `./scripts/remote.sh open --ip <your-ip>` es mejor que dejar
   un puerto abierto. Una direcciêÂ³n de Tailscale es mejor que ambas opciones y no requiere
   ningêÂºn puerto.
4. **Activa el firewall.** `./scripts/remote.sh open --firewall` permite primero SSH y luego
   habilita ufw. Revisa tambiêÂ©n el panel de firewall de tu proveedor de VPS: estêÂ¡ delante de
   ufw y no depende de nadie en la mêÂ¡quina.
5. **Termina HTTPS delante.** Apunta un dominio a la mêÂ¡quina y coloca nginx o Caddy delante
   con un certificado de Let's Encrypt, enrutando `/api`, `/media`, `/previews`, `/inputs`
   y `/projects` a `127.0.0.1:8787` y sirviendo `dist/` de `npm run build` como sitio.
   Luego cierra por completo el puerto 5200. Si haces esto, configura el proxy para que envêÂ­e
   `X-Forwarded-For`: la regla de acceso solo desde la mêÂ¡quina que aparece abajo depende de ello.
6. **EjecêÂºtalo con su propio usuario, no como root**, bajo una unidad de systemd, con `.env`
   en `600`, que es como lo escribe el estudio.
7. **CiêÂ©rralo al terminar la prueba.** `./scripts/remote.sh close`. La exposiciêÂ³n que olvidaste
   es la que te cuesta crêÂ©ditos del proveedor.

## Consejos que te ahorran tiempo y dinero

**Empieza con las rutas gratuitas.** Agnes (4 modelos) e ARCKHêimg (2, en tu propia GPU) no
cuestan nada. En el catêÂ¡logo de modelos, activa exactamente ese grupo con el interruptor
**No cost**. êÅ¡salas para encontrar el prompt que funciona y luego gasta en el modelo que mejor
lo genere.

**Selecciona el catêÂ¡logo una sola vez.** 73 modelos son muchos para recorrer. Filtra por
proveedor y luego usa êÂ«Disable those NêÂ» para ocultar lo que no vayas a usar. La selecciêÂ³n
es una preferencia, no un bloqueo: oculta modelos en los selectores, pero **Redo** de un
resultado anterior sigue funcionando. Al eliminar `data/catalog-prefs.json` restauras el
estado de fêÂ¡brica.

**Refina antes de gastar.** Puedes editar el prompt refinado antes de enviarlo.
LêÂ©elo. Es el momento mêÂ¡s barato para detectar un malentendido: despuêÂ©s de enviarlo,
la correcciêÂ³n cuesta otra ejecuciêÂ³n.

**Configura dos refinadores.** La cadena es Gemini ê¢â â OpenRouter ê¢â â Codex local.
Con uno solo, si se agota la cuota, todo el estudio se queda sin refinamiento: el prompt
se envêÂ­a tal cual y Agnes rechaza los que no estêÂ¡n en inglêÂ©s con un error que parece un
problema de Agnes, pero no lo es.

**Vuelve a ejecutar en lugar de volver a escribir.** Cada resultado conserva el modelo,
los controles, el prompt refinado, la idea original y los archivos adjuntos. Redo restaura
todo, asêÂ­ puedes ajustar una cosa sin pagar por una reescritura.

**Un mismo modelo puede aparecer en dos rutas.** Veo, Nano Banana, gpt-image y
gemini-image estêÂ¡n disponibles a travêÂ©s de mêÂ¡s de un proveedor, con distintos costos
(dêÂ³lares en fal, crêÂ©ditos del plan en Kling). El proveedor aparece junto al nombre en
el selector; es una elecciêÂ³n real, no un duplicado.

**Kling nunca reintenta automêÂ¡ticamente, a propêÂ³sito.** Todos los trabajos de Kling se
cobran, incluso los fallidos. No se vuelve a enviar nada a tus espaldas.

**Vigila el disco, no la CPU.** Cada archivo se replica localmente porque las URL de los
proveedores caducan: 24h en Kling y temporales en Agnes. Aproximadamente 1.3 MB por imagen
y 0.7ê¢â¬â5 MB por video. El estudio en reposo usa 274 MB de RAM.

**êÂ¿EstêÂ¡s creando un sitio web? Prefiere un agente.** Codex y Claude Code escriben los archivos
y corrigen sus propios errores. Los motores de modelos (Qwen local, OpenRouter) solo devuelven
texto, asêÂ­ que no necesitan un entorno aislado y no cuestan nada, pero requieren mêÂ¡s supervisiêÂ³n.

**IndêÂ­cale al creador una referencia propia.** Configura uno de tus sitios o PDFs en Config y
el creador calibra el acabado con respecto a êÂ©l: tokens, fuentes, paleta y radios. Nunca copia
la marca, los textos, la estructura ni los archivos.

## QuêÂ© puedes crear

| Espacio de trabajo | QuêÂ© ofrece |
| --- | --- |
| **Create** | ImêÂ¡genes y videos con referencias adaptadas al modelo, controles, borradores de prompts editables, cotizaciones, progreso y resultados integrados. |
| **Model catalog** | Rutas seleccionadas de texto a imagen, ediciêÂ³n de imêÂ¡genes, texto a video, imagen a video y video de referencia. |
| **Results** | Un archivo local que contiene el prompt enviado, el modelo, la URL del proveedor, el archivo local y el costo registrado. |
| **Websites** | Sitios estêÂ¡ticos originales con cêÂ³digo fuente editable, una vista previa local y un paquete descargable. |
| **Documents** | PDFs diseêÂ±ados respaldados por HTML editable, impresiêÂ³n con Chromium y revisiêÂ³n previa de desbordamientos. |
| **Connect** | ConfiguraciêÂ³n de MCP adaptada a la mêÂ¡quina y una skill portêÂ¡til para agentes compatibles. |

![Espacio de trabajo de creaciêÂ³n de Bench Studio](docs/bench-studio-create.png)

## El sistema en 30 segundos

```mermaid
flowchart LR
    Idea["Tu idea"] --> Client{"êÂ¿CêÂ³mo quieres trabajar?"}
    Client -->|Crear manualmente| UI["Estudio React"]
    Client -->|Delegar a un agente| MCP["Servidor MCP"]

    UI --> API["API local"]
    MCP --> API

    API --> Prompt["Refinamiento de prompt editable"]
    API --> Router["Enrutador adaptado a capacidades"]
    API --> Quote["Motor de cotizaciêÂ³n y precios"]

    Prompt --> Router
    Router --> Prov["fal êÂ· Kling êÂ· Agnes êÂ· kie êÂ· ARCKHêimg"]
    Prov --> Mirror["Copia local de medios"]

    API --> Projects["Ejecutor de sitios web y PDFs"]
    Projects --> Archive["CêÂ³digo fuente del proyecto, inspeccionable"]

    Quote --> Ledger[("Registro local SQLite")]
    Mirror --> Ledger
    Archive --> Ledger
```

El navegador nunca recibe secretos de proveedores. Se comunica con un servicio local que
valida los datos especêÂ­ficos de cada modelo, administra credenciales, transmite el progreso,
replica los artefactos y registra metadatos persistentes.

## Elige la estrategia de conexiêÂ³n adecuada

Bench usa un agregador porque una sola autenticaciêÂ³n y un êÂºnico modelo de cola son la forma
prêÂ¡ctica de ofrecer un catêÂ¡logo amplio e intercambiable. No es la êÂºnica arquitectura vêÂ¡lida.

```mermaid
flowchart TB
    Need{"êÂ¿QuêÂ© necesitas realmente?"}
    Need -->|Un modelo estable| Direct["Usa su API oficial"]
    Need -->|Muchos modelos intercambiables| Bench["Usa Bench + un agregador"]

    Direct --> D1["Posiblemente el precio mêÂ¡s bajo por ruta"]
    Direct --> D2["Una integraciêÂ³n por proveedor"]
    Direct --> D3["Ideal para un flujo de trabajo acotado"]

    Bench --> B1["Un modelo de autenticaciêÂ³n y cola"]
    Bench --> B2["Controles y registros coherentes"]
    Bench --> B3["Ideal para un estudio flexible"]
```

Puede que un agregador no siempre sea la ruta mêÂ¡s barata. Bench deja explêÂ­cita esa
compensaciêÂ³n en lugar de llamarla êÂ«sin recargoêÂ».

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
    R-->>B: Controles, lêÂ­mites y unidad de precio
    B-->>U: Prompt editable y estimaciêÂ³n previa
    U->>B: Aprueba la generaciêÂ³n
    B->>F: Datos validados especêÂ­ficos del modelo
    F-->>B: Progreso de la cola y URL del resultado
    B->>L: Replica los medios y escribe los metadatos
    B-->>U: Resultado local, resultado del proveedor y costo registrado
```

Bench registra lo que se enviêÂ³. Nunca afirma que una referencia adjunta influyêÂ³ en un resultado
solo porque una API aceptêÂ³ el campo; la fidelidad creativa aêÂºn requiere revisiêÂ³n humana.

## Inteligencia sobre modelos, no un menêÂº desplegable lleno de URL

Cada endpoint tiene supuestos distintos. Algunos aceptan una imagen, otros una lista, otros
requieren un fotograma inicial y otros no aceptan referencias. Bench separa el descubrimiento
de la admisiêÂ³n para producciêÂ³n:

```mermaid
flowchart LR
    Catalog["CatêÂ¡logo activo del proveedor"] --> Discover["InstantêÂ¡nea de descubrimiento"]
    Discover --> Evidence["Evidencia de esquemas y precios"]
    Evidence --> Review{"êÂ¿Es seguro para producciêÂ³n?"}
    Review -->|TodavêÂ­a no| Observe["Mantenerlo observable"]
    Review -->|SêÂ­| Registry["Registro seleccionado"]
    Registry --> UI["Controles pertinentes en la interfaz"]
    Registry --> MCP["Entradas MCP validadas"]
```

Esto evita que un modelo reciêÂ©n publicado, renombrado o con especificaciones incompletas
rompa en silencio un flujo de trabajo de pago.

## El refinamiento de prompts permanece visible

1. Escribe una solicitud creativa normal.
2. Bench agrega la estructura que probablemente entenderêÂ¡ el modelo seleccionado.
3. Revisa el prompt reescrito como borrador editable.
4. CêÂ¡mbialo o rechêÂ¡zalo antes de gastar nada.
5. Guarda el prompt final enviado junto con el resultado.

Si no hay una clave de Google configurada, el prompt original se envêÂ­a sin cambios y la
interfaz indica que el refinamiento estêÂ¡ deshabilitado.

## Transparencia de costos sin cêÂ¡lculos de marketing

Antes del envêÂ­o, Bench estima el costo a partir de la unidad de precio del modelo y de los
parêÂ¡metros solicitados. DespuêÂ©s de completar la tarea, registra el monto cobrado cuando el
proveedor ofrece suficientes datos del comprobante.

```mermaid
flowchart LR
    Params["Modelo + duraciêÂ³n + resoluciêÂ³n + cantidad"] --> Estimate["EstimaciêÂ³n previa"]
    Estimate --> Approval["AprobaciêÂ³n explêÂ­cita"]
    Approval --> Run["EjecuciêÂ³n del proveedor"]
    Run --> Record["Costo registrado + nivel de confianza"]
```

Los precios cambian. Las estimaciones no son garantêÂ­as. Bench distingue entre valores
estimados, medidos y registrados, en lugar de presentarlos todos como el mismo dato.

## El lêÂ­mite de tus datos locales

El repositorio comienza sin un directorio `data/`. Bench lo crea la primera vez que se ejecuta:

```text
data/
ê¢âÅê¢ââ¬ê¢ââ¬ bench.db              # generaciones, recursos, gastos y proyectos
ê¢âÅê¢ââ¬ê¢ââ¬ inputs/               # cargas replicadas
ê¢âÅê¢ââ¬ê¢ââ¬ outputs/              # generaciones replicadas
ê¢âÅê¢ââ¬ê¢ââ¬ previews/             # miniaturas locales de videos
ê¢ââê¢ââ¬ê¢ââ¬ projects/             # archivos fuente de sitios web y documentos
```

Todo el directorio estêÂ¡ excluido de Git. Al eliminar un resultado, se elimina su registro de la
base de datos local y sus archivos replicados. No se afirma que tambiêÂ©n se eliminen las copias
que conserve un proveedor externo de modelos.

```mermaid
flowchart LR
    Browser["Interfaz del navegador\nsin claves de proveedores"] --> Local["API loopback\nclaves + validaciêÂ³n"]
    Agent["Cliente MCP local"] --> Local
    Local --> Provider["Proveedor externo de modelos"]
    Local --> Disk["SQLite + archivos locales"]
```

## êÅ¡salo desde Claude, Codex o Cursor

Inicia Bench, abre **Connect**, elige tu cliente y copia la configuraciêÂ³n generada. Bench inserta
la ruta absoluta correcta para la mêÂ¡quina actual; el repositorio no incluye el directorio personal
de ningêÂºn usuario.

El servidor MCP ofrece once herramientas especializadas para:

- descubrir modelos e inspeccionar contratos de capacidades;
- cargar medios de referencia locales;
- generar imêÂ¡genes y videos;
- consultar resultados, vistas previas y gastos;
- crear y consultar el estado de proyectos de sitios web o documentos;
- recuperar artefactos locales de proyectos.

La skill incluida en `integrations/skills/bench-studio/` ofrece orientaciêÂ³n y criterios para
los flujos de trabajo. MCP proporciona la capa de ejecuciêÂ³n en vivo.

## Mapa del proyecto

```text
bench-studio-public/
ê¢âÅê¢ââ¬ê¢ââ¬ src/                     # interfaz React
ê¢âÅê¢ââ¬ê¢ââ¬ server/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ server.mjs           # API loopback y orquestaciêÂ³n
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ mcp.mjs              # servidor MCP stdio
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ registry.json        # lista seleccionada para producciêÂ³n
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ capabilities.json    # contratos de entradas aceptadas
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ profiles/            # inteligencia de prompts y precios
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ mcp-app/             # interfaz MCP integrada
ê¢âÅê¢ââ¬ê¢ââ¬ integrations/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ skills/bench-studio/ # skill portêÂ¡til de flujo de trabajo para agentes
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ macos/               # plantillas opcionales de agente de lanzamiento
ê¢âÅê¢ââ¬ê¢ââ¬ tests/                   # contratos, persistencia, API, a11y y E2E
ê¢âÅê¢ââ¬ê¢ââ¬ docs/                    # recursos multimedia del README pêÂºblico
ê¢âÅê¢ââ¬ê¢ââ¬ .env.example             # solo valores de ejemplo
ê¢ââê¢ââ¬ê¢ââ¬ package.json
```

## DocumentaciêÂ³n

| Documento | QuêÂ© incluye |
|---|---|
| [`docs/COMO-FUNCIONA.md`](docs/COMO-FUNCIONA.md) | CêÂ³mo funciona el sistema internamente: el contrato de proveedores, las particularidades medidas por proveedor, las categorêÂ­as de costos, la disponibilidad frente a la selecciêÂ³n, la cadena de refinamiento, el creador y el modelo de seguridad |
| [`docs/ACESSO-REMOTO.md`](docs/ACESSO-REMOTO.md) | Acceso remoto y configuraciêÂ³n de VPS: por quêÂ© la contraseêÂ±a va antes del puerto, quêÂ© modifica `remote.sh`, el orden de endurecimiento y quêÂ© sigue expuesto |
| [`docs/HISTORICO.md`](docs/HISTORICO.md) | Todo lo que se construyêÂ³ sobre el kit original y cada error encontrado, distinguiendo los que ya existêÂ­an de los introducidos durante el proceso |
| [`CHANGELOG.md`](CHANGELOG.md) | VersiêÂ³n por versiêÂ³n |
| [`.env.example`](.env.example) | Los 19 ajustes, quêÂ© habilita cada uno y dêÂ³nde obtener la clave |
| [`SECURITY.md`](SECURITY.md) | Modelo de amenazas y cêÂ³mo informar problemas |

## Comandos êÂºtiles

| Comando | PropêÂ³sito |
| --- | --- |
| `npm run dev` | Inicia la API local y la interfaz web. |
| `npm run build` | Compila la aplicaciêÂ³n web para producciêÂ³n. |
| `npm run registry` | Reconstruye el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruye el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualiza la informaciêÂ³n de descubrimiento y precios de los proveedores. |
| `npm run mcp` | Inicia el servidor MCP stdio. |
| `npm run set-password` | Configura o cambia la contraseêÂ±a del estudio (`-- --remove` la elimina). |
| `./scripts/remote.sh open` | Publica la interfaz en la IP de esta mêÂ¡quina, incluida la regla de firewall. |
| `./scripts/remote.sh close` | Revierte los cambios y vuelve a permitir solo el acceso local. |
| `./scripts/remote.sh status` | Indica si estêÂ¡ abierto o cerrado, en quêÂ© puerto y si tiene contraseêÂ±a. |
| `npm run test:contracts` | Ejecuta las pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Prueba el descubrimiento MCP y el comportamiento de los medios. |
| `npm run test:e2e` | Ejecuta recorridos en el navegador y comprobaciones de accesibilidad (requiere ejecutar una vez `npx playwright install chromium`). |
| `npm run test:release` | Ejecuta la verificaciêÂ³n completa de lanzamiento. |

## Seguridad y privacidad

**ConfiguraciêÂ³n predeterminada.** Ambos puertos estêÂ¡n vinculados a loopback y **no hay contraseêÂ±a**:
hablar con tu propia mêÂ¡quina no deberêÂ­a requerir una. Nada sale de tu mêÂ¡quina excepto las
llamadas que haces a los proveedores que configuraste.

**Claves.** Se leen en el servidor y nunca se devuelven a la interfaz. La pantalla Config muestra
si estêÂ¡n presentes, su origen y los êÂºltimos 4 caracteres, nunca el valor. `.env` se escribe con
permisos exclusivos para el propietario (`600`) y estêÂ¡ excluido de Git.

**ContraseêÂ±a opcional.** Configura `BENCH_PASSWORD` y la API exigirêÂ¡ una sesiêÂ³n:

```bash
npm run set-password              # la solicita sin mostrarla
npm run set-password -- --remove
```

Se almacena como un hash scrypt, asêÂ­ que nadie puede leer la contraseêÂ±a desde el archivo.
Al configurarla o cambiarla, se cierra la sesiêÂ³n de los demêÂ¡s de inmediato. êÂ¿La olvidaste?
Elimina la lêÂ­nea de `.env` y reinicia: ese es el mêÂ©todo de recuperaciêÂ³n, a propêÂ³sito, porque
quien tenga ese archivo ya tiene las claves que contiene.

La contraseêÂ±a protege la API y tus archivos generados. La estructura de la interfaz se sigue
sirviendo a cualquiera que acceda al puerto, pero sin sesiêÂ³n no muestra nada. Ocultar tambiêÂ©n
esa estructura es tarea de un proxy inverso, no de este proceso.

**La escritura de ajustes solo se permite desde la mêÂ¡quina.** Incluso con una sesiêÂ³n vêÂ¡lida,
las solicitudes `POST` a los endpoints de configuraciêÂ³n se rechazan desde la red: para cambiar
claves hay que estar en la mêÂ¡quina. Esto tambiêÂ©n funciona a travêÂ©s del proxy de desarrollo:
la API solo confêÂ­a en un origen reenviado cuando el socket ya estêÂ¡ en loopback, por lo que una
solicitud desde la red no puede falsificarlo.

**Exponerlo.** `./scripts/remote.sh open` publica la interfaz y abre el puerto; `close` revierte
ambos cambios. Consulta [Accede desde otra mêÂ¡quina](#reaching-it-from-another-machine) y
[DêÂ©jalo en ejecuciêÂ³n de forma segura](#leaving-it-up-safely). Es mejor usar Tailscale o un
proxy inverso protegido por contraseêÂ±a que dejar un puerto abierto.

- Un proveedor externo puede conservar los medios generados segêÂºn sus têÂ©rminos.
- La creaciêÂ³n de sitios web y documentos puede invocar un agente de programaciêÂ³n autenticado
  localmente. Revisa el cêÂ³digo fuente generado antes de desplegarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir el servicio.

## LêÂ­mites claros

- Bench es una herramienta local para un solo usuario, no un producto SaaS alojado para varios usuarios.
- El registro se selecciona deliberadamente; la presencia en el catêÂ¡logo no garantiza la admisiêÂ³n para producciêÂ³n.
- Las entradas aceptadas no garantizan la fidelidad creativa.
- La salida de sitios web es estêÂ¡tica por diseêÂ±o.
- La creaciêÂ³n de PDFs depende de una instalaciêÂ³n local de Chrome.
- La disponibilidad y los precios de los modelos pueden cambiar despuêÂ©s de sincronizar el catêÂ¡logo.
- Ser dueêÂ±o de esta capa implica mantener un pequeêÂ±o componente de software.

## Confianza en el lanzamiento

La verificaciêÂ³n de lanzamiento cubre compilaciones de producciêÂ³n, contratos de API y base de
datos, descubrimiento MCP, recorridos en el navegador, accesibilidad, contenciêÂ³n adaptable,
estados de error, transiciones de modelos y capturas visuales.

```bash
npm run test:release
```

## Licencia

Bench Studio Public estêÂ¡ disponible bajo la [Licencia MIT](LICENSE).

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible ê¢â¬ây tuyaê¢â¬â la capa que los rodea.**

</div>
