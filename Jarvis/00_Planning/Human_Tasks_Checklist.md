# Human Tasks Checklist

This document lists all tasks that require human action, organized by phase. Complete these in order before submitting corresponding Claude Code tasks.

---

## PHASE 1: Foundation Setup (Week 1-2)

### H1.1: Google Cloud VM Provisioning
**Estimated Time**: 30 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Log into Google Cloud Console (console.cloud.google.com)
2. ☐ Navigate to Compute Engine → VM Instances
3. ☐ Click "Create Instance"
4. ☐ Configure VM:
   - Name: `jarvis-brain-prod`
   - Region: `europe-west2` (London)
   - Machine type: `e2-standard-2` (2 vCPU, 8 GB memory)
   - Boot disk: Ubuntu 22.04 LTS, 50 GB SSD
   - Firewall: ✅ Allow HTTP, ✅ Allow HTTPS
5. ☐ Click "Create" and wait for VM to start
6. ☐ Reserve Static IP:
   - VPC Network → External IP addresses → Reserve Static Address
   - Name: `jarvis-static-ip`
   - Attach to: `jarvis-brain-prod`
   - **Note IP address**: ___________________
7. ☐ Create firewall rule for N8N:
   - VPC Network → Firewall → Create Firewall Rule
   - Name: `allow-n8n`
   - Target tags: `n8n-server`
   - Source IP ranges: `0.0.0.0/0`
   - Protocols: tcp:5678
8. ☐ Add network tag to VM: Edit VM → Network tags → Add `n8n-server`

**Deliverable**: Running VM with static IP address  
**Next Step**: H1.2

---

### H1.2: Domain & DNS Setup
**Estimated Time**: 20 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Choose domain name: ___________________
2. ☐ Log into domain registrar
3. ☐ Add DNS A Records:
   - Host: `jarvis` (or chosen subdomain)
   - Points to: [Your VM Static IP from H1.1]
   - TTL: 600
4. ☐ Add A Record for N8N:
   - Host: `n8n.jarvis`
   - Points to: [Your VM Static IP]
   - TTL: 600
5. ☐ Wait 5-10 minutes for DNS propagation
6. ☐ Test: `ping jarvis.yourdomain.com` (should return VM IP)

**Deliverable**: Domain pointing to VM  
**Next Step**: H1.3

---

### H1.3: Service Account & API Keys
**Estimated Time**: 45 minutes  
**Status**: ⬜ Not Started

**Steps**:

#### Anthropic API Key (Claude)
1. ☐ Go to https://console.anthropic.com/
2. ☐ Sign in / Create account
3. ☐ Navigate to API Keys
4. ☐ Click "Create Key" → Name: `jarvis-brain-prod`
5. ☐ **Copy and store securely**: sk-ant-api03-___________________

#### Airtable API Key
1. ☐ Go to https://airtable.com/create/tokens
2. ☐ Click "Create token" → Name: `Jarvis N8N Integration`
3. ☐ Grant scopes: ✅ data.records:read, ✅ data.records:write, ✅ schema.bases:read
4. ☐ Choose workspace
5. ☐ **Copy and store securely**: pat___________________

#### Airtable Base
1. ☐ Go to https://airtable.com/
2. ☐ Click "Create base" → Name: `Jarvis Operations Hub`
3. ☐ **Copy Base ID from URL**: app___________________

#### Google Calendar API
1. ☐ Go to https://console.cloud.google.com/
2. ☐ Enable Google Calendar API
3. ☐ Create OAuth 2.0 credentials
4. ☐ Download credentials JSON
5. ☐ Store securely

#### Telegram Bot Token
1. ☐ Open Telegram, search for @BotFather
2. ☐ Send: `/newbot`
3. ☐ Follow prompts, choose bot name
4. ☐ **Copy token**: ___________________
5. ☐ Send `/setcommands` and add: `start - Start interacting with Jarvis`

#### QuickBooks (Optional - can be done later)
1. ☐ Go to developer.intuit.com
2. ☐ Create app
3. ☐ Get Client ID and Secret
4. ☐ Store securely

**Deliverable**: All API keys documented in password manager  
**Next Step**: H1.4

---

### H1.4: Create Configuration Document
**Estimated Time**: 15 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Create file: `jarvis-config-PRIVATE.env` (DO NOT COMMIT TO GIT)
2. ☐ Fill in template below with your values
3. ☐ Generate strong passwords using: `openssl rand -base64 32`
4. ☐ Store in secure location (password manager)

**Template**:
```bash
# VM Configuration
VM_IP=YOUR_STATIC_IP_FROM_H1.1
VM_DOMAIN=jarvis.yourdomain.com
N8N_DOMAIN=n8n.jarvis.yourdomain.com

# Database Credentials
POSTGRES_PASSWORD=GENERATE_STRONG_PASSWORD
POSTGRES_DB=jarvis
POSTGRES_USER=jarvis_admin

# Redis
REDIS_PASSWORD=GENERATE_STRONG_PASSWORD

# N8N Configuration
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=GENERATE_STRONG_PASSWORD
N8N_ENCRYPTION_KEY=GENERATE_RANDOM_STRING

# API Keys
ANTHROPIC_API_KEY=sk-ant-api03-___FROM_H1.3___
AIRTABLE_API_KEY=pat___FROM_H1.3___
AIRTABLE_BASE_ID=app___FROM_H1.3___
TELEGRAM_BOT_TOKEN=___FROM_H1.3___
GOOGLE_CLIENT_ID=___FROM_H1.3___
GOOGLE_CLIENT_SECRET=___FROM_H1.3___
QUICKBOOKS_CLIENT_ID=___OPTIONAL___
QUICKBOOKS_CLIENT_SECRET=___OPTIONAL___
```

**Deliverable**: Configuration file ready  
**Handoff**: Provide to Claude Code (via secure method)

---

## PHASE 2: Core Intelligence Layer (Week 3-4)

### H2.1: Define Agent Personalities & Prompts
**Estimated Time**: 2 hours  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Review your actual use cases
2. ☐ List top 10 most common tasks
3. ☐ Define Jarvis tone (Professional, casual, friendly?)
4. ☐ Define autonomy levels (What can Jarvis do automatically?)
5. ☐ Create `agents_config.md` (template in Templates folder)
6. ☐ Create `decision_matrix.md` (template in Templates folder)

**Deliverable**: Agent configuration document  
**Handoff**: Provide to Claude Code for prompt engineering

---

### H2.2: Airtable Base Configuration
**Estimated Time**: 1.5 hours  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Log into Airtable with Base ID from H1.3
2. ☐ Create tables (detailed instructions in detailed guide):
   - 👥 Contacts
   - ✅ Tasks
   - 💬 Recent Interactions
   - 📊 Strategic Goals
   - 📅 Upcoming Events
3. ☐ Configure fields for each table
4. ☐ Create views (All, Filtered, Kanban, Calendar)
5. ☐ Set up Airtable Automations (3 automation triggers)
6. ☐ Create Interface dashboard
7. ☐ Get webhook URLs from automations
8. ☐ Export base schema (... menu → Export base schema)

**Deliverable**: Fully configured Airtable base + schema JSON  
**Handoff**: Provide schema and webhook URLs to Claude Code

---

## PHASE 3: External Integrations (Week 5-6)

### H3.1: Google Calendar OAuth Setup
**Estimated Time**: 45 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Go to https://console.cloud.google.com/
2. ☐ Enable Google Calendar API
3. ☐ Create OAuth 2.0 credentials:
   - Application type: Web application
   - Authorized redirect URIs: `https://n8n.jarvis.yourdomain.com/rest/oauth2-credential/callback`
4. ☐ Download credentials JSON
5. ☐ Configure OAuth consent screen
6. ☐ Add test user (your email)

**Deliverable**: OAuth credentials ready

---

### H3.2: WhatsApp Business API Setup
**Estimated Time**: 1 hour  
**Status**: ⬜ Not Started

**Options**:
- ☐ Option A: Official WhatsApp Business API (2 weeks approval)
- ☐ Option B: Third-party provider (Twilio, MessageBird, 360dialog)
- ☐ Option C: Defer and use Telegram only initially

**Deliverable**: WhatsApp credentials OR decision to implement later

---

### H3.3: QuickBooks Integration Setup
**Estimated Time**: 30 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Log into QuickBooks Developer Portal
2. ☐ Create app: "Jarvis Financial Integration"
3. ☐ Copy Client ID and Secret
4. ☐ Add redirect URI: `https://n8n.jarvis.yourdomain.com/rest/oauth2-credential/callback`
5. ☐ Choose scopes (Accounting read/write, Payments read)
6. ☐ Start with Sandbox for testing

**Deliverable**: QuickBooks API credentials

---

## PHASE 4: Intelligence & Automation (Week 7-8)

### H4.1: Define Automation Rules
**Estimated Time**: 1.5 hours  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Review template `automation_rules.yaml` in Templates folder
2. ☐ Customise rules based on your workflows
3. ☐ Define what Jarvis can do autonomously
4. ☐ Define what requires approval
5. ☐ Set confidence thresholds

**Deliverable**: `automation_rules.yaml` file

---

### H4.2: Configure Alert Thresholds
**Estimated Time**: 30 minutes  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Review template `alert_config.yaml` in Templates folder
2. ☐ Set financial alert thresholds
3. ☐ Configure VIP contact list
4. ☐ Define quiet hours
5. ☐ Set notification preferences

**Deliverable**: `alert_config.yaml` file

---

## PHASE 5: Monitoring, Testing & Launch (Week 9-10)

### H5.1: Testing Scenarios
**Estimated Time**: 2 hours  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Review test scenarios document
2. ☐ Execute each scenario (8 comprehensive tests)
3. ☐ Document results and issues
4. ☐ Iterate fixes with Claude Code

**Deliverable**: Completed test results

---

### H5.2: VA Training & Documentation
**Estimated Time**: 3 hours  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Create VA Training Guide
2. ☐ Create Quick Reference Card (1-page PDF)
3. ☐ Record video walkthrough (10-15 minutes)
4. ☐ Schedule training session if hiring VAs

**Deliverable**: Training materials ready

---

### H5.3: Backup & Recovery Plan
**Estimated Time**: 1 hour  
**Status**: ⬜ Not Started

**Steps**:
1. ☐ Document backup strategy
2. ☐ Set up Google Cloud Storage bucket for backups
3. ☐ Test backup restoration to test environment
4. ☐ Document recovery time objectives (RTO)
5. ☐ Create disaster recovery runbook

**Deliverable**: Tested backup & recovery plan

---

## Task Dependencies

```
H1.1 (VM Setup)
  ↓
H1.2 (Domain)
  ↓
H1.3 (API Keys)
  ↓
H1.4 (Config File) → Ready for Claude Code Phase 1
  ↓
[Claude Code Phase 1 Completion]
  ↓
H2.1 (Agent Config) + H2.2 (Airtable) → Ready for Claude Code Phase 2
  ↓
[Claude Code Phase 2 Completion]
  ↓
H3.1, H3.2, H3.3 (Integrations) → Ready for Claude Code Phase 3
  ↓
[Claude Code Phase 3 Completion]
  ↓
H4.1, H4.2 (Automation Config) → Ready for Claude Code Phase 4
  ↓
[Claude Code Phase 4 Completion]
  ↓
H5.1, H5.2, H5.3 (Testing & Launch) → Ready for Claude Code Phase 5
```

---

## Progress Tracking

| Phase | Human Tasks Complete | Claude Tasks Complete | Status |
|-------|---------------------|----------------------|--------|
| Phase 1 | 0/4 | 0/3 | Not Started |
| Phase 2 | 0/2 | 0/4 | Not Started |
| Phase 3 | 0/3 | 0/4 | Not Started |
| Phase 4 | 0/2 | 0/3 | Not Started |
| Phase 5 | 0/3 | 0/3 | Not Started |

---

**Last Updated**: 2026-01-28  
**Version**: 1.0
