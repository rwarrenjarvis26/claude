# Phase 1: Foundation Setup (Week 1-2)

## Overview
This phase establishes the core infrastructure for the entire Jarvis Brain system. By the end of this phase, you'll have a fully functional server with N8N, databases, and supporting services running securely with SSL.

## Goals
- Set up Google Cloud VM with proper hardening
- Deploy Docker-based infrastructure (N8N, PostgreSQL, Redis, Qdrant)
- Configure SSL/TLS with automated renewal
- Implement database schema with migrations
- Create foundational N8N workflows
- Establish backup and monitoring systems

## Human Tasks (Complete First)
See `/00_Planning/Human_Tasks_Checklist.md` for details:
- **H1.1**: Google Cloud VM Provisioning (30 min)
- **H1.2**: Domain & DNS Setup (20 min)
- **H1.3**: Service Account & API Keys (45 min)
- **H1.4**: Create Configuration Document (15 min)

**Total Time**: ~2 hours

## Claude Code Tasks (Submit After Human Tasks)
See `CLAUDE_TASKS.md` in this folder:
- **C1.1**: Initial Server Setup & Hardening
- **C1.2**: Database Schema & Initial Setup
- **C1.3**: N8N Workflow Foundation

## Success Criteria
✅ Can access N8N at https://n8n.yourdomain.com  
✅ All Docker containers running and healthy  
✅ Database schema deployed with seed data  
✅ Core N8N workflows operational  
✅ Backup scripts functional  
✅ System survives VM reboot (services auto-start)  

## Testing Checklist
- [ ] Access N8N UI with credentials
- [ ] Connect to PostgreSQL and query tables
- [ ] Check Redis connection
- [ ] Verify Qdrant API responds
- [ ] Run health_check.sh - all green
- [ ] Create manual backup successfully
- [ ] Reboot VM and verify auto-start

## Common Issues & Solutions

**Issue**: Can't access N8N after setup  
**Solution**: Check firewall rules, verify Nginx config, check Docker logs

**Issue**: PostgreSQL connection refused  
**Solution**: Verify container is running, check credentials in .env file

**Issue**: SSL certificates fail to obtain  
**Solution**: Ensure DNS propagated (wait 10-15 min), check domain ownership

## Next Steps
Once Phase 1 is complete:
1. Verify all success criteria met
2. Document any customisations you made
3. Proceed to `/02_Phase2_Intelligence/`
4. Complete human tasks H2.1 and H2.2
5. Submit Claude Code tasks for Phase 2

---
**Status**: ⬜ Not Started  
**Estimated Duration**: 1-2 weeks  
**Dependencies**: None (starting phase)
