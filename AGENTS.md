# Aurora Clinic site context

Reviewed against the workspace and available session history on 2026-12-30. These notes are context, not a substitute for checking current files and live configuration.

## Sites

- `DPC`: Sarasota Direct Primary Care, https://www.sarasotadpc.com/
- `APC`: Aurora Adult Primary Care, https://www.auroraseniorhealth.com/
- `CLINIC`: Aurora Clinic hub, https://myauroraclinic.com/
- `DOT`: 1111DOT, https://1111dot.com/ and https://1111dot.com/ru/

These are separate business lines; keep their content and claims appropriate to each site. The user-provided office address is 5104 N. Lockwood Ridge Rd Ste. 106, Sarasota FL 34234-3312. Verify current approved details before changing addresses, maps, contact information, fees, hours, or medical claims.

DNS is managed in Route 53 for `1111dot.com` and `myauroraclinic.com`, and in GoDaddy for `sarasotadpc.com` and `auroraseniorhealth.com`. DNS provider does not necessarily mean website host. The user reported all four sites and their sitemaps were set up in Google Search Console on 2026-12-30; verify current indexing and deployment separately.

The shared `../SEO-AUDIT.md` is a historical audit, not a source of current deployment status. Do not put credentials, verification tokens, or patient data in these notes; files in website folders may be deployed publicly.

## Purpose and content

- Aurora Clinic is the parent-brand hub connecting adult primary care, DOT exams, and Direct Primary Care. It helps visitors choose the appropriate practice rather than duplicating their full websites.
- Keep each service description, the clinic's shared contact details, and links consistent with the corresponding practice. Do not conflate DPC membership terms with APC insurance-based care.

## Implementation and workflows

- `index.html` is the single scrolling page, with inline CSS, JavaScript, and MedicalClinic JSON-LD. `images/` contains the clinic's local branding and imagery.
- Main navigation anchors are `#home`, `#services`, `#about`, `#schedule`, `#faqs`, and `#contact`. The responsive menu uses `aria-expanded` and closes after navigation.
- Service cards link to the three practice sites. Scheduling routes visitors to APC's scheduling section or the existing DOT and DPC Elation booking links. Preserve these destinations unless requested.
- The page includes Open Graph metadata, a map link, and a Manatee Chamber membership graphic. When changing relevant content, review these related elements and test desktop and phone layouts.

## Search and deployment

- Canonical and sitemap use the apex `https://myauroraclinic.com/`. Keep visible business information, structured data, maps, and sitemap consistent where appropriate.
- The user verified the site in Search Console using a DNS TXT value. Preserve existing DNS records when adding verification values; never store the values or credentials in these notes. Verify local changes are deployed before making claims about the live site.
