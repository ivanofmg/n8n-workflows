# Conciliarte USA – Piloto de Consultorio Jurídico Online

## Objetivos del Piloto
- **Atención primaria** a colombianos residentes en Estados Unidos que requieren resolver trámites legales en Colombia.
- **Captura estructurada de datos** para calificar la viabilidad de conciliaciones y otros servicios jurídicos.
- **Resolución de dudas frecuentes** mediante agentes asistidos por IA con transferencia fluida hacia abogados humanos.
- **Conversión a servicios pagos** al presentar propuestas claras de valor, costos y siguientes pasos.

## Casos de Uso Prioritarios
1. **Derecho de familia**: divorcios de mutuo acuerdo, cuotas alimentarias, custodia y liquidación de sociedad conyugal.
2. **Derecho civil y comercial**: incumplimientos contractuales, propiedad horizontal, responsabilidad civil menor y liquidación de sociedades.
3. **Orientación migratoria complementaria**: derivaciones hacia aliados en EE. UU. para asuntos que excedan la jurisdicción colombiana.

## Flujo Operativo Digital
1. **Captación omnicanal**
   - Formulario web y landing enfocada en colombianos en EE. UU.
   - Widgets de mensajería (WhatsApp, Messenger, Instagram DM) conectados a Audara CCSaaS.
   - Bot de triage inicial (n8n + OpenAI) que clasifica tipo de caso, urgencia y jurisdicción.
2. **Evaluación gratuita**
   - Creación automática de expediente en CRM (ej. Pipedrive/HubSpot) con checklist legal.
   - Agenda coordinada vía Donna AI con disponibilidad de conciliadores y abogados.
   - Guion de discovery asistido por IA para identificar documentos y partes involucradas.
3. **Presentación de propuesta**
   - Generación de minutas personalizadas: costos, tiempos, alcance y requisitos legales.
   - Envío seguro al cliente por correo/SMS y almacenamiento en Drive/SharePoint.
4. **Onboarding y pago**
   - Integración con pasarela (Stripe/PayU) para pagos desde el exterior.
   - Automatización de emisión de recibos y actualización contable para Jessica/Louis AI.
   - Recolección de poderes y autorizaciones con firma electrónica (DocuSign o eSign compatible Ley 527/1999).
5. **Gestión del trámite**
   - Notificación a la parte convocada vía correo certificado electrónico (Ley 2213/2022, Art. 8).
   - Agenda de audiencia virtual en plataforma segura (Zoom Gov/Teams) con registro y verificación de identidad.
   - Elaboración del acta, firma digital y registro en SICAAC.
6. **Cierre y seguimiento**
   - Entrega de acta y respaldo documental al cliente.
   - Encuesta de satisfacción y programa de referidos.
   - Activación de campañas de nutrición para futuros servicios (arbitraje, conciliación internacional).

## Arquitectura Tecnológica Inicial
- **Canales y Captura**: Landing optimizada (Next.js/Webflow) + formularios, bot conversacional alimentado por n8n + OpenAI.
- **Gestión de casos**: CRM centralizado (Pipedrive/HubSpot) con workflows de seguimiento y recordatorios.
- **Repositorio legal**: Integración con Mike AI para almacenar jurisprudencia, modelos de actas y normativa (Leyes 2213, 2220, 527, CGP Art. 103).
- **Orquestación**: n8n como capa de automatización; Audara CCSaaS para comunicaciones omnicanal.
- **Seguridad y cumplimiento**: Control de acceso basado en roles, cifrado en tránsito, backups diarios, registro de auditoría.

## KPIs del Piloto
- Leads calificados captados por canal.
- Tasa de conversión consulta gratuita → propuesta → pago.
- Tiempo promedio desde intake hasta audiencia.
- Satisfacción del cliente (NPS) y referidos generados.

## Roadmap de Iteraciones (0–12 semanas)
1. **Semana 0–2**: Diseño de experiencia, copy legal y formularios; configuración mínima viable de CRM.
2. **Semana 3–4**: Implementación del bot de triage y automatización de agendamiento; integración con pasarela de pagos.
3. **Semana 5–6**: Habilitación de flujos de conciliación digital (verificación de identidad, notificaciones, firma electrónica).
4. **Semana 7–8**: Puesta en marcha de dashboards para KPIs y retroalimentación continua.
5. **Semana 9–12**: Entrenamiento del equipo, pruebas piloto con clientes beta, ajustes regulatorios y escalamiento de marketing.

## Automatización n8n de intake y respuesta inmediata
- **Workflow**: `workflows/Conciliarte/2001_Conciliarte_Openai_Intake.json`.
- **Componentes clave**:
  - Webhook para recibir formularios del consultorio jurídico online o canales como WhatsApp y Messenger.
  - Normalización de datos (país de residencia, tema jurídico, resumen del caso) para alimentar un CRM único.
  - Clasificación automática mediante OpenAI para priorizar casos (familia, civil, comercial, inmigración u otros).
  - Registro en Google Sheets con métricas críticas (canal, prioridad, pasos sugeridos) para seguimiento del equipo legal.
  - Respuesta JSON estructurada lista para Audara CCSaaS, que envía al cliente un mensaje empático con CTA hacia la evaluación gratuita.
- **Configuraciones pendientes**: sustituir los placeholders de credenciales (OpenAI y Google Sheets), actualizar el ID de la hoja de cálculo y ajustar el prompt según las categorías o scripts internos del despacho.

## Expansión: Centro de Arbitraje y Conciliación “Conciliarte” en Norteamérica
- Ampliar cobertura a Canadá y México con adecuación de horarios, monedas y pasarelas locales.
- Incorporar modalidades de arbitraje virtual y mediación para conflictos comerciales binacionales.
- Fortalecer red de aliados legales y notarios en cada país para trámites complementarios.
- Ajustar estrategia de contenidos y campañas al contexto cultural y regulatorio de cada región.

---
Este documento se basa en el plan preliminar suministrado y en las capacidades del ecosistema SUITS AI para ofrecer una experiencia legal virtual robusta y confiable.
