Sinanzas: asistente de finanzas personales con LangGraph

Agente que registra gastos e ingresos, consulta y analiza finanzas, genera reportes y alertas, y planifica metas de ahorro. Proyecto de ISY0101 Ingeniería de Soluciones con IA, Duoc UC.

EP2: construcción del agente (herramientas, memoria, recuperación semántica y planificación).
EP3: observabilidad, trazabilidad, seguridad y optimización del agente.

Integrantes: Samuel Acosta, Samuel Marín y Matías Pineda

Arquitectura

Grafo de orquestación

Flujo del grafo (LangGraph):

recuperar_contexto: busca en la memoria de largo plazo (FAISS) recuerdos relevantes del usuario.
router: clasifica la petición como simple o plan (regla rápida sin LLM + clasificador con ejemplos).
Ruta simple: agente ⇄ herramientas (ciclo ReAct con 10 herramientas).
Ruta plan: planificador (máx. 3 pasos) → ejecutor → evaluador (por reglas) → sintetizador.
El ejecutor usa un sub-agente de solo lectura (mínimo privilegio).
Antes del grafo, una capa de guardarraíles bloquea entradas inseguras y enmascara datos personales.
Componentes
Componente	Tecnología
Orquestación	LangGraph (StateGraph, ToolNode, conditional edges)
LLM	Gemini (gemini-3.5-flash-lite) vía langchain-google-genai
Memoria de corto plazo	MemorySaver (checkpointer por thread_id)
Memoria de largo plazo	SQLite (tabla memorias) + FAISS
Recuperación semántica	FAISS + gemini-embedding-001 sobre guías financieras
Datos	SQLite (gastos, ingresos, metas, memorias)
Trazabilidad (EP3)	Callback handler de LangChain → SQLite (consultas, eventos, resultados)
Dashboard (EP3)	Plotly, exportado a HTML interactivo
Herramientas

registrar_gasto, registrar_ingreso, crear_meta_ahorro, consultar_gastos, buscar_guias_financieras, detectar_gastos_hormiga, calcular_plan_ahorro, generar_alerta_categoria, generar_reporte_mensual, guardar_memoria.

Los cálculos se hacen en Python/SQL; el LLM solo interpreta y explica los resultados.

Observabilidad (EP3)
Trazabilidad

La clase Trazador (callback de LangChain) registra cada ejecución en SQLite:

consultas: una fila por pregunta (ruta, latencia total, estado, respuesta).
eventos: una fila por nodo, llamada al LLM y herramienta (latencia, tokens de entrada/salida, estado, argumentos y salida de la herramienta).
resultados: evaluación de cada caso de prueba.
Métricas implementadas
Métrica	Cómo se mide
Precisión	Ruta, herramienta y cifras correctas frente al resultado esperado
Consistencia	Mismo caso ejecutado 3 veces: proporción de rutas y herramientas iguales
Frecuencia de errores	Excepciones en agente, LLM o herramientas; estados sin_datos y error_logico
Latencia	p50, p95 y media por ruta; % del tiempo por nodo
Uso de recursos	Llamadas al LLM, tokens por consulta y por nodo, RAM y tamaño de la BD
Casos de prueba

12 casos con variabilidad de datos (normal, informal, dato faltante, entrada errónea, fuera de alcance, seguridad y plan) y 6 casos nuevos de generalización (G01–G06) que no se usaron para diseñar las mejoras.

Resultados antes / después de las mejoras
Métrica	Antes	Después
Precisión	75%	100%
Consistencia de herramientas	73%	100%
Casos con resultado estable	60%	100%
Latencia p50	15,1 s	9,5 s
Latencia p95	81,8 s	32,6 s
Latencia media ruta plan	65,6 s	31,7 s
Llamadas al LLM por consulta	6,5	2,2
Tokens por consulta	5.443	2.418
Precisión en casos nuevos (generalización)	–	83%

Mejoras aplicadas: registro de argumentos de herramientas (M1), router híbrido (M2), planificador acotado (M3), evaluador por reglas (M4), guardarraíles de entrada y corrección de la búsqueda de metas en calcular_plan_ahorro. Muestra pequeña por la cuota gratuita de la API: los porcentajes son indicativos.

Dashboard

Abrir en el navegador (requiere internet para cargar Plotly):

docs/dashboard_base.html: línea base.
docs/dashboard_mejorado.html: después de las mejoras.

Incluye: KPIs, precisión por tipo de caso, distribución de latencia por ruta, % de tiempo por nodo, tokens por nodo, consistencia por caso, estados de eventos y traza de la consulta más lenta.

Seguridad y privacidad (EP3)
Enmascaramiento de datos personales (RUT, tarjetas, correos, teléfonos, claves) en los logs y antes de enviar el texto al LLM.
Bloqueo de prompt injection y de temas fuera de alcance (recomendaciones de inversión) antes del LLM.
Validación de integridad: rechazo de montos negativos.
Mínimo privilegio: el sub-agente del plan solo consulta y calcula.
Retención y supresión: purgar_logs(dias) y suprimir_datos_usuario().
Referencia normativa: Ley N° 19.628 y su reforma, Ley N° 21.719.
Estructura del repositorio
notebooks/sinanzas_agente.ipynb   Notebook completo (agente + observabilidad)
docs/                             Diagrama del grafo y dashboards HTML
logs/base/                        Logs de la línea base (CSV)
logs/mejorado/                    Logs completos tras las mejoras + comparación (CSV)
requirements.txt                  Dependencias
Cómo ejecutarlo
Abre notebooks/sinanzas_agente.ipynb en Google Colab.
Crea una API key en Google AI Studio y guárdala en Secretos de Colab con el nombre GOOGLE_API_KEY (activa "Acceso desde el notebook").
Ejecuta Entorno de ejecución → Ejecutar todo. Las celdas de medición (EP3) tardan en total unos 25 minutos por el limitador de solicitudes.
Para una demo limpia, ejecuta reiniciar_demo() y usa un thread_id nuevo en cada prueba.
Para regenerar el dashboard sin volver a llamar al LLM: construir_dashboard("mejorado", "consistencia_mejorado", "Después de mejoras", "docs/dashboard_mejorado.html").
Evidencia de pruebas
Celdas de prueba del notebook (EP2 y EP3).
logs/base/ y logs/mejorado/: registros de ejecución exportados a CSV.
logs/mejorado/comparacion_antes_despues.csv: métricas antes y después.
Limitaciones
Cuota gratuita de Gemini: se aplica un limitador de 12 solicitudes/min, que explica gran parte de la latencia.
La base SQLite es local a la sesión de Colab: se pierde al cerrarla.
Las guías financieras son contenido de ejemplo.
Los guardarraíles se basan en reglas: no detectan variantes como "menos 3000" (caso G02).
Muestra de prueba pequeña y comportamiento probabilístico del LLM.
Uso de IA

Se utilizó Inteligencia Artificial (Claude/Deepseek) como apoyo para la estructuración del código, la depuración de errores y la redacción de este README. La lógica del agente, las decisiones de arquitectura, el análisis de los resultados y las pruebas fueron diseñadas y validadas por el equipo.
