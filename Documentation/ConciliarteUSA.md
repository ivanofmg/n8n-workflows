# Conciliarte USA – Documento Estratégico del Consultorio Jurídico Online

## 1. Definición del Concepto
Conciliarte USA es el piloto digital del Centro de Conciliación y Arbitraje **Conciliarte**, diseñado para ofrecer un consultorio jurídico 100 % virtual que atiende a colombianos residentes en Estados Unidos. La propuesta combina automatización con acompañamiento humano: el flujo de intake en n8n captura y clasifica solicitudes, mientras que conciliadores y abogados reales continúan la atención a través de Audara CCSaaS (video, voz y mensajería). El resultado es un servicio confiable que permite gestionar conciliaciones, acuerdos y trámites legales en Colombia sin necesidad de viajar.

## 2. Mercado Objetivo
- **Segmento principal:** Aproximadamente 2 millones de colombianos en EE. UU., incluyendo residentes permanentes, temporales y personas en proceso de regularización.
- **Necesidades recurrentes:**
  - Derecho de familia: divorcios de mutuo acuerdo, cuotas alimentarias, custodia, liquidación de sociedad conyugal.
  - Derecho civil y comercial: incumplimientos contractuales, propiedad horizontal, responsabilidad civil menor, disolución de sociedades pequeñas.
  - Trámites conexos: autenticaciones, poderes especiales, asesoría para ejecución de acuerdos en Colombia.
- **Motivaciones clave:** reducir costos de viaje, obtener respuestas ágiles, garantizar validez jurídica en Colombia y acceder a profesionales que comprendan su contexto bicultural.

## 3. Justificación Estratégica
- **Habilitadores legales vigentes:** Las Leyes 2213 y 2220 de 2022 permiten conciliación y actuaciones judiciales virtuales, incluyendo notificaciones electrónicas y firma digital con plena validez.
- **Brecha de oferta:** La diáspora colombiana carece de servicios especializados que operen desde Colombia con soporte integral en horario y canales estadounidenses.
- **Eficiencia operativa:** Automatizar el triage y la captura de datos libera tiempo de los conciliadores, acelera la evaluación y mejora la trazabilidad para reportes regulatorios.
- **Escalabilidad regional:** El modelo digital es replicable en Canadá y México, lo que respalda la expansión del programa Conciliarte a toda Norteamérica.

## 4. Objetivos
### 4.1 Objetivo General
Implementar un consultorio jurídico virtual que permita a colombianos en Estados Unidos resolver trámites legales en Colombia de forma ágil, segura y económicamente viable, integrando automatización n8n + IA con la operación humana de Conciliarte.

### 4.2 Objetivos Específicos
1. **Captación estructurada:** centralizar el registro de leads y antecedentes mediante formularios, bots y canales omnicanal conectados a un webhook único.
2. **Clasificación inteligente:** identificar materia jurídica, urgencia y requisitos mínimos con OpenAI para priorizar asignaciones.
3. **Conversión asistida:** entregar respuestas personalizadas que inviten a la evaluación gratuita y presenten paquetes pagos con transparencia.
4. **Trazabilidad y métricas:** mantener un repositorio actualizado (Google Sheets/CRM) que soporte auditoría, reportes y mejora continua.
5. **Expansión progresiva:** documentar aprendizajes y adaptar el modelo a otros países norteamericanos y al portafolio completo de conciliación y arbitraje.

## 5. Alcance del Sistema
- **Cobertura funcional:** atención inicial, evaluación gratuita, presentación de propuesta, onboarding y seguimiento del trámite de conciliación o asesoría legal.
- **Canales compatibles:** landing web, formularios, WhatsApp Business, Facebook Messenger, Instagram DM, llamadas y videoconferencias.
- **Integraciones tecnológicas:** n8n para automatizaciones, OpenAI para clasificación, Google Sheets/CRM para registros, Audara CCSaaS para comunicaciones, plataformas de firma electrónica y pasarelas de pago internacionales.
- **Gobernanza:** supervisión por parte del Centro Conciliarte, cumplimiento de políticas de protección de datos (habeas data colombiano y normativas estadounidenses relevantes), control de acceso basado en roles y registro de auditoría de cada interacción.

## 6. Arquitectura de Referencia
- **Capa de Experiencia:** sitio web informativo y widgets omnicanal gestionados por Audara CCSaaS.
- **Capa de Integración/Automatización:** workflows n8n (`workflows/Conciliarte/2001_Conciliarte_Openai_Intake.json`) para recibir formularios, normalizar datos, clasificar casos, registrar en Google Sheets/CRM y responder al solicitante.
- **Capa de Servicios Jurídicos:** conciliadores, abogados y asistentes que operan el caso en plataformas seguras de videoconferencia (Zoom Gov/Teams) y sistemas de gestión documental.
- **Capa de Datos y Conocimiento:** repositorio colaborativo (Google Drive/SharePoint) con actas, minutas y normativa; memoria vectorial (Mike AI) para jurisprudencia y prompts especializados.
- **Capa de Soporte y Cumplimiento:** monitoreo de KPIs, backups diarios, cifrado TLS, control de versiones de documentos y registro en SICAAC del Ministerio de Justicia.

## 7. Casos de Uso Clave
1. **Divorcio de mutuo acuerdo desde EE. UU.** – El solicitante entrega datos básicos, el sistema verifica requisitos y agenda audiencia virtual en menos de 3 meses.
2. **Modificación de cuota alimentaria** – Padres residentes en EE. UU. buscan ajustar obligaciones; la automatización detecta urgencia y genera checklist documental.
3. **Liquidación de sociedad conyugal o patrimonial** – Captura de inventario de bienes, coordinación de conciliador experto y guía de firma electrónica.
4. **Incumplimiento de contrato civil/comercial** – Se recopilan pruebas, se notifica a la contraparte y se planifica audiencia de conciliación virtual.
5. **Conflictos de propiedad horizontal** – Administración y residentes en Colombia reciben propuesta conciliatoria respaldada por actas digitales.
6. **Escalamiento a arbitraje regional** – Casos comerciales complejos se derivan al programa “Conciliarte” para Canadá y México, aprovechando la misma infraestructura.

## 8. Plan de Acción por Fases
| Fase | Duración estimada | Actividades principales | Entregables |
|------|-------------------|-------------------------|-------------|
| **1. Descubrimiento y UX** | Semanas 0–2 | Investigación con la diáspora, definición de propuesta de valor, diseño de formularios y landing page, alineación legal. | Brief de experiencia, prototipos y checklist de requisitos legales. |
| **2. Implementación del MVP** | Semanas 3–4 | Configuración de n8n, integración con OpenAI y Google Sheets/CRM, pruebas unitarias del webhook y copy inicial de respuestas. | Workflow funcional, hoja de registro, prompt aprobado. |
| **3. Operación Piloto** | Semanas 5–6 | Activación de canales en Audara, entrenamiento de conciliadores, verificación de identidad y firma electrónica, pruebas con clientes beta. | Manual operativo, casos reales atendidos, feedback recopilado. |
| **4. Optimización y Analítica** | Semanas 7–8 | Construcción de tableros de KPIs, ajustes de prompts, automatización de reportes regulatorios, refinamiento de scripts de venta. | Dashboard de indicadores, versión 2 del flujo de respuesta. |
| **5. Escalamiento Regional** | Semanas 9–12 | Adecuación para Canadá/México (moneda, husos horarios, partners), integración con procesos de conciliación y arbitraje completos, campañas de marketing segmentadas. | Playbook de expansión, lista de aliados, plan de marketing internacional. |

## 9. Automatización de Intake y Próximos Pasos
- **Workflow base:** `workflows/Conciliarte/2001_Conciliarte_Openai_Intake.json` con nodos de webhook, normalización, clasificación, Google Sheets y respuesta concierge.
- **Configuración pendiente:** reemplazar credenciales de OpenAI y Google, actualizar IDs de hojas, adaptar prompts y mensajes según lineamientos del equipo legal.
- **Siguientes acciones recomendadas:**
  1. Completar pruebas end-to-end con el equipo jurídico y documentar ajustes.
  2. Finalizar materiales de onboarding para conciliadores y asistentes.
  3. Establecer métricas objetivo (conversiones, tiempos de respuesta, NPS) y revisiones quincenales.
  4. Preparar la adaptación del flujo para el Centro de Arbitraje y Conciliación “Conciliarte” en Norteamérica.

---

Este documento sintetiza la visión estratégica y operativa del piloto Conciliarte USA y sirve como guía para su ejecución, validación y escalamiento.
