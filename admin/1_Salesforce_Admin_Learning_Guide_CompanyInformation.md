# Salesforce Certified Platform Administrator — Guided Learning Guide

**Source syllabus:** Screenshot supplied in this conversation  
**Prepared:** 8 December 2026  
**Learning objective:** Build practical, enterprise-ready Salesforce administration capability while preparing for the Salesforce Certified Platform Administrator exam.

---

## 1. How to use this guide

This is a guided course, not a chapter to skim from beginning to end. Follow the syllabus order and study one subtopic at a time. The first complete lesson in this file is **Company Information**. Later subtopics are listed in the roadmap but are intentionally not taught yet; we will reach them only after you complete the current lesson and its assessment.

For every subtopic, the training sequence is:

1. **Beginner:** understand the purpose, vocabulary, and basic behaviour.
2. **Intermediate:** configure the feature and understand its options and dependencies.
3. **Advanced:** investigate edge cases, failure modes, and interactions with other Salesforce features.
4. **Expert:** make supportable enterprise design decisions, including governance, deployment, data quality, and integration impacts.
5. **Certification and interview:** distinguish similar features and solve scenario-based problems.

Do not treat a completed explanation as proof of mastery. A subtopic is complete only after you have performed the practical exercise, answered the assessment, and reviewed any gaps.

### Teaching rules for this course

- Explain a new term before relying on it.
- Explain what a feature does, why it exists, how it behaves, when to use it, and when not to use it.
- Use a Developer Edition org or Trailhead Playground for experiments. Do not experiment in a production org.
- Do not skip assessment questions or reveal their answers before an attempt.
- Distinguish **exam knowledge** from **recommended enterprise practice**.
- Check current Salesforce Help and release information when product behaviour may have changed.
- If a requested topic depends on a prerequisite, teach the prerequisite first.
- Do not move to the next syllabus subtopic until the current one has reached the agreed pass standard.

---

## 2. Source syllabus: exact topics visible in the screenshot

The screenshot shows the following hierarchy and order:

```text
Salesforce Certified Platform Administrator (Admin) — Official Exam Syllabus
└── Configuration and Setup — 15%
    └── Company Settings
        ├── Company Information
        ├── Fiscal Year Settings
        ├── Business Hours
        ├── Currency Management
        └── Company Default Settings
```

### Scope and source limitations

- The visible exam-section weighting is **Configuration and Setup — 15%**.
- The screenshot visibly lists **Company Settings** and five child topics, shown above.
- The image is a cropped portion of a larger syllabus view. It does **not** show what follows Company Default Settings or the rest of the exam outline.
- This guide will not invent additional screenshot topics. The current Salesforce exam guide describes a broader Configuration and Setup section, including other objectives such as declarative UI configuration, user setup, security controls, and sharing. Those items are **not visible in the supplied screenshot** and are therefore not silently added to this screenshot-based roadmap. For complete exam coverage, provide the remaining syllabus pages or a full-resolution export.
- Salesforce's current exam guide describes the Company Settings objective as understanding information in company settings, with examples including fiscal year, business hours, currency management, and default settings. See the official [Salesforce Certified Platform Administrator Exam Guide](https://help.salesforce.com/s/articleView?id=005298966&language=en_US&type=1).

### Learning roadmap and tracker

| Order | Screenshot topic | Planned focus | Status | Conceptual understanding | Hands-on exercise | Assessment | Knowledge gaps / revision |
|---:|---|---|---|---|---|---|---|
| 1 | Company Information | Org identity, company address/contact, defaults, locale, language, time zone, organisation metadata and limits shown on the page | In Progress | Not assessed | Not started | Not attempted | To be identified |
| 2 | Fiscal Year Settings | Standard/custom fiscal-year configuration, period labels, reporting and forecasting implications | Not Started | Not assessed | Not started | Not attempted | Not assessed |
| 3 | Business Hours | Support hours, time-dependent service behaviour, holidays and operational use cases | Not Started | Not assessed | Not started | Not attempted | Not assessed |
| 4 | Currency Management | Corporate currency, multiple currencies, conversion rates, personal currency and reporting implications | Not Started | Not assessed | Not started | Not attempted | Not assessed |
| 5 | Company Default Settings | Exact settings and scope to be confirmed from the relevant Setup page and current Salesforce documentation before teaching | Not Started | Not assessed | Not started | Not attempted | Not assessed |

**Status definitions**

- **Not Started:** no lesson has begun.
- **In Progress:** the lesson is underway.
- **Practically Completed:** the learner has performed and verified the hands-on exercise.
- **Assessment Passed:** the learner has demonstrated sufficient understanding in the assessment.
- **Revision Required:** one or more important concepts or practical skills need another explanation or exercise.

### Mastery standard

A subtopic can move to **Assessment Passed** when the learner can:

- explain the purpose and behaviour without merely repeating definitions;
- choose the right setting for a business requirement;
- identify the impact on users, data, reporting, integrations, and support;
- complete the hands-on exercise and explain the result;
- answer scenario questions and explain why plausible alternatives are wrong.

A suggested target is **at least 80% on the assessment**, with no unresolved critical misunderstanding. This is a course progress rule, not a Salesforce-published exam pass threshold.

---

# 3. Lesson 1 — Company Information

<small>Roadmap position: Configuration and Setup → Company Settings → Company Information</small>

**Lesson status:** In Progress  
**Estimated study approach:** Take your time. Complete the fundamentals first, then work through the practical exercise and assessment. There is no need to finish this in one sitting.

## 3.1 Learning outcomes

By the end of this lesson, you should be able to:

1. Explain what a Salesforce organisation (org) is and what the Company Information page represents.
2. Navigate to the page in Lightning Experience Setup.
3. Distinguish organisation-level defaults from personal user settings.
4. Explain the difference between language, locale, time zone, and currency-related settings.
5. Identify important editable, read-only, and edition-dependent information on the page.
6. Explain why a global company must govern these settings carefully.
7. Diagnose common issues caused by incorrect locale, language, or time-zone assumptions.
8. Complete a safe inspection and configuration exercise in a non-production org.

---

## A. Fundamentals — start from zero

### A1. What is Salesforce?

Salesforce is a cloud platform used by organisations to manage business data and processes. A company might use it to track customers, sales opportunities, service cases, contracts, and employee activity.

You access Salesforce through a browser or supported app. The platform stores the company's records and runs the configuration that controls how users work with those records.

### A2. What is a Salesforce org?

An **org** (short for organisation) is a company's distinct Salesforce environment. It contains that environment's data, users, configuration, customisations, and enabled features.

Think of an org as a company's dedicated Salesforce workspace. Two environments can use the same Salesforce product but have different records, users, settings, and configurations.

Examples of separate orgs include:

- a **production org**, where business users perform live work;
- a **sandbox**, used to test changes before they are deployed to production;
- a **Developer Edition org** or **Trailhead Playground**, used for learning and experimentation.

Do not assume that a change in one org automatically changes another org. Each environment must be considered separately, subject to the specific deployment or sandbox process being used.

### A3. What is the Company Information page?

The **Company Information** page is an organisation-level Setup page that displays important information about the Salesforce org. Depending on the org's edition and enabled features, it can show company identity and contact information, default regional settings, currency information, license information, storage usage, API usage, and other organisation details.

It is a central place to inspect the org's administrative identity and several defaults. It is not a page where every company-wide setting is configured. For example, Salesforce provides separate Setup areas for Fiscal Year and Business Hours. That distinction matters in both implementation work and certification questions.

Official Salesforce Help: [Manage Information About Your Company](https://help.salesforce.com/s/articleView?id=company_information_fields.htm&language=en_US&type=5).

### A4. Why does Salesforce provide this page?

Salesforce needs to know certain facts about an org and the defaults that should be used when users are created or when platform information is displayed. For example:

- Which organisation is using the service?
- What company address and primary contact should be associated with the org?
- What language should new users receive by default?
- What regional conventions should be used for dates, numbers, names, and addresses?
- What time zone should be used as the default for new users?
- Which org edition and licenses are available?
- How much storage or API capacity is currently being used?

These settings make an org usable and governable. They also help administrators investigate problems and understand the org's capacity.

### A5. Where do I find Company Information?

In Lightning Experience:

1. Sign in to your non-production Salesforce org.
2. Select the **gear** icon in the upper-right area.
3. Select **Setup**.
4. In **Quick Find**, enter `Company Information`.
5. Select **Company Information** from the results.
6. Review the displayed information. To change editable company details, select **Edit** when available, make an approved change, and save.

Salesforce's current Help article describes the page as available in Salesforce Classic and Lightning Experience, while noting that fields vary by edition. The Setup navigation labels can evolve, so using Quick Find is a reliable way to locate the page.

### A6. Important terminology

| Term | Plain-English meaning | Why an administrator should care |
|---|---|---|
| Org / organisation | A distinct Salesforce environment containing its own data and configuration | Prevents confusing production, sandbox, and learning environments |
| Organisation ID | A unique identifier for a Salesforce org | Used when identifying an org in support, integration, and environment-management work |
| Default | The value Salesforce uses when a user or process has not selected a more specific value | A default is not necessarily forced on every existing user |
| Language | The language used for Salesforce interface text and help | Affects the user experience and some metadata/customisation behaviour |
| Locale | Regional conventions for displaying dates, numbers, names, addresses, and related formats | Prevents users misreading dates or numeric values |
| Time zone | The region's time offset and daylight-saving rules used to display Date/Time values | Prevents time-related confusion across locations |
| Corporate currency | In a multi-currency org, the currency used as the corporate reporting basis | Important for financial reporting and currency conversion; detailed configuration is a later lesson |
| License | The entitlement that determines which Salesforce product or feature a user or org can use | Helps administrators understand capacity and access constraints |
| Data storage | Capacity used by records and other data stored in Salesforce | Supports capacity monitoring and retention planning |
| File storage | Capacity used by files and file-related content | Helps diagnose storage growth and plan file management |
| API request | A request made to Salesforce through an application programming interface | Important when integrations or connected applications consume API capacity |
| Read-only field | Information that can be viewed but not edited directly on that page | Prevents wasting time trying to change system-generated values |

### A7. A simple analogy

Imagine a multinational bank opening a new branch in a country. Before employees begin serving customers, the bank needs to register the branch's identity, address, contact details, local language expectations, and time-zone conventions. It also needs to understand what systems and capacity are available.

The Company Information page is similar to the organisation's administrative identity card and settings summary. It does not replace every operational procedure in the bank. Specific processes—such as financial-year configuration or service hours—are governed in their own places.

---

## B. Detailed technical explanation

### B1. Understand the page in functional groups

The exact fields available depend on the Salesforce edition and org configuration. Salesforce's Help article lists the fields alphabetically. For learning, it is easier to group them by purpose.

#### 1. Company identity and contact information

| Field / information | What it represents | Practical consideration |
|---|---|---|
| Organization Name | Name of the organisation; Salesforce documents a maximum of 80 characters | Use the approved business/legal naming convention. Do not casually rename a production org during a project. |
| Address / Street | Street address associated with the organisation | Keep it aligned with the organisation's approved administrative/billing details. It is not a substitute for customer Account or Contact addresses. |
| City | City in which the organisation is located | Confirm the address is complete and consistent. |
| State/Province | State or province associated with the organisation | Enter/select the value appropriate to the org's available field behaviour. |
| Country | Country associated with the organisation | Do not confuse the organisation's country with a user's personal locale or a customer's country. |
| Zip / Postal Code | Postal code for the organisation's address | Check country-specific postal conventions. |
| Phone | Main organisation phone number | Keep the contact data current and use the company's approved phone format. |
| Fax | Organisation fax number, where used | Often less operationally important, but may exist for legacy or formal business processes. |
| Primary Contact | Main contact or administrator for the organisation | Keep ownership clear so Salesforce or internal stakeholders know whom to contact. |
| Division | A group or division associated with the organisation | This is descriptive org information; do not assume it automatically creates a Salesforce role, business unit, or sharing boundary. |

Salesforce Help describes the address, phone, fax, primary contact, and organisation-name fields, including relevant field limits, in [Manage Information About Your Company](https://help.salesforce.com/s/articleView?id=company_information_fields.htm&language=en_US&type=5).

**Important distinction:** the organisation address on this page is not the same thing as an Account's billing address, a Contact's mailing address, a branch address, or a legal entity record in a custom data model. Do not use one to represent all of them.

#### 2. Default Language

**Default Language** is the language selected by default for new users in the org. It determines the language used for Salesforce user-interface text and Help content. Users can generally select their own language for their login where supported.

There is an additional administrator-level detail: Salesforce documents that the default language also determines the language in which customisations—such as custom fields, tabs, and user-interface options—are stored. A user's personal language selection does not override that customisation-storage language.

Example:

- The organisation's default language is English.
- A new user is created and initially receives English.
- A user who works in another country may select a supported personal language for their own interface.
- The labels of the organisation's customisations still follow the org's customisation language behaviour; changing one user's interface language does not rewrite the org's metadata language.

**Enterprise implication:** agree on the organisation's primary customisation language before a large implementation begins. A multilingual workforce does not automatically mean the org should be configured with a different metadata language for each region.

#### 3. Default Locale

A **locale** controls regional formatting conventions. It is not simply the language a person speaks.

Locale can affect the display of:

- dates and date/time values;
- numbers and decimal/grouping separators;
- names;
- addresses;
- phone-number formats;
- currency presentation in applicable contexts.

Example: a numeric date such as `04/05/2026` can be read as 4 May or April 5 depending on the expected regional format. For critical business processes, prefer unambiguous written dates in requirements, test cases, and operational documents.

A user's personal locale can override the organisation's default for that user's display experience. Salesforce Trailhead explains that the org default is an initial default, while users in different locations can select personal settings: [Regional Settings and Company Information](https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional).

**Do not confuse:**

- **Language** answers: “What language should the interface text use?”
- **Locale** answers: “What regional display conventions should be used?”
- **Time zone** answers: “What local time should a Date/Time value represent for this viewer?”

A user can, for example, use English as the interface language while selecting a locale appropriate to India or the United Kingdom.

#### 4. Default Time Zone

The **Default Time Zone** is the primary time zone associated with the org and is used as a default for users. A user can have an individual time-zone setting that differs from the org default.

Salesforce's support guidance states that changing the organisation's default time zone affects users added after the change; existing users retain their individually configured time zones. Administrators can update an existing user's time zone on the user record, or a user can update their personal setting. See [How to Change Default Time Zones for Users and the Salesforce Organization](https://help.salesforce.com/s/articleView?id=000386323&language=en_US&type=1).

**Example:** an organisation's headquarters is in India, but it has teams in London and New York. The organisation may use an India-based default for new users, while employees in London and New York select their own time zones. The org default should not be mistaken for a command that forces every employee to see every Date/Time value in the headquarters time zone.

##### How Salesforce handles Date and Date/Time values

This distinction is essential for troubleshooting:

- A **Date** represents a calendar date, such as a contract start date.
- A **Date/Time** represents a moment in time, such as when a case was created.
- Salesforce stores Date/Time values internally in UTC/GMT and displays them adjusted to the viewing user's time zone.
- A Date field does not represent a time-of-day and is not shifted in the same way as a Date/Time field.

Official references: [Using Date, Date/Time, and Time Values in Formulas](https://help.salesforce.com/s/articleView?id=platform.formula_using_date_datetime.htm&language=en_US) and [Set the Date and Time timezone during import](https://help.salesforce.com/s/articleView?id=000385916&language=en_US&type=1).

Illustrative example: an event stored as 14:00 UTC may appear at a different local clock time to viewers in Bengaluru, London, and New York. They are viewing the same moment, not three different event records.

**Common mistake:** an administrator sees a Date/Time value that differs from a colleague's screen and assumes the data is corrupted. First compare each user's time-zone setting and the UTC value before changing the record.

#### 5. Currency-related information shown on the page

Depending on the org configuration, Company Information can show **Currency Locale** or **Corporate Currency** information.

- **Currency Locale** affects the formatting of currency amounts in a single-currency org.
- **Corporate Currency** is the currency in which the organisation's corporate headquarters reports revenue in a multi-currency org and is the basis for currency conversion rates.

These are not interchangeable concepts. The configuration of multiple currencies, conversion rates, record currencies, personal currency, and reporting behaviour belongs to the later **Currency Management** lesson. For this lesson, learn to recognise the fields and understand why they matter; do not change currency architecture as part of this exercise.

Official reference: [Language, Locale, and Currency Settings](https://help.salesforce.com/s/articleView?id=admin_language_locale_currency.htm&language=en_US&type=5).

#### 6. Organisation and capacity information

The page can also display operational information that an administrator should know how to interpret.

| Field / information | Meaning | Admin use |
|---|---|---|
| Salesforce Organization ID | A code uniquely identifying the Salesforce org | Confirm the correct org when dealing with Salesforce Support, integrations, deployment documentation, or environment inventories. |
| Organization Edition | The edition of the Salesforce org, such as Developer Edition or Enterprise Edition | Understand which capabilities and limits may apply. |
| Salesforce Licenses | Number of Salesforce user accounts available to the org | Review available user-license capacity before onboarding users. |
| Used Data Space | Amount and percentage of data storage in use | Monitor data growth and investigate storage pressure. |
| Used File Space | Amount and percentage of file storage in use | Monitor file growth and plan file-retention practices. |
| API Requests, Last 24 Hours | API requests consumed in the last 24 hours, subject to edition-specific limits | Investigate integration usage and capacity concerns. |
| Streaming API Events, Last 24 Hours | Streaming API events consumed in the last 24 hours, subject to edition-specific limits | Investigate event-driven integration usage. |
| Restricted Logins, Current Month | Current-month usage by restricted-login users, with the applicable org maximum | Monitor the relevant login allowance where this feature applies. |
| Created By | User who signed up the org and creation date/time | Read-only historical information. |
| Modified By | User who last modified company information and modification date/time | Audit context for changes made on this page. |

Treat the counters as operational indicators, not as a complete capacity-planning solution. For a production org, establish monitoring and alerting appropriate to the organisation's scale and license model.

**Security note:** the Salesforce Organization ID is an identifier, not a password. Still, handle it as controlled operational information. Avoid posting environment identifiers, integration endpoints, or internal org details in public forums unless there is a clear reason and approval.

#### 7. System-notice and communication preferences

Salesforce Help lists fields such as:

- **Hide Notices About System Downtime:** suppresses advance notices about planned system downtime from being displayed to users when they log in.
- **Hide Notices About System Maintenance:** suppresses advance notices about planned system maintenance from being displayed to users when they log in.
- **Newsletter / Admin Newsletter:** controls whether users or administrators can choose to receive the corresponding Salesforce promotional emails.

Do not treat these as security settings or as substitutes for an organisation's incident and maintenance communications. Hiding Salesforce notices can reduce visibility for users. Before changing a notice preference in a production org, understand who is affected and how operational communications are delivered.

#### 8. Locale Formats: ICU and JDK

The Company Information page can show **Locale Formats**, a read-only indicator of whether the org uses ICU or JDK locale formats.

- **ICU** means International Components for Unicode, the newer international locale-format standard used by Salesforce.
- **JDK** refers to the older Java Development Kit-based locale formatting behaviour.

Salesforce recommends ICU locale formats. Salesforce Help says orgs created in Winter '20 or later have ICU formats enabled by default, and admins can inspect the `Locale Formats` field on Company Information. Review the current [Determine Whether Your Org Uses ICU or JDK Locale Formats](https://help.salesforce.com/s/articleView?id=000392555&language=en_US&type=1) article.

Do not assume that a locale-format change is cosmetic. Salesforce notes that locale behaviour can affect date, time, number, currency, address, and name formatting. Custom code, reports, integrations, and components that assume a particular string format should be tested before a locale-related change. See [Test Language and Locale Format Changes](https://help.salesforce.com/s/articleView?id=000380456&language=en_US&type=1).

### B2. How organisation defaults and individual settings relate

Use this mental model:

```text
Salesforce Organisation
│
├── Company Information
│   ├── Default Language
│   ├── Default Locale
│   └── Default Time Zone
│
└── Individual User
    ├── Personal Language  ── may override the org's default for that user
    ├── Personal Locale    ── may override the org's default for that user
    └── Personal Time Zone ── may override the org's default for that user
```

This is a conceptual diagram, not a technical representation of Salesforce's internal storage model.

The important principle is that **an organisation default is not necessarily a forced value for every existing user**. The exact inheritance and override behaviour differs by setting. Always check the current documentation and the specific user record when troubleshooting.

| Setting | Organisation-level behaviour | Individual user behaviour |
|---|---|---|
| Default Language | Default for new users; also governs the language in which customisations are stored | A user can generally select a personal interface language where supported; this does not rewrite the org's customisation language |
| Default Locale | Default regional formatting for new users | A user can select a personal locale, which can change display formats for that user |
| Default Time Zone | Used as the default for users; a change applies to users added after the change according to Salesforce support guidance | A user's personal time zone determines how Date/Time values are displayed to that user |
| Currency | Company Information may show currency locale or corporate currency depending on org setup | In a multi-currency org, personal currency behaviour is managed separately; covered in the Currency Management lesson |

### B3. What happens when an administrator changes a value?

Before changing anything, ask four questions:

1. **Who is affected?** New users, existing users, admins only, or all users?
2. **What is overridden?** Can an individual user select a personal value?
3. **What else depends on it?** Reports, formulas, code, integrations, financial processes, or operational communications?
4. **How will I prove the change worked?** Identify the test user, test record, expected format, and rollback approach first.

Use a controlled change process:

```text
Business request
      ↓
Confirm the requirement and the affected population
      ↓
Inspect current org and user-level settings
      ↓
Assess dependencies and integration/reporting impact
      ↓
Test in a Developer Edition org or sandbox
      ↓
Obtain approval and document the change
      ↓
Apply in the appropriate environment
      ↓
Verify with representative users and records
      ↓
Record evidence and update admin documentation
```

### B4. What Company Information does not do

The page does not:

- create business units, legal entities, branches, roles, or sharing rules merely because a Division or address is entered;
- change every user's personal locale or time zone automatically in all cases;
- replace the separate Fiscal Year setup area;
- replace Business Hours and holiday configuration;
- replace the detailed Currency Management configuration;
- decide which records a user can access;
- replace a data-governance, integration, or capacity-monitoring strategy.

---

## C. Practical hands-on training

### C1. Exercise 1 — inspect the Company Information page safely

**Environment:** Developer Edition org or a fresh Trailhead Playground. Do not use production.

**Goal:** locate the page, identify its sections, and distinguish editable and read-only information.

#### Steps

1. Log in to your Developer Edition org or Trailhead Playground.
2. Open **Setup** using the gear icon.
3. In Setup Quick Find, type `Company Information`.
4. Open **Company Information**.
5. Read through the page from top to bottom.
6. Record the following in your own notes:
   - Organisation Name
   - organisation address and contact information
   - Default Language
   - Default Locale
   - Default Time Zone
   - currency-related fields shown in your org
   - Salesforce Organization ID
   - Organization Edition
   - Salesforce Licenses
   - Used Data Space and Used File Space
   - API Requests, Last 24 Hours, if shown
   - Locale Formats
7. Select **Edit** only to inspect which fields are editable. Do not save a change yet.
8. Cancel or leave the page without saving.

#### Observation worksheet

| Item | Your org's current value | Editable here? | What does it affect? |
|---|---|---|---|
| Organization Name | Fill in | Verify | Fill in |
| Default Language | Fill in | Verify | Fill in |
| Default Locale | Fill in | Verify | Fill in |
| Default Time Zone | Fill in | Verify | Fill in |
| Currency-related field | Fill in / Not shown | Verify | Fill in |
| Organization ID | Fill in privately | No / read-only | Fill in |
| Locale Formats | Fill in | Read-only | Fill in |

Do not post your full Organization ID publicly. It is enough to tell your mentor whether you found it.

#### Expected outcome

You can locate the page, name its main information groups, and explain why some fields are read-only. Your org's exact field list may vary by edition or configuration.

### C2. Exercise 2 — compare organisation defaults with your own user settings

**Goal:** understand the difference between organisation defaults and personal preferences without disrupting other users.

#### Steps

1. Keep the Company Information page available in one browser tab.
2. Open your user avatar/profile menu.
3. Select **Settings**.
4. Under **My Personal Information**, open **Language & Time Zone**. Depending on the interface version, the exact section labels can vary.
5. Record your personal language, locale, and time zone.
6. Compare those values with the Company Information page.
7. Do not change them yet. First explain in your notes which values match and which do not.
8. If you decide to test a personal preference change, use a learning org, record the original values, change only one setting, verify the result, and restore the original values.

#### Expected outcome

You should understand that the org can define defaults while an individual user can have personal values. You should not assume that the org's location is the same as every user's location.

### C3. Exercise 3 — controlled test of regional display behaviour

**Goal:** see why locale and time zone must not be confused.

1. In a learning org, create or identify a harmless test record with a Date field and a Date/Time field, if you already know how to do that. If you have not yet studied objects and fields, skip record creation; do not jump ahead to configure production data.
2. Use an unambiguous date in your test notes, for example `8 December 2026`.
3. Observe how the Date value appears in the record page and a report, if available.
4. Observe how the Date/Time value appears for your current user.
5. If you have a second test user with a different time zone, compare how the same Date/Time record appears to that user.
6. Confirm that you are comparing the same record and that the difference is a display conversion, not a duplicate record or changed underlying event.
7. Restore any personal settings you changed.

**Expected outcome:** the date-only value represents a calendar day, while the Date/Time value represents a moment that can display at different local clock times to different users.

### C4. Exercise 4 — optional test of defaults for a newly created user

Only do this in a learning org where you have permission and an unused test-user license.

1. Record the current Default Language, Default Locale, and Default Time Zone.
2. Identify a supported alternative locale/time zone suitable for a harmless test. Do not pick a value at random in a production org.
3. Change one organisation default in the learning org only.
4. Create a dedicated test user after the change, using a unique username and an appropriate available license.
5. Inspect the new user's default language, locale, and time zone.
6. Compare the new user with an existing user who was created before the change.
7. Restore the organisation default to its original value and remove or deactivate the test user when no longer required, following the user-management rules you will study later.

**Important:** if your org does not have a spare license or you are not yet familiar with safe user creation, do not perform this optional exercise. The conceptual behaviour and the official documentation are enough for this lesson.

### C5. Practical verification checklist

- [ ] I can navigate to Company Information using Setup Quick Find.
- [ ] I identified which fields are editable and which are read-only.
- [ ] I found the organisation's default language, locale, and time zone.
- [ ] I located the organisation ID without sharing it publicly.
- [ ] I distinguished the organisation's address from customer/branch addresses.
- [ ] I can explain why two users may see different times for the same Date/Time record.
- [ ] I recorded the original values before any test change.
- [ ] I restored any personal or organisation defaults I changed during testing.

---

## D. Real-world enterprise scenarios

### D1. Small business

A local services company has one office and a small sales team. The administrator ensures that the organisation name, main address, primary contact, default language, locale, and time zone are correct.

**Admin approach:** keep the configuration simple. Make sure users understand how to set personal preferences if they work in a different region. Do not create complex custom automation to solve a basic default-setting issue.

### D2. Mid-sized organisation

A company has offices in Bengaluru, Mumbai, and London. Most users work in English, but local teams need date and time formats that match their location.

**Admin approach:** agree on a sensible org default, document personal locale/time-zone expectations, and test the impact on reports and integrations. The company default should not be treated as a substitute for onboarding standards.

### D3. Large enterprise

A large organisation has multiple Salesforce environments, a central platform team, regional administrators, external integrations, and strict release governance.

**Admin approach:**

- maintain an inventory of orgs and their Organization IDs;
- define approved naming and address conventions;
- document the default language, locale, and time zone for each org;
- test locale-sensitive code and integrations before changes;
- monitor API usage and storage capacity through the appropriate operational processes;
- use change approval and evidence for production changes.

### D4. Multinational organisation

A multinational company has business users in India, the United Kingdom, Singapore, and the United States. A single org-level time zone cannot represent every user's local working context.

**Admin approach:** distinguish the org's default from the user's personal setting. Verify event and case timestamps with users in different time zones. For integration design, agree on a consistent timestamp contract—commonly UTC for Date/Time exchange—and test daylight-saving transitions where relevant.

### D5. Banking and financial-services example

A financial-services organisation operates customer-service teams in India and the UK. A case is created shortly before the end of a local business day. The India agent and UK supervisor see the same Date/Time field at different local clock times.

**Potential production issue:** the supervisor believes the case was created on the wrong date because the displayed time is different.

**Experienced administrator's investigation:**

1. Confirm both people are looking at the same case record.
2. Inspect the Date/Time field type rather than assuming it is a Date field.
3. Confirm each user's time-zone setting.
4. Compare the stored/API timestamp in UTC where appropriate.
5. Check any integration that created or updated the timestamp and confirm it supplied the correct UTC value.
6. Check whether a downstream report, export, or external system is formatting the same moment differently.
7. Explain the result to users and correct the integration or configuration only if the underlying value or conversion is actually wrong.

**Financial control consideration:** do not use a user's local display format as the sole audit record for a time-critical transaction. Ensure the system-of-record timestamp and any downstream audit requirements are clearly defined.

---

## E. Advanced Administrator knowledge

### E1. Requirements analysis before configuration

When a business stakeholder says, “Change Salesforce to UK time,” do not immediately edit Company Information.

Clarify:

- Do they mean the default time zone for newly created users?
- Do they mean one existing user's personal time zone?
- Do they mean how a report displays Date/Time fields?
- Do they mean a scheduled integration or external system?
- Do they mean the org's headquarters address or a customer-facing business address?

The same sentence can describe several different requirements. The administrator's job is to identify the correct scope before changing a setting.

### E2. Security and governance

Company Information is not a replacement for the Salesforce security model. It does not define record-level sharing or object permissions. However, administrators should still govern it:

- restrict who can change org-level configuration through appropriate administrative permissions;
- use change-management approval for production changes;
- avoid exposing internal environment identifiers or system details unnecessarily;
- document the purpose and owner of each setting;
- maintain separate org inventories for production, sandbox, and development environments.

Detailed profiles, permission sets, Setup Audit Trail, and sharing controls belong to other areas of the full Administrator curriculum and should be studied in their own syllabus lessons.

### E3. Data integrity and time-zone design

A time-zone problem can be a data-integrity problem, not just a display problem.

Typical risks include:

- an integration sends a local time but labels it as UTC;
- a CSV export/import shifts Date/Time values because a time zone is missing or incorrectly assumed;
- a user compares a Date field with a Date/Time field and assumes they are equivalent;
- a report groups events by a date that differs by user time zone;
- daylight-saving transitions cause an incorrect external conversion;
- custom code formats values using assumptions that do not match the org's locale format.

**Best practice:** define the timestamp contract with every integration team. Specify whether the exchanged value is UTC, include an explicit offset or `Z` where the API format requires it, and test with users and events across time zones. Do not try to fix an integration timestamp problem by changing the entire org's default time zone.

### E4. ICU/JDK compatibility and regression testing

Locale format changes can affect the textual representation of dates, times, numbers, names, addresses, and currencies. Code or integration logic that parses formatted display strings can be fragile.

An experienced administrator works with developers and integration owners to:

1. inspect the org's Locale Formats value;
2. inventory reports, formulas, Visualforce pages, Apex, Lightning components, middleware mappings, and external parsers that may depend on formatted strings;
3. test representative locales and boundary dates in a sandbox;
4. review release-specific Salesforce guidance;
5. obtain approval before changing production behaviour;
6. monitor the outcome after deployment.

Prefer machine-readable, locale-neutral values for integrations over parsing a human-formatted display string.

### E5. Capacity and monitoring implications

The Company Information page can provide useful snapshots of licenses, data storage, file storage, and API requests. Experienced administrators do not wait until users report a failure to start thinking about capacity.

A sustainable operating model includes:

- periodic review of license availability and upcoming onboarding needs;
- trend monitoring for data and file storage;
- an owner for API consumption and integration capacity;
- a data-retention and archiving strategy;
- escalation thresholds and operational documentation.

The page's displayed values are useful starting points, but enterprise monitoring may require additional reports, Setup pages, platform monitoring, integration dashboards, or licensed monitoring capabilities.

### E6. Configuration versus Flow, Apex, or integration

Company Information settings are declarative org configuration. They should not normally be recreated with automation.

| Requirement | Preferred direction | Why |
|---|---|---|
| Set the org's default language, locale, or time zone | Company Information / supported user settings | It is a platform configuration requirement, not a business-record automation requirement |
| Display a different local time to a user | User time-zone setting and standard platform display behaviour | Salesforce already provides user-specific time-zone handling |
| Convert a timestamp for an external system | Integration mapping with a defined time-zone contract | The integration must exchange an unambiguous timestamp |
| Store a customer's preferred time zone | Appropriate field/data model on the customer or related record, with explicit business logic | A customer's preference is data, not the org's default |
| Implement complex time-based business actions | Evaluate standard platform scheduling and automation first; consider Apex or external services only when justified | The solution depends on business logic, scale, and supported platform capabilities |

Do not use Flow or Apex merely to compensate for a misunderstood locale or time-zone setting.

### E7. Production change checklist

Before a production change to Company Information:

- [ ] Confirm the exact business requirement and the setting it refers to.
- [ ] Identify whether the change affects new users, existing users, or both.
- [ ] Identify personal overrides and representative user populations.
- [ ] Check downstream reports, code, integrations, exports, and operational procedures.
- [ ] Test in a sandbox or equivalent non-production environment.
- [ ] Capture the current value and agree on a rollback plan.
- [ ] Obtain the required approval.
- [ ] Apply the change during an appropriate change window if user impact is expected.
- [ ] Verify with representative users in relevant regions.
- [ ] Update the admin runbook and change record.

---

## F. Salesforce certification preparation

### F1. What to remember for the exam

The screenshot places Company Information under **Company Settings** within **Configuration and Setup**, a section weighted at 15% in the supplied syllabus view.

For this subtopic, be able to recognise:

- what information is found on the Company Information page;
- which settings are org defaults and which can be personalised by users;
- the difference between language, locale, and time zone;
- the purpose of the Salesforce Organization ID;
- the difference between organisation identity information and separate setup areas such as Fiscal Year and Business Hours;
- why different users can see different clock times for the same Date/Time record;
- which page values are read-only or dependent on edition/configuration.

### F2. Tricky distinctions

| Do not confuse | Correct distinction |
|---|---|
| Default Language vs Default Locale | Language controls interface/help language; locale controls regional display conventions |
| Default Locale vs Default Time Zone | Locale controls regional formatting; time zone controls local clock-time interpretation/display |
| Org default vs personal setting | An org default is not necessarily forced on every existing user |
| Date vs Date/Time | Date is a calendar date; Date/Time represents a moment and is displayed in the viewer's time zone |
| Corporate Currency vs Currency Locale | Corporate Currency is the corporate reporting basis in a multi-currency org; Currency Locale affects formatting in a single-currency org |
| Company Information vs Fiscal Year Setup | Company Information may show fiscal-year summary information, but fiscal-year configuration is a separate setup topic |
| Company Information vs Business Hours | Company Information is an org identity/defaults page; Business Hours has a separate configuration area |
| Organization ID vs username | Organization ID identifies the org; a username identifies a user login |

### F3. Common examination traps

1. **Changing the wrong scope:** the scenario asks to change one user's time zone, but the answer changes the org default.
2. **Confusing locale and language:** the scenario asks for date formatting, but the answer changes the interface language.
3. **Assuming every user changes at once:** the scenario changes the org default but ignores existing users' personal settings.
4. **Misdiagnosing Date/Time values:** the same Date/Time record appears at different local times to different users; the question tests time-zone interpretation.
5. **Selecting Company Information for every company setting:** fiscal-year, business-hour, and currency setup have their own concepts and configuration details.
6. **Assuming every field is editable:** some page values are system-generated or read-only, and field availability varies by edition.

### F4. Assessment — attempt before requesting answers

**Do not look for an answer key in this file; one is intentionally not provided.** Reply with your answers in the chat. Your mentor should grade them, explain any incorrect reasoning, and decide whether revision is required before moving to Fiscal Year Settings.

#### Beginner — 5 questions

1. In your own words, what is a Salesforce org?
2. What is the main purpose of the Company Information page?
3. Where can you find Company Information in Lightning Experience Setup?
4. Explain the difference between language and locale.
5. What is the Salesforce Organization ID used to identify?

#### Intermediate — 5 questions

6. A company has its Default Locale set to English (United States). A user in India wants dates displayed in a way that matches their local convention. What should you investigate before changing the org default?
7. Explain why two users may see different clock times for the same Date/Time field value.
8. The company wants all new users to start with a particular time zone, but existing users should retain their current personal settings. Which scope of setting should the administrator investigate, and what verification should be performed?
9. What is the difference between Default Language and Default Locale? Give one example of a requirement for each.
10. Why should an administrator avoid casually changing locale-related settings in a production org that has custom code and integrations?

#### Advanced scenario questions — 5 questions

11. A bank's India support agent says a case was created at 9:00 PM, while a UK supervisor says the same case was created at 3:30 PM. Both are viewing the same record. Describe a step-by-step investigation before changing any settings.
12. An integration imports a Date/Time value that appears several hours later in Salesforce than in the source CSV. What information would you collect to determine whether the source value, UTC conversion, or viewer's time zone is responsible?
13. A multinational company wants Salesforce menus in English, dates in a regional format, and event times shown in each employee's local time. Explain how language, locale, and time-zone settings should be considered separately.
14. A production org uses custom Apex and an external middleware platform that parses formatted dates. The organisation plans to review its ICU/JDK locale configuration. What impact assessment and testing would you require?
15. A stakeholder asks you to “change the company country to fix the customer address.” Explain why this may be the wrong solution and what requirement clarification is needed.

#### Certification-style multiple-choice questions — 5 questions

16. An administrator is reviewing an org's Company Information page. Which item uniquely identifies the Salesforce organisation?

    A. User's username  
    B. Salesforce Organization ID  
    C. User's locale  
    D. Primary Contact's name

17. A new employee is created after the administrator changes the org's Default Language. Which statement is most accurate?

    A. The language setting determines the default language for new users, while users may have personal language preferences where supported.  
    B. The setting changes the language of every existing user and all customer records.  
    C. The setting changes the org's default time zone.  
    D. The setting changes the corporate currency.

18. Two users in different time zones open the same Salesforce record. The Date/Time field displays different local clock times. What is the best initial explanation?

    A. Salesforce has created two separate versions of the record.  
    B. The Date/Time value is displayed according to each viewer's time zone.  
    C. The organisation name has not been configured correctly.  
    D. The record's owner must be changed.

19. A user asks for dates to display in a different regional format but does not want the Salesforce interface language changed. Which setting is most relevant to investigate?

    A. Default Language only  
    B. Locale  
    C. Organization Name  
    D. Salesforce Organization ID

20. Which statement about Company Information is correct?

    A. Every field on the page is editable in every Salesforce edition.  
    B. It replaces the separate Fiscal Year and Business Hours configuration areas.  
    C. It displays important org information, and the fields available can vary by edition.  
    D. It controls record-level sharing for all users.

---

## G. Lesson review and knowledge-gap log

Complete this section after the assessment.

| Skill / concept | Learner confidence (1–5) | Evidence / example | Revision needed? |
|---|---:|---|---|
| Explain org and Company Information |  |  |  |
| Navigate to Company Information |  |  |  |
| Identify important fields and read-only data |  |  |  |
| Distinguish language, locale, and time zone |  |  |  |
| Explain org defaults vs user overrides |  |  |  |
| Explain Date vs Date/Time display |  |  |  |
| Recognise currency-related fields without confusing them |  |  |  |
| Diagnose a cross-time-zone issue |  |  |  |
| Describe safe production change practices |  |  |  |

**Mentor review fields**

- Assessment score: `Not attempted`
- Practical exercise: `Not started`
- Identified knowledge gaps: `Pending learner response`
- Revision required: `To be determined`
- Final status: `In Progress`

### What to send back after studying

Reply in the chat with:

1. Your answers to questions 1–20.
2. Whether you completed Exercise 1 and Exercise 2 (and optional exercises, if attempted).
3. Any field or concept you could not find or understand.

Your answers will be evaluated. Incorrect answers will be retaught with a different example. We will not move to **Fiscal Year Settings** until you demonstrate reasonable understanding of **Company Information**.

---

# 4. Next lessons — roadmap only, not yet taught

The following syllabus items are visible in the screenshot. They remain locked until the Company Information lesson is passed.

## Lesson 2 — Fiscal Year Settings

Planned coverage, subject to the official Setup interface and Salesforce documentation current at lesson time:

- what a fiscal year is and why organisations use one;
- standard fiscal year versus custom fiscal year;
- start-month and fiscal-year labelling concepts;
- implications for reports, forecasts, quotas, and business performance comparisons;
- configuration steps and verification in a learning org;
- historical-data, reporting, and production-change considerations;
- certification distinctions and scenario questions.

## Lesson 3 — Business Hours

Planned coverage:

- what Business Hours represent and why Salesforce uses them;
- how time-dependent support processes can depend on business hours;
- business-hour schedules, time zones, and holiday considerations;
- relationships to service operations and time-based automation;
- practical configuration and troubleshooting;
- enterprise support scenarios and certification questions.

## Lesson 4 — Currency Management

Planned coverage:

- single-currency and multi-currency concepts;
- corporate currency, record currency, personal currency, and currency locale;
- conversion rates and their effect on reports and financial analysis;
- implications for integrations, historical values, and financial controls;
- safe implementation decisions and certification scenarios.

## Lesson 5 — Company Default Settings

The screenshot supplies this exact topic title but does not show a list of the individual settings it contains. Before teaching this lesson, inspect the relevant Salesforce Setup page and current official documentation. Do not assume that every organisation-wide setting belongs to this topic merely because it is a default.

Planned approach:

- identify the exact settings included in the learner's syllabus or Setup interface;
- distinguish org-wide defaults from user-specific preferences;
- teach each setting's purpose, scope, dependencies, impact, and limitations;
- perform a safe hands-on exercise;
- complete enterprise scenarios and assessment questions.

---

# 5. Official references used for this version

The links below are official Salesforce resources. Interface labels, product behaviour, availability, and certification content can change; revisit the relevant documentation when taking a later lesson.

1. [Salesforce Certified Platform Administrator Exam Guide](https://help.salesforce.com/s/articleView?id=005298966&language=en_US&type=1) — current exam objectives and section weighting.
2. [Manage Information About Your Company](https://help.salesforce.com/s/articleView?id=company_information_fields.htm&language=en_US&type=5) — Company Information field descriptions and edition notes.
3. [Regional Settings and Company Information — Trailhead](https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional) — company settings, locale behaviour, and guided setup exercise.
4. [Language, Locale, and Currency Settings](https://help.salesforce.com/s/articleView?id=admin_language_locale_currency.htm&language=en_US&type=5) — administrator and user settings for language, locale, and currency.
5. [How to Change Default Time Zones for Users and the Salesforce Organization](https://help.salesforce.com/s/articleView?id=000386323&language=en_US&type=1) — org and user time-zone configuration behaviour.
6. [Using Date, Date/Time, and Time Values in Formulas](https://help.salesforce.com/s/articleView?id=platform.formula_using_date_datetime.htm&language=en_US) — Date, Date/Time, and Time field behaviour.
7. [Set the Date and Time timezone during import](https://help.salesforce.com/s/articleView?id=000385916&language=en_US&type=1) — UTC handling for Date/Time values in API/import scenarios.
8. [Determine Whether Your Org Uses ICU or JDK Locale Formats](https://help.salesforce.com/s/articleView?id=000392555&language=en_US&type=1) — how to inspect the org's locale format.
9. [Test Language and Locale Format Changes](https://help.salesforce.com/s/articleView?id=000380456&language=en_US&type=1) — testing considerations for locale-related changes.

---

## End of current learning scope

**Current lesson:** Company Information  
**Next topic, only after passing:** Fiscal Year Settings  
**Reminder:** this guide is based on the visible screenshot topics. It is not a claim that the screenshot contains the complete Platform Administrator exam syllabus.
