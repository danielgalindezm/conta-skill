# conta-skill

Skill de contabilidad española para agentes de IA. Responde a dudas de registro, valoración, asientos y
cuentas anuales a partir de los textos normativos incluidos, citando norma y apartado.

Sigue el formato abierto [Agent Skills](https://agentskills.io): una carpeta con un archivo `SKILL.md` y sus
referencias. No ejecuta código ni necesita conexión, claves ni dependencias.

## Instalación

### Como plugin de Claude Code

```bash
claude plugin marketplace add danielgalindezm/conta-skill
```

```bash
claude plugin install conta-skill@conta-skill
```

Conviene usar un solo método de instalación, para que la skill no aparezca dos veces.

### Con el instalador `skills`

Requiere Node.js. Detecta los agentes presentes y permite elegir en cuáles instalar:

```bash
npx skills add danielgalindezm/conta-skill -g
```

Sin `-g`, la skill se instala solo en el proyecto actual. Con `-a` se indica el agente:

```bash
npx skills add danielgalindezm/conta-skill -g -a claude-code -a codex
```

### Manual

Se clona el repositorio y se copia la carpeta `conta-skill` en el directorio de skills del agente.

```bash
git clone --depth 1 https://github.com/danielgalindezm/conta-skill.git
```

| Agente | Todos los proyectos | Un proyecto |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode | `~/.agents/skills/` | `.agents/skills/` |

Ejemplo para Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R conta-skill/conta-skill ~/.claude/skills/
```

Ejemplo para los agentes que usan `.agents`:

```bash
mkdir -p ~/.agents/skills && cp -R conta-skill/conta-skill ~/.agents/skills/
```

Las rutas dependen de la versión de cada agente; en caso de duda, prevalece su documentación.

Después de instalarla hay que abrir una sesión nueva del agente.

### Agentes y chats sin directorio de skills

En las aplicaciones que admiten subir skills, se comprime la carpeta `conta-skill` en un ZIP y se
carga. En un agente que solo lee archivos, basta con indicarle:
«Lee `conta-skill/SKILL.md` y sigue sus instrucciones».

## Funcionamiento

La skill se activa cuando la consulta trata de contabilidad en España, aunque no cite el Plan General de
Contabilidad. También se puede pedir por su nombre: «usa la skill conta-skill».

Ejemplos de consulta:

- «¿Cómo se contabiliza un anticipo a un proveedor de inmovilizado?»
- «Una pyme vende mercancía con derecho de devolución. ¿Qué asiento corresponde?»
- «¿Qué requisitos debe cumplir un inmueble para clasificarse como mantenido para la venta?»
- «¿En qué casilla del modelo abreviado van las inversiones inmobiliarias?»

El agente sigue siempre el mismo recorrido:

1. Elige la norma en `references/INDICE.md`.
2. Abre el índice de esa norma, que señala archivo y líneas de cada apartado.
3. Lee solo esas líneas, lo que evita cargar normas completas.
4. Contesta con la respuesta directa, el criterio por pasos con norma y apartado, un ejemplo o asiento cuando
   procede y los avisos sobre excepciones, vigencia o fuentes incompletas.

Si el tipo de entidad cambia la respuesta y no se conoce, el agente lo pregunta.

## Contenido

- Plan General de Contabilidad, PGC de Pymes y normas de consolidación.
- Adaptaciones sectoriales y entidades sin fines lucrativos.
- Resoluciones del ICAC.
- Código de Comercio y Ley de Sociedades de Capital.
- Ley 11/2009 de SOCIMI, con una guía de consulta.
- Órdenes y resoluciones sobre los modelos de cuentas del Registro Mercantil, y modelos 2025.

El listado completo está en [`references/INDICE.md`](conta-skill/references/INDICE.md).

Fuera de alcance: consultas del BOICAC, bancos y entidades financieras, aseguradoras, contabilidad pública,
NIIF y fiscalidad. La Ley de SOCIMI se incluye como texto legal; su guía es contable y del impuesto sobre
beneficios solo recoge lo necesario para contabilizarlo.

## Fuentes y fiabilidad

| Contenido | Origen |
|---|---|
| Normas consolidadas y Ley 11/2009 | [legalize-es](https://github.com/legalize-dev/legalize-es), cotejadas con el BOE en diciembre de 2026 sin diferencias de contenido |
| Normas sin texto consolidado añadidas | XML del diario del [BOE](https://www.boe.es) |
| Modelos 2025 | PDF del [Registro Mercantil de Barcelona](https://www.registromercantilbcn.es/?page_id=41388&lang=es) |

- El cotejo compara palabras y cifras, no la puntuación, las imágenes ni la posición de los datos en las tablas.
- Varias normas son el texto original sin consolidar. Sus correcciones van al final de cada una y prevalecen.
- La adaptación del sector del agua está derogada y figura señalada.
- Los anexos publicados como imagen no tienen texto.
- Los modelos 2025 son una extracción automática, solo en castellano y sin las partes que el PDF trae
  únicamente en catalán. La casilla se debe confirmar en el PDF oficial.
- Los textos reflejan la normativa a diciembre de 2026 y no se actualizan solos.

La sección «Límites de las fuentes» de [`SKILL.md`](conta-skill/SKILL.md) recoge el detalle.

## Actualización

Con el instalador:

```bash
npx skills update
```

En una instalación manual, se sustituye la carpeta por la versión nueva.

## Aviso

Las respuestas son orientativas y no sustituyen el asesoramiento profesional. El texto con validez jurídica es
el publicado en el BOE. Este proyecto no está afiliado al BOE, al ICAC ni al Registro Mercantil, ni cuenta con
su respaldo.

## Licencia

Las instrucciones de la skill, las guías, los índices y esta documentación se publican bajo licencia
[MIT](LICENSE). La licencia no se aplica a los textos normativos ni a los modelos, que conservan las
condiciones de sus fuentes.
