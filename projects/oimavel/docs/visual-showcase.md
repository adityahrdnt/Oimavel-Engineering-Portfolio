# Oimavel: Product Visual Showcase

> **Portfolio asset guide** | Product: **Oimavel** | Internal engineering codebase: **SpendMate**
> Status: MVP. Screenshots supplied by the project owner; publication requires privacy review.

## 1. Purpose

Oimavel is a family-oriented expense management web application. This showcase connects visible product workflows to the engineering case studies in this portfolio. It is not a claim of production availability or an independent usability assessment.

## 2. Recommended Gallery

Place approved, redacted screenshots in `../assets/screenshots/` using the filenames below. These links are **planned asset paths** and will work only after the image files are added.

### Dashboard: Family Financial Overview

![Oimavel desktop dashboard](../assets/screenshots/dashboard-desktop.jpg)

The dashboard presents spending summaries, transaction metrics, date-range controls, and recent activity. It illustrates the product's family-workspace context.

**Source screenshot:** `Desktop - dashboard.jpg`.

### Expense History

![Oimavel expense history on desktop](../assets/screenshots/expense-desktop.jpg)

The expense view provides a list of transactions with date-range controls. It is the visible interface for the family-scoped expense use case described in [Expense Management](expense-management.md).

**Source screenshot:** `Desktop - expense.jpg`.

### Add an Expense: Desktop and Mobile

![Oimavel add-expense form on desktop](../assets/screenshots/add-expense-desktop.jpg)

![Oimavel add-expense form on mobile](../assets/screenshots/add-expense-mobile.jpg)

The form exposes description, amount in IDR, category, and expense date. The mobile layout demonstrates the same task in a narrower viewport.

**Source screenshots:** `Desktop - Add Expense.jpg` and `Mobile - Add Expense.jpg`.

### Mobile Dashboard

![Oimavel mobile dashboard](../assets/screenshots/dashboard-mobile.jpg)

The mobile dashboard presents workspace navigation, date-range selection, and spending metrics in a compact layout.

**Source screenshot:** `Mobile - dashboard - 1.jpg`.

### Chat Demo (Simulation Only)

![Oimavel simulated chat interface](../assets/screenshots/chat-demo-mobile.jpg)

The chat-like UI is a **demo simulation**, not an AI assistant, WhatsApp integration, or production messaging service.

**Source screenshot:** `Mobile - Chat Demo - 1.jpg`.

## 3. Optional Gallery After Redaction

These screens can expand the showcase once privacy checks are complete:

| Workflow                 | Source screenshot                                 | Why it may be useful                      | Publication gate                                      |
| ------------------------ | ------------------------------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| Family management        | `Desktop - Family Management.jpg`                 | Illustrates invitations and membership UI | Replace names, email addresses and member identifiers |
| Invitation inbox         | `Desktop - Inbox.jpg`                             | Shows invitation workflow                 | Confirm no personal details                           |
| Account settings         | `Desktop - Account Setting - 1.jpg`               | Shows verification and profile UI         | Redact email, phone number, account names             |
| Sign in and registration | `Desktop - sign in.jpg`, `Desktop - register.jpg` | Shows entry points                        | Remove account credentials and identifiers            |
| Edit expense             | `Mobile - Edit Expense.jpg`                       | Complements CRUD workflow                 | Use synthetic transaction details if needed           |

## 4. Publication Checklist

Before committing images to the public repository:

- [ ] Review every screenshot at full resolution.
- [ ] Remove or replace real names, email addresses, phone numbers, account identifiers, and private family information.
- [ ] Use synthetic transaction amounts/descriptions where necessary and label the imagery as demo data.
- [ ] Crop browser developer-tool chrome and irrelevant UI when it improves clarity.
- [ ] Verify images contain no access tokens, internal endpoints, or other secrets.
- [ ] Confirm image rights and ownership.
- [ ] Compress assets without making labels unreadable.
- [ ] Check every Markdown image link after adding the corresponding file.

**Important:** Blurring is not always reliable for sensitive data. Prefer retaking screenshots with deliberately synthetic accounts and transactions.

## 5. File Mapping for the Public Repository

```text
projects/oimavel/
  docs/
    visual-showcase.md
  assets/
    screenshots/
      dashboard-desktop.jpg
      expenses-desktop.jpg
      add-expense-desktop.jpg
      add-expense-mobile.jpg
      dashboard-mobile.jpg
      chat-demo-mobile.jpg
```

Do not copy unreviewed originals directly into a public commit. Six product screenshots are included in this portfolio. Their contents must be reviewed for privacy and accuracy before the pull request is merged.

## 6. Related Engineering Documentation

- [System Architecture](system-architecture.md)
- [Expense Management](expense-management.md)
- [Authentication & Security](authentication-security.md)
- [Testing Strategy](testing-strategy.md)
- [Engineering Decisions](engineering-decisions.md)

---

_Evidence: screenshots and project documentation supplied by the project owner. Product capabilities beyond the visible screens are documented separately and require code-level verification._
