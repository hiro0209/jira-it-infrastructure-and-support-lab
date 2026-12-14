# 05 — Triage & Prioritisation

## Objective

Practice analysing incoming IT support requests, classifying tickets, assessing business impact and urgency, and assigning appropriate priorities.

This exercise uses eight practice tickets created through the Jira Service Management (JSM) customer portal.

## 1. Ticket Overview

The eight tickets represent common IT service desk scenarios: connectivity problems, equipment requests, authentication failures, security concerns, and software requests.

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

## 2. Detailed Ticket Scenarios

### ISDL-1 — Unable to connect to Wi-Fi

**Category:** Incident

**Reported issue:**

The user reported being unable to connect to the Wi-Fi network and requested assistance with troubleshooting the connection.

**Description submitted:**

> I am unable to connect to the Wi-Fi network. I would like assistance troubleshooting the connection.

**Triage considerations:**

- Confirm whether the issue affects only this device or multiple users.
- Establish whether the device can detect the wireless network.
- Check whether the problem is related to wireless connectivity, authentication, or IP configuration.
- Determine whether an alternative connection is available.

**Impact:** Moderate  
**Urgency:** Medium  
**Priority:** Medium

The issue was assessed as a limited connectivity problem requiring investigation, rather than an organisation-wide outage.

### ISDL-2 — Request for a new monitor

**Category:** Service Request

**Reported issue:**

The user requested a larger monitor because the current display was too small for daily work.

**Description submitted:**

> My current monitor is too small for my daily work. I need a larger display to work more efficiently.

**Triage considerations:**

- Confirm the business need and intended use.
- Check available hardware and procurement procedures.
- Confirm compatibility with the user's computer and workspace.
- This is a request for new equipment, not a failure of an existing IT service.

**Impact:** Minor  
**Urgency:** Low  
**Priority:** Lowest

The request does not describe an interruption to an existing service. It can normally follow the standard hardware request and approval process.

### ISDL-3 — Company-wide network outage

**Category:** Incident

**Reported issue:**

All employees are unable to access the company network. Multiple departments are affected, and business operations are disrupted.

**Description submitted:**

> All employees are unable to access the company network. Multiple departments are affected, and business operations are disrupted.

**Triage considerations:**

- Treat this as a major service disruption.
- Confirm the scope and whether wired and wireless connections are both affected.
- Check for a common network or infrastructure failure.
- Coordinate urgent investigation with the appropriate network support team.
- Provide updates to affected users through the incident communication process.

**Impact:** Extensive / Widespread  
**Urgency:** Critical  
**Priority:** Highest

The reported organisation-wide outage has a substantial business impact and requires immediate attention.

### ISDL-4 — Unable to log in to company account

**Category:** Incident

**Reported issue:**

An employee cannot log in to their company account despite making several attempts. The employee needs account access to continue daily work.

**Description submitted:**

> I am unable to log in to my company account. I have tried several times, but the login attempt keeps failing. I need access to continue my daily work.

**Triage considerations:**

- Confirm the exact error message and affected account.
- Check whether the issue affects one application or multiple services.
- Investigate possible account lockout, password problems, or authentication failures.
- Check authentication logs and account status using authorised procedures.
- Confirm whether an approved alternative access method is available.

**Impact:** Minor  
**Urgency:** High  
**Priority:** High

The exercise assumes that one employee is affected and cannot use an alternative access method. Although the scope is limited, the user is blocked from essential work, so prompt investigation is required.

### ISDL-5 — Office printer is not working

**Category:** Incident

**Reported issue:**

The printer in the user's department cannot print documents. Several employees are affected and cannot print documents required for their daily tasks.

**Description submitted:**

> The printer in our department is unable to print documents. Several employees are affected and cannot print documents required for their daily tasks.

**Triage considerations:**

- Confirm whether the problem affects all users or only one workstation.
- Check printer power, status, connectivity, and error messages.
- Determine whether print jobs are stuck in the queue.
- Check whether an alternative printer is available.
- Consider the operational impact on the affected department.

**Impact:** Significant / Large  
**Urgency:** Medium  
**Priority:** Medium

Several employees are affected, but the reported issue is limited to one department. The exercise assumes that the problem does not stop all business operations.

### ISDL-6 — Request for administrator access

**Category:** Service Request

**Reported issue:**

The user requested administrator permissions to install and configure software needed for work.

**Description submitted:**

> I need administrator access to install and configure software required for my work. Please review my request and confirm whether the required permissions can be granted.

**Business justification submitted:**

> The requested access is required to perform specific software installation and configuration tasks. I agree to use the permissions only for approved business purposes.

**Triage considerations:**

- Identify the specific software and tasks requiring elevated permissions.
- Verify the business justification and obtain the required approval.
- Consider whether a standard user installation or managed software deployment can meet the need.
- Apply the Principle of Least Privilege: grant only the minimum permissions required, for the appropriate duration.
- Do not grant administrator access solely because it was requested.

**Impact:** Minor  
**Urgency:** Low  
**Priority:** Lowest

This is an access request that requires review and authorisation. It is not automatically an incident or a reason to grant permanent administrator privileges.

### ISDL-7 — Suspicious email received

**Category:** Security Incident

**Reported issue:**

The user received a suspicious email asking them to verify their company account through an unfamiliar link. The user had not clicked the link or submitted any information.

**Description submitted:**

> I received a suspicious email asking me to verify my company account through an unfamiliar link. I have not clicked the link or provided any information. Please investigate whether this email is malicious.

**Triage considerations:**

- Advise the user not to click the link, reply, or provide credentials.
- Preserve the email and relevant details according to the organisation's reporting procedure.
- Determine whether other employees received the same message.
- Check the sender, links, and message indicators using approved security tools.
- Escalate to the security team according to the organisation's security incident process.
- Do not assume that no compromise occurred until the scope has been checked.

**Impact:** Minor (initial exercise assumption)  
**Urgency:** High  
**Priority:** High

The exercise assumes one recipient and no interaction with the link. However, a suspicious message may target other users, so it still requires prompt security assessment. The actual impact and priority may change as more evidence becomes available.

### ISDL-8 — Request to install business software

**Category:** Service Request

**Reported issue:**

The user requested installation of a software application on their work computer to complete daily tasks.

**Description submitted:**

> I need a specific software application installed on my work computer to complete my daily tasks. Please review the request and confirm whether the software can be installed.

**Triage considerations:**

- Confirm the software name, version, and business purpose.
- Check whether the software is approved by the organisation.
- Review licensing, security, and compatibility requirements.
- Follow the standard software approval and deployment process.
- Do not install unapproved software without authorisation.

**Impact:** Minor  
**Urgency:** Low  
**Priority:** Lowest

This is a standard software request. It should follow the organisation's approval and deployment process rather than being treated as an incident.

## 3. Ticket Classification

Each ticket was classified according to the nature of the request.

- **Incident:** An unplanned interruption or reduction in the quality of an IT service.
- **Service Request:** A request for a standard service, equipment, software, or access.
- **Security Incident:** A suspected or confirmed event that may affect information security. In practice, this is generally handled as a specialised type of incident.

**Result: 8/8 (100%)**

All eight tickets were classified correctly in the exercise.

## 4. Impact Assessment

Impact measures how widely a problem affects users or business operations.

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

**Result: 6/8 (75%)**

## 5. Urgency Assessment

Urgency measures how quickly an issue needs to be addressed, considering factors such as work disruption, available workarounds, and potential risk.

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

**Result: 5/8 (62.5%)**

## 6. Priority Assessment

Priority was determined by combining Impact and Urgency using the practice matrix below.

| Impact  Urgency | Critical | High | Medium | Low |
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

**Result: 7/8 (87.5%)**

Note: This matrix is a learning model. Actual organisations may use different priority matrices, service-level agreements (SLAs), and security-specific escalation rules. Priority should be reassessed when new information changes the known impact or urgency.

## 7. Jira Priority Updates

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

## 8. Final Triage Summary

| Ticket | Category | Impact | Urgency | Priority |
|---|---|---|---|---|
| ISDL-1 | Incident | Moderate | Medium | Medium |
| ISDL-2 | Service Request | Minor | Low | Lowest |
| ISDL-3 | Incident | Extensive | Critical | Highest |
| ISDL-4 | Incident | Minor | High | High |
| ISDL-5 | Incident | Significant | Medium | Medium |
| ISDL-6 | Service Request | Minor | Low | Lowest |
| ISDL-7 | Security Incident | Minor* | High | High |

*For ISDL-7, Minor is the initial exercise assumption only. The actual impact must be confirmed by checking whether other users received the email or whether any account or system was compromised.*

| Ticket | Category | Impact | Urgency | Priority |
|---|---|---|---|---|
| ISDL-8 | Service Request | Minor | Low | Lowest |

## 9. Skills Demonstrated

Through this exercise, I practised the following Help Desk skills:

1. **Ticket Classification** — Identifying incidents, service requests, and security-related incidents.
2. **Impact Assessment** — Evaluating how widely an issue affects users and business operations.
3. **Urgency Assessment** — Determining how quickly an issue requires attention.
4. **Priority Assessment** — Combining impact and urgency to determine an appropriate priority.
5. **Business Impact Analysis** — Considering the operational consequences of IT disruptions.
6. **Security Risk Awareness** — Recognising suspicious emails as potential security threats and understanding the need to assess their scope.
7. **Access Control Awareness** — Reviewing administrator access requests using business justification and the Principle of Least Privilege.
8. **Jira Service Management** — Updating and verifying ticket priorities.

## 10. Screenshots

### Priority Update

Evidence of updating a ticket's priority in Jira Service Management.

![ISDL-2 Priority Update](screenshots/05-priority-update.png)

## Conclusion

This exercise provided practical experience in ticket triage and prioritisation using Jira Service Management.

I created eight practice tickets, reviewed their reported symptoms and business context, classified each request, assessed impact and urgency, calculated priorities using a practice matrix, and updated the corresponding Priority fields in Jira.

The exercise demonstrates how a service desk analyst uses the information available at intake to make an initial prioritisation decision. These decisions should be reviewed when investigation provides new evidence.
