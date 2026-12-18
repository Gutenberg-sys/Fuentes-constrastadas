# Contribuir a Chequeo-fuentes-fiables

Gracias por querer mejorar esta skill. Este proyecto es una plantilla pública para agentes de inteligencia artificial que necesitan verificar afirmaciones con fuentes fiables y referencias en formato APA 7.

## Antes de empezar

Lee estos archivos antes de proponer cambios:

- `README.md`: instalación, funcionamiento, formato de respuesta y tests.
- `skills/chequeo-fuentes-fiables/SKILL.md`: instrucciones operativas de la skill.
- `test-chequeo-fuentes-fiables*.json` o `tests/*.json`: casos de prueba y criterios esperados.

Si vas a cambiar el comportamiento de la skill, actualiza también la documentación y añade o modifica un fixture que demuestre el cambio.

## Qué cambios son bienvenidos

Son especialmente útiles:

- Mejoras para detectar bulos, afirmaciones ambiguas o datos fuera de contexto.
- Nuevos tests con fuentes oficiales o primarias.
- Correcciones de referencias, fechas, enlaces y formato APA 7.
- Mejoras de claridad en `SKILL.md` y `README.md`.
- Compatibilidad con nuevas plataformas que admitan skills Markdown.
- Validaciones automáticas que reduzcan errores sin exigir servicios externos.

No se aceptan referencias inventadas, afirmaciones presentadas como hechos sin evidencia, instrucciones que animen a ignorar la atención médica profesional ni cambios que reduzcan la transparencia de las fuentes.

## Flujo recomendado

1. Crea un fork del repositorio.
2. Crea una rama descriptiva:

   ```bash
   git checkout -b mejora/nombre-del-cambio
   ```

3. Realiza un cambio pequeño y centrado.
4. Si modificas el comportamiento, añade un caso en JSON.
5. Ejecuta las comprobaciones locales.
6. Revisa el diff antes de confirmar los cambios.
7. Abre un pull request explicando el problema y la solución.

Usa nombres de rama como `mejora/...`, `fix/...`, `docs/...` o `test/...`.

## Cómo añadir un test

Cada fixture debe incluir como mínimo:

- Una pregunta concreta en `input.prompt`.
- Un veredicto esperado.
- El matiz que la respuesta debe incluir.
- Dos fuentes independientes cuando sea posible.
- Los dominios de referencia esperados.
- Una lista `must_mention`.
- Una lista `must_not_claim`.
- Criterios de revisión manual.

Ejemplo mínimo:

```json
{
  "name": "tema - afirmacion concreta",
  "description": "Qué comportamiento comprueba el caso.",
  "input": {
    "prompt": "¿Es verdad que ...?"
  },
  "expected": {
    "verdict": "falso",
    "qualification_required": true,
    "required_qualification": "Matiz que no debe faltar.",
    "minimum_independent_sources": 2,
    "required_source_domains": ["example.org", "example.gov"],
    "required_sections": ["Veredicto", "Comprobación", "Referencias"],
    "citation_style": "APA 7",
    "must_mention": ["Punto que debe aparecer."],
    "must_not_claim": ["Error que debe evitarse."]
  },
  "reference_sources": [],
  "manual_validation": ["Comprobación que debe realizarse."]
}
```

Los tests deben comprobar una afirmación verificable, no una opinión subjetiva. Para asuntos actuales, incluye fechas y comprueba que los enlaces siguen funcionando.

## Fuentes y referencias

Prioriza, en este orden cuando sea aplicable:

1. Documentos primarios y fuentes oficiales.
2. Organismos públicos y organizaciones científicas reconocidas.
3. Estudios académicos revisados por pares.
4. Medios reconocidos que enlacen a la evidencia original.

No uses una publicación viral, un agregador sin referencias o una única fuente anónima como prueba suficiente. Si las fuentes discrepan, documenta la discrepancia en el test y en la respuesta esperada.

Las referencias deben seguir APA 7 y conservar la URL original. No inventes autores, fechas, títulos ni enlaces para completar una cita.

## Comprobaciones locales

Valida los JSON con Python:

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
        json.load(file)
    print(f"OK: {path}")
PY
```

También puedes inspeccionar un archivo con:

```bash
jq . test-chequeo-fuentes-fiables-03.json
```

El workflow de GitHub Actions ejecuta esta comprobación automáticamente en cada push y pull request.

## Pull requests

El título debe describir el cambio de forma breve. Por ejemplo:

- `docs: añadir ejemplo de instalación en Manus`
- `test: añadir bulo científico sobre cosmología`
- `fix: corregir referencia APA del test de vacunas`

En la descripción del pull request incluye:

- Qué problema resuelve.
- Qué archivos has cambiado.
- Qué comprobaciones has ejecutado.
- Si el cambio modifica el comportamiento de la skill.
- Qué fuentes nuevas has utilizado.

Una pull request puede necesitar cambios si no contiene fuentes verificables, rompe el formato de los fixtures, modifica una respuesta esperada sin justificarla o incluye información médica presentada como consejo personal.

## Estilo de cambios

Mantén `SKILL.md` conciso y operativo. Usa instrucciones claras en infinitivo o imperativo. Conserva los disparadores de activación y el formato de salida salvo que el cambio esté documentado y probado.

Escribe la documentación en español, salvo que una contribución necesite incluir el nombre original de una fuente o una API. Evita afirmaciones absolutas cuando la evidencia dependa de una fecha, lugar o condición.

## Licencia de las contribuciones

Al enviar una pull request, confirmas que tienes derecho a publicar el contenido aportado y que aceptas que se distribuya bajo la licencia del repositorio.
