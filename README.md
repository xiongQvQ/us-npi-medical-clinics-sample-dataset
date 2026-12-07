# US Active Medical Clinics & Dental Practices NPI Sample Dataset (2026)

A clean, deduplicated 500-row CSV sample of active U.S. Entity Type-2 healthcare clinics, dental practices, physical therapy centers, urgent cares, behavioral health clinics, and home health agencies extracted from the official **US CMS NPPES NPI Registry**, covering all 50 states + Washington, D.C.

- **Live Web Directory & Interactive Clinic Pack Finder:** https://clinics.b2binsights.io
- **2026 US Medical Clinics Census Report:** https://clinics.b2binsights.io/reports/us-medical-clinics-census-2026
- **Free Live NPI Lookup Tool & JSON API:** https://clinics.b2binsights.io/npi-lookup
- **CMS NPPES CSV Export Guide (Fix 330-Column Crashes):** https://clinics.b2binsights.io/nppes-npi-csv-export
- **Download Unmasked 500-Row Sample CSV:** https://clinics.b2binsights.io/sample/download

---

## Full Cleaned Dataset Telemetry (Snapshot 2026-12-07)

| Metric | Verified Count |
| :--- | :--- |
| **Active Cleaned Entity Type-2 Clinics** | **143,323** |
| **Authorized Official Decision-Makers (`official_name` + `title`)** | **143,323 (100.0%)** |
| **Normalized 10-Digit Practice Phones** | **143,323 (100.0%)** |
| **Normalized Clinic Fax Lines** | **77,655** |
| **New 2025–2026 Registered Clinics** | **28,135** |
| **Dental Practices (`1223*`)** | **15,919** |
| **Chiropractic Clinics (`111N*`)** | **14,571** |
| **Physical Therapy Clinics (`2251*`)** | **11,087** |
| **Optometry Clinics (`152W*`)** | **12,952** |
| **Mental & Behavioral Health Clinics** | **22,507** |
| **Home Health & Hospice Agencies** | **15,605** |
| **Urgent Care Centers** | **8,109** |
| **Dermatology & Aesthetics Clinics** | **6,483** |

Browse live state breakdowns such as [Texas Medical Clinics & Dental Practices](https://clinics.b2binsights.io/states/texas) or [US Dental Practices Directory](https://clinics.b2binsights.io/specialties/dental-practices).

---

## CSV Schema (28 Clean Columns)

`npi`, `organization_name`, `dba_name`, `practice_street`, `practice_city`, `practice_state`, `practice_zip`, `practice_phone`, `practice_fax`, `official_name`, `official_title`, `official_credential`, `official_phone`, `primary_taxonomy_code`, `primary_taxonomy_desc`, `license_state`, `endpoint_contact`, `enumeration_date`, `last_updated`, plus 9 boolean specialty flags (`is_dental`, `is_chiro`, `is_pt`, `is_optometry`, `is_behavioral`, `is_home_health`, `is_urgent_care`, `is_derm_medspa`, `is_new_clinic`).

---

## Quick Start (Python / pandas)

```python
import pandas as pd

df = pd.read_csv("us-active-medical-clinics-500-sample.csv")
print(df.shape)

# Inspect Authorized Official decision-makers for dental & new clinics
sample = df[(df["is_dental"] == 1) | (df["is_new_clinic"] == 1)]
print(sample[["npi", "organization_name", "official_name", "official_title", "practice_city", "practice_state", "practice_phone"]].head(10))
```

---

## Need Full State, Specialty, or Nationwide Data? (Zero Subscription)

- **$49** — Single State × Clinical Specialty CSV Pack (459 combinations)
- **$99** — Full Single State CSV Pack OR Nationwide Specialty Cut (Dental, Chiro, PT, Home Health, New 2025–2026)
- **$249** — Full Nationwide Master US Clinics Dataset (143,323 clinics across 51 regions)

Explore workflows & pricing:
- **Medical Billing / RCM Leads:** https://clinics.b2binsights.io/use-cases/medical-billing-leads
- **Dental & MedSpa SaaS Leads:** https://clinics.b2binsights.io/use-cases/dental-saas-leads
- **CarePrecise Alternative:** https://clinics.b2binsights.io/careprecise-alternative
- **Definitive Healthcare Alternative:** https://clinics.b2binsights.io/definitive-healthcare-alternative

## License

Compiled from public-domain US CMS NPPES NPI Registry filings and released under **CC0 1.0 Universal (Public Domain Dedication)**.
