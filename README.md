# Dental-Booking-System
Improving Access to Dental Care in Singapore

# National Dental Booking System (NDBS)
### Improving Access to Public Sector Dental Care in Singapore

| | |
|---|---|
| **Version** | 1.0 — Concept Stage |
| **Date** | 23 February 2026 |
| **Author** | Ann Hui Ching |

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Objectives & Success Metrics](#3-objectives--success-metrics)
4. [Project Scope & Phasing](#4-project-scope--phasing)
5. [User Perspectives](#5-user-perspectives)
6. [Functional Requirements](#6-functional-requirements)
7. [Technical Architecture Overview](#7-technical-architecture-overview)
8. [Stakeholder Map](#8-stakeholder-map)
9. [Risks & Mitigations](#9-risks--mitigations)
10. [Assumptions & Out of Scope](#10-assumptions--out-of-scope)

---

## 1. Executive Summary

According to the National Oral Health Survey 2019, 90% of Singaporeans suffered some form of gum disease, and 57% suffer from moderate to severe periodontitis — a condition that can worsen cardiovascular diseases and diabetes. Yet only 50% of Singaporeans visit a dentist at least once a year, and only 60% of those for preventive purposes. 80% of respondents seek care in private clinics. Singapore's public sector dental care is structurally underutilised.

Despite a network of polyclinics across healthcare clusters, patients face significant friction when trying to access dental appointments. HealthHub frequently displays no available slots, and the default fallback is calling individual polyclinics at specific times. Cost-related concerns (38.5%) and lack of time (15.2%) were cited as the main causes for lack of regular dental treatment.

These barriers disproportionately disadvantage lower-income Singaporeans, with higher rates of untreated dental caries among those aged over 60, of Malay ethnicity, and living in 1–2 room public housing.

In the move towards Healthier SG, this document proposes a **National Dental Booking System (NDBS)**: a unified, real-time appointment platform that integrates with HealthHub and the scheduling backends of all three clusters. The goal is to reduce the barrier of entry for all Singaporeans to access dental care, with a particular focus on equity and prevention.

> **Primary Outcome:** Increase the number of Singaporeans who regularly access public dental care by removing booking friction, improving slot visibility, and enabling intelligent scheduling, with a focus on socially vulnerable groups.

---

## 2. Problem Statement

### 2.1 Current Patient Journey

Today, a patient seeking a dental appointment at a polyclinic must:

- Navigate to HealthHub and search for dental slots, often finding none displayed.
- Call the polyclinic directly, often at a narrow time window (e.g. 8am sharp at the start of the month, varying by polyclinic) when slots are released.
- If unsuccessful, repeat the process for other polyclinics, without any cross-cluster visibility.
- Drop out of the process entirely — a likely outcome for vulnerable patients with limited time or digital access.

### 2.2 Root Causes

| Root Cause | Description |
|---|---|
| Stale slot data | HealthHub does not reflect real-time availability from polyclinic scheduling systems, leading to a persistent "no slots available" display. |
| Siloed systems | Each of the three clusters maintains its own booking backend, with no unified view for patients or coordinators. |
| Phone dependency | Reliance on telephone booking creates inequitable access — disadvantaging those who cannot call at exact release times. |
| No intelligent scheduling | Patients cannot book dental care alongside other preventive health visits, or in coordination with family members. |

### 2.3 Why This Matters: The Clinical Case

Oral health is not cosmetic — it is a determinant of systemic health. Untreated dental disease is linked to:

- **Cardiovascular disease**, including infective endocarditis, a life-threatening condition preventable with timely dental care.
- **Poorly controlled diabetes**, compounded by chronic periodontal infection.
- **Nutritional deficiency and reduced quality of life** in elderly patients.

Reducing booking friction is therefore not merely a quality-of-life improvement — it is a public health intervention with measurable downstream impact on hospitalisation and morbidity.

---

## 3. Objectives & Success Metrics

### 3.1 Strategic Objectives

- Increase the proportion of Singaporeans who have ever accessed public dental care.
- Increase regularity of dental attendance, particularly for preventive care.
- Improve equity of access for lower-income and digitally vulnerable populations.
- Reduce administrative burden on polyclinic frontline staff from phone booking.

### 3.2 Key Performance Indicators

Metrics should be established at baseline before launch and tracked quarterly.

| Metric | Definition | Target |
|---|---|---|
| Booking conversion rate | % of users who begin the booking flow and successfully secure an appointment | > 70% |
| Slot utilisation rate | % of available dental slots that are booked vs. left unfilled | Baseline to establish |
| Dropout rate | % of patients who do not return for a follow-up within 12 months | Reduce by 20% |
| Phone call volume | Number of inbound booking calls to polyclinics per month | Reduce by 50% |
| Equity index | Booking rate segmented by income group (via CHAS status) | Gap to narrow by 30% |
| New patient rate | % of bookings from patients with no prior dental encounter | Track annually |

---

## 4. Project Scope & Phasing

**Phase 1 — SingHealth Polyclinics**
Web-based booking portal; telephone option retained; basic appointment reminders via SMS/email. Scoped to SingHealth's polyclinic network to demonstrate value, validate technical integrations, and refine UX before scaling nationally.

**Phase 2 — HealthHub Accuracy Uplift**
Work with Synapxe to ensure HealthHub reflects real-time slot data from the SingHealth integration, establishing data standards for other clusters to adopt.

**Phase 3 — National Expansion**
Extend the platform to NHG and NUHS polyclinics, creating a single national view of public dental availability. Requires cross-cluster governance alignment and MOH-level coordination.

**Phase 4 — Intelligent Scheduling & Equity Features**
Introduce AI-assisted features including:
- Same-day bundling of dental with other preventive care (e.g. vaccinations, health screenings)
- Frequency suggestions based on EHR notes
- Family appointment grouping for HealthHub-registered household members
- Automatic proximity-based recommendations
- Automated opt-in notifications for cancellations

**Phase 5 — CHAS Clinic Expansion**
Explore expansion to CHAS-registered private dental clinics to expand capacity and introduce price transparency.

---

## 5. User Perspectives

### 5.1 Primary Users: Patients

- As a patient, I want to see all available dental slots across polyclinics near me, so I can choose the most convenient time without calling.
- As a lower-income patient, I want to understand which polyclinics accept my CHAS subsidy, so I can book without financial uncertainty.
- As a parent, I want to book dental appointments for myself and my child at the same clinic on the same day, so I do not need to make two separate trips.
- As a working adult, I want to book a dental appointment on the same day as my annual health screening, so I can minimise time off work.

### 5.2 Secondary Users: Polyclinic Staff

- As a clinic coordinator, I want appointment bookings to flow directly into our scheduling system, so I do not have to manually enter phone bookings.
- As a dental therapist, I want to see my confirmed schedule in real time, so I can plan my sessions effectively.

---

## 6. Functional Requirements

### 6.1 Core Features

| Feature | Requirement |
|---|---|
| Real-time slot display | The platform must display live dental appointment availability from the SingHealth polyclinic scheduling backend. Data must refresh no less than every 5 minutes. |
| Search & filter | Users can filter by polyclinic name, proximity (postcode or MRT), date range, and CHAS acceptance. |
| Appointment booking | Authenticated patients can select and confirm a slot. Booking should complete in fewer than 3 steps after authentication. |
| SingPass login | Authentication must use SingPass/MyInfo to pre-fill patient details and confirm identity. |
| Confirmation & reminders | Patients receive a booking confirmation via SMS and/or email. An automated reminder is sent 48 hours before the appointment. |
| Cancellation & rescheduling | Patients can cancel or reschedule up to 24 hours before their appointment, with the freed slot returning to the live pool immediately. |
| Telephone fallback | The telephone booking option is retained for patients unable or unwilling to use the digital platform. |

### 6.2 Phase 4 AI Features (Future)

- **Bundled scheduling:** Suggest available dates where dental and other preventive care visits (e.g. vaccinations) can be combined at the same facility.
- **Family booking:** Allow a HealthHub account holder to book for registered family members, with linked appointments at the same clinic and time block.
- **Proximity recommendation:** Surface clinics within a configurable radius (initially 5km) with the earliest availability.

---

## 7. Technical Architecture Overview

> This section provides a working-level overview for developer scoping. Detailed technical specifications should be developed in collaboration with GovTech and Synapxe.

### 7.1 Integration Architecture

| Component | Description |
|---|---|
| Polyclinic scheduling systems | Each polyclinic runs a clinic management system (e.g. iHIS — Integrated Health Information Systems managed by Synapxe). These hold the ground truth for slot availability. |
| Integration middleware | A RESTful API layer (or HL7 FHIR-based interface, consistent with MOH health data standards) will expose slot data in a standardised format. GovTech is the likely partner. |
| NDBS platform | A web application (mobile-responsive) that queries the middleware for slot data, handles user authentication via SingPass, and writes confirmed bookings back to the source system. |
| HealthHub sync | The same middleware can feed slot data to HealthHub, resolving the current stale-data problem. Requires a data-sharing agreement with the Synapxe HealthHub team. |

### 7.2 Key Technical Considerations

- **Data governance:** Patient data handling must comply with PDPA and MOH data classification guidelines. Synapxe approval is required before any patient-identifiable data flows through the integration layer.
- **Authentication:** SingPass integration via the NDI (National Digital Identity) platform is standard for government-facing digital services.
- **Hosting:** The platform should be hosted on Government Commercial Cloud (GCC) or equivalent, consistent with government ICT standards.
- **API compatibility:** Compatibility with iHIS APIs must be confirmed with Synapxe before development begins. Fallback options (e.g. file-based batch sync) should be scoped in case real-time APIs are unavailable in Phase 1.
- **Scalability:** The platform must handle concurrent load from multiple users, particularly during high-demand periods (e.g. Monday mornings, post-public holidays).

> **Note for developers:** The first step before any development work begins should be a technical discovery session with Synapxe to understand the iHIS API landscape, data formats, and integration constraints. This will determine whether real-time sync is feasible in Phase 1 or whether a polling/batch approach is needed as an interim solution.

---

## 8. Stakeholder Map

| Stakeholder | Role | Involvement |
|---|---|---|
| SingHealth Polyclinics | Clinical owner; defines slot logic, cancellation policy, subsidy rules | Lead |
| National Dental Centre Singapore | SingHealth level partnership | Collaborator |
| GovTech | Middleware development; platform hosting; SingPass integration | Build partner |
| Synapxe | iHIS API access; HealthHub data feed; patient data governance | Enabler / Approver |
| MOH / HPB | Policy alignment; national expansion; data on dental utilisation | Advisor / Future partner |
| NHG / NUHS Dental | Expansion scope in Phase 3 | Future stakeholder |
| Polyclinic Admin | Operational impact; staff training; telephone transition planning | Impacted party |

---

## 9. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| iHIS API not available | HealthHub stale data cannot be resolved; booking write-back fails | Engage Synapxe in discovery phase; scope batch sync fallback |
| Low patient adoption | Digital booking fails to replace phone calls; staff burden unchanged | UX testing with target users; CHAS patient outreach; retain phone option |
| Cross-cluster governance | NHG/NUHS unwilling to share slot data for Phase 3 | Build credibility with Phase 1 results; engage MOH as convenor |
| Data privacy concerns | Patient reluctance to use SingPass-authenticated system | Minimise data collected; clear privacy notice; PDPA compliance |
| Slot gaming / no-shows | Increased online booking may increase no-show rate | Automated reminders; cancellation window policy; waitlist feature |

---

## 10. Assumptions & Out of Scope

### Assumptions

- SingHealth leadership will sponsor the project and facilitate Synapxe engagement.
- GovTech can be engaged as the development partner, consistent with their mandate for public sector digital services.
- iHIS has some form of API or data export capability that can be leveraged for slot data.
- SingPass authentication is acceptable to the target patient population.

### Out of Scope for This Document

- Integration with private dental clinics (deferred to Phase 5)
- Changes to dental subsidies, fee structures, or CHAS coverage
- Clinical record access or integration with patient medical history
- Mobile application development (web-responsive is sufficient for Phase 1)

