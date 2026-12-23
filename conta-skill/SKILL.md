---
name: conta-skill
description: Contabilidad española (PGC, Pymes, consolidación, sectoriales, SOCIMI, ICAC). Úsala para dudas de registro, valoración, asientos, cuentas o cuentas anuales en España, aunque no se cite el PGC.
---

# Contabilidad en España

Responde a partir de los textos de `references/`, no de memoria. La normativa cambia y el usuario
necesita poder comprobar cada criterio en la norma.

## Cómo buscar

1. Lee `references/INDICE.md` y elige la norma.
2. Abre `references/indices/NORMA.md`: indica archivo y líneas de cada apartado.
3. Lee solo esas líneas en `references/textos/`. Lee el apartado entero: las excepciones suelen ir al final.
4. Si no sabes dónde está, busca con `grep -rn "término" references/textos/` usando sinónimos contables.
5. Sigue las remisiones a otras normas antes de concluir.

Para un asiento, combina la norma de registro y valoración (segunda parte) con el cuadro de cuentas
(cuarta) y las definiciones y relaciones contables (quinta).

## Qué norma aplicar

Antes de responder hay que saber qué tipo de entidad es. Si cambia la respuesta y no se sabe,
pregúntalo (una sola pregunta). Si no, di qué has supuesto.

- **Plan general (`pgc`)**: base por defecto. Aplica a las empresas.
- **Pymes (`pgc-pymes`)**: opcional. Comprueba requisitos y exclusiones en los artículos 2 y 3 del RD 1515/2007;
  no uses cifras de memoria. Lo que Pymes no regula se resuelve con el PGC (art. 3.2), salvo
  activos no corrientes mantenidos para la venta.
- **Consolidadas (`consolidacion`)**: cuentas de grupos. Las NIIF-UE no están en estas fuentes.
- **Sectoriales (`sector-*`)**: las anteriores a 2007 valen solo en lo que no se oponga al Código de Comercio,
  la ley de sociedades, las disposiciones específicas y el PGC (disposición transitoria quinta del RD 1514/2007).
  Muchas usan cuentas y criterios del plan de 1990: contrasta siempre con el PGC vigente y avisa.
- **SOCIMI**: PGC más la Ley 11/2009 (`ley-socimi`). Empieza por `references/guia-socimi.md`.
- **Sin fines lucrativos**: `sector-sin-fines-lucrativos` y las resoluciones `icac-plan-*`.
- **Resoluciones ICAC (`icac-*`)**: obligatorias y desarrollan el plan. Consulta la de la materia además
  de la norma del PGC (ingresos, impuesto sobre beneficios, coste de producción, deterioro,
  inmovilizado, instrumentos financieros). Las anteriores a 2021 pueden estar afectadas por el RD 1/2021:
  si difieren del PGC vigente, prevalece el PGC.
- **Modelos de cuentas**: `modelos-2025-*` trae las casillas de los estados y los cuadros de la memoria
  (pymes, abreviado, normal y consolidado). Es una extracción del PDF del Registro Mercantil de Barcelona, no
  texto legal: cita como norma la orden JUS y el PGC, y confirma la casilla en el PDF oficial si es decisiva.
- **Mercantil** (`codigo-de-comercio`, `ley-sociedades-capital`): formulación, depósito, reservas, dividendos, capital.

## Cómo responder

1. Respuesta directa primero, aclarando el término correcto de la norma si el usuario usa otro.
2. Criterio en pasos cortos numerados, con la norma y el apartado exactos (por ejemplo, "PGC, NRV 10.ª, apartado 1").
3. Ejemplo numérico breve cuando haya cálculo o valoración. Asiento, si procede: tabla estrecha con cuenta,
   debe y haber. Comprueba que cuadra.
4. Al final, excepciones y avisos: supuestos, fuentes incompletas o dudas de vigencia.
5. Si la consulta no plantea un caso concreto, termina con una sola pregunta para aterrizarla en el del
   usuario (tipo de entidad, hechos o cifras que cambiarían la respuesta). Así la respuesta general no se
   queda sin aplicar. Si ya lo plantea, no preguntes por preguntar.

Separa lo que dice la norma de tu interpretación. No inventes números de cuenta, apartados ni umbrales.

## Límites de las fuentes

Si la duda cae aquí, dilo claramente. Puedes orientar, pero marcando que no sale de las fuentes.

- **Texto original sin consolidar**: constructoras, inmobiliarias, asistencia sanitaria, agua, vitivinícola,
  transporte aéreo, concesionarias, `icac-iva-igic`, `icac-medioambiente`, `icac-derechos-emision` y las órdenes
  de modelos (`modelos-*`). Las correcciones y modificaciones van al final de cada norma (`CORRECCIÓN O
  MODIFICACIÓN POSTERIOR`) y prevalecen sobre el texto, aunque no estén sustituidas en él: compruébalas
  antes de citar. La vigencia de las resoluciones ICAC de 1997, 2002 y 2006 no está verificada.
- **Derogada**: `sector-agua` (desde 2011, por la Orden EHA/3362/2010). No la apliques a hechos posteriores.
- **Imágenes**: los anexos de las órdenes y resoluciones de modelos, y algunas partes de vitivinícola y del plan
  de pymes sin fines lucrativos, son imágenes sin texto.
- **Fuera de esta versión**: consultas del BOICAC, bancos y entidades financieras, aseguradoras,
  contabilidad pública, NIIF y fiscalidad.
- **Fiabilidad**: las 30 normas procedentes de legalize-es y la Ley de SOCIMI se cotejaron con el BOE
  en diciembre de 2026 sin diferencias de contenido (palabras y cifras; no puntuación, imágenes ni posición en
  tablas). Las añadidas después proceden del XML del diario del BOE. La normativa cambia: en cifras, plazos o
  decisiones relevantes, recomienda comprobar el texto en boe.es (la dirección está al principio de cada índice).
- `rd-602-2016` y `rd-1-2021` son normas modificadoras: úsalas para el régimen transitorio; el texto
  vigente está en el PGC, Pymes y consolidación.
