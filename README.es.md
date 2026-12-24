# IA bajo tu control

[![Tu IA bajo control](guia/assets/banner-es.jpg)](https://inematds.github.io/ia-sob-seu-controle/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Este es un kit gratuito de decisión y verificación para quienes usan IA en el trabajo. Separa dos decisiones: quién puede acceder a los datos y qué solicitudes acepta responder el modelo. El kit incluye un ejercicio con una respuesta conocida, una ficha para completar y un verificador local para registrar tus decisiones. Para entender el tema, basta con leer; para ejecutar el verificador, necesitas Python. No instala ni configura modelos de IA.

Este repo ofrece un kit de decisión y verificación. Te ayuda a evaluar por separado la privacidad, la libertad de respuesta y la calidad. No instala una IA privada ni un modelo sin censura.

## Guía de uso

**https://inematds.github.io/ia-sob-seu-controle/guia/es/**

## Empezar

Python 3.10+ y Git, sin dependencias externas.

```bash
git clone https://github.com/inematds/ia-sob-seu-controle.git
cd ia-sob-seu-controle
python3 -m unittest discover -s tests -v
python3 scripts/conferir.py kit/exemplos/ficha.json
```

El ejemplo empieza incompleto y devuelve `invalida` (código 2). Abre `kit/exemplos/ficha.json` en un editor: completa el modelo y los campos, y marca las evidencias solo después de verificarlas. `revisar` (código 1) indica que hay algo pendiente; `ficha-conferida` (código 0) indica coherencia declarada, no una certificación. Aún hay que leer los avisos. En Windows, `py` puede sustituir a `python3`.

## Cuánto cuesta

La guía y el kit son gratuitos, y el verificador no cobra por uso. Para el ejercicio, usas la IA que elijas: en tu dispositivo, sin cobro por pregunta, o en un servicio, que puede exigir suscripción o cobrar por uso. Un servidor alquilado es un gasto aparte. Consulta el precio en el sitio oficial.

- **🧠 IA:** Responde el ejercicio y revisa el resultado en la aplicación que elijas. En un servicio por suscripción, consume el límite de tu plan.
- **⚙️ Programa, sin IA:** El verificador en Python lee tu ficha en la computadora y señala errores y pendientes. No usa internet ni IA.

## Qué incluye el kit

Este kit te ayuda a decidir dónde se ejecuta la IA, a qué puede acceder y cómo verificar la respuesta antes de usar datos reales de tu trabajo. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Ficha de decisiones](kit/exemplos/ficha.json)**: registra la tarea, el tipo de dato, dónde se ejecuta la IA, el modelo, los accesos, quién revisa y lo que ya verificaste.
- **[Verificador de la ficha](scripts/conferir.py)**: lee la ficha en tu computadora y muestra errores, pendientes y avisos. No prueba la IA ni demuestra privacidad.
- **[Ejercicio con una respuesta conocida](kit/exemplos/relatorio-ficticio.md)**: trae ingresos y gastos de una empresa inventada, con las cuentas correctas para comparar con la respuesta de tu IA.
- **[Prompt de revisión](kit/prompts/revisor.md)**: pide que la IA rehaga las cuentas, separe hechos de opiniones y termine con aprobado, corregir o no concluyente.

**Qué más incluye**

- **[Análisis para leer antes de decidir (en portugués)](docs/ANALISE.md)**: explica por qué menos rechazos no es lo mismo que privacidad y qué cambia entre IA local, servidor alquilado y nube.
- **[Pruebas del verificador](tests/test_conferir.py)**: comprueba, en nueve casos, si el programa reacciona bien ante fichas completas, incompletas o con respuestas inválidas.

## El proceso, de principio a fin

1. Lee el [análisis](../../docs/ANALISE.md) y elige lo que necesitas.
2. Completa la [ficha](../../kit/exemplos/ficha.json) con la configuración que pretendes usar.
3. Ejecuta la tarea con el [informe ficticio](../../kit/exemplos/relatorio-ficticio.md) en la aplicación de IA que hayas elegido.
4. Entrega los datos y el resultado al [revisor](../../kit/prompts/revisor.md) y compáralos con la referencia.
5. Si necesitas trabajar sin conexión, haz la prueba con la red desconectada después de descargar el modelo.
6. Registra las evidencias y ejecuta el verificador.

## Límites

El verificador solo lee JSON local y valida las decisiones declaradas. No inspecciona la red, el modelo, el hardware ni los archivos del usuario. No mide la calidad de la IA, no garantiza que no haya filtraciones y no instala software. El código es independiente del idioma de la guía; los archivos del kit y sus mensajes están en portugués (en portugués).


MIT para el código y los textos originales de este proyecto. Las marcas y los materiales externos pertenecen a sus respectivos autores.
