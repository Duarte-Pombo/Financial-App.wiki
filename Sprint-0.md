# Requirements Specification and DB Initialization

> Duration: 2 weeks

This sprint focused on designing the User Stories, User interface, Wiremap and Wireframe and all visual elements along with the first iteration of the database - a local host of a sqlite database.

Apart from the start of the backend, no code was written since all team efforts where appointed to designing and making sure the User interface was carefully crafted along with the user's data handeling and storing.

For the next sprint, the team shall focus on designing the first essencial features, colaborating using the Issues table and making sure we maximize productivity through a dinamic and agile workflow. With this, we aim to implement some elements of this sprint in designing our first prototype.

## User Stories

## Wiremap

## Wireframe

## UI (Main Pages)

## Relational Schema

```

USERS ( id [PK], email, username, password_hash, avatar_url,
        timezone, currency_code, created_at, updated_at )

EMOTIONS ( id [PK], name, category, polarity, energy,
           emoji, color_hex, description )

SPENDING_CATEGORIES ( id [PK], parent_id [FK → SPENDING_CATEGORIES.id],
                      user_id [FK → USERS.id],
                      name, icon, color_hex, is_system )

EMOTION_LOGS ( id [PK], user_id [FK → USERS.id],
               emotion_id [FK → EMOTIONS.id],
               intensity, source, context_note,
               logged_at, created_at )

TRANSACTIONS ( id [PK], user_id [FK → USERS.id],
               category_id [FK → SPENDING_CATEGORIES.id],
               emotion_log_id [FK → EMOTION_LOGS.id],
               amount, currency_code, merchant_name, note,
               type, is_impulse, transacted_at, created_at )

EMOTIONAL_PATTERNS ( id [PK], user_id [FK → USERS.id],
                     emotion_id [FK → EMOTIONS.id],
                     category_id [FK → SPENDING_CATEGORIES.id],
                     pattern_type, avg_spend_amount,
                     occurrence_count, time_of_day, days_of_week,
                     correlation_score, computed_at, valid_until )

INSIGHTS ( id [PK], user_id [FK → USERS.id],
           emotion_id [FK → EMOTIONS.id],
           category_id [FK → SPENDING_CATEGORIES.id],
           type, title, body, confidence, data_window_days,
           metadata, seen_at, dismissed_at, generated_at )

JOURNAL_ENTRIES ( id [PK], user_id [FK → USERS.id],
                  emotion_log_id [FK → EMOTION_LOGS.id],
                  transaction_id [FK → TRANSACTIONS.id],
                  title, body, prompt_used, is_private,
                  created_at, updated_at )

INTERVENTIONS ( id [PK], user_id [FK → USERS.id],
                emotion_log_id [FK → EMOTION_LOGS.id],
                transaction_id [FK → TRANSACTIONS.id],
                type, trigger_context, presented_at, outcome,
                cooldown_until, responded_at )

BUDGETS ( id [PK], user_id [FK → USERS.id],
          category_id [FK → SPENDING_CATEGORIES.id],
          name, amount_limit, period, period_start, period_end,
          alert_threshold, is_active, created_at )

USER_SETTINGS ( id [PK], user_id [FK → USERS.id],
                emotion_check_freq, nudge_enabled,
                cooldown_minutes, weekly_digest_on,
                notification_prefs, theme, updated_at )


----------------------------------------------------------------
SUMMARY
----------------------------------------------------------------

USERS ──< TRANSACTIONS             One user has many transactions
USERS ──< EMOTION_LOGS             One user has many emotion logs
USERS ──< BUDGETS                  One user has many budgets
USERS ──< JOURNAL_ENTRIES          One user has many journal entries
USERS ──< INTERVENTIONS            One user has many interventions
USERS ──< SPENDING_CATEGORIES      One user has many custom categories
USERS ──< EMOTIONAL_PATTERNS       One user has many computed patterns
USERS ──< INSIGHTS                 One user has many insights
USERS ──┤ USER_SETTINGS            One user has exactly one settings record

EMOTIONS ──< EMOTION_LOGS          One emotion can be logged many times
EMOTIONS ──< EMOTIONAL_PATTERNS    One emotion can appear in many patterns
EMOTIONS ──< INSIGHTS              One emotion can relate to many insights

SPENDING_CATEGORIES ──< SPENDING_CATEGORIES   Self-referencing hierarchy
                                              (parent → subcategory)
SPENDING_CATEGORIES ──< TRANSACTIONS
SPENDING_CATEGORIES ──< BUDGETS
SPENDING_CATEGORIES ──< EMOTIONAL_PATTERNS
SPENDING_CATEGORIES ──< INSIGHTS

EMOTION_LOGS ──o TRANSACTIONS      An emotion log may link to one transaction
EMOTION_LOGS ──< JOURNAL_ENTRIES   An emotion log may have many journal entries
EMOTION_LOGS ──< INTERVENTIONS     An emotion log may trigger many interventions

TRANSACTIONS ──< JOURNAL_ENTRIES   A transaction may have many journal entries
TRANSACTIONS ──< INTERVENTIONS     A transaction may trigger many interventions
```

## Business Rules

```
  --- USERS ---

  BR-U1   Every user must have a unique email and a unique username.
  BR-U2   A user's password must be stored only as a hash; plaintext
          is never persisted.
  BR-U3   currency_code must be exactly 3 characters (ISO 4217).
  BR-U4   updated_at must be refreshed automatically on every update.
  BR-U5   Deleting a user cascades deletion to all owned records
          (transactions, emotion logs, budgets, journal entries,
          interventions, custom categories, patterns, insights,
          and user settings).


  --- EMOTIONS ---

  BR-E1   Emotions are global reference data; they are not owned
          by any user and cannot be deleted if referenced by
          existing emotion logs or patterns.
  BR-E2   polarity must be an integer between -5 and +5 inclusive.
  BR-E3   energy must be an integer between 1 and 10 inclusive.
  BR-E4   category must be one of: positive, negative, neutral.


  --- SPENDING CATEGORIES ---

  BR-SC1  A category with is_system = TRUE is a global default
          (e.g. Rent, Transport) and is not owned by any user
          (user_id is NULL).
  BR-SC2  Custom categories (is_system = FALSE) must have a
          user_id and belong exclusively to that user.
  BR-SC3  A category may optionally have a parent_id to form a
          two-level hierarchy (e.g. Food → Restaurants).
          Circular references are forbidden at the application layer.
  BR-SC4  Deleting a parent category sets child parent_id to NULL
          (orphans become top-level categories).


  --- EMOTION LOGS ---

  BR-EL1  Every emotion log must reference a valid user and a
          valid emotion.
  BR-EL2  intensity must be an integer between 1 and 10 inclusive.
  BR-EL3  source must be one of: manual, prompted.
            - manual:   user initiated the log themselves.
            - prompted: app triggered a check-in (e.g. post-transaction).
  BR-EL4  An emotion log may optionally be linked to one transaction,
          but a transaction does not require an emotion log.


  --- TRANSACTIONS ---

  BR-T1   Every transaction must belong to a user.
  BR-T2   amount must be a positive value; the direction of money
          flow is determined by type (debit or credit).
  BR-T3   type must be one of: debit, credit.
  BR-T4   currency_code must be exactly 3 characters (ISO 4217).
  BR-T5   is_impulse is nullable; it is set when the user or the
          system explicitly classifies the transaction.
  BR-T6   transacted_at records the real-world time of the
          transaction, which may differ from created_at
          (the time of data entry).
  BR-T7   Deleting a transaction sets related emotion_log_id,
          journal_entry.transaction_id, and
          intervention.transaction_id to NULL (no cascade delete).


  --- EMOTIONAL PATTERNS ---

  BR-EP1  Patterns are system-computed and must never be manually
          inserted by the user.
  BR-EP2  Each pattern has a valid_until timestamp; expired patterns
          must not be used for active insights or nudges.
  BR-EP3  correlation_score represents the statistical strength of
          the emotion-to-spending relationship (0.0 to 1.0).
  BR-EP4  time_of_day and days_of_week are stored as JSON arrays
          and are optional (e.g. [9, 14, 21] for hours,
          [1, 3, 5] for weekday numbers).


  --- INSIGHTS ---

  BR-I1   Insights are system-generated and must not be manually
          created by users.
  BR-I2   type must be one of: pattern, warning, milestone, nudge.
  BR-I3   confidence is a float between 0.0 and 1.0 representing
          how strongly the data supports the insight.
  BR-I4   An insight may only be dismissed once; dismissed_at
          cannot be un-set.
  BR-I5   seen_at is set the first time the user views the insight
          and must not be updated again after that.
  BR-I6   metadata stores supplementary JSON for analytical or
          ML purposes and must always be valid JSON.


  --- JOURNAL ENTRIES ---

  BR-J1   Every journal entry must belong to a user.
  BR-J2   body is mandatory; title is optional.
  BR-J3   A journal entry may optionally link to an emotion log,
          a transaction, or both — but neither is required.
  BR-J4   is_private defaults to TRUE; private entries must never
          be exposed to other users or included in shared reports.
  BR-J5   updated_at must be refreshed automatically on every update.


  --- INTERVENTIONS ---

  BR-IV1  Every intervention must belong to a user.
  BR-IV2  type must be one of: breathing, cooldown, journal_nudge,
          reflection.
  BR-IV3  outcome defaults to pending and must transition to one of:
          heeded, bypassed, ignored — only once.
  BR-IV4  responded_at must be set at the same time outcome changes
          from pending.
  BR-IV5  cooldown_until, when set, defines a period during which
          no new intervention of the same type should be presented
          to the user. The app layer is responsible for enforcing this.
  BR-IV6  An intervention may optionally reference the emotion log
          and/or transaction that triggered it.


  --- BUDGETS ---

  BR-B1   Every budget must belong to a user.
  BR-B2   period must be one of: weekly, monthly, custom.
          For weekly and monthly, period_start and period_end
          must align with the chosen cadence.
  BR-B3   period_end must be strictly after period_start.
  BR-B4   alert_threshold is a percentage (1–100). When cumulative
          spending in the budget's category reaches this percentage
          of amount_limit, the user must be notified.
  BR-B5   Only budgets where is_active = TRUE are considered for
          alert calculations.
  BR-B6   A budget may target all spending (category_id NULL) or
          a specific spending category.


  --- USER SETTINGS ---

  BR-US1  Every user must have exactly one USER_SETTINGS record,
          created automatically at registration.
  BR-US2  emotion_check_freq must be one of: per_transaction,
          daily, manual.
  BR-US3  cooldown_minutes defines the minimum gap (in minutes)
          between consecutive intervention prompts.
  BR-US4  notification_prefs stores channel-specific preferences
          as JSON and must always be valid JSON.
  BR-US5  theme must be one of: light, dark, system.
  BR-US6  updated_at must be refreshed automatically on every update.

```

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
