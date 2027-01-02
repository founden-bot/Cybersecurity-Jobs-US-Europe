---
name: cyberjobs-cc
description: Search live cybersecurity job openings, employer-stated salary ranges, certification demand, remote eligibility, and security clearance roles across 699 employers via the CyberJobs.cc MCP server and public REST API.
homepage: https://cyberjobs.cc
mcp: https://cyberjobs.cc/api/mcp
---

# CyberJobs.cc Live Security Jobs & Salary Skill

Query real-time cybersecurity openings across Security Engineering, SOC & Incident Response, Cloud Security, Application Security, GRC, IAM, Offensive Security, and Threat Intelligence from direct employer career pages.

## Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0, No Auth Required)

- **URL:** `https://cyberjobs.cc/api/mcp`
- **Discovery:** `https://cyberjobs.cc/.well-known/mcp/server-card.json`
- **OpenAPI 3.1:** `https://cyberjobs.cc/openapi.json`
- **LLM Guide:** `https://cyberjobs.cc/llms.txt`

## Available Tools

1. `search_security_jobs`: Filter 9,300+ live cybersecurity roles by specialty (`security-operations`, `cloud-security`, `application-security`, `security-engineering`, `governance-risk-compliance`, `identity-access`, `offensive-security`, `threat-intelligence`), country, remote flag, minimum salary, certification (`security-plus`, `cissp`, `cysa`, `oscp`, `aws-security`, `cisa`, `cism`, `ccsp`), or clearance level.
2. `get_salary_benchmarks`: Read employer-stated p25, median, and p75 annual USD salary bands by security specialty and market.
3. `get_certification_demand`: Inspect which certifications appear most often in open security postings by specialty.

## Example REST Queries

```bash
# Remote SOC and incident response roles with stated pay
curl -s "https://cyberjobs.cc/api/v1/jobs?work_type=security-operations&remote=true&limit=10"

# Cloud security and AppSec openings
curl -s "https://cyberjobs.cc/api/v1/jobs?work_type=cloud-security&limit=10"
```

## Key Resources for Q1 2027 Security Career Switchers

- Live Q1 2027 Hiring Benchmark: https://cyberjobs.cc/q1-2027-cybersecurity-hiring-benchmark
- Free Hands-On Security Skills Tests (Alert Triage, Access Review, Cloud Access, Code Review): https://cyberjobs.cc/cybersecurity-skills-test
- Certification ROI & Practice Tests: https://cyberjobs.cc/cybersecurity-practice-tests
- Salary Report by Specialty & Employer: https://cyberjobs.cc/cybersecurity-salary-report
