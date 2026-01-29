# Jarvis Brain System - Quick Reference

## 📂 What's Where

```
/Jarvis/
│
├── README.md                          ← START HERE: Package overview
├── GETTING_STARTED.md                 ← Your first hour guide
│
├── 00_Planning/
│   ├── Project_Overview.md            ← System architecture
│   ├── Human_Tasks_Checklist.md       ← ALL your manual tasks
│   └── QUICK_REFERENCE.md             ← This file
│
├── 01_Phase1_Foundation/
│   ├── README.md                      ← Phase overview
│   ├── CLAUDE_TASKS.md                ← Submit to Claude Code
│   └── (Human tasks in checklist)
│
├── 02-05_Phase[X]/                    ← Future phases (same structure)
│
├── Templates/                          ← Config templates (coming soon)
└── Docs/                               ← Reference docs (coming soon)
```

## 🎯 Your Workflow

### For Each Phase:

```
1. Read: /0X_Phase[X]/README.md
   ↓
2. Do: Human tasks from /00_Planning/Human_Tasks_Checklist.md
   ↓
3. Submit: /0X_Phase[X]/CLAUDE_TASKS.md to Claude Code
   ↓
4. Test: Verify success criteria from README
   ↓
5. Next: Move to next phase
```

## 🚀 Start Right Now

**If you have 10 minutes:**
- Read `/Jarvis/GETTING_STARTED.md`
- Skim `/00_Planning/Project_Overview.md`

**If you have 30 minutes:**
- Above + Start H1.1 (Create VM)

**If you have 2 hours:**
- Complete ALL Phase 1 human tasks (H1.1-H1.4)
- Submit Claude tasks

## 📋 Phase Checklist

Copy this to track progress:

```
Phase 1: Foundation (Week 1-2)
├── [ ] H1.1 VM Setup (30min)
├── [ ] H1.2 DNS Setup (20min)
├── [ ] H1.3 API Keys (45min)
├── [ ] H1.4 Config File (15min)
├── [ ] C1.1-C1.3 Submitted to Claude
└── [ ] ✅ Phase 1 Complete

Phase 2: Intelligence (Week 3-4)
├── [ ] H2.1 Define Agents (2hrs)
├── [ ] H2.2 Configure Airtable (1.5hrs)
├── [ ] C2.1-C2.4 Submitted to Claude
└── [ ] ✅ Phase 2 Complete

Phase 3: Integrations (Week 5-6)
├── [ ] H3.1 Google Calendar (45min)
├── [ ] H3.2 WhatsApp (1hr)
├── [ ] H3.3 QuickBooks (30min)
├── [ ] C3.1-C3.4 Submitted to Claude
└── [ ] ✅ Phase 3 Complete

Phase 4: Automation (Week 7-8)
├── [ ] H4.1 Automation Rules (1.5hrs)
├── [ ] H4.2 Alert Config (30min)
├── [ ] C4.1-C4.3 Submitted to Claude
└── [ ] ✅ Phase 4 Complete

Phase 5: Launch (Week 9-10)
├── [ ] H5.1 Testing (2hrs)
├── [ ] H5.2 VA Training (3hrs)
├── [ ] H5.3 Backup Plan (1hr)
├── [ ] C5.1-C5.3 Submitted to Claude
└── [ ] ✅ System Live! 🎉
```

## 🔑 Key Commands

### Check What's Built (After Claude Code completes Phase 1):
```bash
# SSH into your VM
ssh user@your-vm-ip

# Check services running
docker ps

# Check health
./deployment/health_check.sh

# View logs
docker-compose logs -f n8n
```

### Access Your System:
- **N8N**: https://n8n.yourdomain.com
- **Database**: `psql -h localhost -U jarvis_admin -d jarvis`
- **Airtable**: https://airtable.com/[your-base-id]

## 📞 Need Help?

**Question**: "Where do I start?"  
**Answer**: `/Jarvis/GETTING_STARTED.md`

**Question**: "What are MY tasks?"  
**Answer**: `/00_Planning/Human_Tasks_Checklist.md`

**Question**: "What do I give Claude Code?"  
**Answer**: `/0X_Phase[X]/CLAUDE_TASKS.md` for current phase

**Question**: "How do I test Phase X?"  
**Answer**: Success Criteria in `/0X_Phase[X]/README.md`

**Question**: "I'm stuck on..."  
**Answer**: Ask Claude with full context and error messages

## ⏰ Time Estimates

**Your total hands-on time**: ~16 hours

**Breakdown**:
- Reading/Planning: 2 hrs
- Phase 1 Human Tasks: 2 hrs
- Phase 2 Human Tasks: 3.5 hrs
- Phase 3 Human Tasks: 2.25 hrs
- Phase 4 Human Tasks: 2 hrs
- Phase 5 Human Tasks: 6 hrs
- Troubleshooting buffer: 2 hrs

**Claude Code working time**: ~5-10 days (you just wait)

## 🎯 Success = Done When

✅ Send Telegram message → Jarvis responds intelligently  
✅ Task auto-created and synced to Airtable  
✅ Calendar events sync bidirectionally  
✅ Email drafts generated automatically  
✅ Financial transactions tracked  
✅ Weekly strategic reports delivered  
✅ Saving 10+ hours per week  

## 💡 Pro Tips

1. **Do human tasks in one sitting** - Easier than context switching
2. **Test immediately after each phase** - Don't accumulate issues
3. **Document your configs** - You'll forget details in 2 weeks
4. **Ask Claude for clarification** - Better than guessing
5. **Join N8N community** - Great resource for workflow help

## 📱 Mobile Friendly

**Can't access computer right now?**

You can:
- Read documentation on mobile
- Create accounts (Anthropic, Airtable, Telegram bot)
- Plan your implementation timeline
- Watch intro videos about Docker/N8N

You need computer for:
- Setting up Google Cloud VM
- SSH access to server
- Testing and verification

---

## 🚦 Your Current Status

**Update this as you progress:**

```
Started: [DATE]
Current Phase: Phase 0 (Planning)
Last Completed: None yet
Next Action: Read GETTING_STARTED.md
Blockers: None
Notes: 
```

---

**Ready?** Open `/Jarvis/GETTING_STARTED.md` and let's build this! 🚀
