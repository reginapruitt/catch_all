# Careers Page Strategy - User Journey Flow

## 🗺️ CANDIDATE JOURNEY OPTIONS

### JOURNEY A: Via Clover Health Website
```
User lands on: cloverhealth.com/about-us/careers
    ↓
Sees 4 Tabs:
┌─────────────────────────────────────────────────────────────────┐
│  ALL OPENINGS │ CLOVER HEALTH │ COUNTERPART HEALTH │  MSPNJ    │
└─────────────────────────────────────────────────────────────────┘
    ↓               ↓                   ↓                  ↓
Shows all       Shows only         AUTO-REDIRECT       AUTO-REDIRECT
jobs            CH jobs            to:                 to:
(CH+CPH+        (filtered)         counterparthealth   mspnj.com/
MSPNJ)                             .com/careers        careers
    ↓               ↓                   
Stay on         Stay on
Clover          Clover
branding        branding
```

**Tab 1 "All Openings":** Shows CH + CPH + MSPNJ jobs with entity badges
**Tab 2 "Clover Health":** Filters to show ONLY CH jobs (entity = Clover Health)
**Tab 3 "Counterpart Health":** IMMEDIATELY redirects to counterparthealth.com/careers
**Tab 4 "MSPNJ":** IMMEDIATELY redirects to mspnj.com/careers (when ready)

**Branding:** Clover Health (for tabs 1 & 2)
**URL:** cloverhealth.com/about-us/careers (for tabs 1 & 2)


### JOURNEY B: Via Counterpart Health Website
```
User lands on: counterparthealth.com/careers
    ↓
Shows ONLY Counterpart Health jobs
    ↓
Applies to CPH role
    ↓
Submits to Greenhouse (tagged as CPH source)
```

**Branding:** All Counterpart Health
**URL:** counterparthealth.com/careers


### JOURNEY C: Via MSPNJ Website (Future)
```
User lands on: mspnj.com/careers
    ↓
Shows ONLY MSPNJ jobs
    ↓
Applies to MSPNJ role
    ↓
Submits to Greenhouse (tagged as MSPNJ source)
```

**Branding:** All MSPNJ
**URL:** mspnj.com/careers

---

## 🏗️ TECHNICAL ARCHITECTURE

### Single Greenhouse Board Powers Everything:
```
                    ┌─────────────────────────┐
                    │  Greenhouse Board:      │
                    │  "cloverhealth"         │
                    │                         │
                    │  All Jobs Tagged By:    │
                    │  • Department           │
                    │  • Office               │
                    │  • Custom Field         │
                    └─────────────────────────┘
                              ↓
                    ┌─────────┴─────────┐
                    ↓                   ↓
        ┌───────────────────┐  ┌──────────────────┐
        │ Backend API       │  │ Backend API      │
        │ Filter: ALL       │  │ Filter: CPH only │
        └───────────────────┘  └──────────────────┘
                ↓                       ↓
    ┌───────────────────────┐  ┌─────────────────────┐
    │ cloverhealth.com      │  │ counterparthealth   │
    │ /about-us/careers     │  │ .com/careers        │
    │                       │  │                     │
    │ Shows: All Jobs       │  │ Shows: CPH Only     │
    │ Branding: Clover      │  │ Branding: CPH       │
    └───────────────────────┘  └─────────────────────┘
```

---

## 🎨 CLOVER HEALTH CAREERS HUB MOCKUP

### Page: cloverhealth.com/about-us/careers

```
┌────────────────────────────────────────────────────────────┐
│  [Clover Health Logo]                              [Nav]   │
└────────────────────────────────────────────────────────────┘

                    Join Clover Health
            Build the future of healthcare with us

┌────────────────────────────────────────────────────────────┐
│                                                            │
│   BROWSE OPENINGS BY COMPANY                               │
│                                                            │
│  ┌──────────┬──────────────┬─────────────────┬─────────┐  │
│  │          │              │                 │         │  │
│  │   ALL    │    CLOVER    │   COUNTERPART   │  MSPNJ  │  │
│  │ OPENINGS │    HEALTH    │     HEALTH      │         │  │
│  │          │              │                 │         │  │
│  └──────────┴──────────────┴─────────────────┴─────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                                                            │
│  TAB BEHAVIOR:                                             │
│                                                            │
│  "ALL OPENINGS" TAB SELECTED:                              │
│  → Shows all jobs (Clover + Counterpart + MSPNJ)           │
│  → Tag each job card with entity badge                     │
│  → Apply button → Stays on Clover branding                 │
│  → URL stays: cloverhealth.com/about-us/careers            │
│                                                            │
│  "CLOVER HEALTH" TAB SELECTED:                             │
│  → Shows ONLY Clover Health jobs (filtered by entity)      │
│  → Apply button → Stays on Clover branding                 │
│  → URL stays: cloverhealth.com/about-us/careers            │
│  → (OR redirect to cloverhealth.com/careers if needed)     │
│                                                            │
│  "COUNTERPART HEALTH" TAB CLICKED:                         │
│  → IMMEDIATELY redirects to:                               │
│     https://reginapruitt.github.io/counterpart-health/     │
│     (production: counterparthealth.com/careers)            │
│  → NO intermediate page, auto-redirect on tab click        │
│                                                            │
│  "MSPNJ" TAB CLICKED:                                      │
│  → IMMEDIATELY redirects to:                               │
│     mspnj.com/careers (when live)                          │
│  → NO intermediate page, auto-redirect on tab click        │
│  → (Until MSPNJ site ready: tab disabled or shows message) │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 📋 IMPLEMENTATION PHASES

### PHASE 1: Counterpart Careers Page (Standalone)
**Timeline:** 2-3 weeks  
**Scope:**
- Build: counterparthealth.com/careers
- Shows: Only CPH jobs
- Branding: Full Counterpart brand
- Backend: Lambda + Greenhouse filter

**Questions for Jordan:**
1. ✅ Approve CPH-only standalone page first?
2. ✅ URL: counterparthealth.com/careers - correct?
3. ✅ We'll update Clover page to link to it later?

---

### PHASE 2: Update Clover Careers Hub
**Timeline:** 1-2 weeks after Phase 1  
**Scope:**
- Replace: cloverhealth.com/about-us/current-openings (iframe)
- New: cloverhealth.com/about-us/careers (custom page with 4 tabs)
- **Tab 1 "All Openings":** Shows all jobs (CH + CPH + MSPNJ) with entity badges
- **Tab 2 "Clover Health":** Filters to show ONLY CH jobs (entity = Clover Health)
- **Tab 3 "Counterpart Health":** Auto-redirects to counterparthealth.com/careers
- **Tab 4 "MSPNJ":** Auto-redirects to mspnj.com/careers (or disabled until ready)
- All branding stays Clover Health (tabs 1 & 2)

**Questions for Jordan:**
1. ✅ Replace iframe or keep both during transition?
2. ✅ Show MSPNJ tab now (disabled) or hide until MSPNJ site is ready?
3. ✅ "All Openings" - should job cards show entity badges (e.g., "🏢 Counterpart Health")?
4. ✅ Demo at: https://reginapruitt.github.io/counterpart-health/ - is this the right look for CPH?

---

### PHASE 3: MSPNJ Careers Page (Future)
**Timeline:** TBD  
**Scope:**
- Build: mspnj.com/careers (or whatever domain)
- Shows: Only MSPNJ jobs
- Branding: MSPNJ brand
- Update Clover Hub tab to link here

**Questions for Jordan:**
1. ❓ What's the MSPNJ website URL?
2. ❓ When does MSPNJ page become priority?
3. ❓ Does MSPNJ have brand guidelines ready?

---

## 🎯 GREENHOUSE CONFIGURATION

### Job Tagging Strategy: Entity Field (CONFIRMED)

**All jobs MUST be tagged with custom field "Entity":**

**Entity Values:**
- "Clover Health"
- "Counterpart Health"  
- "MSPNJ"

**Also tagged by Department for additional filtering:**
- "Clover Health - Engineering"
- "Counterpart Health - Product"
- "MSPNJ - Clinical"

**Example Job Configuration:**
```
Job: Senior Software Engineer
├─ Department: "Counterpart Health - Engineering"
├─ Office: "Remote - USA"
└─ Custom Field "Entity": "Counterpart Health"
```

**Backend Filter Logic:**
```javascript
// All Openings Tab
const allJobs = await fetchJobs(); // No filter

// Clover Health Tab
const cloverJobs = jobs.filter(job => 
  job.entity === 'Clover Health'
);

// Counterpart Tab - redirects, but filter is:
const cphJobs = jobs.filter(job => 
  job.entity === 'Counterpart Health'
);

// MSPNJ Tab - redirects, but filter is:
const mspnjJobs = jobs.filter(job => 
  job.entity === 'MSPNJ'
);
```

---

## 🔍 FILTERING LOGIC

### Clover Careers Hub (All Roles Tab):
```javascript
// Show ALL jobs from Greenhouse board
const allJobs = await fetchJobs();
// No filter
```

### Counterpart Careers Page:
```javascript
// Show ONLY Counterpart jobs
const jobs = await fetchJobs();
const cphJobs = jobs.filter(job => 
  job.department.includes('Counterpart')
);
```

### MSPNJ Careers Page:
```javascript
// Show ONLY MSPNJ jobs
const jobs = await fetchJobs();
const mspjJobs = jobs.filter(job => 
  job.department.includes('MSPNJ')
);
```

**Same API, different filters!**

---

## ✅ BENEFITS OF THIS APPROACH

### For Candidates:
✅ Find jobs specific to company they're interested in  
✅ See brand identity of company they're applying to  
✅ Option to browse ALL opportunities if exploring  

### For Recruiting:
✅ Single Greenhouse board (no duplication)  
✅ Track source: Did they apply via CH or CPH page?  
✅ Easy to add new entities (just add filter)  

### For Technology:
✅ One backend serves all pages  
✅ Same code, just different filters  
✅ Easy to maintain  
✅ Fast to deploy new entity pages  

---

## 🚧 KNOWN CHALLENGES & SOLUTIONS

### Challenge 1: Branding on "All Openings" tab
**Issue:** User sees CPH job on Clover-branded page, might be confusing
**Solution:** Add entity badge to each job card
- Example: "🏢 Counterpart Health | Senior Software Engineer"
- Makes it clear which entity the role belongs to
- Apply button stays Clover-branded (user knows they're on Clover site)

### Challenge 2: MSPNJ site not ready yet
**Issue:** Tab 4 links to mspnj.com/careers but site doesn't exist
**Solutions:**
- **Option A:** Hide tab until MSPNJ site is ready
- **Option B:** Show tab but disable it with tooltip "Coming Soon"
- **Option C:** Show MSPNJ jobs on Clover site (don't redirect) until site ready
**Decision needed from Jordan**

### Challenge 3: SEO and duplicate content
**Issue:** Same jobs appear on multiple pages (CH hub + CPH site)
**Solution:** Not actually a problem!
- Different URLs, different filters
- Search engines understand this pattern
- Use canonical tags if needed

### Challenge 4: Tracking which page drives better candidates
**Issue:** CPH roles can be found on both Clover and CPH pages
**Solution:** Different Greenhouse source tags:
- Clover Hub → Source: "Clover Careers Hub"
- CPH Page → Source: "Counterpart Careers Page"
- Track application quality and volume per source

---

## 💬 QUESTIONS FOR JORDAN

### STRATEGY:
1. Should we start with CPH standalone page first, THEN update Clover hub?
2. Or build both simultaneously?
3. What's priority timeline for MSPNJ page?

### BRANDING:
4. On "All Openings" tab - should job cards show entity badges (e.g., "🏢 Counterpart Health")?
5. Should "Clover Health" tab show a different hero/header than "All Openings"?
6. Demo at https://reginapruitt.github.io/counterpart-health/ - approve this design for production?

### TECHNICAL:
7. Can Kyle's team support both sites? (cloverhealth.com + counterparthealth.com)
8. Or should CPH use Lambda and Clover use existing backend?
9. What's the MSPNJ domain/website status?

### TIMELINE:
10. Target launch date for CPH page?
11. When should Clover hub be updated?
12. Any hiring urgency for specific entity?

---

## 🎯 RECOMMENDED APPROACH

### MY RECOMMENDATION:

**Step 1:** Build counterparthealth.com/careers (standalone)
- Fast to deploy
- Proves concept
- CPH-branded experience
- Timeline: 2-3 weeks

**Step 2:** Update Clover Hub to link to it
- Keep current iframe for now
- Add link/tab to CPH page
- Low-risk addition
- Timeline: 1 week

**Step 3:** Replace Clover iframe with custom page
- Build "All Roles" view
- Include tabs for entities
- Timeline: 2-3 weeks

**Step 4:** MSPNJ page when ready
- Same process as CPH
- Update Clover hub tab
- Timeline: TBD

**Total time to CPH live:** 2-3 weeks  
**Total time to Clover hub updated:** 6-8 weeks  

---

## 📊 SUCCESS METRICS TO TRACK

### Per Page:
- Application volume
- Application quality (screen-in rate)
- Time on page
- Source effectiveness

### Compare:
- CPH page vs Clover hub (for CPH roles)
- Which page drives better candidates?
- Should we focus traffic on one?

---

This is 100% doable! Questions?
