# HealthHub
### SMART on FHIR R4 Application – Appointments & Visits

**Application:** [Launch HealthHub](https://delaneyfaber.github.io/HealthHub/launch.html)  
**GitHub Repository:** [HealthHub Repository](https://github.com/DelaneyFaber/HealthHub)  
**Main Application:** [index.html](https://delaneyfaber.github.io/HealthHub/index.html)

---

## Application Overview

HealthHub is a patient-facing SMART on FHIR application designed to help individuals review and organize their documented healthcare visits. The application connects to a healthcare record through the SMART on FHIR authorization process and retrieves information using the HL7 FHIR R4 standard.

The primary purpose of HealthHub is to make healthcare visit information easier to review and understand. Rather than navigating individual medical record entries, users can view their documented encounters through a chronological timeline or monthly calendar.

HealthHub is intended for patients who want a more organized way to review their healthcare history. The application provides a read-only view of information returned by the connected electronic health record (EHR).

### Main Features

- **Visit Timeline:** Displays documented healthcare encounters in chronological order.
- **Calendar View:** Organizes encounters by date in a monthly calendar.
- **Encounter Details:** Displays available information about a selected visit, including its date, type, status, provider, location, and associated diagnoses when available.
- **Search and Filters:** Allows users to search visits and filter encounters by status.
- **Personal Notes:** Allows users to save personal notes or questions for their own reference. These notes are stored in the browser and are not added to the official medical record.
- **Responsive Interface:** Provides a clean interface designed for desktop and smaller-screen use.

---

# Launch Instructions

## Application Links

| Resource | Link |
|---|---|
| HealthHub Launch Page | [Open HealthHub](https://delaneyfaber.github.io/HealthHub/launch.html) |
| Main Application | [index.html](https://delaneyfaber.github.io/HealthHub/index.html) |
| GitHub Repository | [View Source Code](https://github.com/DelaneyFaber/HealthHub) |
| Launch Page Source | [View launch.html](https://github.com/DelaneyFaber/HealthHub/blob/main/launch.html) |
| Application Source | [View index.html](https://github.com/DelaneyFaber/HealthHub/blob/main/index.html) |

## Sandbox and Configuration

HealthHub uses the [SMART Health IT Launch Sandbox](https://launch.smarthealthit.org/) and the HL7 FHIR R4 standard.

The current launch configuration is included in the application's `launch.html` file.

| Setting | Configuration |
|---|---|
| Sandbox | SMART Health IT Launch Sandbox |
| FHIR Version | R4 |
| Launch Type | EHR-style launch with patient context |
| Client ID | `my_web_app` |
| Redirect URI | `https://delaneyfaber.github.io/HealthHub/index.html` |
| Authorization | SMART on FHIR OAuth 2.0 |
| JavaScript Library | `fhirclient` version 3.0.1 |

### Required Scopes

The application requests the following scopes:

```text
launch/patient
openid
fhirUser
patient/Patient.read
patient/Encounter.read
patient/Condition.read
```

These scopes provide the authorization needed to identify the patient context and retrieve the patient, encounter, and condition information used by HealthHub.

## Steps to Launch the Application

1. Open the [HealthHub Launch Page](https://delaneyfaber.github.io/HealthHub/launch.html).
2. Select **Connect to health record**.
3. The application initiates the SMART on FHIR authorization process using the configured SMART Health IT R4 sandbox.
4. Complete the authorization process and select or confirm the available patient context when prompted by the sandbox.
5. After authorization, the application redirects to the HealthHub main application page.
6. Review the available healthcare visits using the timeline or calendar.
7. Select an encounter to view its available details and associated diagnoses.

### Expected Successful Launch

After successful authorization, HealthHub should display the **Appointments & Visits** interface.

The application should show the available encounter records associated with the authorized patient. Depending on the data available in the sandbox, users can review visit dates, encounter types, statuses, provider information, locations, and associated diagnoses.

If information is not available in the connected record, the application may display a fallback message rather than inventing or assuming information.

**Important:** The launch instructions describe the intended workflow based on the current application configuration. The complete process should be tested in the deployed environment before final submission.

---

# Requirement 1: Working Application and Clear Purpose

HealthHub addresses the challenge of reviewing healthcare visit information by organizing documented encounters into a more accessible interface.

The application was developed by modifying the starter SMART on FHIR patient application and adapting it to focus on appointments and healthcare visits.

### Intended Users

The intended users are patients who want to review their documented healthcare history in a more organized format.

### Application Functionality

HealthHub includes the following functionality:

- Retrieves patient-related information through SMART on FHIR authorization.
- Displays documented healthcare encounters in a chronological timeline.
- Provides a monthly calendar to view encounters by date.
- Allows users to select individual encounters and review available details.
- Displays associated diagnoses when they can be matched to the encounter.
- Provides search and status-filtering functionality.
- Allows users to create personal notes for their own reference.

### Read-Only Functionality

HealthHub does not create, edit, or delete official EHR records. The application is designed to retrieve and display information from the connected EHR.

Personal notes are separate from the official medical record and are saved in the user's browser.

---

# Requirement 2: FHIR Data Retrieval and Use

HealthHub uses the HL7 FHIR R4 standard to retrieve and organize healthcare information.

The application uses three primary FHIR resources.

## FHIR Resources

| FHIR Resource | Purpose in HealthHub |
|---|---|
| `Patient` | Identifies the patient associated with the authorized SMART launch. |
| `Encounter` | Provides healthcare visit information, including dates, types, statuses, participants, locations, and diagnoses. |
| `Condition` | Provides documented condition and diagnosis information associated with the patient. |

### Patient Resource

The Patient resource establishes the patient context for the application.

HealthHub uses the patient context provided through SMART on FHIR authorization to retrieve records associated with the correct patient.

### Encounter Resource

The Encounter resource is the primary resource used by HealthHub.

Encounter information is used to populate the timeline, calendar, and encounter detail panel.

Relevant Encounter elements include:

- `period.start` and `period.end` – encounter dates.
- `type` – type of healthcare visit.
- `class` – encounter classification.
- `status` – current or final encounter status.
- `participant` – available provider or participant information.
- `location` – available location information.
- `diagnosis` – diagnoses associated with the encounter.

### Condition Resource

The Condition resource provides additional information about documented diagnoses and conditions.

HealthHub uses the references in `Encounter.diagnosis.condition.reference` to associate available Condition records with their corresponding encounters.

This allows the application to display diagnosis information alongside the relevant visit when the necessary data is available.

## FHIR Data Retrieval Examples

The following examples illustrate the FHIR operations used to retrieve patient-related information.

### Retrieve the Patient

```javascript
const patient = await client.patient.read();
```

### Retrieve Encounters

```javascript
const encounterBundle = await client.request(
  "Encounter?patient=" +
  encodeURIComponent(patientId) +
  "&_sort=-date&_count=100"
);
```

### Retrieve Conditions

```javascript
const conditionBundle = await client.request(
  "Condition?patient=" +
  encodeURIComponent(patientId) +
  "&_count=100"
);
```

### Associate Diagnoses with Encounters

The application uses the encounter's diagnosis references to locate corresponding Condition records.

```javascript
const reference = diagnosis.condition?.reference || "";
const conditionId = reference.split("/").pop();

const condition = conditionsById.get(conditionId);
```

The diagnosis information can then be displayed with the corresponding encounter.

### How the Data Is Used

The retrieved information is organized into several parts of the application:

1. Patient context establishes which patient's records are being accessed.
2. Encounter records populate the visit timeline and calendar.
3. Condition records provide additional diagnosis information.
4. Encounter details are displayed when a user selects a visit.
5. Available information is presented without changing the original EHR data.

---

# Requirement 3: SMART on FHIR Workflow and Configuration

HealthHub uses SMART on FHIR to establish an authorized connection to a FHIR R4 server.

The application uses the `fhirclient` JavaScript library to manage the SMART authorization process.

## SMART Configuration

| Configuration | Value |
|---|---|
| FHIR Version | R4 |
| Sandbox | SMART Health IT Launch Sandbox |
| Client ID | `my_web_app` |
| Launch Context | Patient |
| Authorization Standard | SMART on FHIR OAuth 2.0 |
| JavaScript Library | `fhirclient` 3.0.1 |
| Redirect Page | `index.html` |

### JavaScript Library

HealthHub uses the following library:

```html
<script src="https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js"></script>
```

### Launch Configuration

The `launch.html` file contains the SMART sandbox configuration.

The application constructs the FHIR server's `iss` URL using the configured SMART Health IT R4 simulator settings.

```javascript
const launchOptions = [
  3, "", "", "AUTO", 0, 0, 0, "",
  "", "", "", "", "", "", 0, 1, ""
];

const iss =
  "https://launch.smarthealthit.org/v/r4/sim/" +
  base64url(JSON.stringify(launchOptions)) +
  "/fhir";
```

### Authorization Request

The application uses `FHIR.oauth2.authorize()` to initiate the SMART authorization process.

```javascript
await FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope:
    "launch/patient openid fhirUser " +
    "patient/Patient.read " +
    "patient/Encounter.read " +
    "patient/Condition.read",
  redirectUri:
    new URL("./index.html", window.location.href).href,
  iss
});
```

The redirect URI is generated from the current application URL so that the authorization process returns to the main application page.

### Authorization Workflow

The SMART authorization process follows this general sequence:

1. The user opens the HealthHub launch page.
2. The user selects the connect button.
3. HealthHub initiates the SMART authorization request.
4. The user completes the authorization process through the sandbox.
5. The authorization server redirects the user to `index.html`.
6. The `fhirclient` library manages the authorization-code exchange and token handling.
7. HealthHub uses the authorized connection to retrieve FHIR resources.
8. The retrieved information is organized and displayed in the application.

The JavaScript library manages the OAuth authorization and token exchange rather than requiring the application to manually handle the authorization code.

---

# Requirement 4: Accurate and Understandable Information

HealthHub is designed to display information returned by the connected EHR without creating or assuming missing medical information.

The application uses available FHIR data elements to populate encounter details and provides fallback text when information is unavailable.

### Data Accuracy

HealthHub uses the information returned by the FHIR server.

For example:

- Encounter dates are based on the available encounter period.
- Visit types are based on the available encounter type or classification.
- Provider information is based on available encounter participants.
- Location information is based on available encounter location references.
- Diagnosis information is based on encounter diagnosis references and available Condition records.
- Encounter status is displayed using understandable labels.

### Missing Information

Not all EHR records contain every possible data element.

When information is missing, HealthHub uses messages such as:

- `Not available in record`
- `Provider not listed`
- `Date not available`

The absence of information in HealthHub does not necessarily mean that a service, diagnosis, or condition is absent from the patient's overall medical record.

### Current Limitations

The current application has several limitations:

- The information displayed depends on the records returned by the connected FHIR server.
- Encounter records may not contain every detail about a visit.
- Provider and location information may be unavailable or incomplete.
- Diagnosis information may not be available for every encounter.
- The application retrieves a limited set of records and does not currently implement full pagination.
- The calendar and timeline are separate views; timeline search and status filters do not automatically filter the calendar.
- The application does not independently retrieve additional Practitioner or Location resources.
- Date display depends on the date values returned by the FHIR server and the browser's date handling.

HealthHub is intended to improve access to documented information, not replace the EHR or provide clinical interpretation.

---

# Requirement 5: Responsible Development and Privacy

HealthHub was designed with attention to privacy, security, and responsible handling of healthcare information.

### Read-Only Access

The application requests read-only access to the Patient, Encounter, and Condition resources.

It does not request permission to create, update, or delete official medical records.

### Minimum Necessary Access

HealthHub requests only the scopes needed to establish patient context and retrieve the information required for its intended functionality.

### Authorization and Tokens

The application uses the SMART on FHIR authorization process and the `fhirclient` library to manage authorization and access tokens.

No client secret is embedded in the front-end application.

### Personal Notes

HealthHub includes a personal notes feature that allows users to record questions or reminders related to an encounter.

These notes:

- Are saved in the browser only.
- Are not transmitted to the connected EHR.
- Are not added to the official medical record.
- Should not contain highly sensitive information, particularly when using a shared device.

### Testing Environment

HealthHub is configured to use the SMART Health IT FHIR R4 sandbox for demonstration and development.

The sandbox provides a controlled environment for testing SMART on FHIR functionality without requiring access to a real patient's healthcare record.

### Clinical Limitations

HealthHub is a demonstration application and is not intended for clinical decision-making.

The application does not provide medical advice, diagnose conditions, recommend treatment, or replace communication with healthcare professionals.

Users should refer to their healthcare provider or official medical record for clinical questions and decisions.

---

# Requirement 6: Kill the Clipboard

**Not Applicable**

HealthHub does not currently implement the capabilities associated with the Kill the Clipboard requirement.

The application does not use:

- International Patient Summary (IPS) document generation.
- SMART Health Links.
- QR-code-based health information sharing.
- External patient record sharing.

HealthHub focuses on retrieving and organizing patient encounter information through a SMART on FHIR connection.

---

# Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Styling and responsive layout |
| JavaScript | Application functionality and FHIR data handling |
| HL7 FHIR R4 | Healthcare data standard |
| SMART on FHIR | Authorization and EHR connectivity |
| `fhirclient` 3.0.1 | SMART authorization and FHIR client functionality |
| SMART Health IT Sandbox | FHIR R4 testing environment |
| GitHub Pages | Application hosting |

---

# Project Files

The source code for HealthHub is available in the [GitHub repository](https://github.com/DelaneyFaber/HealthHub).

| File | Description |
|---|---|
| [launch.html](https://github.com/DelaneyFaber/HealthHub/blob/main/launch.html) | Launch page that initiates the SMART on FHIR authorization process. |
| [index.html](https://github.com/DelaneyFaber/HealthHub/blob/main/index.html) | Main application containing the appointments and visits interface. |
| [health.html](https://github.com/DelaneyFaber/HealthHub/blob/main/health.html) | Additional health-related application page. |

### Access the Application

- [Launch HealthHub](https://delaneyfaber.github.io/HealthHub/launch.html)
- [Open Main Application](https://delaneyfaber.github.io/HealthHub/index.html)
- [View GitHub Repository](https://github.com/DelaneyFaber/HealthHub)

---

# References and Documentation

The following resources were used to support the development of HealthHub and its SMART on FHIR functionality.

1. [HL7 FHIR Release 4 Documentation](https://hl7.org/fhir/R4/)  
   Provides the FHIR R4 resource definitions and technical specifications.

2. [SMART App Launch Implementation Guide](https://hl7.org/fhir/smart-app-launch/)  
   Describes the SMART authorization framework and application launch process.

3. [SMART Health IT Launch Sandbox](https://launch.smarthealthit.org/)  
   Provides a testing environment for SMART on FHIR applications.

4. [SMART on FHIR JavaScript Client Library](https://github.com/smart-on-fhir/client-js)  
   Provides the JavaScript library used to manage SMART authorization and FHIR requests.

5. [HealthHub GitHub Repository](https://github.com/DelaneyFaber/HealthHub)  
   Contains the application source code and project files.

---

## Project Summary

HealthHub demonstrates how SMART on FHIR and HL7 FHIR R4 can be used to make healthcare information more accessible to patients.

By organizing documented encounters into a timeline and calendar, providing access to encounter details, and allowing users to maintain personal notes, HealthHub offers a more organized way to review healthcare visit information.

The application demonstrates the use of patient context, FHIR resource retrieval, OAuth-based authorization, and responsible handling of healthcare data while maintaining read-only access to the connected EHR.
