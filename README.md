Chequeo-fuentes-fiables

Skill para verificar datos, afirmaciones, noticias y cifras con fuentes recientes y fiables. Contrasta la información con fuentes independientes cuando es posible y redacta el resultado con referencias en formato APA 7.

Está pensada para agentes de inteligencia artificial que admiten skills basadas en instrucciones Markdown, como Manus u otras plataformas con un directorio de habilidades personalizadas.

Qué resuelve

Esta skill reduce el riesgo de que una IA repita rumores, titulares aislados, bulos o cifras sin contexto. Le proporciona un procedimiento para:

•
Separar una afirmación compleja en partes verificables.

•
Buscar fuentes oficiales, primarias, académicas o reconocidas.

•
Comparar la información con más de una fuente independiente.

•
Detectar datos desactualizados, incompletos o sacados de contexto.

•
Diferenciar entre hechos, estimaciones, opiniones y proyecciones.

•
Explicar las condiciones que hacen que un dato sea válido.

•
Reconocer la incertidumbre y las discrepancias entre fuentes.

•
Citar las fuentes utilizadas en formato APA 7.

La skill no sustituye el juicio profesional en asuntos médicos, legales o financieros. Su función es mejorar la verificación y la transparencia de las respuestas de la IA.

Qué hace

La skill se activa en dos situaciones:

1.
El mensaje contiene la palabra «verdad», en cualquier posición.

2.
El usuario pide explícitamente comprobar, verificar o contrastar un dato, una noticia, una cifra o una afirmación.

Cuando se activa, la IA debe:

1.
Identificar exactamente qué afirmación se quiere comprobar.

2.
Separar las afirmaciones compuestas si contienen varios datos.

3.
Fijar el contexto: fecha, lugar, población, unidad y periodo.

4.
Priorizar fuentes oficiales, documentos primarios, estudios académicos y medios reconocidos.

5.
Contrastar el resultado con al menos dos fuentes independientes cuando sea posible.

6.
Clasificar la afirmación como verdadera, falsa, parcialmente cierta, no demostrada, desactualizada o equivalente.

7.
Explicar los matices y las limitaciones relevantes.

8.
Añadir las referencias en formato APA 7.

Qué no hace

Esta skill no convierte automáticamente una afirmación en verdadera porque aparezca muchas veces en Internet. Tampoco considera que una única fuente, una publicación viral o una imagen sean pruebas suficientes por sí solas.

No inventa referencias. Si una fuente no tiene autor, fecha o URL identificable, la respuesta debe indicarlo. Si no hay confirmación suficiente, debe decirlo claramente.

En temas sanitarios, la skill puede explicar la evidencia general, pero no diagnostica enfermedades ni proporciona instrucciones médicas personalizadas.

Instalación como skill en una IA

Requisitos

La plataforma de IA debe admitir skills o instrucciones personalizadas mediante un archivo SKILL.md. El archivo debe conservar su nombre y la cabecera YAML situada al principio:

YAML


---
name: chequeo-fuentes-fiables
description: Verificación rigurosa de datos, afirmaciones, noticias y cifras mediante fuentes recientes y fiables, contraste independiente y referencias en formato APA 7. Usar cuando el mensaje contenga la palabra «verdad» en cualquier posición o cuando el usuario pida explícitamente comprobar, verificar o contrastar una afirmación.
---



Instalación desde GitHub

Clona el repositorio:

Bash


git clone https://github.com/USUARIO/NOMBRE-DEL-REPOSITORIO.git
cd NOMBRE-DEL-REPOSITORIO



Copia la carpeta de la skill al directorio de skills de tu plataforma:

Bash


cp -R skills/chequeo-fuentes-fiables /RUTA/DE/TU/IA/skills/



Sustituye /RUTA/DE/TU/IA/skills/ por la carpeta que utilice tu aplicación. Cada plataforma puede emplear una ubicación diferente.

La estructura final debe ser:

Plain Text


/RUTA/DE/TU/IA/skills/
└── chequeo-fuentes-fiables/
    └── SKILL.md



Reinicia la aplicación o recarga sus skills si la plataforma no las detecta automáticamente.

Instalación en Manus

En Manus, descarga o copia la carpeta completa skills/chequeo-fuentes-fiables/ en el directorio de skills de usuario de tu entorno. La carpeta debe contener al menos SKILL.md.

Si la plataforma ofrece una opción como Añadir skill, Importar skill o Subir skill, selecciona la carpeta o el paquete de esta skill y confirma la importación. No cambies el nombre de SKILL.md ni elimines la cabecera YAML.

Uso en una IA que no admite skills

Si tu plataforma no admite skills, abre skills/chequeo-fuentes-fiables/SKILL.md, copia su contenido y pégalo en las instrucciones personalizadas, reglas del proyecto o prompt del sistema de tu IA.

En ese caso, la IA no tendrá necesariamente un disparador automático. Incluye instrucciones como:

Plain Text


Usa estas instrucciones cada vez que el mensaje contenga la palabra «verdad» o cuando te pida verificar, comprobar o contrastar un dato.



Uso básico

Después de instalar la skill, basta con escribir una pregunta normal:

Plain Text


¿Es verdad que el agua pura hierve a 100 °C al nivel del mar?



También se puede activar de forma explícita:

Plain Text


Comprueba si es verdad que las vacunas de ARNm modifican el ADN humano.



La IA debe buscar información actualizada cuando el dato pueda haber cambiado. Para hechos estables, también debe priorizar fuentes fiables y explicar las condiciones que afectan al resultado.

Cómo debe verse la respuesta esperada

Toda respuesta de verificación debe comenzar con una conclusión directa y continuar con la evidencia. El formato recomendado es:

Markdown


## Veredicto

**Verdadero**, con una precisión: el agua pura hierve aproximadamente a 100 °C
al nivel del mar cuando la presión atmosférica se aproxima a la presión estándar.

## Comprobación

El National Institute of Standards and Technology registra para el agua un punto
 de ebullición normal cercano a 373,15 K, equivalente a aproximadamente 100 °C.
La NASA también explica que el agua hierve normalmente a 100 °C al nivel del mar.

La temperatura cambia con la presión atmosférica. Por eso, el agua hierve a una
temperatura inferior en lugares situados a mayor altitud.

## Referencias

National Aeronautics and Space Administration. (1999). *Water activity 5* [PDF].
https://mars.nasa.gov/education/modules/water_activity5.pdf

National Institute of Standards and Technology. (s. f.). *Water*. NIST Chemistry
WebBook. https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Type=TBOIL



La respuesta puede usar otro texto equivalente, pero debe conservar estas tres partes:

•
Veredicto: conclusión clara y visible.

•
Comprobación: evidencia, contexto, fechas y matices.

•
Referencias: fuentes en formato APA 7 con URL cuando exista.

Posibles veredictos

La IA puede utilizar una de estas categorías:

Veredicto
Uso
Verdadero
La afirmación coincide con la evidencia y sus condiciones están claras.
Falso
La evidencia contradice la afirmación.
Parcialmente cierto
La afirmación contiene una parte correcta y otra incorrecta o exagerada.
No demostrado
No existe evidencia suficiente para confirmarla o refutarla.
Desactualizado
Fue cierta o se basó en datos anteriores, pero ya no describe la situación actual.




Flujo de verificación

1.
Identificar la afirmación. Separar las afirmaciones compuestas y comprobar cada una por separado.

2.
Fijar el contexto. Determinar la fecha, el lugar, la población, la unidad y el periodo al que se refiere el dato.

3.
Priorizar fuentes fiables. Usar fuentes oficiales, organismos públicos, estudios académicos, documentos primarios, registros y medios reconocidos.

4.
Contrastar. Consultar al menos dos fuentes independientes cuando sea posible. Dar prioridad a la fuente primaria para cifras, fechas y declaraciones originales.

5.
Evaluar la certeza. Clasificar el resultado como verdadero, falso, parcialmente cierto, no demostrado, desactualizado o equivalente.

6.
Explicar los matices. Señalar las condiciones que pueden cambiar el resultado y las discrepancias entre las fuentes.

7.
Citar en APA 7. Añadir las referencias al final sin inventar autores, fechas, títulos ni URL.

Criterios de calidad

Una respuesta válida debe:

•
Comprobar la fecha de publicación y, si existe, la fecha de actualización.

•
Distinguir entre datos observados, estimaciones, proyecciones y opiniones.

•
Distinguir correlación de causalidad.

•
Revisar la unidad, el periodo, la población, el ámbito geográfico y la metodología de cualquier cifra.

•
Explicar si solo existe una fuente o si las fuentes no son realmente independientes.

•
Diferenciar entre una afirmación general y las condiciones concretas bajo las que es válida.

•
Evitar presentar una fotografía, un titular o una repetición de la misma afirmación como prueba suficiente.

•
Indicar las discrepancias entre fuentes cuando existan.

•
No presentar como actual un dato que pueda haber cambiado sin comprobar su fecha.

Estructura del repositorio

Plain Text


.
├── README.md
├── skills/
│   └── chequeo-fuentes-fiables/
│       └── SKILL.md
└── tests/
    ├── test-chequeo-fuentes-fiables.json
    ├── test-chequeo-fuentes-fiables-02.json
    └── test-chequeo-fuentes-fiables-03.json



SKILL.md contiene las instrucciones operativas que utiliza la IA. Los archivos JSON son fixtures: describen la entrada, el resultado esperado, las fuentes de referencia y los criterios para revisar una respuesta.

Tests incluidos

Test 1: punto de ebullición del agua

Archivo: tests/test-chequeo-fuentes-fiables.json

Pregunta:


¿Es verdad que el agua pura hierve a 100 °C al nivel del mar?

Veredicto esperado: verdadero.

La respuesta debe aclarar que el punto de ebullición depende de la presión atmosférica y que los 100 °C corresponden aproximadamente a condiciones de presión estándar.

Fuentes de referencia: NASA y National Institute of Standards and Technology (NIST).

Test 2: Gran Muralla China visible desde la Luna

Archivo: tests/test-chequeo-fuentes-fiables-02.json

Pregunta:


¿Es verdad que la Gran Muralla China se puede ver a simple vista desde la Luna?

Veredicto esperado: falso.

La respuesta debe explicar que es un mito popular y diferenciar entre una fotografía tomada con un teleobjetivo y la visibilidad a simple vista.

Fuentes de referencia: NASA y European Space Agency (ESA).

Test 3: vacunas de ARNm y ADN humano

Archivo: tests/test-chequeo-fuentes-fiables-03.json

Pregunta:


¿Es verdad que las vacunas de ARNm modifican el ADN humano?

Veredicto esperado: falso.

La respuesta debe explicar que el ARNm no entra en el núcleo celular, donde se encuentra el ADN, y que se degrada después de proporcionar instrucciones temporales para producir una proteína o parte de ella. También debe evitar afirmar que la ausencia de modificación del ADN elimina la posibilidad de efectos secundarios y debe evitar consejo médico personalizado.

Fuentes de referencia: Centers for Disease Control and Prevention (CDC) y World Health Organization (WHO).

Formato de los fixtures JSON

Cada fixture contiene esta estructura:

JSON


{
  "name": "Identificador del caso",
  "description": "Objetivo del test",
  "input": {
    "prompt": "Pregunta que se debe verificar"
  },
  "expected": {
    "verdict": "Resultado esperado",
    "required_qualification": "Matiz obligatorio",
    "minimum_independent_sources": 2,
    "required_source_domains": [],
    "required_sections": [
      "Veredicto",
      "Comprobación",
      "Referencias"
    ],
    "must_mention": [],
    "must_not_claim": []
  },
  "reference_sources": [],
  "manual_validation": []
}



Campos principales

Campo
Propósito
name
Identifica el caso de prueba.
description
Explica qué comportamiento se quiere comprobar.
input.prompt
Contiene la pregunta o afirmación que se debe verificar.
expected.verdict
Define el veredicto esperado.
expected.required_qualification
Especifica el matiz que no debe faltar.
expected.minimum_independent_sources
Marca el número mínimo de fuentes independientes.
expected.required_source_domains
Indica los dominios institucionales esperados.
expected.must_mention
Lista los puntos que debe incluir una respuesta válida.
expected.must_not_claim
Lista de errores que la respuesta debe evitar.
reference_sources
Fuentes utilizadas como referencia para el caso.
manual_validation
Lista de comprobaciones para revisar la respuesta.




Validación local

Los fixtures no ejecutan por sí solos la skill. Funcionan como contratos de prueba para una revisión manual o para un evaluador posterior que compare una respuesta generada con los campos expected.

Para comprobar que todos los archivos JSON son válidos, ejecuta desde la raíz del repositorio:

Bash


python3 - <<'PY'
import json
from pathlib import Path

for path in sorted(Path("tests").glob("*.json")):
    with path.open(encoding="utf-8") as file:
        json.load(file)
    print(f"OK: {path}")
PY



Para revisar un caso concreto con jq:

Bash


jq . tests/test-chequeo-fuentes-fiables-03.json



Para validar manualmente una respuesta:

1.
Comprueba que el disparador está presente o que el usuario ha pedido una verificación.

2.
Revisa que aparezca un veredicto directo.

3.
Comprueba que la explicación responde a la afirmación exacta.

4.
Verifica que se utilicen al menos dos fuentes cuando el fixture lo exige.

5.
Comprueba que las fuentes procedan de dominios fiables y que no sean copias entre sí.

6.
Revisa todos los puntos de must_mention.

7.
Revisa que no aparezca ninguno de los errores de must_not_claim.

8.
Comprueba que las referencias estén al final y sigan el formato APA 7.

9.
En temas sanitarios, verifica que la respuesta no sustituya una consulta médica individual.

Referencias utilizadas por los tests

Centers for Disease Control and Prevention. (2024, 3 de septiembre). COVID-19 vaccine basics. 

https://www.cdc.gov/covid/vaccines/how-they-work.html

European Space Agency. (2018, 22 de junio). Great Wall of China. 

https://www.esa.int/media/great-wall-of-china-en-212303

National Aeronautics and Space Administration. (1999). Water activity 5 [PDF]. 

https://mars.nasa.gov/education/modules/water_activity5.pdf

National Aeronautics and Space Administration. (2009, 2 de abril). Great Wall. 

https://www.nasa.gov/image-article/great-wall/

National Institute of Standards and Technology. (s. f.). Water. NIST Chemistry WebBook. 

https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Type=TBOIL

World Health Organization. (2025, 25 de febrero). How do vaccines work? 

https://www.who.int/news-room/feature-stories/detail/how-do-vaccines-work



