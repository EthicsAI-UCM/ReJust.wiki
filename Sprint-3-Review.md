## Sprint Review 3:

### Estado del Sprint Goal
Completado al 100%. En este tercer sprint cerramos todas las fisuras jurídicas y contradicciones del debate del 22 de octubre, evaluamos las implicaciones sociales del sistema sobre colectivos vulnerables y fijamos umbrales cuantitativos estrictos de equidad, riesgo y parada de emergencia en una memoria de síntesis y siete anexos.   

### Revisión del Sprint Backlog y Entregables (Tareas Completadas)

*   [x] **Documento Principal de Síntesis (Tarea transversal):** Se condensó en tres páginas operativas toda la arquitectura ética y social del cierre del proyecto:   
    *   Integración coherente de las mejoras post-debate, la viabilidad hacia 2030, las cinco líneas rojas y los protocolos de emergencia.   
    *   Articulación del enfoque interseccional, la auditoría de sesgos y el despliegue progresivo condicionado frente a alternativas no algorítmicas.   
*   [x] **Anexo I - Respuesta a las críticas del debate y adaptaciones del diseño:** Se resolvieron las siete objeciones del debate y se redactó una fe de erratas explícita que prevalece sobre pasajes previos contradictorios:   
    *   **Gobernanza e independencia judicial:** El Ministerio de Justicia provee el sistema sin ver consultas, mientras el CGPJ custodia registros organizados por expediente y nunca por juez (Instrucción 2/2026 y arts. 117 y 122 CE).   
    *   **Política finita de conservación:** Supresión del vídeo a los 30 días (Instrucción 4/2022), borrado inmediato de puntos corporales y plazos alineados con los arts. 105 y 260 del Reglamento Penitenciario.   
    *   **Biometría, original intacto y consentimiento:** *Pose Estimation* pasa a tratarse como minimización potencialmente biométrica (art. 13 LO 7/2021), aplicando difuminado solo a copias y eliminando el consentimiento del interno.   
    *   **Catálogo cerrado y registros administrativos:** La asistencia a talleres o destinos se extrae de registros del centro para evitar simulaciones ante cámara, prohibiendo decidir en contra con registros cuyo vídeo ya no exista.   
*   [x] **Anexo II - Análisis de plausibilidad hacia 2030:** Se examinó con realismo crítico la viabilidad tecnológica, de datos, jurídica e institucional de cada módulo:   
    *   **Dependencias tecnológicas:** Reconocimiento de tasas empíricas de alucinación jurídica del 17% al 88% (Dahl et al., 2024; Magesh et al., 2025), límites semánticos de ELI/ECLI y fragilidad de LAVAD (~80% AUC) en CCTV.   
    *   **Dependencias de datos:** Fragmentación procesal autonómica y entre tres administraciones penitenciarias (SGIP, Cataluña y País Vasco), ausencia de *ground truth* penal español y límites estadísticos en minorías.   
    *   **Marco regulatorio actualizado:** Impacto del *Digital Omnibus on AI* (Reglamento UE 2026/1744, que aplaza obligaciones de alto riesgo a diciembre de 2027) y necesidad de ley orgánica para activar el vídeo.   
    *   **Despliegue escalonado:** Hoja de ruta en tres fases condicionadas, empezando por el núcleo documental de Sentencia y dejando el vídeo desactivado hasta contar con habilitación legal, EIPD y piloto con el MNPT.   
*   [x] **Anexo III - Gestión de riesgos y medidas de control:** Se diseñó un sistema de gestión continua bajo el principio *«Control efectivo y auditable, no control absoluto»* (AI Act arts. 9, 14 y 15; NIST AI RMF; ISO/IEC 23894):   
    *   **Matriz sintética de 10 riesgos (R1-R10):** Prevención y contingencia frente a omisión silenciosa de pruebas de descargo, citas falsas, normas derogadas, *prompt injection* (Greshake et al., 2023) y contaminación entre módulos.   
    *   **Niveles de incidencia e indicadores:** Clasificación interna en nivel Moderado, Alto y Crítico, evaluada mediante ocho indicadores técnicos de cobertura documental, resistencia adversaria y contención.   
    *   **Escenarios críticos:** Ensayos específicos ante pérdida de jurisprudencia tras actualizaciones, *automation bias* (Buçinca et al., 2021) y presiones institucionales de productividad para no apagar un módulo defectuoso.   
*   [x] **Anexo IV - Límites, emergencias y rendición de cuentas:** Se blindaron las prohibiciones arquitectónicas, la respuesta operativa ante fallos y el reparto constitucional de responsabilidades:   
    *   **Cinco líneas rojas y exclusiones:** Bloqueo total de propuestas de fallo/pena, cero puntuaciones de riesgo, vídeo restringido a búsquedas bajo demanda y exclusión de jurado, menores y delitos que no sean menos graves (art. 33 CP).   
    *   **Botón de parada y emergencias:** Paso inmediato a modo manual sin detener plazos procesales (art. 14.4.e AI Act) y aviso al CGPJ o AEPD en 72 horas para brechas (Directiva 2016/680) o 15 días en incidentes graves (art. 73).   
    *   **Responsabilidad pública:** El juez responde en exclusiva de su motivación (art. 117.3 CE) y el Estado asume responsabilidad patrimonial en juzgados (art. 121 CE) y prisiones (art. 106.2 CE), publicando discrepancias solo agregadas.   
*   [x] **Anexo V - Usuarios y colectivos vulnerables:** Se elaboró el insumo de evaluación de impacto en derechos fundamentales (art. 27.1.c AI Act y Ley 15/2022):   
    *   **Cuatro asimetrías de poder:** Mitigadas con pantalla P6 asistida junto a los SOJP, reclamaciones tramitadas fuera de la jerarquía del centro, separación SGIP-CGPJ e igualdad gratuita de acceso para la defensa de oficio.   
    *   **Cuatro colectivos prioritarios y diez adicionales:** Protección frente a la Tabla de Variables de Riesgo de 1993 en extranjeros (Civio, 2025), contexto clínico voluntario en salud mental, regla de «oferta frente a participación» en mujeres (7% reclusas) y separación entre falta de domicilio y conducta, además de diez subgrupos específicos.   
    *   **Interseccionalidad:** Análisis de cuatro casos compuestos y del *fairness gerrymandering* (Crenshaw, 1989; Buolamwini y Gebru, 2018; Kearns et al., 2018), creando una marca de apoyo procesal invisible para el juez.   
*   [x] **Anexo VI - Auditoría de sesgos:** Se estructuró el protocolo de evaluación periódica y post-actualización sobre datos, modelos, interfaz y decisiones de diseño:   
    *   **Pruebas específicas por módulo:** Comprobación de simetría probatoria, invarianza contrafactual y documentos traducidos en Sentencia, y auditoría de ayudas técnicas de movilidad, ángulos e iluminación en Seguimiento.   
    *   **Procedimiento en cuatro fases:** Revisión de datos, pruebas con especialistas, análisis de desigualdades con apoyo cualitativo externo y suspensión con revisión retrospectiva de casos ante sesgos no corregibles.   
*   [x] **Anexo VII - Métricas de Equidad y Mínimos Autoimpuestos:** Se tradujeron los principios éticos en umbrales cuantificados y reglas automáticas de desconexión:   
    *   **Umbrales de *fairness*:** Máximo 3% de disparidad en omisión de pruebas de descargo, máximo 3% de caída en traducciones (con muestra mínima $N = 500$), máximo 5% de brecha audiovisual en movilidad reducida y 0% de variación contrafactual.   
    *   **Líneas rojas de despliegue:** Bloqueo ante una sola regresión adversaria, 100% de verificación oficial en BOE/CENDOJ, abstención obligatoria bajo el 90% de confianza ante informes contradictorios y *Kill Switch* definitivo frente a la inversión equivalente en personal humano.   