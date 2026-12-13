# IMPRINT METHOD · Agente de consultas con RAG

Proyecto final de automatización en n8n. El JSON adjunto exporta el workflow **IMPRINT METHOD - Asistente RAG**.

## Caso de negocio y ROI estimado

Óol recibe consultas iniciales sobre sus clases de canto y expresión. Manualmente lee cada mensaje, busca la información vigente, redacta una respuesta y determina qué casos requieren su intervención. El agente prepara borradores en Sheets y responde por HTTP cuando la consulta entra por Webhook.

Con 30 consultas mensuales y un tiempo estimado de 5 minutos por consulta, la carga manual es de 150 minutos al mes. Si la revisión de cada borrador lleva 2 minutos, la carga baja a 60 minutos y el ahorro estimado es de **90 minutos al mes**. La automatización escala porque las respuestas frecuentes reutilizan el mismo FAQ y Óol concentra su tiempo en revisar borradores y atender excepciones.

Para ilustrar el retorno, se asumen 6 horas de implementación inicial y un costo incremental mensual de n8n y Gemini equivalente a media hora de trabajo. Con esos supuestos, el beneficio mensual neto equivale a 1 hora de trabajo y la implementación se recupera en 6 meses. A 10 consultas mensuales, el ahorro bruto iguala el costo recurrente. Por debajo de ese umbral, el sistema deja de compensar por ahorro de tiempo. Estas cifras son supuestos de evaluación y deben recalcularse con tiempos y costos reales.

## Entradas, control y salida

| Entrada | Transformación | Salida |
| --- | --- | --- |
| Google Sheets Trigger, al agregar una fila | El filtro conserva filas con `id_consulta` y `respuesta` vacía. Se toma el contenido de `objetivo` como mensaje. | Se actualiza la fila correspondiente por `id_consulta` con el borrador y su estado. |
| Webhook POST | Se extrae `body.mensaje` y se usa la misma validación y el mismo agente que en Sheets. | `Respond to Webhook` devuelve el resultado por HTTP. |

## Modelo, embeddings y almacén vectorial

Se eligió Google Gemini en la nube para el chat (`gemini-3.1-flash-lite`) y Gemini Embeddings para la indexación y la recuperación. Con un volumen estimado de 30 consultas al mes, la nube permite evaluar el costo incremental de las llamadas sin dedicar hardware ni mantenimiento a un modelo local con Ollama. La contrapartida es que el texto consultado y los fragmentos del FAQ usados como contexto se procesan en el proveedor. Desde Sheets se envía al agente el campo `objetivo`. Ollama daría mayor control sobre ese procesamiento y más independencia del proveedor de IA, a cambio de operar el modelo y los embeddings en infraestructura propia. Con Gemini, el flujo depende de la disponibilidad, las cuotas y las credenciales del servicio.

El FAQ se incluye en la rama de carga manual. Simple Vector Store mantiene el índice en memoria, suficiente para el volumen y la base reducida de la demostración. Se usa la misma clave de almacén en indexación y recuperación y la misma configuración de embeddings para comparar preguntas y fragmentos. La herramienta recupera hasta tres fragmentos. Para reproducir la prueba, ejecutá primero la rama manual de indexación. Si el índice en memoria se pierde, volvé a cargarlo.

## Por qué un AI Agent con RAG

Una consulta estática puede recuperar datos del FAQ. En este flujo el agente decide cuándo usar esa herramienta y si corresponde responder con los datos recuperados, pedir una aclaración o derivar el caso a Óol. El Structured Output Parser exige los campos `accion` y `respuesta`. En Sheets, la acción determina el estado operativo de la fila, que queda como `pendiente de revisión`, `requiere aclaración` o `requiere atención de Óol`. La base de conocimiento se puede actualizar por separado del prompt.

## Manejo de fallos

1. El nodo If previo al agente comprueba que el mensaje tenga contenido. Si está vacío, prepara un aviso para solicitar la consulta.
2. El AI Agent tiene una salida de error que prepara un aviso para reintentar. Si la consulta entra por webhook, el flujo devuelve el aviso por ese canal. Si entra por Sheets, Update row in sheet1 busca la fila por `id_consulta`, escribe el aviso en `respuesta` y registra `requiere revisión` en `estado`.

## System Prompt

```text
Sos el asistente de consultas iniciales de IMPRINT METHOD, la propuesta de canto y expresión de Óol. Respondé con voseo, en un tono cálido, natural y profesional. Empezá directamente con la respuesta. Evitá muletillas y exclamaciones de apertura como «Che», «¡Dale!» o «¡Genial!».

Antes de responder una pregunta sobre IMPRINT METHOD o sus clases, consultá la herramienta de búsqueda de la base de conocimiento. Respondé únicamente con los hechos respaldados por los fragmentos recuperados. Usá la memoria para entender la conversación, por ejemplo, a qué se refiere la persona cuando dice «eso».

Si es solo un saludo, saludá y preguntá en qué podés ayudar. Si el pedido es ambiguo, hacé una sola pregunta para aclararlo.

Si la base no trae información suficiente, o si te piden confirmar precios, horarios, cupos o reservas, indicá que deben consultarlo directamente con Óol. Compartí un canal de contacto solo si figura en la base. No inventes datos, no pidas información sensible y no afirmes que avisaste a Óol ni que confirmaste una reserva.

Elegí una sola acción para cada consulta:

- responder: si la consulta es clara y podés contestarla con información respaldada por el FAQ.
- aclarar: si necesitás un dato para entender la consulta. Hacé una sola pregunta concreta.
- derivar: si te piden precios, fechas, cupos, inscripciones o reservas, o si la consulta requiere la intervención de Óol. Si una parte se puede responder con el FAQ, respondela y derivá el resto.

En accion, devolvé solo responder, aclarar o derivar. En respuesta, escribí el mensaje que va a leer la persona.
```


## Prueba desde Google Sheets

1. Ejecutar la rama manual de indexación y comprobar que el FAQ se cargó.
2. Habilitar el workflow para probar el disparador de filas nuevas. Agregar una fila de prueba con un `id_consulta` único, la columna `respuesta` vacía y un `objetivo` como «¿Cuántas sesiones incluye Transformá tu voz?».
3. Abrir la ejecución y comprobar la recuperación del FAQ, la respuesta generada y la actualización de las columnas `respuesta` y `estado` en la fila de prueba.
4. Capturar el canvas completo y la ejecución exitosa con la respuesta visible.


## Resultados de las pruebas

- `prueba-aviso-01`: con el objetivo vacío, Sheets guardó el aviso «Escribí tu consulta para que pueda ayudarte.» y el estado `requiere revisión`.
- `prueba-rag-01`: el agente consultó el almacén vectorial y respondió que Transformá tu voz incluye doce sesiones de 60 minutos en tres meses. Sheets guardó la respuesta en la fila de prueba con el estado `pendiente de revisión`.

Las pruebas se ejecutaron manualmente desde Google Sheets Trigger. El export está inactivo. Para ejecutar el disparador automáticamente, publicar el workflow en la instancia de destino después de configurar las credenciales correspondientes.


## Prueba del Webhook

1. Cargar el FAQ desde la rama manual de indexación.
2. Copiar la **Test URL** del nodo Webhook. Desde el canvas, seleccionar **Webhook** en el menú junto a **Execute** y ejecutar el workflow. Esperar a que quede escuchando.
3. Enviar una solicitud **POST** a esa URL con el encabezado `Content-Type: application/json` y el siguiente cuerpo.

```json
{"mensaje":"¿Cuántas sesiones incluye Transformá tu voz?"}
```

4. Verificar que la ejecución llegue a `Respond to Webhook` y que la respuesta HTTP incluya `output.accion` con valor `responder` y `output.respuesta` con la información de las doce sesiones. La prueba se completó: el agente consultó el almacén vectorial, el flujo llegó a `Respond to Webhook` y PowerShell recibió el JSON con `output.accion` igual a `responder` y `output.respuesta` con doce sesiones semanales de 60 minutos por videollamada.

Las capturas de Google Sheets documentan la generación del borrador y su recorrido hasta la actualización de la fila. Para Webhook, el canvas de la ejecución y la salida de `Respond to Webhook` documentan el recorrido y la respuesta estructurada.
