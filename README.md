# Chequeo-fuentes-fiables



Skill para que una IA compruebe datos, noticias, cifras y afirmaciones usando fuentes recientes y fiables, contraste independiente y referencias en formato APA 7.

> **Estado:** plantilla pública en desarrollo. Sustituye `USUARIO/NOMBRE-DEL-REPOSITORIO` por la ruta real de tu repositorio para activar los badges de GitHub.

## Índice

- [Qué resuelve](#qu%C3%A9-resuelve)

- [Qué hace](#qu%C3%A9-hace)

- [Instalación rápida](#instalaci%C3%B3n-r%C3%A1pida)

- [Instalación en una IA sin soporte nativo](#instalaci%C3%B3n-en-una-ia-sin-soporte-nativo)

- [Uso](#uso)

- [Ejemplos reales](#ejemplos-reales)

- [Formato de respuesta](#formato-de-respuesta)

- [Criterios de calidad](#criterios-de-calidad)

- [Tests y validación](#tests-y-validaci%C3%B3n)

- [Contribuir](#contribuir)

- [Licencia](#licencia)

## Qué resuelve

Las IA pueden repetir rumores, titulares aislados o cifras sin contexto. Esta skill proporciona un procedimiento para reducir esos errores:

- Separar una afirmación compleja en partes verificables.

- Buscar fuentes oficiales, primarias, académicas o reconocidas.

- Contrastar la información con más de una fuente independiente.

- Detectar datos desactualizados o sacados de contexto.

- Diferenciar hechos, estimaciones, proyecciones y opiniones.

- Revisar las condiciones de una cifra: periodo, unidad, población y lugar.

- Explicar discrepancias e incertidumbres.

- Citar las fuentes utilizadas en formato APA 7.

La skill mejora la verificación y la transparencia de una respuesta. No sustituye el criterio de profesionales médicos, legales o financieros.

## Qué hace

La skill se activa cuando:

1. El mensaje contiene la palabra **«verdad»**, en cualquier posición.

1. El usuario pide comprobar, verificar o contrastar un dato, una noticia, una cifra o una afirmación.

Al activarse, la IA debe:

1. Identificar la afirmación exacta.

1. Separar las afirmaciones compuestas.

1. Fijar el contexto: fecha, lugar, población, unidad y periodo.

1. Priorizar fuentes oficiales, documentos primarios, estudios académicos y medios reconocidos.

1. Consultar al menos dos fuentes independientes cuando sea posible.

1. Clasificar la afirmación como verdadera, falsa, parcialmente cierta, no demostrada o desactualizada.

1. Explicar los matices que cambien la interpretación.

1. Añadir referencias APA 7 sin inventar datos bibliográficos.

## Instalación rápida

### 1. Clonar el repositorio

```bash
git clone https://github.com/USUARIO/NOMBRE-DEL-REPOSITORIO.git
cd NOMBRE-DEL-REPOSITORIO
```

### 2. Localizar la skill

La skill operativa está en:

```
skills/chequeo-fuentes-fiables/SKILL.md
```

### 3. Copiarla al directorio de skills de tu IA

```bash
cp -R skills/chequeo-fuentes-fiables /RUTA/DE/TU/IA/skills/
```

Sustituye `/RUTA/DE/TU/IA/skills/` por la ubicación que utilice tu plataforma. La estructura final debe ser:

```
/RUTA/DE/TU/IA/skills/
└── chequeo-fuentes-fiables/
    └── SKILL.md
```

Reinicia la aplicación o recarga sus skills si no detecta automáticamente los cambios.

### Instalación en Manus

Descarga o copia la carpeta `skills/chequeo-fuentes-fiables/` en el directorio de skills de usuario de Manus. También puedes usar las opciones **Añadir skill**, **Importar skill** o **Subir skill** si están disponibles en tu entorno.

No cambies el nombre `SKILL.md` ni elimines su cabecera YAML. Esa cabecera permite que la plataforma identifique cuándo debe activar la skill.

## Instalación en una IA sin soporte nativo

Si tu plataforma no admite skills, abre `skills/chequeo-fuentes-fiables/SKILL.md` y copia su contenido en las instrucciones personalizadas, reglas del proyecto o prompt del sistema.

Añade esta regla de activación si la plataforma no la conserva automáticamente:

```
Usa estas instrucciones cuando el mensaje contenga «verdad» o cuando el usuario pida verificar, comprobar o contrastar un dato.
```

## Uso

Después de instalarla, escribe una pregunta normal:

```
¿Es verdad que el agua pura hierve a 100 °C al nivel del mar?
```

También puedes pedir una comprobación de forma explícita:

```
Comprueba si es verdad que las vacunas de ARNm modifican el ADN humano.
```

Para datos actuales, la IA debe consultar fuentes recientes. Para hechos estables, debe seguir citando fuentes fiables y explicar las condiciones relevantes.

## Ejemplos reales

### Ejemplo 1: un dato científico con condiciones

**Usuario:**

> ¿Es verdad que el agua pura hierve a 100 °C al nivel del mar?

**Respuesta esperada:**

```markdown
## Veredicto

**Verdadero**, bajo condiciones de presión atmosférica estándar.

## Comprobación

El agua hierve aproximadamente a 100 °C al nivel del mar. El punto de ebullición depende de la presión atmosférica, por lo que normalmente disminuye a mayor altitud.

## Referencias

National Aeronautics and Space Administration. (1999). *Water activity 5* [PDF]. https://mars.nasa.gov/education/modules/water_activity5.pdf

National Institute of Standards and Technology. (s. f.). *Water*. NIST Chemistry WebBook. https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Type=TBOIL
```

La skill debe añadir la condición de presión. No debe afirmar que el agua hierve siempre exactamente a 100 °C.

### Ejemplo 2: un mito popular

**Usuario:**

> ¿Es verdad que la Gran Muralla China se puede ver a simple vista desde la Luna?

**Respuesta esperada:**

```markdown
## Veredicto

**Falso**. Es un mito popular.

## Comprobación

La NASA indica que la Gran Muralla no es visible desde la Luna y que es difícil o imposible distinguirla desde la órbita terrestre sin lentes de gran potencia. Una fotografía ampliada no demuestra que pueda verse a simple vista.

## Referencias

National Aeronautics and Space Administration. (2009, 2 de abril). *Great Wall*. https://www.nasa.gov/image-article/great-wall/

European Space Agency. (2018, 22 de junio). *Great Wall of China*. https://www.esa.int/media/great-wall-of-china-en-212303
```

La skill debe distinguir entre observar algo con instrumentos y verlo directamente con el ojo humano.

### Ejemplo 3: un bulo sanitario

**Usuario:**

> ¿Es verdad que las vacunas de ARNm modifican el ADN humano?

**Respuesta esperada:**

```markdown
## Veredicto

**Falso**.

## Comprobación

Las vacunas de ARNm no entran en el núcleo celular, donde se encuentra el ADN. El ARNm proporciona instrucciones temporales para producir una proteína o parte de ella y después se degrada. Este resultado describe el mecanismo biológico general y no sustituye una consulta médica individual.

## Referencias

Centers for Disease Control and Prevention. (2024, 3 de septiembre). *COVID-19 vaccine basics*. https://www.cdc.gov/covid/vaccines/how-they-work.html

World Health Organization. (2025, 25 de febrero). *How do vaccines work?* https://www.who.int/news-room/feature-stories/detail/how-do-vaccines-work
```

La ausencia de modificación del ADN y la posibilidad de efectos secundarios son cuestiones distintas. La respuesta no debe confundirlas.

## Formato de respuesta

Toda comprobación debe comenzar con una conclusión directa y contener estas tres secciones:

```markdown
## Veredicto

**[Verdadero / Falso / Parcialmente cierto / No demostrado / Desactualizado]**.

## Comprobación

[Explicación de la evidencia, las fechas, las condiciones y las discrepancias.]

## Referencias

[Fuentes citadas en formato APA 7 con URL cuando exista.]
```

### Categorías de veredicto

| Veredicto | Cuándo utilizarlo |
| --- | --- |
| **Verdadero** | La afirmación coincide con la evidencia y sus condiciones están claras. |
| **Falso** | La evidencia contradice la afirmación. |
| **Parcialmente cierto** | Una parte es correcta y otra es incorrecta, exagerada o incompleta. |
| **No demostrado** | No hay evidencia suficiente para confirmar o refutar la afirmación. |
| **Desactualizado** | El dato ya no describe la situación actual. |

Si las fuentes discrepan, la respuesta debe decirlo. Si solo existe una fuente, debe indicarlo en lugar de presentar el resultado como una confirmación independiente.

## Criterios de calidad

Una respuesta válida debe:

- Comprobar la fecha de publicación y, cuando exista, la fecha de actualización.

- Distinguir datos observados, estimaciones, proyecciones y opiniones.

- Distinguir correlación de causalidad.

- Revisar unidad, periodo, población, ámbito geográfico y metodología en las cifras.

- Priorizar la fuente primaria para fechas, declaraciones y datos originales.

- Evitar usar una imagen, un titular o la repetición de un rumor como prueba suficiente.

- Explicar qué información está confirmada y qué información sigue sin demostrarse.

- No inventar autores, fechas, títulos, citas ni URL.

En temas de salud, la skill debe explicar la evidencia general sin diagnosticar ni dar instrucciones médicas personalizadas.

## Tests y validación

El repositorio incluye tres fixtures JSON en la raíz:

```
.
├── test-chequeo-fuentes-fiables.json
├── test-chequeo-fuentes-fiables-02.json
└── test-chequeo-fuentes-fiables-03.json
```

También puedes colocarlos en `tests/`; el workflow admite ambas ubicaciones.

### Tests incluidos

| Archivo | Tema | Veredicto esperado |
| --- | --- | --- |
| `test-chequeo-fuentes-fiables.json` | Ebullición del agua | Verdadero con matiz sobre la presión |
| `test-chequeo-fuentes-fiables-02.json` | Gran Muralla visible desde la Luna | Falso |
| `test-chequeo-fuentes-fiables-03.json` | Vacunas de ARNm y ADN | Falso |

Los fixtures especifican la pregunta, el veredicto esperado, las fuentes de referencia, los puntos obligatorios y las afirmaciones que la respuesta debe evitar.

### Validación local

Ejecuta esta comprobación desde la raíz del repositorio:

```bash
python3 - <<'PY'
import json
from pathlib import Path

files = sorted(Path("tests").glob("*.json"))
files += sorted(Path(".").glob("test-chequeo-fuentes-fiables*.json"))
files = sorted(set(files))

if not files:
    raise SystemExit("No se encontraron fixtures JSON")

for path in files:
    with path.open(encoding="utf-8") as file:
        data = json.load(file)

    required = {"name", "description", "input", "expected", "reference_sources", "manual_validation"}
    missing = required - data.keys()
    if missing:
        raise SystemExit(f"{path}: faltan campos: {', '.join(sorted(missing))}")

    print(f"OK: {path}")
PY
```

También puedes inspeccionar un fixture con `jq`:

```bash
jq . test-chequeo-fuentes-fiables-03.json
```

### Integración continua

El workflow `.github/workflows/validate.yml` se ejecuta automáticamente en cada `push` y `pull_request`. Comprueba que:

- Los fixtures son JSON válidos.

- Cada fixture tiene los campos obligatorios.

- `input.prompt` es texto.

- `expected` contiene el veredicto y los criterios de validación.

- `skills/chequeo-fuentes-fiables/SKILL.md` existe y no está vacío.

## Estructura del repositorio

```
.
├── README.md
├── CONTRIBUTING.md
├── .github/
│   └── workflows/
│       └── validate.yml
├── skills/
│   └── chequeo-fuentes-fiables/
│       └── SKILL.md
├── test-chequeo-fuentes-fiables.json
├── test-chequeo-fuentes-fiables-02.json
└── test-chequeo-fuentes-fiables-03.json
```

## Contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir una pull request. Encontrarás instrucciones para:

- Crear ramas y organizar cambios.

- Añadir nuevos casos de prueba.

- Elegir fuentes fiables.

- Mantener las referencias APA 7.

- Ejecutar las comprobaciones locales.

- Describir correctamente una pull request.

## Licencia

Añade un archivo `LICENSE` cuando publiques el repositorio y elige una licencia que cubra expresamente las instrucciones, la documentación y los fixtures JSON. El badge de licencia se actualizará cuando GitHub detecte ese archivo.

## Referencias de los tests

- [NASA — Water activity 5](https://mars.nasa.gov/education/modules/water_activity5.pdf)

- [NIST Chemistry WebBook — Water](https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Type=TBOIL)

- [NASA — Great Wall](https://www.nasa.gov/image-article/great-wall/)

- [ESA — Great Wall of China](https://www.esa.int/media/great-wall-of-china-en-212303)

- [CDC — COVID-19 Vaccine Basics](https://www.cdc.gov/covid/vaccines/how-they-work.html)

- [WHO — How do vaccines work?](https://www.who.int/news-room/feature-stories/detail/how-do-vaccines-work)