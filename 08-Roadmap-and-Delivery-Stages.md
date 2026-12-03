# Roadmap and Delivery Stages

**Owner**: Seema J Chikhale  
**Status**: Initial delivery plan for Retail Sales Analytics

This roadmap provides a high-level view of project execution from requirement definition through dashboard deployment.

---

# Reusable Template

| Epic and Issue | Accountable Owner | Start | Target | Dependency / Exit Gate |
|----------------|------------------|--------|---------|------------------------|
| [Issue Name] | [Owner] | [YYYY-MM-DD] | [YYYY-MM-DD] | [Required predecessor and evidence] |

---

# Worked Example

| Epic / Issue | Dates | Exit Gate |
|--------------|--------|-----------|
| Define Sales KPIs | 2026-12-01 to 2026-12-07 | KPI definitions approved by business owner |
| Develop Sales Aggregation SQL | 2026-12-01 to 2026-12-15 | SQL results validated against source system |
| Build Power BI Dashboard | 2026-12-08 to 2026-12-21 | Dashboard development completed and self-tested |
| Validate Dashboard Numbers | 2026-12-16 to 2026-12-21 | UAT completed and stakeholders approve results |
| Revenue Definition | 2026-12-07 to 2026-12-21 | Revenue KPI approved and documented |

---

# Delivery Timeline

```text
Dec 2026

01-07 Dec
│
├── Define Sales KPIs
│
01-15 Dec
│
├── Develop Sales Aggregation SQL
│
08-21 Dec
│
├── Build Power BI Dashboard
│
16-21 Dec
│
├── Validate Dashboard Numbers
│
07-21 Dec
│
└── Revenue Definition
```

---

# Dependency Flow

```text
Define Sales KPIs
        ↓
Revenue Definition
        ↓
Develop Sales Aggregation SQL
        ↓
Build Power BI Dashboard
        ↓
Validate Dashboard Numbers
        ↓
Production Release
```

---

# Board Stages

| Board Stage | Current Item Example | What The Stage Communicates |
|-------------|---------------------|-----------------------------|
| Backlog | Future KPI Enhancement | Requirement exists but work has not started |
| Requirements | Define Sales KPIs | Business requirements being finalized |
| Data Engineering | Develop Sales Aggregation SQL | Data model and SQL development in progress |
| Analytics Development | Build Power BI Dashboard | Dashboard, visuals and DAX being built |
| Testing | Validate Dashboard Numbers | Business and technical validation underway |
| Ready for Deployment | Approved Dashboard Release | All testing completed and awaiting deployment |
| Done | Completed KPI Delivery | Released to business users |

---

# Milestone 1: KPI Foundation

## Included Deliverables

- KPI Definitions
- Revenue Definition
- Business Sign-off

### Success Criteria

- KPI calculations documented
- Data sources identified
- Stakeholder approval obtained

---

# Milestone 2: Data Engineering

## Included Deliverables

- Sales Aggregation SQL
- Data Validation Results

### Success Criteria

- SQL logic validated
- Performance requirements met
- Data quality checks passed

---

# Milestone 3: Dashboard Delivery

## Included Deliverables

- Power BI Dashboard
- UAT Testing Results

### Success Criteria

- Dashboard published
- UAT completed
- Business approval received

---

# Delivery Lifecycle

```text
Backlog
    ↓
Requirements
    ↓
Data Engineering
    ↓
Analytics Development
    ↓
Testing
    ↓
Ready for Deployment
    ↓
Done
```

---

# GitHub Workflow

```text
Issue
    ↓
Branch
    ↓
Development
    ↓
Commit
    ↓
Pull Request
    ↓
Merge
    ↓
Close Issue
```

---

# Current Active Work

| Issue | Priority | Target Date | Status |
|---------|---------|-------------|---------|
| Revenue Definition | High | 2026-12-21 | Requirements |
| Define Sales KPIs | High | 2026-12-07 | Requirements |
| Develop Sales Aggregation SQL | High | 2026-12-15 | Data Engineering |
| Build Power BI Dashboard | Medium | 2026-12-21 | Backlog |
| Validate Dashboard Numbers | Medium | 2026-12-21 | Backlog |

---

# Release Criteria

The project may be released when:

- [ ] KPI definitions approved
- [ ] Revenue definition approved
- [ ] SQL development completed
- [ ] Dashboard development completed
- [ ] Data validation completed
- [ ] UAT approved
- [ ] Documentation updated
- [ ] Release sign-off received