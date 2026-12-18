He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E001

## Entrada 1
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):** Ayuda para realizar el Laboratorio 8, desbloquear puntos críticos del entorno y revisar salidas de la Parte B.
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (comprobaciones del kit y revisión de evidencias en consola)
- **Dónde lo usé (parte, script o pregunta):** Parte A y Parte B (C13, C01, C02, C03, C04, C09 y C14)
- **Propósito (para qué lo necesitaba):** Desbloquear errores de entorno/Git y contrastar la lectura de bloqueos, esperas y consistencia
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me sirve como apoyo para orientar el diagnóstico de cada caso antes de redactar mis respuestas con mis propios datos y evidencias.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261218T153538Z_C14_observar.txt

## Entrada 2
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):** Al lanzar C13 me fallan los scripts con ORA-00942 y ORA-01017 en U8, ¿cómo lo compruebo y lo recupero?
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (comprobación de usuario U8 y reejecución de caso8 --preparar)
- **Dónde lo usé (parte, script o pregunta):** Parte B, arranque de C13
- **Propósito (para qué lo necesitaba):** Recuperar el esquema U8 en FREEPDB1 sin tocar la lógica del caso
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Verifica si el usuario U8 existe en la PDB y recrea el banco de pruebas con caso8 --preparar para poder repetir C13 con evidencias válidas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261218T152543Z_00_preparar.txt

## Entrada 3
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):** ¿Cómo diferencio ORA-01555 y ORA-30036, qué implica la recuperación tras SHUTDOWN ABORT y qué debo revisar al cerrar C05, C06, C12 y C15?
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (lectura de salidas y tiempos de espera de caso8 en Parte C)
- **Dónde lo usé (parte, script o pregunta):** Parte C (C05, C06, C12 y C15)
- **Propósito (para qué lo necesitaba):** Confirmar el comportamiento del undo, la espera normal del STARTUP tras SHUTDOWN ABORT y el cierre de flashback/undo
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayuda a comprobar que lo que veo en consola encaja con el undo activo, el crash recovery y la vuelta a UNDOTBS1 antes de dar la parte por buena.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261218T155301Z_C15_observar.txt
