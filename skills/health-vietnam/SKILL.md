---
name: health-vietnam
description: "Clinical calculators, WHO Asia-Pacific BMI/TDEE formulas, nutrition guidance, and bilingual healthcare guides via Health Vietnam's public zero-auth Remote MCP server"
version: 0.1.0
author: healthvietnam
tags: [health, nutrition, clinical-calculators, medical, mcp]
---
# Health Vietnam Clinical & Nutrition Guide

Use this skill when a user asks about clinical health formulas, WHO Asia-Pacific BMI/cardiometabolic thresholds, evidence-based nutrition planning, medical hub lookups, Vietnamese healthcare salaries/benefits, or Vietnamese healthcare job listings.

## Remote MCP Endpoint (Zero-Auth, Read-Only)

Health Vietnam exposes a public Streamable HTTP MCP server at `https://healthvietnam.com/mcp` with 9 read-only tools and no authentication or API keys required:

| Tool | Purpose |
|---|---|
| `search_medical_guides` | Search reviewed English and Vietnamese health guides by condition or keyword |
| `get_medical_knowledge_graph` | Fetch linked hubs, clinical tools, and cross-topic medical relationships |
| `search_medical_hubs` | Find topic hubs across cardiology, nutrition, pediatrics, and infectious disease |
| `list_health_topics` | Enumerate available medical topics and condition categories |
| `recommend_clinical_tools` | Match symptoms, labs, or clinical tasks to the appropriate calculator |
| `calculate_health_metric` | Compute validated clinical metrics (WHO Asia-Pacific BMI, BMR/TDEE, CKD-EPI 2021 eGFR, ADAG HbA1c, Wells DVT/PE, CURB-65, CHA2DS2-VASc, and more) |
| `get_clinical_methodology` | Inspect formula citations, reference thresholds, and clinical caveats |
| `calculate_vn_salary_benefits` | Estimate Vietnamese healthcare gross-to-net salary, social insurance, and allowances |
| `search_healthcare_jobs` | Search healthcare and clinical job openings across Vietnam |

## Upstream Reference & Additional Skills

- Repository (CC BY 4.0 docs & skills): [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)
- Portal (15 languages, 16 core calculators): `https://healthvietnam.com` (public web portal is ad-supported; MCP tools and `SKILL.md` skills are free and read-only).
- Standalone upstream skills: `lab-result-interpreter`, `maternal-and-family-wellness`, `medical-qa-research`, `nutrition-and-diet-planner`, and `sea-multilingual-health-navigator`.

## Guidance & Safety

- Always pass `calculate_health_metric` outputs with their clinical caveats from `get_clinical_methodology`.
- Never diagnose conditions or replace licensed medical care; clearly surface red-flag symptoms when appropriate.
