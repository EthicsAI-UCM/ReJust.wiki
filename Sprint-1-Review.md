## Sprint Review 1

### Estado del Sprint Goal
Completado. Durante este primer sprint logramos asentar las bases conceptuales, técnicas, legales y éticas del proyecto, culminando en la entrega del documento de especificación inicial de ReJust para el horizonte de 2030.

### Revisión del Sprint Backlog (Tareas Completadas)

*   [x] Ámbito y Alcance (Rodrigo): Se delimitó la actuación del sistema al ámbito penal y penitenciario en España para 2030 dentro del marco *DigitalJustice@2030*, respetando el art. 117.3 de la Constitución y la Instrucción 2/2026 del CGPJ. Se estructuró la división funcional entre ReJust-Sentencia (enjuiciamiento, excluyendo instrucción, menores y Tribunal del Jurado) y ReJust-Seguimiento (ejecución de penas bajo el art. 76 de la LOGP, exclusivamente para condenados en firme y respetando las competencias de Cataluña y País Vasco).
*   [x] Uso de IA y Componentes (Lucas): Se diseñó la arquitectura funcional combinando recuperación léxica y semántica, grafos de conocimiento y búsquedas *multi-hop* (tomando *Graph-R1* como referencia) junto con un razonamiento multiagente. Asimismo, se planteó la descripción de acontecimientos observables en vídeo (basada en *LAVAD*) y el estudio *offline* de mejoras mediante *Dream-RSI*.
*   [x] Definición de Actores (Pablo): Se mapearon todos los actores del ecosistema: colectivos afectados (encausados, internos, víctimas), operadores jurídicos/penitenciarios y organismos reguladores como AESIA y AEPD. Se fundamentó la elección de la perspectiva de la persona interna por ser el sujeto más vulnerable y quien soporta las consecuencias directas del sistema con menor control sobre sus datos, garantizando la igualdad de armas para su defensa.
*   [x] Datos y Modelos (Alberto): Se estableció una arquitectura donde ambos módulos comparten infraestructura pero mantienen estrictamente separados los datos, permisos, finalidades y evaluación para no contaminar el juicio de culpabilidad con datos penitenciarios. Se aplicó el principio de minimización descartando la telemetría continua por defecto y prohibiendo que los datos reales alimenten automáticamente el entrenamiento de los modelos.
*   [x] Análisis de Riesgos Éticos (Andrea): Se identificaron y establecieron medidas de mitigación para cinco bloques críticos: privacidad y videovigilancia (excluyendo espacios íntimos e inferencias emocionales), sesgos y discriminación (auditando variables *proxy* socioeconómicas), transparencia y explicabilidad, errores u omisiones del sistema (obligación de abstenerse ante incertidumbre) y supervisión humana efectiva.
*   [x] Investigación de Referencias (Jesús): Se fundamentó la originalidad y viabilidad del proyecto mediante 15 referencias normativas y científicas, contrastando ReJust con sistemas previos de evaluación de riesgo como COMPAS y RisCanvi (Informe Tiresias), asistentes jurídicos como PROMETEA y los desarrollos de la *Cour de cassation* junto a INRIA.

### Feedback del Debate e Inspección
Durante la presentación y defensa del Sprint 1 en clase, recibimos críticas constructivas por parte de los compañeros y del profesor que evidenciaron puntos que requerían mayor concreción:

Identidad del promotor y prohibición de influencia: Surgieron dudas sobre si éramos una empresa privada o el Gobierno, y sobre cómo evitar que el sistema influyera ilegalmente en la decisión del juez.

Gestión de videovigilancia y dataset: Fue el punto más criticado; se cuestionó cómo entrenaríamos la IA sin violar la privacidad de los presos y cómo encajaba el análisis conductual con la obligación legal de borrar las grabaciones a los 30 días.

Juez vs. Jurado y omisión de pruebas: Se nos pidió profundizar en por qué un juez profesional sí puede usar la herramienta frente a un jurado popular, y cómo garantizar que la IA no omita pruebas favorables o contrarias.