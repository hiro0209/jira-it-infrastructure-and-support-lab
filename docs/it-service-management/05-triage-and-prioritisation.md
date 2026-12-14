# Jira Service Management – Triage & Prioritisation

## Objective

Practice analysing incoming IT support requests, classifying tickets, assessing business impact and urgency, and assigning appropriate priorities.

This exercise uses eight practice tickets in Jira Service Management (JSM).

## 1. Ticket Overview

Eight practice tickets were created through the customer portal.

| Ticket | Summary | Category |
|---|---|---|
| ISDL-1 | Unable to connect to Wi-Fi | Incident |
| ISDL-2 | Request for a new monitor | Service Request |
| ISDL-3 | Company-wide network outage | Incident |
| ISDL-4 | Unable to log in to company account | Incident |
| ISDL-5 | Office printer is not working | Incident |
| ISDL-6 | Request for administrator access | Service Request |
| ISDL-7 | Suspicious email received | Security Incident |
| ISDL-8 | Request to install business software | Service Request |

**Classification note:** A Security Incident is generally a specialised type of incident. It was separated in this exercise to practise identifying security-related risks.

<img width="2542" height="1348" alt="image" src="https://github.com/user-attachments/assets/e6096546-c4fd-40d8-bc94-5337144206bd" />


## 2. Ticket Classification

Each ticket was classified according to the nature of the request.

- Incident: An unexpected interruption or degradation of an IT service.
- Service Request: A request for a standard IT service, access, or equipment.
- Security Incident: A suspected or confirmed event that may affect information security.

<img width="1051" height="555" alt="image" src="https://github.com/user-attachments/assets/b6ae3612-0a65-4267-b39d-288493e1e2f1" />

<img width="1052" height="554" alt="image" src="https://github.com/user-attachments/assets/c4466827-224e-4bfd-becc-85e2a6aa61b8" />

<img width="376" height="367" alt="image" src="https://github.com/user-attachments/assets/3470ed0d-abe0-4647-815d-0ad7cf95d873" />


## 3. Impact Assessment

Impact measures how widely a problem affects users or business operations.

The following four levels were used:

| Impact Level | Meaning |
|---|---|
| Extensive / Widespread | Affects the entire organisation or multiple departments |
| Significant / Large | Affects a department or a substantial number of users |
| Moderate / Limited | Affects a limited group of users or a specific service |
| Minor / Localized | Affects one user or a small, isolated area |

**Assessment results:**

| Ticket | Impact |
|---|---|
| ISDL-1 | Moderate |
| ISDL-2 | Minor |
| ISDL-3 | Extensive |
| ISDL-4 | Minor |
| ISDL-5 | Significant |
| ISDL-6 | Minor |
| ISDL-7 | Minor |
| ISDL-8 | Minor |

## 4. Urgency Assessment

Urgency measures how quickly an issue needs to be addressed.

| Urgency Level | Meaning |
|---|---|
| Critical | Immediate response required |
| High | Requires prompt attention |
| Medium | Should be addressed within a reasonable timeframe |
| Low | Can be handled with lower priority |

**Assessment results:**

| Ticket | Urgency |
|---|---|
| ISDL-1 | Medium |
| ISDL-2 | Low |
| ISDL-3 | Critical |
| ISDL-4 | High |
| ISDL-5 | Medium |
| ISDL-6 | Low |
| ISDL-7 | High |
| ISDL-8 | Low |

## 5. Priority Assessment

Priority was determined by combining Impact and Urgency using the practice matrix below.

| Impact \ Urgency | Critical | High | Medium | Low |
|---|---|---|---|---|
| Extensive | Highest | Highest | High | Medium |
| Significant | Highest | High | Medium | Low |
| Moderate | High | Medium | Medium | Low |
| Minor | Medium | Low | Low | Lowest |

**Final priority assessment:**

| Ticket | Impact | Urgency | Priority |
|---|---|---|---|
| ISDL-1 | Moderate | Medium | Medium |
| ISDL-2 | Minor | Low | Lowest |
| ISDL-3 | Extensive | Critical | Highest |
| ISDL-4 | Minor | High | High |
| ISDL-5 | Significant | Medium | Medium |
| ISDL-6 | Minor | Low | Lowest |
| ISDL-7 | Minor | High | High |
| ISDL-8 | Minor | Low | Lowest |

Note: This matrix is a learning model. Actual organisations may use different priority matrices, SLAs, and security escalation rules.

## 6. Jira Priority Updates

After completing the assessment, the Priority field was updated in Jira Service Management.

| Ticket | Initial Priority | Final Priority |
|---|---|---|
| ISDL-1 | Medium | Medium |
| ISDL-2 | Medium | Lowest |
| ISDL-3 | Medium | Highest |
| ISDL-4 | Medium | High |
| ISDL-5 | Medium | Medium |
| ISDL-6 | Medium | Lowest |
| ISDL-7 | Medium | High |
| ISDL-8 | Medium | Lowest |

All eight tickets were checked after the updates.

Six tickets required a priority change. ISDL-1 and ISDL-5 remained at Medium.

## 7. Final Triage Summary

| Ticket | Category | Impact | Urgency | Priority |
|---|---|---|---|---|
| ISDL-1 | Incident | Moderate | Medium | Medium |
| ISDL-2 | Service Request | Minor | Low | Lowest |
| ISDL-3 | Incident | Extensive | Critical | Highest |
| ISDL-4 | Incident | Minor | High | High |
| ISDL-5 | Incident | Significant | Medium | Medium |
| ISDL-6 | Service Request | Minor | Low | Lowest |
| ISDL-7 | Security Incident | Minor | High | High |
| ISDL-8 | Service Request | Minor | Low | Lowest |

## 8. Skills Demonstrated

Through this exercise, I practised the following Help Desk skills:

1. **Ticket Classification** — Identifying incidents, service requests, and security-related incidents.
2. **Impact Assessment** — Evaluating how widely an issue affects users and business operations.
3. **Urgency Assessment** — Determining how quickly an issue requires attention.
4. **Priority Assessment** — Combining impact and urgency to determine an appropriate priority.
5. **Business Impact Analysis** — Considering the operational consequences of IT disruptions.
6. **Security Risk Awareness** — Recognising suspicious emails as potential security threats.
7. **Jira Service Management** — Updating and verifying ticket priorities.

## Conclusion

This exercise provided practical experience in ticket triage and prioritisation using Jira Service Management.

I created eight practice tickets, classified them, assessed their impact and urgency, calculated priorities using a practice matrix, and updated the corresponding Priority fields in Jira.

These skills are essential for handling incoming support requests and ensuring that critical business issues receive appropriate attention.
