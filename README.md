# HealthHub – Appointments & Visits

### Your healthcare visits, clearly organized.

## Application Overview

HealthHub is a patient-facing SMART on FHIR application designed to help patients review and understand their healthcare visit history. The primary purpose of HealthHub is to make previous healthcare encounters easier to review through a chronological timeline and monthly calendar.

Patients can select individual encounters to view available details, including visit type, provider, location, status, dates, and associated diagnoses. The application also includes a personal notes feature that allows users to save reminders or questions within their browser.

| Application Detail | Description |
|---|---|
| Application | HealthHub |
| Focus | Appointments and Visits |
| FHIR Version | R4 |
| JavaScript Library | fhirclient v3.0.1 |
| Intended User | Patients accessing their own healthcare information |
| Application Type | Patient-facing SMART on FHIR application |

---

# Launch Instructions

## Application and Sandbox

- **Application URL:** [INSERT YOUR DEPLOYED APPLICATION URL]
- **GitHub Repository:** [INSERT YOUR GITHUB REPOSITORY URL]
- **Sandbox:** [SMART Health IT Launch Sandbox](https://launch.smarthealthit.org/)
- **FHIR Version:** R4
- **Launch Mode:** EHR launch with patient context
- **Client ID:** `my_web_app`

## Sandbox Configuration

HealthHub uses the SMART Health IT R4 simulation server. The launch configuration in `launch.html` constructs the FHIR server URL using the selected simulation settings.

The application uses the following public configuration values:

| Setting | Value |
|---|---|
| FHIR Version | R4 |
| Launch Mode | EHR launch |
| Client ID | `my_web_app` |
| Redirect URI | Absolute URL to the deployed `index.html` file |
| Patient Context | `launch/patient` |
| Authentication | SMART on FHIR OAuth 2.0 |
| JavaScript Library | `fhirclient` v3.0.1 |

### Requested Scopes

```text
launch/patient openid fhirUser patient/Patient.read patient/Encounter.read patient/Condition.read
