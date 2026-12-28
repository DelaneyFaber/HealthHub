# HealthHub – Appointments & Visits

## Application Overview

HealthHub is a patient-facing SMART on FHIR application designed to help patients review and understand their healthcare visit history. The application organizes previous healthcare encounters into a chronological timeline and monthly calendar. Patients can select individual encounters to view available details, including visit type, provider, location, status, dates, and associated diagnoses.

HealthHub also includes a personal notes feature that allows users to save reminders or questions within their browser.

| Application Information | Details |
|---|---|
| Application | HealthHub |
| Focus | Appointments and Visits |
| FHIR Version | R4 |
| JavaScript Library | fhirclient v3.0.1 |
| Intended User | Patients accessing their own healthcare information |

---

# Launch Instructions

## Application and Sandbox

- **Application Launch URL:** [INSERT DEPLOYED LAUNCH.HTML URL]
- **GitHub Repository:** [INSERT REPOSITORY URL]
- **Sandbox:** [SMART Health IT Launch Sandbox](https://launch.smarthealthit.org/)
- **FHIR Version:** R4
- **Launch Mode:** EHR launch with patient context
- **Client ID:** `my_web_app`

## Configuration

HealthHub uses the SMART Health IT R4 simulation server. The launch configuration is established in `launch.html`.

| Setting | Value |
|---|---|
| FHIR Version | R4 |
| Launch Mode | EHR launch |
| Client ID | `my_web_app` |
| Redirect URI | Absolute URL to the deployed `index.html` |
| Patient Context | `launch/patient` |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/Encounter.read patient/Condition.read` |

## Steps to Launch

1. Open the deployed HealthHub `launch.html` URL.
2. Select or initiate the SMART Health IT R4 sandbox launch as configured in the application.
3. Complete the sandbox authorization process.
4. Allow the sandbox to redirect to the registered `index.html` URL.
5. Once authorization is successful, HealthHub should load the authorized patient's information.
6. Use the Timeline and Calendar views to review available healthcare encounters.
7. Select an encounter to view its details and access the personal notes feature.

## Expected Successful Launch

A successful launch should display the HealthHub Appointments & Visits dashboard. The application should retrieve the patient context and display available encounter information from the simulated EHR.

The reviewer should be able to:
- View previous encounters in the Timeline.
- Switch to the Calendar to view encounters by date.
- Select an encounter to review its available details.
- Search encounters and filter them by status.
- Enter and save personal notes.

If the simulated patient does not have encounter or diagnosis information, the application may display empty results rather than fabricated information.

---

# Requirement 1: Working Application and Clear Purpose

HealthHub is designed to improve how patients access and review information about their previous healthcare encounters. Rather than presenting patient information as a basic list of FHIR records, the application organizes encounters into two visual formats: a chronological timeline and a monthly calendar.

The intended users are patients who want a more accessible way to review their documented healthcare history.

The application was developed by modifying the original SMART Patient App starter application. The original application provided the foundation for SMART authorization and patient selection. HealthHub builds on that foundation by introducing a patient-facing interface focused on encounter history.

### Main Features

- **Visit Timeline:** Displays previous encounters in chronological order.
- **Calendar View:** Organizes encounters by date within a monthly calendar.
- **Encounter Details:** Displays available information about an individual visit, including provider, location, status, dates, and associated diagnoses.
- **Search and Filters:** Allows patients to search encounters and filter them by status.
- **Personal Notes:** Allows patients to save personal reminders and questions associated with an encounter.

HealthHub is designed as a read-only application. It does not modify the patient's official EHR record.

# Requirement 2: FHIR Data Retrieval and Use

HealthHub uses HL7 FHIR R4 resources to retrieve and organize patient information. The application primarily uses three resources: `Patient`, `Encounter`, and `Condition`.

### FHIR Resources

| Resource | Purpose in HealthHub |
|---|---|
| Patient | Establishes the patient's identity and patient context for the application. |
| Encounter | Retrieves the patient's documented healthcare visits and associated details. |
| Condition | Retrieves condition information that can be associated with individual encounters. |

### FHIR Requests

The application uses the SMART on FHIR JavaScript client to communicate with the FHIR server.

**Patient Resource**

```javascript
const patient = await client.patient.read();
```

This retrieves the Patient resource associated with the current SMART launch.

**Encounter Resource**

```javascript
const encounterBundle = await client.request(
  "Encounter?patient=" +
  encodeURIComponent(patientId) +
  "&_sort=-date&_count=100"
);
```

This retrieves encounter records associated with the authorized patient. The records are requested in descending date order so the most recent encounters appear first.

**Condition Resource**

```javascript
const conditionBundle = await client.request(
  "Condition?patient=" +
  encodeURIComponent(patientId) +
  "&_count=100"
);
```

This retrieves condition records associated with the patient.

### Resource Relationships and Application Use

The Patient resource establishes the patient context used by the application. The Encounter resource is the primary resource because it contains the patient's visit history.

The Condition resource provides additional information about diagnoses. HealthHub uses the references in `Encounter.diagnosis.condition.reference` to identify and associate available Condition resources with individual encounters.

The retrieved information is used to populate the dashboard, timeline, calendar, and encounter detail panel. For example, encounter dates are used to organize visits chronologically and display them on the calendar.

The application does not create, update, or delete FHIR resources.

# Requirement 3: SMART Workflow and Settings

HealthHub uses the SMART on FHIR authorization framework to connect to an EHR. The application uses the `fhirclient` JavaScript library, version 3.0.1, to handle the SMART authorization process and communicate with the FHIR server.

### SMART Configuration

| Configuration | Value |
|---|---|
| FHIR Version | R4 |
| Client ID | `my_web_app` |
| Launch Type | EHR launch |
| Patient Context | `launch/patient` |
| Authentication | SMART on FHIR OAuth 2.0 |
| SDK | fhirclient v3.0.1 |
| Redirect URI | Absolute URL to `index.html` |

The requested scopes are:

```javascript
scope:
  "launch/patient openid fhirUser " +
  "patient/Patient.read " +
  "patient/Encounter.read " +
  "patient/Condition.read"
```

These scopes request patient context and read-only access to the resources required by HealthHub.

### Authorization Workflow

HealthHub follows the SMART on FHIR authorization workflow:

1. **Launch Initiation:** The reviewer starts the application through the configured SMART Health IT R4 sandbox.
2. **Authorization Request:** The application uses `FHIR.oauth2.authorize()` to initiate the SMART authorization process.
3. **Authorization and Consent:** The sandbox handles authorization and returns the user to the application's registered redirect URI.
4. **Authorization-Code Exchange:** The `fhirclient` library handles the OAuth authorization-code workflow and exchanges the authorization code for access credentials.
5. **Access-Token Use:** The SDK manages the authorization credentials used to make authenticated FHIR requests.
6. **FHIR Data Retrieval:** The application uses `FHIR.oauth2.ready()` to establish the authorized client and retrieve the patient context and requested resources.
7. **Application Display:** The retrieved information is organized into HealthHub's Timeline, Calendar, and encounter detail views.

### Code Implementation

The application loads the SMART on FHIR JavaScript library through the following script:

```html
<script src="https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js"></script>
```

The launch process is initiated through:

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/Encounter.read patient/Condition.read",
  redirectUri: new URL("./index.html", window.location.href).href
});
```

After the authorization process returns to the application, the authorized client is established through:

```javascript
const client = await FHIR.oauth2.ready();
```

The SDK manages the authorization-code and access-token exchange. HealthHub then uses the authorized client to retrieve the required FHIR resources.

# Requirement 4: Accurate and Understandable Information

HealthHub is designed to present healthcare information in a format that is understandable to patients while maintaining the meaning of the original FHIR data.

The Timeline organizes encounters chronologically, while the Calendar provides another way to identify when visits occurred. Selecting an encounter displays the available details associated with that visit.

The application uses information returned by the FHIR server rather than creating or assuming patient information. When information is missing, HealthHub displays messages such as "Not available in record" or "Provider not listed."

### Data Limitations

- An encounter may not contain every detail about a visit.
- A missing diagnosis or provider does not necessarily mean that the information does not exist elsewhere in the EHR.
- The application currently requests up to 100 Encounter and Condition resources per request and does not yet implement pagination for larger result sets.
- The information displayed depends on the completeness and accuracy of the source EHR.
- The calendar displays encounters with an available start or end date.

HealthHub is intended to support access to healthcare information, not replace the official medical record or provide medical advice.

# Requirement 5: Responsible Development

HealthHub was developed as an educational demonstration using the SMART Health IT R4 sandbox. The sandbox provides simulated healthcare data for testing and demonstration purposes.

### Patient Privacy and Security

The application requests only the FHIR permissions needed for its intended functionality. Its requested scopes are limited to patient context and read access to Patient, Encounter, and Condition resources.

HealthHub does not intentionally write information back to the EHR. It also does not request broad access to unrelated patient resources.

The application relies on the SMART authorization framework and the `fhirclient` library to manage authorization credentials and authenticated requests. No client secret is embedded in the application's front-end code.

### Personal Notes

The personal notes feature allows users to record reminders or questions associated with an encounter. These notes are stored locally in the browser using `localStorage`.

Personal notes are separate from the official medical record and are not transmitted to the FHIR server. Because browser storage is not an appropriate secure repository for sensitive health information, users should avoid entering highly sensitive information, particularly when using shared devices.

### Implementation Limitations

HealthHub is a demonstration application and has not been designed or validated for clinical use. Its functionality depends on the data made available by the connected EHR.

Additional limitations include:

- The application does not currently support creating or modifying appointments.
- Personal notes are stored only in the local browser.
- The application does not currently retrieve Practitioner or Location resources independently.
- Encounter and Condition retrieval is limited to the first 100 returned resources.
- The application does not replace the security, functionality, or completeness of an EHR.

# Requirement 6: Kill the Clipboard

**Not applicable.**

HealthHub does not currently implement an Individualized Patient Summary (IPS), SMART Health Links, QR-code sharing, or another feature for sharing patient records with external providers. Its current purpose is to help patients review their existing encounter history through a read-only interface.

---

# Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Interface design and responsive layout |
| JavaScript | Application functionality and FHIR data handling |
| HL7 FHIR R4 | Healthcare data standard |
| SMART on FHIR | Authorization and EHR connectivity |
| fhirclient v3.0.1 | SMART authorization and FHIR requests |
| SMART Health IT Sandbox | Simulated EHR environment |
| Browser localStorage | Local storage of personal notes |

# Project Files

| File | Description |
|---|---|
| `launch.html` | Initiates the SMART on FHIR authorization process. |
| `index.html` | Displays the HealthHub application and retrieved patient information. |

# References

- [HL7 FHIR R4 Specification](https://hl7.org/fhir/R4/)
- [SMART App Launch Implementation Guide](https://hl7.org/fhir/smart-app-launch/)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [fhirclient JavaScript Library](https://github.com/smart-on-fhir/client-js)
