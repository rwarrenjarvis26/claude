# Phase 1 Claude Code Tasks - Foundation Setup

## Prerequisites
Before starting these tasks, ensure the human has completed:
- ✅ H1.1: Google Cloud VM Provisioning
- ✅ H1.2: Domain & DNS Setup  
- ✅ H1.3: Service Account & API Keys
- ✅ H1.4: Configuration Document Created

You should have received:
- VM IP address and SSH access
- Domain name configured
- `jarvis-config-PRIVATE.env` file with all credentials

---

## TASK C1.1: Initial Server Setup & Hardening

### Context
We have a fresh Ubuntu 22.04 VM on Google Cloud. This will host the entire Jarvis Brain system including N8N, databases, and supporting services.

### Current State
- VM is running with Ubuntu 22.04 LTS
- Static IP assigned and domain configured
- SSH access available
- No software installed yet

### Your Task
Create a complete server setup and deployment infrastructure with the following components:

#### 1. Server Hardening Script (`deployment/setup_server.sh`)
Create a bash script that:
- Updates all system packages
- Installs Docker and Docker Compose
- Configures UFW firewall (allow only 22, 80, 443, 5678)
- Installs and configures fail2ban for SSH protection
- Creates non-root user `jarvis` for running services
- Configures automatic security updates (unattended-upgrades)
- Sets up log rotation for all services
- Installs essential utilities: git, curl, wget, htop, vim, net-tools
- Hardens SSH (disable root login, key-only authentication)
- Sets appropriate system limits and kernel parameters

#### 2. Docker Compose Configuration (`deployment/docker-compose.yml`)
Create a production-ready Docker Compose file that orchestrates:

**N8N Service**:
- Image: n8nio/n8n:latest
- Environment variables from .env file
- Volume mounts for data persistence
- Depends on: postgres, redis
- Restart policy: unless-stopped
- Health check configured
- Port: 5678 (internal only, Nginx will proxy)

**PostgreSQL Service**:
- Image: postgres:15-alpine
- Dedicated volume for data
- Custom postgresql.conf for optimization
- Backup-friendly configuration
- Health check
- Port: 5432 (internal only)

**Redis Service**:
- Image: redis:7-alpine
- Persistence enabled (AOF + RDB)
- Memory limits configured
- Health check
- Port: 6379 (internal only)

**Qdrant Service**:
- Image: qdrant/qdrant:latest
- Volume for vector data
- API and gRPC ports
- Health check
- Port: 6333 (internal), 6334 (gRPC internal)

**Nginx Service**:
- Image: nginx:alpine
- Reverse proxy for N8N and future web UI
- SSL certificate volume mounts
- Ports: 80, 443
- Custom configuration

**Certbot Service**:
- Image: certbot/certbot
- Volume sharing with Nginx for certificates
- Automated renewal configuration

All services should:
- Use named volumes for persistence
- Be on isolated Docker networks (frontend, backend)
- Have resource limits (CPU, memory)
- Include health checks
- Auto-restart on failure

#### 3. Nginx Configuration (`deployment/nginx/`)
Create Nginx configs:

**nginx.conf** (Main configuration):
- Worker processes optimization
- Security headers
- Gzip compression
- Request rate limiting
- Connection limits
- Error logging

**jarvis-n8n.conf** (N8N site):
- Reverse proxy to N8N container
- WebSocket support (required for N8N)
- SSL configuration
- Security headers (HSTS, CSP, X-Frame-Options)
- Request size limits
- Timeout configurations

**jarvis-api.conf** (Future web UI):
- Placeholder for future frontend

#### 4. SSL/TLS Setup Script (`deployment/init_ssl.sh`)
Automated certificate acquisition:
- Uses Certbot with DNS or HTTP-01 challenge
- Obtains certificates for both n8n.domain and jarvis.domain
- Configures auto-renewal via cron
- Tests certificate validity
- Graceful handling if certificates already exist

#### 5. Health Check Script (`deployment/health_check.sh`)
Comprehensive system validation:
- Checks if all Docker containers are running
- Verifies database connectivity
- Tests Redis connection
- Checks Qdrant API
- Verifies N8N API responds
- Checks SSL certificate validity
- Validates Nginx configuration
- Reports disk space usage
- Exits with appropriate code for monitoring systems

#### 6. Backup Script (`deployment/backup_system.sh`)
Automated backup solution:
- PostgreSQL dump with compression
- N8N workflow export
- Redis snapshot
- Qdrant data backup
- Nginx configurations
- Upload to Google Cloud Storage (optional)
- Retention policy (keep last 30 days)
- Logging and error handling
- Lock file to prevent concurrent runs

#### 7. Environment Template (`deployment/.env.template`)
Template for environment variables:
```bash
# Domain Configuration
DOMAIN=jarvis.yourdomain.com
N8N_DOMAIN=n8n.jarvis.yourdomain.com

# PostgreSQL
POSTGRES_DB=jarvis
POSTGRES_USER=jarvis_admin
POSTGRES_PASSWORD=<FROM_CONFIG_FILE>
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

# Redis
REDIS_PASSWORD=<FROM_CONFIG_FILE>
REDIS_HOST=redis
REDIS_PORT=6379

# N8N Configuration
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=<FROM_CONFIG_FILE>
N8N_ENCRYPTION_KEY=<FROM_CONFIG_FILE>
N8N_HOST=${N8N_DOMAIN}
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://${N8N_DOMAIN}/
N8N_METRICS=true

# Timezone
GENERIC_TIMEZONE=Europe/London
TZ=Europe/London

# Email (for SSL renewal notifications)
SSL_EMAIL=your-email@domain.com
```

#### 8. Deployment Guide (`deployment/README.md`)
Comprehensive documentation:
- Prerequisites checklist
- Step-by-step deployment instructions
- Verification steps
- Common issues and solutions
- Rollback procedures
- Maintenance commands
- Security considerations

### Acceptance Criteria
- [ ] All scripts are executable and well-documented
- [ ] Docker Compose starts all services successfully
- [ ] Health checks pass for all services
- [ ] Nginx serves N8N over HTTPS with valid SSL
- [ ] Firewall only allows necessary ports
- [ ] Backup script successfully creates backups
- [ ] All services auto-restart on failure
- [ ] System survives VM reboot (services start automatically)

### File Structure to Create
```
/deployment/
├── docker-compose.yml
├── .env.template
├── setup_server.sh
├── init_ssl.sh
├── health_check.sh
├── backup_system.sh
├── nginx/
│   ├── nginx.conf
│   ├── jarvis-n8n.conf
│   └── jarvis-api.conf
├── scripts/
│   ├── start.sh
│   ├── stop.sh
│   ├── restart.sh
│   └── logs.sh
└── README.md
```

### Testing Instructions
1. Run `setup_server.sh` on fresh VM
2. Copy `.env.template` to `.env` and fill in credentials
3. Run `docker-compose up -d`
4. Run `health_check.sh` to verify all services
5. Run `init_ssl.sh` to get SSL certificates
6. Access https://n8n.yourdomain.com and verify N8N loads
7. Run `backup_system.sh` and verify backups created
8. Reboot VM and verify services auto-start

### Integration Points
- Connects with: N8N, PostgreSQL, Redis, Qdrant, Nginx
- APIs used: Docker, Let's Encrypt
- Configuration: All via environment variables

### Handoff
When complete, provide:
1. Brief summary of infrastructure deployed
2. How to access N8N (URL and credentials)
3. Output of `health_check.sh`
4. Any deviations from spec with reasoning
5. Recommended next steps

---

## TASK C1.2: Database Schema & Initial Setup

### Context
PostgreSQL container is running. We need a production-ready database schema that will serve as the foundation for all data storage.

### Current State
- PostgreSQL 15 is running in Docker
- Empty database named `jarvis`
- User `jarvis_admin` with full permissions
- Connection details available in environment variables

### Your Task
Create a complete database layer with proper schema, migrations, and utility tools.

#### 1. Database Initialization Script (`database/init_database.sql`)
Create comprehensive SQL schema with:

**Tables** (with all fields from architecture):
- `contacts` - Central hub for all people/entities
- `interactions` - All communications and touchpoints
- `tasks` - Task management with dependencies
- `conversations` - Message threading and context
- `context_embeddings` - Links to vector database
- `calendar_events` - Calendar synchronization
- `financial_transactions` - QuickBooks sync
- `strategic_goals` - OKR tracking
- `system_events` - Audit log
- `workflows_execution_log` - N8N workflow tracking
- `airtable_sync_status` - Sync tracking

**For Each Table**:
- UUID primary keys (using uuid_generate_v4())
- Proper data types and constraints
- NOT NULL where required
- Check constraints for validation
- Foreign keys with CASCADE/RESTRICT as appropriate
- JSONB metadata fields for flexibility
- Timestamp fields (created_at, updated_at)

**Indexes**:
- Primary key indexes (automatic)
- Foreign key indexes
- Frequently queried fields (email, status, dates)
- GIN indexes for JSONB fields
- Partial indexes for common filtered queries

**Functions**:
- `update_updated_at_column()` - Trigger function for updated_at
- `log_system_event()` - Audit logging trigger
- `get_contact_summary(contact_id UUID)` - Returns contact with stats
- `get_recent_interactions(contact_id UUID, days INTEGER)` - Recent activity
- `mark_for_airtable_sync(table_name TEXT, record_id UUID)` - Flag for sync

**Triggers**:
- Auto-update `updated_at` on all relevant tables
- Audit logging on sensitive operations
- Auto-populate default values

**Row-Level Security** (Optional but recommended):
- Policies for multi-tenancy if planning to expand
- Placeholder policies that can be enabled later

#### 2. Migration Framework (`database/migrations/`)
Versioned SQL migrations:

**001_initial_schema.sql**:
- Extensions (uuid-ossp, pgcrypto)
- Core tables (contacts, interactions)

**002_add_tasks.sql**:
- Tasks and strategic goals tables

**003_add_integrations.sql**:
- Calendar, financial, system event tables

**004_add_indexes.sql**:
- Performance indexes

**005_add_triggers.sql**:
- Automated triggers and functions

**migration_runner.sh**:
- Bash script that applies migrations in order
- Tracks which migrations have been applied
- Idempotent (safe to run multiple times)
- Rollback capability

#### 3. Seed Data (`database/seed_data.sql`)
Sample data for development/testing:
- 5-10 sample contacts (varied types)
- 20 sample tasks (different statuses, priorities)
- 30 interactions (emails, calls, meetings)
- 5 strategic goals with key results
- System events showing various activities

#### 4. Database Utility Scripts (`database/scripts/`)

**db_backup.sh**:
- Creates compressed PostgreSQL dump
- Names with timestamp
- Rotates old backups (keeps 30 days)
- Can upload to cloud storage

**db_restore.sh**:
- Restores from backup file
- Safety checks before restore
- Option to restore to different database name

**db_reset.sh** (DEVELOPMENT ONLY):
- Drops and recreates database
- Runs all migrations
- Loads seed data
- Big warning messages

**db_stats.sh**:
- Shows table sizes
- Row counts
- Index usage
- Dead tuple counts (for VACUUM monitoring)

**db_vacuum.sh**:
- Runs VACUUM ANALYZE
- Reindexes tables
- Updates statistics

#### 5. Database Helper Module (`database/helpers/db.py`)
Python module for database operations:

```python
# Connection pool management
def get_connection_pool()
def get_connection()
def close_pool()

# Query helpers
def execute_query(sql, params=None)
def fetch_one(sql, params=None)
def fetch_all(sql, params=None)
def execute_many(sql, params_list)

# Transaction helpers
@contextmanager
def transaction()

# Convenience functions
def insert_contact(contact_data)
def update_contact(contact_id, updates)
def get_contact(contact_id)
def insert_interaction(interaction_data)
def create_task(task_data)
def get_tasks_by_contact(contact_id)
```

#### 6. Database Configuration (`database/postgresql.conf.custom`)
Performance tuning for the workload:
- shared_buffers = 2GB (25% of RAM)
- effective_cache_size = 6GB (75% of RAM)
- work_mem = 16MB
- maintenance_work_mem = 512MB
- max_connections = 100
- checkpoint settings for write performance
- WAL configuration for replication-ready setup

### Acceptance Criteria
- [ ] All tables created successfully
- [ ] Foreign key relationships enforced
- [ ] Triggers update timestamps automatically
- [ ] Migrations apply cleanly
- [ ] Seed data loads without errors
- [ ] Helper functions work correctly
- [ ] Backup and restore scripts functional
- [ ] Database survives restart without data loss

### File Structure to Create
```
/database/
├── init_database.sql
├── migrations/
│   ├── 001_initial_schema.sql
│   ├── 002_add_tasks.sql
│   ├── 003_add_integrations.sql
│   ├── 004_add_indexes.sql
│   ├── 005_add_triggers.sql
│   └── migration_runner.sh
├── seed_data.sql
├── scripts/
│   ├── db_backup.sh
│   ├── db_restore.sh
│   ├── db_reset.sh
│   ├── db_stats.sh
│   └── db_vacuum.sh
├── helpers/
│   ├── db.py
│   └── requirements.txt
├── postgresql.conf.custom
└── README.md
```

### Testing Instructions
1. Connect to PostgreSQL container
2. Run `psql -U jarvis_admin -d jarvis -f init_database.sql`
3. Verify all tables created: `\dt`
4. Run migrations: `./migration_runner.sh`
5. Load seed data: `psql -U jarvis_admin -d jarvis -f seed_data.sql`
6. Test helper functions in Python
7. Run backup script and verify dump file
8. Test restore to new database

### Integration Points
- Connects with: N8N workflows, Airtable sync, Qdrant embeddings
- Used by: All application components
- Configuration: Via environment variables

### Handoff
When complete, provide:
1. Entity Relationship Diagram (ERD) if possible
2. Table documentation with field descriptions
3. Query examples for common operations
4. Performance considerations
5. Recommended indexes for scale

---

## TASK C1.3: N8N Workflow Foundation

### Context
N8N is running and accessible. We need foundational workflows and utilities that will support all future automations.

### Current State
- N8N is running at https://n8n.yourdomain.com
- Basic auth configured
- No workflows or credentials yet
- Database and Redis available for use

### Your Task
Create the foundation for all N8N workflows including credentials, core utility workflows, and management tools.

#### 1. Credential Templates (`n8n/credentials/credentials_template.json`)
JSON templates for all required credentials:

**Anthropic API**:
- Credential type: httpHeaderAuth
- Header name: x-api-key
- Header value: (from config)

**Airtable**:
- Credential type: airtableApi
- API Key: (from config)

**PostgreSQL**:
- Host, Port, Database, User, Password

**Redis**:
- Host, Port, Password

**Telegram Bot**:
- Access Token

**Google OAuth2**:
- Client ID, Client Secret, Auth URL, Token URL

Include instructions for manual setup in N8N UI.

#### 2. Core Utility Workflows

**workflow_health_monitor.json**:
Monitors system health every 5 minutes:
- Checks: N8N API responding
- Checks: PostgreSQL connection
- Checks: Redis connection
- Checks: Qdrant API
- Checks: Disk space
- If any check fails: Log to PostgreSQL system_events
- If critical: Send Telegram alert
- Store health status in Redis cache

**workflow_database_sync.json**:
Background sync task every minute:
- Queries pending sync records from PostgreSQL
- Batches updates for Airtable
- Handles rate limiting (5 req/sec)
- Marks records as synced
- Logs any failures for retry

**workflow_context_builder.json**:
Generates embeddings for new content:
- Triggered by new interaction/document/note
- Extracts text content
- Calls embedding API (or local model)
- Stores vector in Qdrant
- Links to PostgreSQL record
- Updates context_embeddings table

**workflow_error_handler.json**:
Catches and processes workflow failures:
- Receives error from any workflow
- Logs to system_events table
- Implements retry logic (exponential backoff)
- After 3 retries: Send alert to Telegram
- Includes error details and context

#### 3. Workflow Development Tools

**export_workflows.sh**:
```bash
#!/bin/bash
# Exports all N8N workflows to JSON files
# Uses N8N API to fetch workflows
# Saves to git-tracked directory
# Includes timestamp in commit message
```

**import_workflows.sh**:
```bash
#!/bin/bash
# Imports workflows from JSON files
# Can import specific workflow or all
# Validates JSON before import
# Provides confirmation before overwriting
```

**test_workflow.sh**:
```bash
#!/bin/bash
# CLI tool to trigger workflow with test data
# Accepts workflow ID and test payload
# Prints execution result
# Useful for CI/CD testing
```

**workflow_validator.py**:
```python
# Validates workflow JSON structure
# Checks for common issues:
# - Missing credentials
# - Invalid node connections
# - Deprecated node types
# Returns validation report
```

#### 4. N8N Management Scripts

**n8n_backup.sh**:
- Exports all workflows
- Exports all credentials (encrypted)
- Creates tar.gz archive
- Stores with timestamp

**n8n_restore.sh**:
- Restores workflows from backup
- Restores credentials
- Validates after restore

**n8n_deploy.sh**:
- Git-based deployment workflow
- Pulls latest workflows from repo
- Imports to N8N
- Runs validation tests

#### 5. Workflow Execution Logging

**Database Logging Function**:
Create N8N workflow snippet (reusable sub-workflow):
- Logs: workflow name, execution ID, status, duration
- Stores in workflows_execution_log table
- Can be included in all workflows

**Performance Monitoring**:
- Tracks average execution time per workflow
- Identifies slow workflows
- Stores metrics in PostgreSQL

#### 6. N8N Configuration Documentation (`n8n/README.md`)
Comprehensive guide:
- How to set up each credential type
- Workflow naming conventions
- Best practices for error handling
- How to use shared sub-workflows
- Debugging tips
- Common patterns and examples

### Acceptance Criteria
- [ ] All credential types documented
- [ ] Core utility workflows execute successfully
- [ ] Health monitor sends test alert
- [ ] Error handler catches and logs failures
- [ ] Export/import scripts work
- [ ] Workflows can be version controlled
- [ ] Logging to database functional
- [ ] Documentation is clear and complete

### File Structure to Create
```
/n8n/
├── workflows/
│   ├── core/
│   │   ├── health_monitor.json
│   │   ├── database_sync.json
│   │   ├── context_builder.json
│   │   ├── error_handler.json
│   │   └── workflow_logger.json (sub-workflow)
│   └── README.md
├── credentials/
│   ├── credentials_template.json
│   └── SETUP_INSTRUCTIONS.md
├── scripts/
│   ├── export_workflows.sh
│   ├── import_workflows.sh
│   ├── test_workflow.sh
│   ├── n8n_backup.sh
│   ├── n8n_restore.sh
│   └── n8n_deploy.sh
├── validators/
│   ├── workflow_validator.py
│   └── requirements.txt
└── README.md
```

### Testing Instructions
1. Access N8N UI at https://n8n.yourdomain.com
2. Manually set up one credential (Anthropic)
3. Import health_monitor.json workflow
4. Execute manually and verify it runs
5. Check PostgreSQL for execution log
6. Trigger error handler with test error
7. Run export_workflows.sh and verify JSON files
8. Make change to workflow, import again
9. Verify workflow versioning works

### Integration Points
- Connects with: PostgreSQL, Redis, Qdrant, Telegram
- Used by: All future workflows
- Configuration: N8N credentials, environment variables

### Handoff
When complete, provide:
1. List of workflows created with descriptions
2. How to import workflows into N8N
3. Credential setup checklist
4. Example of triggering a workflow
5. Recommended workflow patterns

---

## Phase 1 Success Criteria

By end of Phase 1, you should have:
1. ✅ Fully functional server infrastructure
2. ✅ All services running with SSL
3. ✅ Database schema deployed and tested
4. ✅ N8N accessible with core workflows operational
5. ✅ Backup and monitoring systems in place
6. ✅ All systems survive VM reboot
7. ✅ Documentation for operations and maintenance

## Next Steps After Phase 1

Once Phase 1 is complete:
1. Human completes Phase 2 tasks (H2.1, H2.2)
2. Submit Phase 2 Claude Code tasks
3. Begin building Jarvis Brain and intelligence layer

---

**Document Version**: 1.0  
**Last Updated**: 2026-01-28  
**Status**: Ready for Implementation
