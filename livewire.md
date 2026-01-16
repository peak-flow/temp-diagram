# Calendar Groups Patients Diagrams

## Metadata
| Field | Value |
|-------|-------|
| Source Documents | `pf-docs/08-group-management-flow.md`, `pf-docs/09-patient-management-flow.md`, `pf-docs/10-calendar-flow.md`, `pf-docs/03-data-models.md` |
| Source Commit | `fa94c1b1` |
| Generated | `2026-01-16` |

## Legend

| Style | Meaning |
|-------|---------|
| Solid box/line | [VERIFIED] - confirmed in source doc |
| *Italic label* | [INFERRED] - logical conclusion |
| Dashed box/line | [NOT_FOUND] - expected but missing |
| Dotted line | [ASSUMED] - convention-based |

---

## 1. Component Architecture Diagram

Shows how Calendar, Groups, and Patients components are embedded and interact.

```mermaid
graph TB
    subgraph "Calendar Page"
        Route[GET /livecal2<br/>routes/web.php:19]
        Controller[CalendarController<br/>app/Http/Controllers/]

        subgraph "Main View"
            Calendar[Calendar Component<br/>Calendar.php]
        end

        subgraph "Side Panel"
            GroupList[GroupList<br/>Group/GroupList.php]
            PatientList[PatientList<br/>Patient/PatientList.php]
            Scheduler[Scheduler<br/>Scheduler.php]
        end

        subgraph "Flyout Panels"
            CreateGroup[CreateGroup<br/>Group/CreateGroup.php]
            EditGroup[EditGroup<br/>Group/EditGroup.php]
            PatientAdd[PatientAdd<br/>Patient/PatientAdd.php]
            PatientEdit[PatientEdit<br/>Patient/PatientEdit.php]
        end

        subgraph "Search Components"
            SearchPatientAdd[SearchPatientAdd<br/>Patient/SearchPatientAdd.php]
            SearchPatientEdit[SearchPatientEdit<br/>Patient/SearchPatientEdit.php]
        end

        subgraph "Modal"
            DayScheduleDetails[DayScheduleDetails<br/>Day/DayScheduleDetails.php]
        end
    end

    Route --> Controller
    Controller --> Calendar
    Calendar --> GroupList
    Calendar --> PatientList
    Calendar --> Scheduler
    Calendar --> DayScheduleDetails

    GroupList --> CreateGroup
    GroupList --> EditGroup

    PatientList --> SearchPatientAdd
    PatientList --> SearchPatientEdit
    SearchPatientAdd --> PatientAdd
    SearchPatientEdit --> PatientEdit

    EditGroup --> SearchPatientAdd
    CreateGroup --> SearchPatientAdd
```

### Components Shown
| Component | Source Reference | Status |
|-----------|-----------------|--------|
| CalendarController | 10-calendar-flow.md §2.2 | [VERIFIED] |
| Calendar | 10-calendar-flow.md §3.1 | [VERIFIED] |
| GroupList | 08-group-management-flow.md §3.1 | [VERIFIED] |
| PatientList | 09-patient-management-flow.md §3.1 | [VERIFIED] |
| CreateGroup | 08-group-management-flow.md §4.1 | [VERIFIED] |
| EditGroup | 08-group-management-flow.md §5.1 | [VERIFIED] |
| PatientAdd | 09-patient-management-flow.md §5.1 | [VERIFIED] |
| PatientEdit | 09-patient-management-flow.md §7.1 | [VERIFIED] |
| SearchPatientAdd | 09-patient-management-flow.md §4.1 | [VERIFIED] |
| SearchPatientEdit | 09-patient-management-flow.md §6.1 | [VERIFIED] |
| DayScheduleDetails | 10-calendar-flow.md §5.1 | [VERIFIED] |
| Scheduler | 10-calendar-flow.md §9 | [VERIFIED] |

---

## 2. Entity Relationship Diagram

Shows data relationships between Groups, Patients, and Appointments.

```mermaid
erDiagram
    copia_patient ||--o{ location_patient : "registered at"
    copia_patient ||--o{ group_patient : "belongs to"
    copia_patient ||--o{ patient_options : "has"

    copia_location ||--o{ location_patient : "has"
    copia_location ||--o{ groups : "contains"

    groups ||--|| group_options : "has"
    groups ||--o{ group_patient : "contains"
    groups ||--o{ appointments : "scheduled for"
    groups ||--o{ appointment_skip_days : "skips"

    group_options ||--o| group_scheduling_adjustments : "may have"

    copia_patient {
        bigint patientkey PK "[VERIFIED]"
        string firstName "[VERIFIED]"
        string lastName "[VERIFIED]"
        string id1 "[VERIFIED]"
        tinyint isactive "[VERIFIED]"
    }

    copia_location {
        bigint locationkey PK "[VERIFIED]"
        int ID "[VERIFIED]"
        string name "[VERIFIED]"
        tinyint isactive "[VERIFIED]"
    }

    groups {
        bigint id PK "[VERIFIED]"
        string name "[VERIFIED]"
        string spanish_name "[VERIFIED] nullable"
        string color "[VERIFIED]"
        bigint locationkey FK "[VERIFIED]"
        bigint group_option_id FK "[VERIFIED]"
        tinyint is_active "[VERIFIED]"
        timestamp deactivation_time "[VERIFIED] nullable"
    }

    group_options {
        bigint id PK "[VERIFIED]"
        int appointments_per_time_unit "[VERIFIED]"
        int min_days_between_appointments "[VERIFIED]"
        string time_unit "[VERIFIED]"
        int discard_tests_per_time_unit "[VERIFIED]"
        tinyint is_schedule_appointments_on_empty_days_only "[VERIFIED]"
        tinyint is_schedule_refresh_disabled_on_save "[VERIFIED]"
    }

    group_patient {
        bigint id PK "[VERIFIED]"
        bigint group_id FK "[VERIFIED]"
        bigint patientkey FK "[VERIFIED]"
        tinyint is_active "[VERIFIED]"
        timestamp created_time "[VERIFIED] nullable"
        timestamp deactivation_time "[VERIFIED] nullable"
    }

    location_patient {
        bigint id PK "[VERIFIED]"
        bigint locationkey FK "[VERIFIED]"
        bigint patientkey FK "[VERIFIED]"
        tinyint is_active "[VERIFIED]"
        timestamp created_time "[VERIFIED] nullable"
        timestamp deactivation_time "[VERIFIED] nullable"
    }

    patient_options {
        bigint id PK "[VERIFIED]"
        int access_code UK "[VERIFIED]"
        string phone_number "[VERIFIED] nullable"
        tinyint is_send_text "[VERIFIED]"
        tinyint is_active_randomization "[VERIFIED]"
        bigint patientkey FK "[VERIFIED]"
    }

    appointments {
        bigint id PK "[VERIFIED]"
        date appointment_date "[VERIFIED]"
        bigint group_id FK "[VERIFIED]"
        tinyint is_random "[VERIFIED]"
        tinyint is_active "[VERIFIED]"
        tinyint discard_specimen "[VERIFIED]"
    }

    appointment_skip_days {
        bigint id PK "[VERIFIED]"
        int day_of_week "[VERIFIED]"
        bigint group_id FK "[VERIFIED]"
    }

    group_scheduling_adjustments {
        bigint id PK "[VERIFIED]"
        bigint group_option_id FK "[VERIFIED]"
        string adjustment_type "[VERIFIED]"
        int percentage_chance "[VERIFIED]"
        tinyint is_active "[VERIFIED]"
    }
```

### Tables Shown
| Table | Source Reference | Status |
|-------|-----------------|--------|
| copia.patient | 03-data-models.md §copia.patient | [VERIFIED] |
| copia.location | 03-data-models.md §copia.location | [VERIFIED] |
| groups | 03-data-models.md §groups | [VERIFIED] |
| group_options | 03-data-models.md §group_options | [VERIFIED] |
| group_patient | 03-data-models.md §group_patient | [VERIFIED] |
| location_patient | 03-data-models.md §location_patient | [VERIFIED] |
| patient_options | 03-data-models.md §patient_options | [VERIFIED] |
| appointments | 03-data-models.md §appointments | [VERIFIED] |
| appointment_skip_days | 08-group-management-flow.md §6.1 | [VERIFIED] |
| group_scheduling_adjustments | 08-group-management-flow.md §6.5 | [VERIFIED] |

### Relationships
| Relationship | Source Reference | Status |
|--------------|-----------------|--------|
| patient → location_patient | 09-patient-management-flow.md §9.1 | [VERIFIED] |
| patient → group_patient | 08-group-management-flow.md §6.4 | [VERIFIED] |
| patient → patient_options | 09-patient-management-flow.md §9.3 | [VERIFIED] |
| location → groups | 08-group-management-flow.md §6.2 | [VERIFIED] |
| groups → appointments | 03-data-models.md §appointments | [VERIFIED] |
| groups → group_options | 03-data-models.md §groups | [VERIFIED] |
| group_options → group_scheduling_adjustments | 08-group-management-flow.md §6.5 | [VERIFIED] |

---

## 3. Add Patient to Group Flow

Shows the complete flow of adding a patient to a group.

```mermaid
flowchart TD
    A[User opens Calendar page<br/>GET /livecal2] --> B[CalendarController loads view<br/>CalendarController.php:13-61]
    B --> C[Side Panel renders<br/>side-panel.blade.php]
    C --> D[GroupList component<br/>GroupList.php]

    D --> E{User Action}

    E -->|Click Create Group| F[CreateGroup flyout opens<br/>createGroup JS event]
    E -->|Click existing Group| G[EditGroup flyout opens<br/>editGroup JS event]

    F --> H[User searches for patient<br/>CreateGroup.searchPatient]
    G --> I[User searches for patient<br/>EditGroup patient search]

    H --> J[SearchPatientAdd component<br/>searches COPIA patients]
    I --> K[SearchPatientAdd component<br/>searches COPIA patients]

    J --> L[Patient selected<br/>addTempPatientToGroup]
    K --> M[Patient selected<br/>addPatientToGroup]

    L --> N[Patient added to tempPatients array<br/>CreateGroup.php:245-255]
    M --> O[GroupPatient record created<br/>EditGroup.php:130-147]

    N --> P[User clicks Save Group<br/>CreateGroup.createGroup]
    O --> Q[Audit: Add Patient to Group<br/>EditGroup.php:145]

    P --> R[GroupOption created<br/>CreateGroup.php:131-139]
    R --> S[Group created<br/>CreateGroup.php:145-153]
    S --> T[GroupPatient records created<br/>for each tempPatient]
    T --> U[Audit: Group created<br/>CreateGroup.php:192]

    Q --> V[Emit: patientAddedToGroup<br/>Emit: updateCalendar]
    U --> V

    V --> W[Calendar refreshes<br/>showing new appointments]

    style A fill:#e1f5fe
    style W fill:#c8e6c9
```

### Steps Shown
| Step | Source Reference | Status |
|------|-----------------|--------|
| CalendarController loads view | 10-calendar-flow.md §2.2 | [VERIFIED] |
| Side Panel renders | 08-group-management-flow.md §2.1 | [VERIFIED] |
| CreateGroup flyout opens | 08-group-management-flow.md §4.2 | [VERIFIED] |
| EditGroup flyout opens | 08-group-management-flow.md §5.2 | [VERIFIED] |
| Patient search | 08-group-management-flow.md §4.3 | [VERIFIED] |
| addTempPatientToGroup | 08-group-management-flow.md §4.1 | [VERIFIED] |
| addPatientToGroup | 08-group-management-flow.md §5.4 | [VERIFIED] |
| GroupPatient record created | 08-group-management-flow.md §5.4 | [VERIFIED] |
| Group creation flow | 08-group-management-flow.md §4.2 | [VERIFIED] |
| Audit events | 08-group-management-flow.md §9 | [VERIFIED] |

---

## 4. Add Patient to Location Flow

Shows how patients from COPIA are added to a randomization location.

```mermaid
flowchart TD
    A[User opens Calendar page] --> B[PatientList component renders<br/>PatientList.php]
    B --> C[SearchPatientAdd component<br/>embedded in PatientList]

    C --> D[User enters search term<br/>debounce 400ms]
    D --> E[searchPatients method<br/>SearchPatientAdd.php:26-57]

    E --> F[Query: Find COPIA patients<br/>NOT in location_patient<br/>for this location]
    F --> G[Results displayed<br/>Name, DOB, PID]

    G --> H[User clicks patient row]
    H --> I[emit patientAdded event<br/>SearchPatientAdd.php:22]

    I --> J[PatientAdd.addingPatient<br/>PatientAdd.php:52-59]
    J --> K[PatientAdd flyout opens<br/>loads patient info from COPIA]

    K --> L[User fills form:<br/>- Phone number<br/>- Send text checkbox<br/>- Select group optional]

    L --> M[User clicks Save Patient]
    M --> N[saveNewPatient<br/>PatientAdd.php:145-220]

    N --> O[Get unused access code<br/>PatientService.getUnusedAccessCodes]
    O --> P[Create PatientOption record<br/>access_code, phone, is_send_text]
    P --> Q[Create LocationPatient record<br/>locationkey, patientkey]

    Q --> R{Group selected?}
    R -->|Yes| S[Create GroupPatient record]
    R -->|No| T[Skip group assignment]

    S --> U[Audit: Added Patient to Location<br/>PatientAdd.php]
    T --> U

    U --> V[Emit: updatePatientList<br/>Emit: refreshSearchPatientEdit]

    V --> W[Patient appears in<br/>SearchPatientEdit list]

    style A fill:#e1f5fe
    style W fill:#c8e6c9
```

### Steps Shown
| Step | Source Reference | Status |
|------|-----------------|--------|
| PatientList renders | 09-patient-management-flow.md §3.1 | [VERIFIED] |
| SearchPatientAdd embedded | 09-patient-management-flow.md §2.2 | [VERIFIED] |
| Patient search query | 09-patient-management-flow.md §4.2 | [VERIFIED] |
| patientAdded event | 09-patient-management-flow.md §4.3 | [VERIFIED] |
| PatientAdd.addingPatient | 09-patient-management-flow.md §5.2 | [VERIFIED] |
| saveNewPatient flow | 09-patient-management-flow.md §5.2 | [VERIFIED] |
| Access code generation | 09-patient-management-flow.md §10.2 | [VERIFIED] |
| LocationPatient creation | 09-patient-management-flow.md §9.2 | [VERIFIED] |
| GroupPatient optional | 09-patient-management-flow.md §5.2 | [VERIFIED] |
| Audit events | 09-patient-management-flow.md §12 | [VERIFIED] |

---

## 5. Calendar Day View - Groups with Patients

Shows how groups and patients are displayed on a calendar day.

```mermaid
flowchart TD
    A[User clicks calendar day cell] --> B[dispatch showDayScheduleModal<br/>calendar.blade.php]

    B --> C[DayScheduleDetails.showDayScheduleModal<br/>DayScheduleDetails.php:138-166]

    C --> D[Parse date<br/>set prettyDate]
    D --> E{Day Type?}

    E -->|Past| F[Load groupsWithPatientPastAppointments]
    E -->|Future| G[Load groupsWithPatientFutureAppointments]
    E -->|Closed| H[Show closed day indicator]

    F --> I[Show collected/missed counts<br/>Green check / Red X]
    G --> J[Show scheduled appointments<br/>User icons]

    I --> K[Display patient names<br/>with group color bars]
    J --> K

    K --> L{User Action?}

    L -->|Add Manual Group| M[saveManualGroup<br/>DayScheduleDetails.php:243-292]
    L -->|Remove Group| N[removeGroupFromDay<br/>DayScheduleDetails.php]
    L -->|Close Day| O[Close specific day<br/>DayScheduleDetails.php:349-408]

    M --> P[Create Appointment record<br/>is_random = 0 for manual]
    M --> Q[Sync to Legacy<br/>if syncable]
    M --> R[Audit: Save Manual Group]

    N --> S[Deactivate Appointment<br/>is_active = 0]
    N --> T[Audit: Remove Group from Day]

    O --> U[Create LocationSpecificClosedDate]
    O --> V[Deactivate all appointments<br/>for that day]
    O --> W[Audit: Close Specific Day]

    P --> X[Emit: updateCalendar]
    S --> X
    U --> X

    X --> Y[Calendar refreshes<br/>with updated data]

    style A fill:#e1f5fe
    style Y fill:#c8e6c9
```

### Steps Shown
| Step | Source Reference | Status |
|------|-----------------|--------|
| showDayScheduleModal | 10-calendar-flow.md §5.2 | [VERIFIED] |
| Day type determination | 10-calendar-flow.md §5.2 | [VERIFIED] |
| groupsWithPatientFutureAppointments | 10-calendar-flow.md §5.1 | [VERIFIED] |
| groupsWithPatientPastAppointments | 10-calendar-flow.md §5.1 | [VERIFIED] |
| saveManualGroup | 10-calendar-flow.md §5.5 | [VERIFIED] |
| removeGroupFromDay | 10-calendar-flow.md §5.3 | [VERIFIED] |
| Close specific day | 10-calendar-flow.md §5.4 | [VERIFIED] |
| Audit events | 10-calendar-flow.md §8 | [VERIFIED] |

---

## 6. Event Communication Sequence Diagram

Shows Livewire event flow between Calendar, Groups, and Patient components.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Calendar
    participant GL as GroupList
    participant CG as CreateGroup
    participant EG as EditGroup
    participant PL as PatientList
    participant SPA as SearchPatientAdd
    participant SPE as SearchPatientEdit
    participant PA as PatientAdd
    participant PE as PatientEdit
    participant DSD as DayScheduleDetails

    Note over U,DSD: Group Creation Flow
    U->>GL: Click "Create Group"
    GL->>CG: dispatch(createGroup)
    CG->>CG: showCreateGroupPanel
    U->>SPA: Search patient
    SPA-->>CG: addTempPatientToGroup
    U->>CG: Click Save
    CG->>GL: emit(updateGroupList)
    CG->>C: emit(updateCalendarGroup)
    C-->>U: Calendar refreshes

    Note over U,DSD: Add Patient to Location Flow
    U->>SPA: Search COPIA patient
    SPA-->>PA: emit(patientAdded)
    PA->>PA: addingPatient opens flyout
    U->>PA: Fill form, Save
    PA->>PL: emit(updatePatientList)
    PA->>SPE: emit(refreshSearchPatientEdit)
    SPE-->>U: Patient in edit list

    Note over U,DSD: Edit Patient / Add to Group
    U->>SPE: Click patient row
    SPE->>PE: emit(patientEdit)
    SPE->>C: emit(showPatientCalendarSchedule)
    C-->>U: Highlight patient appointments
    U->>PE: Select group, Save
    PE->>C: emit(hidePatientCalendarSchedule)
    PE->>SPE: emit(refreshSearchPatientEdit)

    Note over U,DSD: Calendar Day Actions
    U->>C: Click day cell
    C->>DSD: dispatch(showDayScheduleModal)
    DSD-->>U: Show day details
    U->>DSD: Add manual group
    DSD->>C: emit(updateCalendar)
    C-->>U: Calendar refreshes
```

### Events Shown
| Event | Source Reference | Status |
|-------|-----------------|--------|
| createGroup | 08-group-management-flow.md §7.1 | [VERIFIED] |
| showCreateGroupPanel | 08-group-management-flow.md §4.1 | [VERIFIED] |
| addTempPatientToGroup | 08-group-management-flow.md §4.1 | [VERIFIED] |
| updateGroupList | 08-group-management-flow.md §7.2 | [VERIFIED] |
| updateCalendarGroup | 08-group-management-flow.md §7.2 | [VERIFIED] |
| patientAdded | 09-patient-management-flow.md §11.1 | [VERIFIED] |
| updatePatientList | 09-patient-management-flow.md §11.1 | [VERIFIED] |
| refreshSearchPatientEdit | 09-patient-management-flow.md §11.1 | [VERIFIED] |
| patientEdit | 09-patient-management-flow.md §11.1 | [VERIFIED] |
| showPatientCalendarSchedule | 10-calendar-flow.md §4.5 | [VERIFIED] |
| hidePatientCalendarSchedule | 10-calendar-flow.md §7.2 | [VERIFIED] |
| showDayScheduleModal | 10-calendar-flow.md §7.1 | [VERIFIED] |
| updateCalendar | 10-calendar-flow.md §7.1 | [VERIFIED] |

---

## 7. Delete Group Flow

Shows what happens when a group is deleted.

```mermaid
flowchart TD
    A[User clicks delete icon<br/>on group row] --> B[confirmDeleteGroup<br/>GroupList.php:65-68]

    B --> C[Show confirmation modal<br/>showGroupDeleteConfirmationModal = true]

    C --> D{User confirms?}
    D -->|Cancel| E[Close modal]
    D -->|Confirm| F[deleteGroup<br/>GroupList.php:70-108]

    F --> G[Soft-delete GroupPatients<br/>is_active = 0<br/>deactivation_time = now]

    G --> H[Soft-delete Group<br/>is_active = 0<br/>deactivation_time = now]

    H --> I[Soft-delete future Appointments<br/>WHERE appointment_date > today<br/>is_active = 0]

    I --> J{Location syncable?}
    J -->|Yes, Patient-based| K[syncPatientBasedCalendar<br/>LegacySyncService]
    J -->|Yes, Color-based| L[syncColorBasedCalendar<br/>LegacySyncService]
    J -->|No| M[Skip legacy sync]

    K --> N[Audit: Synced Group to Legacy]
    L --> N
    M --> O[Emit: updateCalendar]
    N --> O

    O --> P[Emit: updateGroupList]
    P --> Q[Components refresh<br/>Group removed from list<br/>Appointments removed from calendar]

    style A fill:#ffcdd2
    style Q fill:#c8e6c9
```

### Steps Shown
| Step | Source Reference | Status |
|------|-----------------|--------|
| confirmDeleteGroup | 08-group-management-flow.md §3.4 | [VERIFIED] |
| Confirmation modal | 08-group-management-flow.md §3.3 | [VERIFIED] |
| deleteGroup method | 08-group-management-flow.md §3.4 | [VERIFIED] |
| Soft-delete GroupPatients | 08-group-management-flow.md §3.4 | [VERIFIED] |
| Soft-delete Group | 08-group-management-flow.md §3.4 | [VERIFIED] |
| Soft-delete future Appointments | 08-group-management-flow.md §3.4 | [VERIFIED] |
| Legacy sync | 08-group-management-flow.md §8.2 | [VERIFIED] |
| Audit events | 08-group-management-flow.md §9 | [VERIFIED] |

---

## 8. Patient Calendar Schedule View

Shows how patient appointments are highlighted on the calendar.

```mermaid
flowchart LR
    subgraph "SearchPatientEdit"
        A[User clicks patient row]
    end

    subgraph "Calendar Component"
        B[showPatientCalendarSchedule<br/>Calendar.php:84-98]
        C[Set currentPatientKey]
        D[isPatientEditPanelVisible = true]
        E[Load patientAppointments<br/>getPatientAppointments]
    end

    subgraph "Calendar View"
        F[Calendar grid renders<br/>with patient overlay]
        G[Past dates: Green check<br/>= collected with accession_no]
        H[Past dates: Red X<br/>= missed without accession_no]
        I[Future dates: User icon<br/>= scheduled]
    end

    subgraph "PatientEdit"
        J[User clicks Save or Close]
        K[emit hidePatientCalendarSchedule]
    end

    A -->|emit showPatientCalendarSchedule| B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I

    J --> K
    K -->|Calendar listens| L[isPatientEditPanelVisible = false]
    L --> M[Calendar returns to normal view]
```

### Steps Shown
| Step | Source Reference | Status |
|------|-----------------|--------|
| showPatientCalendarSchedule | 10-calendar-flow.md §4.5 | [VERIFIED] |
| currentPatientKey set | 10-calendar-flow.md §4.5 | [VERIFIED] |
| isPatientEditPanelVisible | 10-calendar-flow.md §3.1 | [VERIFIED] |
| getPatientAppointments | 10-calendar-flow.md §4.5 | [VERIFIED] |
| Green check (collected) | 10-calendar-flow.md §4.5 | [VERIFIED] |
| Red X (missed) | 10-calendar-flow.md §4.5 | [VERIFIED] |
| User icon (future) | 10-calendar-flow.md §4.5 | [VERIFIED] |
| hidePatientCalendarSchedule | 10-calendar-flow.md §7.2 | [VERIFIED] |

---

## Gaps Represented

Items that were [NOT_FOUND] in source documentation:

| Item | Source Note | Why Missing |
|------|-------------|-------------|
| Composite unique constraint on group_patient | 03-data-models.md | Same patient could be added to same group multiple times |
| FK constraints on audit_trails | 03-data-models.md | No foreign key constraints on locationkey, patientkey, or group_id |
| Composite unique on location_patient | 03-data-models.md §Missing Constraints | Duplicate location memberships possible |

---

*Diagrams generated following anti-hallucination methodology. All elements trace to verified source documentation.*
