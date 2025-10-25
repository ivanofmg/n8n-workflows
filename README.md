# ⚡ N8N Workflow Collection & Documentation

A professionally organized collection of **2,053 n8n workflows** with a lightning-fast documentation system that provides instant search, analysis, and browsing capabilities.

> **⚠️ IMPORTANT NOTICE (Aug 14, 2025):** Repository history has been rewritten due to DMCA compliance. If you have a fork or local clone, please see [Issue #X](https://github.com/Zie619/n8n-workflows/issues) for instructions on syncing your copy.

## 🚀 **NEW: High-Performance Documentation System**

**Experience 100x performance improvement over traditional documentation!**

### Quick Start - Fast Documentation System
```bash
# Install dependencies
pip install -r requirements.txt

# Start the fast API server
python run.py

# Open in browser
http://localhost:8000
```

**Features:**
- ⚡ **Sub-100ms response times** with SQLite FTS5 search
- 🔍 **Instant full-text search** with advanced filtering
- 📱 **Responsive design** - works perfectly on mobile
- 🌙 **Dark/light themes** with system preference detection
- 📊 **Live statistics** - 365 unique integrations, 29,445 total nodes
- 🎯 **Smart categorization** by trigger type and complexity
- 🎯 **Use case categorization** by service name mapped to categories
- 📄 **On-demand JSON viewing** and download
- 🔗 **Mermaid diagram generation** for workflow visualization
- 🔄 **Real-time workflow naming** with intelligent formatting

### Performance Comparison

| Metric | Old System | New System | Improvement |
|--------|------------|------------|-------------|
| **File Size** | 71MB HTML | <100KB | **700x smaller** |
| **Load Time** | 10+ seconds | <1 second | **10x faster** |
| **Search** | Client-side only | Full-text with FTS5 | **Instant** |
| **Memory Usage** | ~2GB RAM | <50MB RAM | **40x less** |
| **Mobile Support** | Poor | Excellent | **Fully responsive** |

---

## 📂 Repository Organization

### Workflow Collection
- **2,053 workflows** with meaningful, searchable names
- **365 unique integrations** across popular platforms
- **29,445 total nodes** with professional categorization
- **Quality assurance** - All workflows analyzed and categorized

### Advanced Naming System ✨
Our intelligent naming system converts technical filenames into readable titles:
- **Before**: `2051_Telegram_Webhook_Automation_Webhook.json`
- **After**: `Telegram Webhook Automation`
- **100% meaningful names** with smart capitalization
- **Automatic integration detection** from node analysis

### Use Case Category ✨

The search interface includes a dropdown filter that lets you browse 2,000+ workflows by category.

The system includes an automated categorization feature that organizes workflows by service categories to make them easier to discover and filter.

### How Categorization Works

1. **Run the categorization script**
   ```
   python create_categories.py
   ```

2. **Service Name Recognition**
   The script analyzes each workflow JSON filename to identify recognized service names (e.g., "Twilio", "Slack", "Gmail", etc.)

3. **Category Mapping**
   Each recognized service name is matched to its corresponding category using the definitions in `context/def_categories.json`. For example:
   - Twilio → Communication & Messaging
   - Gmail → Communication & Messaging  
   - Airtable → Data Processing & Analysis
   - Salesforce → CRM & Sales

4. **Search Categories Generation**
   The script produces a `search_categories.json` file that contains the categorized workflow data

5. **Filter Interface**
   Users can then filter workflows by category in the search interface, making it easier to find workflows for specific use cases

### Available Categories

The categorization system includes the following main categories:
- AI Agent Development
- Business Process Automation
- Cloud Storage & File Management
- Communication & Messaging
- Creative Content & Video Automation
- Creative Design Automation
- CRM & Sales
- Data Processing & Analysis
- E-commerce & Retail
- Financial & Accounting
- Marketing & Advertising Automation
- Project Management
- Social Media Management
- Technical Infrastructure & DevOps
- Web Scraping & Data Extraction

### Contribute Categories

You can help expand the categorization by adding more service-to-category mappings (e.g., Twilio → Communication & Messaging) in context/defs_categories.json.

Many workflow JSON files are conveniently named with the service name, often separated by underscores (_).


---

## 🛠 Usage Instructions


## 🧭 Conciliarte USA – Manual Operativo y Casos de Uso

El piloto **Conciliarte USA** habilita un consultorio jurídico virtual para colombianos residentes en Estados Unidos, conectando el flujo de intake inteligente desarrollado en este repositorio con la operación omnicanal del Centro de Conciliación y Arbitraje Conciliarte. Este manual describe el alcance, la justificación, los objetivos y los escenarios de uso para que el equipo legal y de operaciones adopte la solución.

### Alcance del Proyecto
- Captura y normalización de datos de solicitantes mediante un webhook central que puede integrarse con formularios web, WhatsApp, Facebook Messenger u otros canales soportados por Audara CCSaaS.
- Clasificación automática de la necesidad jurídica y priorización del caso con OpenAI, basada en el contexto legal colombiano vigente.
- Registro estructurado de los leads en Google Sheets (o CRM equivalente) para seguimiento por parte de los abogados y conciliadores.
- Generación de una respuesta “concierge” que brinda orientación inicial, define próximos pasos y promueve la transición hacia un servicio de pago o un paquete de conciliación.
- Preparación para escalar el modelo hacia el centro de arbitraje y conciliación “Conciliarte” para otros países (Canadá, México) conservando la infraestructura digital.

### Justificación
- **Barreras geográficas y costo:** la diáspora colombiana en EE. UU. necesita resolver asuntos legales en Colombia sin viajar; la digitalización del proceso reduce costos y tiempos.
- **Marco legal habilitante:** las Leyes 2213 y 2220 de 2022 reconocen la conciliación 100 % virtual con plena validez jurídica, lo que permite operar el consultorio a distancia.
- **Demanda recurrente:** temas de familia, civil y comercial generan solicitudes constantes que pueden canalizarse y priorizarse con inteligencia artificial para optimizar la asignación de conciliadores.
- **Integración omnicanal:** la coordinación con Audara CCSaaS garantiza atención humana en video, voz y mensajería, enriqueciendo la experiencia del cliente y elevando la tasa de conversión hacia servicios remunerados.

### Objetivos del Piloto
1. **Capturar leads calificados** provenientes del consultorio jurídico online y evaluarlos en tiempo real.
2. **Priorizar y enrutar casos** a los abogados o conciliadores adecuados según materia (familia, civil, comercial) y urgencia.
3. **Ofrecer orientación inicial clara** con lineamientos legales, tiempos estimados y requisitos documentales, generando confianza en el servicio.
4. **Documentar trazabilidad** de cada solicitud en repositorios colaborativos (Google Sheets/CRM) para facilitar el seguimiento y las métricas de desempeño.
5. **Escalar el modelo** hacia nuevas jurisdicciones (Canadá, México) y al servicio de conciliación formal “Conciliarte” tras validar el MVP con la audiencia en Estados Unidos.

### Manual Operativo del Flujo de Intake
1. **Despliegue en n8n**
   - Importar `workflows/Conciliarte/2001_Conciliarte_Openai_Intake.json` en una instancia n8n (local o en la nube).
   - Configurar credenciales para OpenAI y Google Sheets/CRM según la infraestructura interna.
   - Activar el webhook y verificar la recepción de datos con solicitudes de prueba.
2. **Integración con canales**
   - Conectar la URL del webhook a formularios web y flujos de mensajería de Audara CCSaaS (WhatsApp, Messenger, email, etc.).
   - Mapear los campos requeridos: datos personales, ubicación, necesidad jurídica, documentación disponible y canal preferido.
3. **Clasificación automática**
   - El nodo OpenAI evalúa la solicitud y determina categoría legal, prioridad, nivel de riesgo y próximos pasos sugeridos.
   - Ajustar el prompt según pautas del equipo legal (por ejemplo, nuevas categorías o políticas de escalamiento).
4. **Registro y seguimiento**
   - La automatización anexa cada caso a Google Sheets con timestamp, datos de contacto, clasificación y estado inicial.
   - Definir reglas de asignación (por ejemplo, etiquetas o columnas para abogados responsables) y sincronizar con el CRM si es necesario.
5. **Respuesta al cliente**
   - El workflow devuelve un JSON estructurado con mensaje de bienvenida, requisitos, estimación de tiempos y CTA hacia la agenda o reunión virtual.
   - Audara o el canal correspondiente entrega el mensaje al cliente, habilitando la reserva de la evaluación gratuita o el pago del paquete de conciliación.
6. **Monitoreo y mejora continua**
   - Revisar semanalmente métricas de captación, conversión y tiempos de respuesta.
   - Alimentar el prompt con nuevos ejemplos o políticas cuando se incorporen servicios adicionales (p. ej., arbitraje comercial).

### Casos de Uso Priorizados
- **Divorcio o cesación de efectos civiles en Colombia:** pareja residente en EE. UU. solicita divorcio de mutuo acuerdo; el flujo recopila datos, valida documentos y asigna conciliador especializado en familia.
- **Ajuste de cuota alimentaria:** padre o madre en EE. UU. requiere fijar, aumentar o exonerar cuota alimentaria; el sistema detecta urgencia y programa audiencia virtual.
- **Liquidación de sociedad conyugal o patrimonial:** se capturan activos y pasivos, se identifican documentos soporte y se coordina negociación en línea.
- **Incumplimiento de contrato civil o comercial:** deudor en Colombia incumple pago; el flujo genera checklist de evidencias y prepara carta de invitación a conciliación.
- **Conflictos de propiedad horizontal:** residentes con deudas o disputas de convivencia; se emite respuesta con pasos para conciliación y seguimiento con la administración del conjunto.
- **Planeación de escalamiento a “Conciliarte” regional:** reutilizar la misma estructura de intake para audiencias en Canadá y México, ajustando categorías legales y canales conforme a la expansión.

### Próximos Pasos Recomendados
1. **Validación del MVP:** ejecutar un sprint de pruebas internas con el equipo jurídico y ajustar textos de respuesta, clasificación y requisitos.
2. **Onboarding del equipo legal:** documentar guías rápidas para los conciliadores (cómo leer la hoja de registro, cómo actualizar estados, flujos de escalamiento).
3. **Medición y analítica:** definir KPIs (tiempo de respuesta, tasa de conversión a pago, satisfacción del cliente) y tableros en Sheets o BI.
4. **Extensión al centro de conciliación:** una vez validado el consultorio jurídico, adaptar el workflow a los procesos formales de conciliación y arbitraje, incluyendo registro en SICAAC y control documental.

### Option 1: Modern Fast System (Recommended)
```bash
# Clone repository
git clone <repo-url>
cd n8n-workflows

# Install Python dependencies
pip install -r requirements.txt

# Start the documentation server
python run.py

# Browse workflows at http://localhost:8000
# - Instant search across 2,053 workflows
# - Professional responsive interface
# - Real-time workflow statistics
```

### Option 2: Development Mode
```bash
# Start with auto-reload for development
python run.py --dev

# Or specify custom host/port
python run.py --host 0.0.0.0 --port 3000

# Force database reindexing
python run.py --reindex
```

### Import Workflows into n8n
```bash
# Use the Python importer (recommended)
python import_workflows.py

# Or manually import individual workflows:
# 1. Open your n8n Editor UI
# 2. Click menu (☰) → Import workflow
# 3. Choose any .json file from the workflows/ folder
# 4. Update credentials/webhook URLs before running
```

---

## 📊 Workflow Statistics

### Current Collection Stats
- **Total Workflows**: 2,053 automation workflows
- **Active Workflows**: 215 (10.5% active rate)
- **Total Nodes**: 29,445 (avg 14.3 nodes per workflow)
- **Unique Integrations**: 365 different services and APIs
- **Database**: SQLite with FTS5 full-text search

### Trigger Distribution
- **Complex**: 831 workflows (40.5%) - Multi-trigger systems
- **Webhook**: 519 workflows (25.3%) - API-triggered automations  
- **Manual**: 477 workflows (23.2%) - User-initiated workflows
- **Scheduled**: 226 workflows (11.0%) - Time-based executions

### Complexity Analysis
- **Low (≤5 nodes)**: ~35% - Simple automations
- **Medium (6-15 nodes)**: ~45% - Standard workflows
- **High (16+ nodes)**: ~20% - Complex enterprise systems

### Popular Integrations
Top services by usage frequency:
- **Communication**: Telegram, Discord, Slack, WhatsApp
- **Cloud Storage**: Google Drive, Google Sheets, Dropbox
- **Databases**: PostgreSQL, MySQL, MongoDB, Airtable
- **AI/ML**: OpenAI, Anthropic, Hugging Face
- **Development**: HTTP Request, Webhook, GraphQL

---

## 🔍 Advanced Search Features

### Smart Search Categories
Our system automatically categorizes workflows into 12 service categories:

#### Available Categories:
- **messaging**: Telegram, Discord, Slack, WhatsApp, Teams
- **ai_ml**: OpenAI, Anthropic, Hugging Face 
- **database**: PostgreSQL, MySQL, MongoDB, Redis, Airtable
- **email**: Gmail, Mailjet, Outlook, SMTP/IMAP
- **cloud_storage**: Google Drive, Google Docs, Dropbox, OneDrive
- **project_management**: Jira, GitHub, GitLab, Trello, Asana
- **social_media**: LinkedIn, Twitter/X, Facebook, Instagram
- **ecommerce**: Shopify, Stripe, PayPal
- **analytics**: Google Analytics, Mixpanel
- **calendar_tasks**: Google Calendar, Cal.com, Calendly
- **forms**: Typeform, Google Forms, Form Triggers
- **development**: Webhook, HTTP Request, GraphQL, SSE

### API Usage Examples
```bash
# Search workflows by text
curl "http://localhost:8000/api/workflows?q=telegram+automation"

# Filter by trigger type and complexity
curl "http://localhost:8000/api/workflows?trigger=Webhook&complexity=high"

# Find all messaging workflows
curl "http://localhost:8000/api/workflows/category/messaging"

# Get database statistics
curl "http://localhost:8000/api/stats"

# Browse available categories
curl "http://localhost:8000/api/categories"
```

---

## 🏗 Technical Architecture

### Modern Stack
- **SQLite Database** - FTS5 full-text search with 365 indexed integrations
- **FastAPI Backend** - RESTful API with automatic OpenAPI documentation
- **Responsive Frontend** - Modern HTML5 with embedded CSS/JavaScript
- **Smart Analysis** - Automatic workflow categorization and naming

### Key Features
- **Change Detection** - MD5 hashing for efficient re-indexing
- **Background Processing** - Non-blocking workflow analysis
- **Compressed Responses** - Gzip middleware for optimal speed
- **Error Handling** - Graceful degradation and comprehensive logging
- **Mobile Optimization** - Touch-friendly interface design

### Database Performance
```sql
-- Optimized schema for lightning-fast queries
CREATE TABLE workflows (
    id INTEGER PRIMARY KEY,
    filename TEXT UNIQUE,
    name TEXT,
    active BOOLEAN,
    trigger_type TEXT,
    complexity TEXT,
    node_count INTEGER,
    integrations TEXT,  -- JSON array of 365 unique services
    description TEXT,
    file_hash TEXT,     -- MD5 for change detection
    analyzed_at TIMESTAMP
);

-- Full-text search with ranking
CREATE VIRTUAL TABLE workflows_fts USING fts5(
    filename, name, description, integrations, tags,
    content='workflows', content_rowid='id'
);
```

---

## 🔧 Setup & Requirements

### System Requirements
- **Python 3.7+** - For running the documentation system
- **Modern Browser** - Chrome, Firefox, Safari, Edge
- **50MB Storage** - For SQLite database and indexes
- **n8n Instance** - For importing and running workflows

### Installation
```bash
# Clone repository
git clone <repo-url>
cd n8n-workflows

# Install dependencies
pip install -r requirements.txt

# Start documentation server
python run.py

# Access at http://localhost:8000
```

### Development Setup
```bash
# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or .venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Run with auto-reload for development
python api_server.py --reload

# Force database reindexing
python workflow_db.py --index --force
```

---

## 📋 Naming Convention

### Intelligent Formatting System
Our system automatically converts technical filenames to user-friendly names:

```bash
# Automatic transformations:
2051_Telegram_Webhook_Automation_Webhook.json → "Telegram Webhook Automation"
0250_HTTP_Discord_Import_Scheduled.json → "HTTP Discord Import Scheduled"  
0966_OpenAI_Data_Processing_Manual.json → "OpenAI Data Processing Manual"
```

### Technical Format
```
[ID]_[Service1]_[Service2]_[Purpose]_[Trigger].json
```

### Smart Capitalization Rules
- **HTTP** → HTTP (not Http)
- **API** → API (not Api)  
- **webhook** → Webhook
- **automation** → Automation
- **scheduled** → Scheduled

---

## 🚀 API Documentation

### Core Endpoints
- `GET /` - Main workflow browser interface
- `GET /api/stats` - Database statistics and metrics
- `GET /api/workflows` - Search with filters and pagination
- `GET /api/workflows/{filename}` - Detailed workflow information
- `GET /api/workflows/{filename}/download` - Download workflow JSON
- `GET /api/workflows/{filename}/diagram` - Generate Mermaid diagram

### Advanced Search
- `GET /api/workflows/category/{category}` - Search by service category
- `GET /api/categories` - List all available categories
- `GET /api/integrations` - Get integration statistics
- `POST /api/reindex` - Trigger background reindexing

### Response Examples
```json
// GET /api/stats
{
  "total": 2053,
  "active": 215,
  "inactive": 1838,
  "triggers": {
    "Complex": 831,
    "Webhook": 519,
    "Manual": 477,
    "Scheduled": 226
  },
  "total_nodes": 29445,
  "unique_integrations": 365
}
```

---

## 🤝 Contributing

### Adding New Workflows
1. **Export workflow** as JSON from n8n
2. **Name descriptively** following the established pattern
3. **Add to workflows/** directory
4. **Remove sensitive data** (credentials, personal URLs)
5. **Run reindexing** to update the database

### Quality Standards
- ✅ Workflow must be functional and tested
- ✅ Remove all credentials and sensitive data
- ✅ Follow naming convention for consistency
- ✅ Verify compatibility with recent n8n versions
- ✅ Include meaningful description or comments

---

## ⚠️ Important Notes

### Security & Privacy
- **Review before use** - All workflows shared as-is for educational purposes
- **Update credentials** - Replace API keys, tokens, and webhooks
- **Test safely** - Verify in development environment first
- **Check permissions** - Ensure proper access rights for integrations

### Compatibility
- **n8n Version** - Compatible with n8n 1.0+ (most workflows)
- **Community Nodes** - Some workflows may require additional node installations
- **API Changes** - External services may have updated their APIs since creation
- **Dependencies** - Verify required integrations before importing

---

## 📚 Resources & References

### Workflow Sources
This comprehensive collection includes workflows from:
- **Official n8n.io** - Documentation and community examples
- **GitHub repositories** - Open source community contributions  
- **Blog posts & tutorials** - Real-world automation patterns
- **User submissions** - Tested and verified workflows
- **Enterprise use cases** - Business process automations

### Learn More
- [n8n Documentation](https://docs.n8n.io/) - Official documentation
- [n8n Community](https://community.n8n.io/) - Community forum and support
- [Workflow Templates](https://n8n.io/workflows/) - Official template library
- [Integration Docs](https://docs.n8n.io/integrations/) - Service-specific guides

---

## 🏆 Project Achievements

### Repository Transformation
- **2,053 workflows** professionally organized and named
- **365 unique integrations** automatically detected and categorized
- **100% meaningful names** (improved from basic filename patterns)
- **Zero data loss** during intelligent renaming process
- **Advanced search** with 12 service categories

### Performance Revolution
- **Sub-100ms search** with SQLite FTS5 full-text indexing
- **Instant filtering** across 29,445 workflow nodes
- **Mobile-optimized** responsive design for all devices
- **Real-time statistics** with live database queries
- **Professional interface** with modern UX principles

### System Reliability
- **Robust error handling** with graceful degradation
- **Change detection** for efficient database updates
- **Background processing** for non-blocking operations
- **Comprehensive logging** for debugging and monitoring
- **Production-ready** with proper middleware and security

---

*This repository represents the most comprehensive and well-organized collection of n8n workflows available, featuring cutting-edge search technology and professional documentation that makes workflow discovery and usage a delightful experience.*

**🎯 Perfect for**: Developers, automation engineers, business analysts, and anyone looking to streamline their workflows with proven n8n automations.

---

[中文](./README_ZH.md)
