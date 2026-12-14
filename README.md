# Chequeo de fuentes fiables

Skill para Claude que activa un modo de verificación reforzada de datos y afirmaciones.

## Qué hace
Cuando se activa, Claude:
1. Identifica el dato o afirmación a comprobar.
2. Busca en fuentes fiables y verificables, evitando blogs o fuentes sin respaldo.
3. Contrasta el dato con al menos dos fuentes independientes cuando es posible.
4. Prioriza la información más reciente.
5. Responde con total sinceridad, señalando dudas o contradicciones en vez de ocultarlas.
6. Cita cada fuente en formato APA 7, incluyendo la URL cuando la fuente es una página web o un PDF.

## Cuándo se activa
- Si el mensaje contiene la palabra "verdad" en cualquier parte.
- Si el usuario pide explícitamente verificar, contrastar o comprobar algo.

## Instalación
Coloca la carpeta `chequeo-fuentes-fiables/` (con su `SKILL.md`) en el directorio de skills de Claude.

## Uso fuera de Claude
El formato `SKILL.md` es específico de Claude. Para usar esta misma lógica en otra IA (ChatGPT, Gemini, etc.), copia el contenido de los pasos como instrucción personalizada o prompt de sistema, sin necesidad de la cabecera YAML.
