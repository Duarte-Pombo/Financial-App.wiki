# Requirements Specification and DB Initialization

> Duration: 2 weeks

This sprint focused on designing the User Stories, User Interface, Wireframes and all visual elements, alongside the first full iteration of the database — including the relational schema, business rules, and a local SQLite setup.

As expected for a Sprint 0, no feature code was written; all team efforts were directed towards carefully crafting the user interface and defining how user data is structured, handled and stored.

For the next sprint, the team will focus on implementing the first essential features, collaborating through the Issues board, and maintaining a dynamic agile workflow — with the goal of delivering a first working prototype.

# A1 – Awared Project Presentation
 
The *Awared* project proposes the development of a digital application that combines financial management with emotional awareness, addressing a gap identified in current personal finance tools. While existing financial applications focus primarily on numerical tracking and budgeting, they rarely consider the psychological and emotional factors that influence spending behavior. At the same time, applications dedicated to emotional tracking or journaling do not establish a connection between emotions and financial decisions. As a result, users lack tools that allow them to understand not only how much they spend, but also why they spend.
 
*Awared* aims to bridge this gap by creating an integrated platform where financial data and emotional context coexist. The application allows users to record their expenses while associating them with emotional states or motivations at the moment of the purchase. By linking spending events with emotional inputs, the system enables users to identify patterns in their behavior, recognize triggers for impulsive consumption, and reflect on how emotions influence their financial decisions.
 
Through clear visualizations, such as summaries and emotional spending patterns over time, the application helps transform raw financial data into meaningful insights. Rather than focusing exclusively on strict budgeting or restrictive alerts, *Awared* promotes a reflective and supportive approach to financial management. The goal is not only to improve expense tracking but also to foster self-awareness, encouraging users to develop a healthier and more balanced relationship with money.
 
---
 
# 2. A2 - Actors and User Stories
 
## 2.1. Actors
 
| Identifier | Description |
| ---------- | ----------- |
| Registered User | Authenticated user who can access the full functionality of *Awared*, including logging expenses and exploring emotional insights. |
| Visitor | Unauthenticated user who can register or sign-in to the system. |
| Admin | Reserved for future use. Will be responsible for user management and system moderation functions. |
 
---
 
## 2.2. User Stories
 
### Actor: Visitor
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US001 | Sign-In | High | As a *Visitor*, I want to log into my account so that I can access my personalized financial and emotional data. |
| US002 | Sign-Up | High | As a *Visitor*, I want to create an account so that I can access the application's financial and emotional tracking features. |
| US003 | View About Page | Low | As a *Visitor*, I want to access an about page so that I can understand what Awared is and what it offers before creating an account. |
| US004 | Recover Password | Medium | As a *Visitor*, I want to recover my password so that I can regain access to my account if I forget my credentials. |
 
---
 
### Actor: Registered User
 
#### Account Management
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US101 | Log Out | High | As a *Registered User*, I want to be able to log out of my account so that my personal financial and emotional data remains secure. |
| US102 | Delete Account | Medium | As a *Registered User*, I want to be able to delete my account so that all my personal data and purchase history are permanently removed from the system. |
| US103 | Edit Profile | Medium | As a *Registered User*, I want to be able to edit my account so that I can change my name, password, profile picture and email. |
| US104 | Contextual Help | Low | As a *Registered User*, I want to access contextual help hints within the app so that I can understand how to use features without leaving the current page. |
 
---
 
#### Expense Management
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US201 | View Recent Expenses | High | As a *Registered User*, I want to see my most recent expenses on the Home Page so that I can quickly review my latest purchases. |
| US202 | View Expense Details | High | As a *Registered User*, I want to be able to review the details of my expenses (amount, date, category, emotion, location, notes) so that I can understand the full context of that purchase. |
| US203 | Log a New Expense | High | As a *Registered User*, I want to add a new expense quickly by entering its details so that I can track my financial activity with ease and with full emotional and contextual information. |
| US204 | Edit an Expense | High | As a *Registered User*, I want to edit any expenses made in the last 3 days so that I can keep my information as truthful as possible. |
| US205 | Delete an Expense | High | As a *Registered User*, I want to delete any expenses that I made by accident. |
| US206 | Mark an Expense as Refunded | Low | As a *Registered User*, I want to mark an expense as refunded so that I can keep an accurate record of purchases that were returned. |
| US207 | View Dominant Emotion of the Day | Medium | As a *Registered User*, I want to quickly see what my dominant emotion of the current day is, so that I can reflect on how I've been feeling while spending. |
| US208 | Manage Emotion List | Medium | As a *Registered User*, I want to add or remove emotions from my personal list so that I can tailor the emotion options to better reflect how I actually feel. |
| US209 | Search Expense | Low | As a *Registered User*, I want to filter my expenses by category, emotion, and date range so that I can quickly find and analyze specific purchases. |
 
---
 
#### Emotional Heatmap & Calendar
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US301 | Access Emotional Heatmap | High | As a *Registered User*, I want to see a visual heatmap of my expenses and emotions over time so that I can easily identify behavioral trends. |
| US302 | View Daily Expenses from Heatmap | High | As a *Registered User*, I want to select a date on the heatmap so that I can see the purchases and emotions recorded on that day. |
| US303 | Switch to Calendar View | Medium | As a *Registered User*, I want to switch between weekly and monthly calendar views so that I can analyze my spending patterns at different time scales. |
 
---
 
#### Summaries & Insights
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US401 | View Weekly Spending Summary | High | As a *Registered User*, I want to see a weekly summary of my spending so that I understand my recent financial behavior. |
| US402 | View Monthly Spending Summary | High | As a *Registered User*, I want to see a monthly summary of my expenses so that I can analyze long-term patterns. |
| US403 | View Top Spending Category | Medium | As a *Registered User*, I want to see which category I spend the most on so that I can understand my spending habits. |
| US404 | View Top Emotion | Medium | As a *Registered User*, I want to see my dominant emotion for the current week and month so that I can understand how my emotional state has influenced my spending over time. |
| US405 | View Emotional Spending Patterns | Medium | As a *Registered User*, I want to see patterns between my emotions and spending categories so that I can better understand the relationship between my mood and financial decisions. |
 
---
 
#### Reflective Notifications
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US501 | Receive Reflective Prompt | High | As a *Registered User*, I want to receive reflective prompts about my spending so that I can better understand the emotions behind my purchases. |
| US502 | Receive Positive Reinforcement | High | As a *Registered User*, I want to receive positive feedback when I manage my spending well so that I feel encouraged to maintain healthy financial habits. |
| US503 | Manage Notification Preferences | Medium | As a *Registered User*, I want to individually enable or disable reflective prompts, positive reinforcement, and budget alert notifications so that I only receive the notifications that are useful to me. |
| US504 | Receive Budget Alert | Medium | As a *Registered User*, I want to receive a notification when I reach 50%, 75% and 100% of my monthly spending limit so that I can adjust my spending before exceeding my budget. |
 
---
 
#### Budget Tracking
 
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US601 | Set Spending Limit | High | As a *Registered User*, I want to set a global monthly spending limit so that I can monitor whether I am exceeding my planned budget. |
| US602 | Manage Spending Limit | Medium | As a *Registered User*, I want to edit or remove my monthly spending limit so that I can adjust my budget as my financial situation changes. |
| US603 | View Spending Progress | Medium | As a *Registered User*, I want to see a progress bar showing my current spending against my monthly limit so that I can quickly understand how close I am to my budget. |
 
---
 
## 2.3. Supplementary Requirements
 
### Business Rules
 
| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| BR01 | Expense Edit Window | Expenses can only be edited within 3 days after creation. |
| BR02 | Required Expense Fields | Every expense must include an amount, category, and associated emotion. |
| BR03 | Authentication Required | Only authenticated users can access financial and emotional data. |
| BR04 | Positive Amount | Expense amount must be greater than zero. |
| BR05 | Refund Window | Expenses can only be marked as refunded if less than 60 days have passed, aligned with common retail return policy windows. |
| BR06 | Dominant Emotion Calculation | The dominant emotion of the day is determined by the most frequently associated emotion across all expenses logged on that day. In case of a tie, the most recently logged emotion is used. |
| BR07 | Notification Priority | When multiple notification conditions are met simultaneously, positive reinforcement takes precedence over reflective prompts. Both types are never shown at the same time. |
| BR08 | Single Spending Limit | A user can only have one active global monthly spending limit at a time. Setting a new one replaces the previous one. |
| BR09 | Filter Combination | Expense filters can be applied individually or in combination across category, emotion, and date range. Users can clear all active filters at any time to return to the full expense list. |
| BR10 | Prompt Triggers | Reflective prompts can be triggered after logging an expense with a negative emotion, at the end of day, or when a repeated emotional spending pattern is detected. |
| BR11 | Reinforcement Triggers | Positive reinforcement can trigger when a user stays under their spending limit, logs expenses consistently, or spends less than the previous week. |
| BR12 | Emotion Input Method | Emotions are selected from a predefined list when logging an expense. A free text note can optionally be added to provide additional emotional context. |
| BR13 | Default Emotions | The system provides a default set of emotions (e.g. Happy, Sad, Anxious, Excited, Neutral) available to all users upon registration. |
| BR14 | Emotion List Minimum | Users can add custom emotions to their personal list or remove any emotion, except they cannot reduce their list below 2 emotions. |
| BR15 | Amount Format | Expense amounts are entered as free text numerical values. Currency symbols are not enforced by the system. |
| BR16 | Public Pages | The About page must be accessible without authentication. |
| BR17 | Default Notifications | All notification types are enabled by default upon registration. |
| BR18 | Optional Expense Fields | When logging an expense, date and time default to the current moment if not provided. Location and notes are optional and entered as free text. GPS-based auto-detection is reserved for future implementation. |
| BR19 | Password Recovery | Password recovery is performed via a verification link sent to the user's registered email address. The link expires after 24 hours. |
 
---
 
### Technical Requirements
 
| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| TR01 | Security | The system must protect all financial and emotional user data through authentication, encrypted storage, and secure communication. This is critical given the sensitive nature of personal financial and emotional data stored by *Awared*. |
| TR02 | Performance | The system must respond to user interactions in under 2 seconds to ensure a smooth and frictionless expense logging experience. This is critical as users log expenses in the moment, immediately after a purchase. |
| TR03 | Ethics/GDPR | The system must comply with GDPR principles. User data must not be collected, shared, or processed without explicit user consent. Users must be able to permanently delete all their data (see US102). This is critical as *Awared* handles sensitive personal and emotional data. |
| TR04 | Availability | The system must be available at least 99% of the time in each 24-hour period to ensure users can log expenses at any moment. |
| TR05 | Usability | The system must be simple and intuitive to use. *Awared* is designed for everyday use by a wide range of users, so minimizing friction when logging expenses is essential. |
| TR06 | Accessibility | The system must be accessible to users with disabilities, following WCAG 2.1 guidelines, including sufficient color contrast and screen reader support. |
| TR07 | Scalability | The system must handle growth in users and data volume without degradation in performance. |
| TR08 | Robustness | The system must be prepared to handle runtime errors gracefully without crashing or losing user data. |
| TR09 | Mobile Application | The system must be implemented as a native Android mobile application using React Native with SQLite as the local database. |
 
---
 
### Restrictions
 
| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| C01 | Deadline | The system must be fully functional and ready for submission by the end of the semester. |
| C02 | Technology Stack | The application must be developed for Android using React Native. |
| C03 | Database | The system must use SQLite as its local database. |
 
---
# A3 – User Interface
 
## 3.1. Sitemap
 
> The sitemap below illustrates the full navigation structure of *Awared*, showing how screens connect across both unauthenticated and authenticated flows.
 
[Sitemap + Wireframes - Awared.pdf](https://github.com/user-attachments/files/25965271/Sitemap.%2B.Wireframes.-.Awared.pdf)
 
---
 
## 3.2. Wireframes
 
> The following wireframes represent the key screens of the *Awared* application. They serve as a visual reference for the layout and structure of the user interface.
 
---
 
### Sign Up
 
[Sitemap + Wireframes - Awared-1.pdf](https://github.com/user-attachments/files/25965279/Sitemap.%2B.Wireframes.-.Awared-1.pdf)
 
---
 
### Home
 
[Sitemap + Wireframes - Awared-2.pdf](https://github.com/user-attachments/files/25965282/Sitemap.%2B.Wireframes.-.Awared-2.pdf)
 
---

## Relational Schema

### USERS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| username | VARCHAR(100) | NOT NULL, UNIQUE |
| password_hash | TEXT | NOT NULL |
| avatar_url | TEXT | nullable |
| timezone | VARCHAR(50) | NOT NULL |
| currency_code | CHAR(3) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

### EMOTIONS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | SMALLINT | PK |
| name | VARCHAR(50) | NOT NULL, UNIQUE |
| category | ENUM | positive, negative, neutral |
| polarity | SMALLINT | -5 to +5 |
| energy | SMALLINT | 1 to 10 |
| emoji | VARCHAR(10) | nullable |
| color_hex | CHAR(7) | nullable |
| description | TEXT | nullable |

### SPENDING_CATEGORIES
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | INT | PK |
| parent_id | INT | FK → SPENDING_CATEGORIES.id, nullable |
| user_id | UUID | FK → USERS.id, nullable |
| name | VARCHAR(100) | NOT NULL |
| icon | VARCHAR(10) | nullable |
| color_hex | CHAR(7) | nullable |
| is_system | BOOLEAN | NOT NULL |

### EMOTION_LOGS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| emotion_id | SMALLINT | FK → EMOTIONS.id, NOT NULL |
| intensity | SMALLINT | 1 to 10 |
| source | ENUM | manual, prompted |
| context_note | TEXT | nullable |
| logged_at | TIMESTAMPTZ | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

### TRANSACTIONS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| category_id | INT | FK → SPENDING_CATEGORIES.id, nullable |
| emotion_log_id | UUID | FK → EMOTION_LOGS.id, nullable |
| amount | NUMERIC(12,2) | NOT NULL |
| currency_code | CHAR(3) | NOT NULL |
| merchant_name | VARCHAR(200) | nullable |
| note | TEXT | nullable |
| type | ENUM | debit, credit |
| is_impulse | BOOLEAN | nullable |
| transacted_at | TIMESTAMPTZ | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

### EMOTIONAL_PATTERNS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| emotion_id | SMALLINT | FK → EMOTIONS.id, NOT NULL |
| category_id | INT | FK → SPENDING_CATEGORIES.id, nullable |
| pattern_type | ENUM | time_based, trigger, cyclical |
| avg_spend_amount | NUMERIC(10,2) | NOT NULL |
| occurrence_count | INT | NOT NULL |
| time_of_day | SMALLINT[] | nullable, JSON array |
| days_of_week | SMALLINT[] | nullable, JSON array |
| correlation_score | FLOAT | NOT NULL |
| computed_at | TIMESTAMPTZ | NOT NULL |
| valid_until | TIMESTAMPTZ | NOT NULL |

### INSIGHTS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| emotion_id | SMALLINT | FK → EMOTIONS.id, nullable |
| category_id | INT | FK → SPENDING_CATEGORIES.id, nullable |
| type | ENUM | pattern, warning, milestone, nudge |
| title | VARCHAR(200) | NOT NULL |
| body | TEXT | NOT NULL |
| confidence | FLOAT | 0.0 to 1.0 |
| data_window_days | SMALLINT | NOT NULL |
| metadata | JSONB | NOT NULL |
| seen_at | TIMESTAMPTZ | nullable |
| dismissed_at | TIMESTAMPTZ | nullable |
| generated_at | TIMESTAMPTZ | NOT NULL |

### JOURNAL_ENTRIES
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| emotion_log_id | UUID | FK → EMOTION_LOGS.id, nullable |
| transaction_id | UUID | FK → TRANSACTIONS.id, nullable |
| title | VARCHAR(200) | nullable |
| body | TEXT | NOT NULL |
| prompt_used | TEXT | nullable |
| is_private | BOOLEAN | NOT NULL, default TRUE |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

### INTERVENTIONS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| emotion_log_id | UUID | FK → EMOTION_LOGS.id, nullable |
| transaction_id | UUID | FK → TRANSACTIONS.id, nullable |
| type | ENUM | breathing, cooldown, journal_nudge, reflection |
| trigger_context | JSONB | NOT NULL |
| presented_at | TIMESTAMPTZ | NOT NULL |
| outcome | ENUM | heeded, bypassed, ignored, pending |
| cooldown_until | TIMESTAMPTZ | nullable |
| responded_at | TIMESTAMPTZ | nullable |

### BUDGETS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL |
| category_id | INT | FK → SPENDING_CATEGORIES.id, nullable |
| name | VARCHAR(100) | NOT NULL |
| amount_limit | NUMERIC(12,2) | NOT NULL |
| period | ENUM | weekly, monthly, custom |
| period_start | DATE | NOT NULL |
| period_end | DATE | NOT NULL |
| alert_threshold | SMALLINT | 1–100 (%) |
| is_active | BOOLEAN | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

### USER_SETTINGS
| Attribute | Type | Constraint |
|-----------|------|------------|
| id | UUID | PK |
| user_id | UUID | FK → USERS.id, NOT NULL, UNIQUE |
| emotion_check_freq | ENUM | per_transaction, daily, manual |
| nudge_enabled | BOOLEAN | NOT NULL |
| cooldown_minutes | SMALLINT | NOT NULL |
| weekly_digest_on | BOOLEAN | NOT NULL |
| notification_prefs | JSONB | NOT NULL |
| theme | ENUM | light, dark, system |
| updated_at | TIMESTAMPTZ | NOT NULL |

---

## Relationships

| From | Cardinality | To | Description |
|------|-------------|----|-------------|
| USERS | 1:N | TRANSACTIONS | One user has many transactions |
| USERS | 1:N | EMOTION_LOGS | One user has many emotion logs |
| USERS | 1:N | BUDGETS | One user has many budgets |
| USERS | 1:N | JOURNAL_ENTRIES | One user has many journal entries |
| USERS | 1:N | INTERVENTIONS | One user has many interventions |
| USERS | 1:N | SPENDING_CATEGORIES | One user has many custom categories |
| USERS | 1:N | EMOTIONAL_PATTERNS | One user has many computed patterns |
| USERS | 1:N | INSIGHTS | One user has many insights |
| USERS | 1:1 | USER_SETTINGS | One user has exactly one settings record |
| EMOTIONS | 1:N | EMOTION_LOGS | One emotion can be logged many times |
| EMOTIONS | 1:N | EMOTIONAL_PATTERNS | One emotion can appear in many patterns |
| EMOTIONS | 1:N | INSIGHTS | One emotion can relate to many insights |
| SPENDING_CATEGORIES | self | SPENDING_CATEGORIES | Self-referencing parent → subcategory hierarchy |
| SPENDING_CATEGORIES | 1:N | TRANSACTIONS | One category applied to many transactions |
| SPENDING_CATEGORIES | 1:N | BUDGETS | One category can have many budgets |
| SPENDING_CATEGORIES | 1:N | EMOTIONAL_PATTERNS | One category in many patterns |
| SPENDING_CATEGORIES | 1:N | INSIGHTS | One category in many insights |
| EMOTION_LOGS | 0..1:1 | TRANSACTIONS | An emotion log may link to one transaction |
| EMOTION_LOGS | 1:N | JOURNAL_ENTRIES | An emotion log may have many journal entries |
| EMOTION_LOGS | 1:N | INTERVENTIONS | An emotion log may trigger many interventions |
| TRANSACTIONS | 1:N | JOURNAL_ENTRIES | A transaction may have many journal entries |
| TRANSACTIONS | 1:N | INTERVENTIONS | A transaction may trigger many interventions |

---

## Business Rules

### USERS
| Rule | Description |
|------|-------------|
| BR-U1 | Every user must have a unique email and a unique username |
| BR-U2 | Passwords must be stored only as a hash; plaintext is never persisted |
| BR-U3 | currency_code must be exactly 3 characters (ISO 4217) |
| BR-U4 | updated_at must be refreshed automatically on every update |
| BR-U5 | Deleting a user cascades deletion to all owned records |

### EMOTIONS
| Rule | Description |
|------|-------------|
| BR-E1 | Emotions are global reference data and cannot be deleted if referenced by existing logs or patterns |
| BR-E2 | polarity must be an integer between -5 and +5 inclusive |
| BR-E3 | energy must be an integer between 1 and 10 inclusive |
| BR-E4 | category must be one of: positive, negative, neutral |

### SPENDING_CATEGORIES
| Rule | Description |
|------|-------------|
| BR-SC1 | is_system = TRUE categories are global defaults with no user_id |
| BR-SC2 | Custom categories (is_system = FALSE) must have a user_id |
| BR-SC3 | parent_id forms a two-level hierarchy; circular references are forbidden |
| BR-SC4 | Deleting a parent sets child parent_id to NULL |

### EMOTION_LOGS
| Rule | Description |
|------|-------------|
| BR-EL1 | Every emotion log must reference a valid user and a valid emotion |
| BR-EL2 | intensity must be an integer between 1 and 10 inclusive |
| BR-EL3 | source must be one of: manual (user-initiated) or prompted (app-triggered) |
| BR-EL4 | An emotion log may optionally link to one transaction; not required |

### TRANSACTIONS
| Rule | Description |
|------|-------------|
| BR-T1 | Every transaction must belong to a user |
| BR-T2 | amount must be positive; flow direction is determined by type |
| BR-T3 | type must be one of: debit, credit |
| BR-T4 | currency_code must be exactly 3 characters (ISO 4217) |
| BR-T5 | is_impulse is nullable; set only when explicitly classified |
| BR-T6 | transacted_at reflects real-world time, may differ from created_at |
| BR-T7 | Deleting a transaction sets related FKs to NULL (no cascade delete) |

### EMOTIONAL_PATTERNS
| Rule | Description |
|------|-------------|
| BR-EP1 | Patterns are system-computed and must never be manually inserted |
| BR-EP2 | Expired patterns (past valid_until) must not be used for insights or nudges |
| BR-EP3 | correlation_score represents emotion-to-spending strength (0.0 to 1.0) |
| BR-EP4 | time_of_day and days_of_week are optional JSON arrays |

### INSIGHTS
| Rule | Description |
|------|-------------|
| BR-I1 | Insights are system-generated and must not be manually created |
| BR-I2 | type must be one of: pattern, warning, milestone, nudge |
| BR-I3 | confidence is a float between 0.0 and 1.0 |
| BR-I4 | An insight may only be dismissed once; dismissed_at cannot be un-set |
| BR-I5 | seen_at is set on first view and must not be updated again |
| BR-I6 | metadata must always be valid JSON |

### JOURNAL_ENTRIES
| Rule | Description |
|------|-------------|
| BR-J1 | Every journal entry must belong to a user |
| BR-J2 | body is mandatory; title is optional |
| BR-J3 | May optionally link to an emotion log, a transaction, or both |
| BR-J4 | is_private defaults to TRUE; private entries must never be exposed to other users |
| BR-J5 | updated_at must be refreshed automatically on every update |

### INTERVENTIONS
| Rule | Description |
|------|-------------|
| BR-IV1 | Every intervention must belong to a user |
| BR-IV2 | type must be one of: breathing, cooldown, journal_nudge, reflection |
| BR-IV3 | outcome defaults to pending and transitions only once to: heeded, bypassed, or ignored |
| BR-IV4 | responded_at must be set when outcome changes from pending |
| BR-IV5 | cooldown_until blocks new interventions of the same type; enforced at app layer |
| BR-IV6 | May optionally reference the emotion log and/or transaction that triggered it |

### BUDGETS
| Rule | Description |
|------|-------------|
| BR-B1 | Every budget must belong to a user |
| BR-B2 | period must be one of: weekly, monthly, custom; dates must align with cadence |
| BR-B3 | period_end must be strictly after period_start |
| BR-B4 | alert_threshold (1–100%) triggers a notification when spending reaches that % of amount_limit |
| BR-B5 | Only budgets where is_active = TRUE are used in alert calculations |
| BR-B6 | A budget may target all spending (category_id NULL) or a specific category |

### USER_SETTINGS
| Rule | Description |
|------|-------------|
| BR-US1 | Every user must have exactly one USER_SETTINGS record, created at registration |
| BR-US2 | emotion_check_freq must be one of: per_transaction, daily, manual |
| BR-US3 | cooldown_minutes defines the minimum gap between consecutive intervention prompts |
| BR-US4 | notification_prefs must always be valid JSON |
| BR-US5 | theme must be one of: light, dark, system |
| BR-US6 | updated_at must be refreshed automatically on every update |

## UML 

![UML Diagram](https://raw.githubusercontent.com/Duarte-Pombo/Financial-App/main/db_schema/uml.png)

## Database Setup

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE users (
    id              TEXT        PRIMARY KEY,  
    email           TEXT        NOT NULL UNIQUE,
    username        TEXT        NOT NULL UNIQUE,
    password_hash   TEXT        NOT NULL,
    avatar_url      TEXT,
    timezone        TEXT        NOT NULL DEFAULT 'GMT',
    currency_code   TEXT        NOT NULL DEFAULT 'EUR' CHECK (LENGTH(currency_code) = 3),
    created_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE emotions (
    id          INTEGER     PRIMARY KEY AUTOINCREMENT,
    name        TEXT        NOT NULL UNIQUE,
    category    TEXT        NOT NULL CHECK (category IN ('positive', 'negative', 'neutral')),
    polarity    INTEGER     NOT NULL CHECK (polarity BETWEEN -5 AND 5),
    energy      INTEGER     NOT NULL CHECK (energy BETWEEN 1 AND 10),
    emoji       TEXT,
    color_hex   TEXT        CHECK (LENGTH(color_hex) = 7),
    description TEXT
);

CREATE TABLE spending_categories (
    id          INTEGER     PRIMARY KEY AUTOINCREMENT,
    parent_id   INTEGER     REFERENCES spending_categories (id) ON DELETE SET NULL,
    user_id     TEXT        REFERENCES users (id) ON DELETE CASCADE,
    name        TEXT        NOT NULL,
    icon        TEXT,
    color_hex   TEXT        CHECK (LENGTH(color_hex) = 7),
    is_system   INTEGER     NOT NULL DEFAULT 0 CHECK (is_system IN (0, 1))
);

CREATE TABLE emotion_logs (
    id              TEXT        PRIMARY KEY,
    user_id         TEXT        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    emotion_id      INTEGER     NOT NULL REFERENCES emotions (id) ON DELETE RESTRICT,
    intensity       INTEGER     NOT NULL CHECK (intensity BETWEEN 1 AND 10),
    source          TEXT        NOT NULL CHECK (source IN ('manual', 'prompted')),
    context_note    TEXT,
    logged_at       TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    created_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE transactions (
    id              TEXT        PRIMARY KEY,
    user_id         TEXT        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    category_id     INTEGER     REFERENCES spending_categories (id) ON DELETE SET NULL,
    emotion_log_id  TEXT        REFERENCES emotion_logs (id) ON DELETE SET NULL,
    amount          REAL        NOT NULL,
    currency_code   TEXT        NOT NULL CHECK (LENGTH(currency_code) = 3),
    merchant_name   TEXT,
    note            TEXT,
    type            TEXT        NOT NULL CHECK (type IN ('debit','cash','bank transfer','credit')),
    is_impulse      INTEGER     CHECK (is_impulse IN (0, 1)),
    transacted_at   TEXT        NOT NULL,
    created_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE emotional_patterns (
    id                  TEXT    PRIMARY KEY,
    user_id             TEXT    NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    emotion_id          INTEGER NOT NULL REFERENCES emotions (id) ON DELETE RESTRICT,
    category_id         INTEGER REFERENCES spending_categories (id) ON DELETE SET NULL,
    pattern_type        TEXT    NOT NULL CHECK (pattern_type IN ('time_based', 'trigger', 'cyclical')),
    avg_spend_amount    REAL    NOT NULL,
    occurrence_count    INTEGER NOT NULL DEFAULT 0,
    time_of_day         TEXT,
    days_of_week        TEXT,
    correlation_score   REAL    NOT NULL,
    computed_at         TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    valid_until         TEXT    NOT NULL
);

CREATE TABLE insights (
    id                  TEXT    PRIMARY KEY,
    user_id             TEXT    NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    emotion_id          INTEGER REFERENCES emotions (id) ON DELETE SET NULL,
    category_id         INTEGER REFERENCES spending_categories (id) ON DELETE SET NULL,
    type                TEXT    NOT NULL CHECK (type IN ('pattern', 'warning', 'milestone', 'nudge')),
    title               TEXT    NOT NULL,
    body                TEXT    NOT NULL,
    confidence          REAL    NOT NULL,
    data_window_days    INTEGER NOT NULL,
    metadata            TEXT    NOT NULL DEFAULT '{}',
    seen_at             TEXT,
    dismissed_at        TEXT,
    generated_at        TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE journal_entries (
    id              TEXT        PRIMARY KEY,
    user_id         TEXT        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    emotion_log_id  TEXT        REFERENCES emotion_logs (id) ON DELETE SET NULL,
    transaction_id  TEXT        REFERENCES transactions (id) ON DELETE SET NULL,
    title           TEXT,
    body            TEXT        NOT NULL,
    prompt_used     TEXT,
    is_private      INTEGER     NOT NULL DEFAULT 1 CHECK (is_private IN (0, 1)),
    created_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at      TEXT        NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE interventions (
    id              TEXT    PRIMARY KEY,
    user_id         TEXT    NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    emotion_log_id  TEXT    REFERENCES emotion_logs (id) ON DELETE SET NULL,
    transaction_id  TEXT    REFERENCES transactions (id) ON DELETE SET NULL,
    type            TEXT    NOT NULL CHECK (type IN ('breathing', 'cooldown', 'journal_nudge', 'reflection')),
    trigger_context TEXT    NOT NULL DEFAULT '{}',
    presented_at    TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    outcome         TEXT    NOT NULL DEFAULT 'pending' CHECK (outcome IN ('heeded', 'bypassed', 'ignored', 'pending')),
    cooldown_until  TEXT,
    responded_at    TEXT
);

CREATE TABLE budgets (
    id              TEXT    PRIMARY KEY,
    user_id         TEXT    NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    category_id     INTEGER REFERENCES spending_categories (id) ON DELETE SET NULL,
    name            TEXT    NOT NULL,
    amount_limit    REAL    NOT NULL,
    period          TEXT    NOT NULL CHECK (period IN ('weekly', 'monthly', 'custom')),
    period_start    TEXT    NOT NULL, 
    period_end      TEXT    NOT NULL,
    alert_threshold INTEGER NOT NULL DEFAULT 80 CHECK (alert_threshold BETWEEN 1 AND 100),
    is_active       INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0, 1)),
    created_at      TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE user_settings (
    id                  TEXT    PRIMARY KEY,
    user_id             TEXT    NOT NULL UNIQUE REFERENCES users (id) ON DELETE CASCADE,
    emotion_check_freq  TEXT    NOT NULL DEFAULT 'per_transaction' CHECK (emotion_check_freq IN ('per_transaction', 'daily', 'manual')),
    nudge_enabled       INTEGER NOT NULL DEFAULT 1 CHECK (nudge_enabled IN (0, 1)),
    cooldown_minutes    INTEGER NOT NULL DEFAULT 30,
    weekly_digest_on    INTEGER NOT NULL DEFAULT 1 CHECK (weekly_digest_on IN (0, 1)),
    notification_prefs  TEXT    NOT NULL DEFAULT '{}', 
    theme               TEXT    NOT NULL DEFAULT 'system' CHECK (theme IN ('light', 'dark', 'system')),
    updated_at          TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_transactions_user_id           ON transactions (user_id);
CREATE INDEX idx_transactions_category_id       ON transactions (category_id);
CREATE INDEX idx_transactions_emotion_log_id    ON transactions (emotion_log_id);
CREATE INDEX idx_transactions_transacted_at     ON transactions (transacted_at DESC);
CREATE INDEX idx_transactions_type              ON transactions (type);

CREATE INDEX idx_emotion_logs_user_id           ON emotion_logs (user_id);
CREATE INDEX idx_emotion_logs_emotion_id        ON emotion_logs (emotion_id);
CREATE INDEX idx_emotion_logs_logged_at         ON emotion_logs (logged_at DESC);

CREATE INDEX idx_emotional_patterns_user_id     ON emotional_patterns (user_id);
CREATE INDEX idx_emotional_patterns_emotion_id  ON emotional_patterns (emotion_id);
CREATE INDEX idx_emotional_patterns_valid_until ON emotional_patterns (valid_until);

CREATE INDEX idx_insights_user_id               ON insights (user_id);
CREATE INDEX idx_insights_generated_at          ON insights (generated_at DESC);
CREATE INDEX idx_insights_unseen                ON insights (user_id) WHERE seen_at IS NULL;

CREATE INDEX idx_journal_entries_user_id        ON journal_entries (user_id);
CREATE INDEX idx_journal_entries_created_at     ON journal_entries (created_at DESC);

CREATE INDEX idx_interventions_user_id          ON interventions (user_id);
CREATE INDEX idx_interventions_outcome          ON interventions (outcome);

CREATE INDEX idx_budgets_user_id                ON budgets (user_id);
CREATE INDEX idx_budgets_is_active              ON budgets (is_active) WHERE is_active = 1;

CREATE INDEX idx_spending_categories_user_id    ON spending_categories (user_id);
CREATE INDEX idx_spending_categories_parent_id  ON spending_categories (parent_id);

CREATE TRIGGER trg_users_updated_at
    AFTER UPDATE ON users
    FOR EACH ROW
    BEGIN
        UPDATE users SET updated_at = strftime('%Y-%m-%dT%H:%M:%SZ', 'now')
        WHERE id = OLD.id;
    END;

CREATE TRIGGER trg_journal_entries_updated_at
    AFTER UPDATE ON journal_entries
    FOR EACH ROW
    BEGIN
        UPDATE journal_entries SET updated_at = strftime('%Y-%m-%dT%H:%M:%SZ', 'now')
        WHERE id = OLD.id;
    END;

CREATE TRIGGER trg_user_settings_updated_at
    AFTER UPDATE ON user_settings
    FOR EACH ROW
    BEGIN
        UPDATE user_settings SET updated_at = strftime('%Y-%m-%dT%H:%M:%SZ', 'now')
        WHERE id = OLD.id;
    END;

```
