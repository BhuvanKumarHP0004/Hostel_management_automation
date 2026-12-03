# Hostel Mess Feedback Loop Automation (n8n)

An automated **Hostel Mess Feedback Loop** workflow built with **n8n** and **Google Sheets**. It collects daily student meal feedback via webhook, validates and deduplicates submissions, stores accepted entries in Google Sheets, and generates an on-demand daily summary report for the hostel warden—highlighting low-rated meals, top complaints, and hygiene concerns.

![Hostel Mess Feedback Loop Workflow](./final.png)

---

## Table of Contents

- [Problem & Solution Overview](#problem--solution-overview)
- [Repository Contents](#repository-contents)
- [Workflow Architecture](#workflow-architecture)
  - [1. Student Feedback Flow (`mess-feedback`)](#1-student-feedback-flow-mess-feedback)
  - [2. Warden Report Flow (`mess-report`)](#2-warden-report-flow-mess-report)
- [API Reference](#api-reference)
  - [POST `/webhook/mess-feedback`](#post-webhookmess-feedback)
  - [POST `/webhook/mess-report`](#post-webhookmess-report)
- [Google Sheets Schema](#google-sheets-schema)
- [Setup & Import Instructions](#setup--import-instructions)
- [Validation & Business Rules](#validation--business-rules)

---

## Problem & Solution Overview

Hostel students often face issues with food quality, taste, and hygiene, while informal feedback makes it difficult for hostel management to spot recurring issues or tell whether a complaint affects one student or many.

This automation solves that in three stages:
1. **Collect**: Students submit their roll number, meal (`Breakfast`, `Lunch`, `Snacks`, or `Dinner`), rating (`1`–`5`), optional comment, and optional date.
2. **Validate & Deduplicate**: Invalid submissions are rejected and duplicate submissions (same student, meal, and date) are blocked without overwriting or duplicating stored rows.
3. **Analyze & Report**: On request, the workflow aggregates all accepted feedback for a target date, computes per-meal and overall averages, flags meals with an average rating below `2.5`, surfaces the top 3 complaints, and extracts hygiene-related comments.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`final_ciphers.json`](./final_ciphers.json) | Exported n8n workflow (`Hostel Mess Feedback Loop with AI Summary`) containing both webhook pipelines. |
| [`final.png`](./final.png) | Screenshot of the complete n8n workflow canvas. |
| [`Hostel_Mess_Feedback_Loop.pdf`](./Hostel_Mess_Feedback_Loop.pdf) | Problem statement, API contract, rules, and expected report format specification. |
| [`README.md`](./README.md) | Documentation for setup, architecture, and API usage. |

---

## Workflow Architecture

The workflow in [`final_ciphers.json`](./final_ciphers.json) contains two independent webhook-triggered pipelines sharing a single Google Sheets data store (`Sheet1`).

### 1. Student Feedback Flow (`mess-feedback`)

```text
Webhook Student Feedback (POST /mess-feedback)
  └─▶ Validate & Process Feedback (Code)
        └─▶ Read Sheet For Dup Check (Google Sheets)
              └─▶ check duplicate (Code)
                    └─▶ IF Accepted (IF status == "accepted")
                          ├── true  ──▶ Google Sheets Store (Append Row) ──┐
                          └── false ───────────────────────────────────────┴─▶ Format Feedback Response ──▶ Respond Feedback Status
```

- **`Webhook Student Feedback`**: Listens for `POST` requests at path `mess-feedback` (`responseMode: responseNode`).
- **`Validate & Process Feedback`**:
  - Trims and lowercases `roll_number`.
  - Case-insensitively validates `meal` against `Breakfast`, `Lunch`, `Snacks`, `Dinner` and normalizes capitalization.
  - Validates `rating` as an integer from `1` to `5` (accepts both numbers like `4` and strings like `"4"`).
  - Defaults missing/empty `date` to today's date in `Asia/Kolkata` (`YYYY-MM-DD`).
  - Sets `status` to `"accepted"` or `"rejected"`.
- **`Read Sheet For Dup Check`**: Reads existing rows from Google Sheets (`Sheet1`).
- **`check duplicate`**: Checks if an `"accepted"` row already exists with the same `roll_number`, `meal`, and normalized `date`. If found, sets `status` to `"duplicate"`.
- **`IF Accepted`**: Appends the row via **`Google Sheets Store`** only when `status === "accepted"`.
- **`Format Feedback Response` & `Respond Feedback Status`**: Returns `{ status, message }` to the caller.

### 2. Warden Report Flow (`mess-report`)

```text
Webhook Warden Report (POST /mess-report)
  └─▶ Fetch Day's Data (Code)
        └─▶ Get row(s) in sheet (Google Sheets)
              └─▶ Format Warden Report JSON (Code)
                    └─▶ Respond Warden Report
```

- **`Webhook Warden Report`**: Listens for `POST` requests at path `mess-report` (`responseMode: responseNode`).
- **`Fetch Day's Data`**: Reads `date` from the JSON body (or query parameter `?date=`), defaulting to today's date in `Asia/Kolkata` (`YYYY-MM-DD`).
- **`Get row(s) in sheet`**: Loads all rows from `Sheet1`.
- **`Format Warden Report JSON`**:
  - Filters for rows matching `report_date` with `status === "accepted"`.
  - Computes `total_responses` and `overall_rating` (rounded to 2 decimal places, or `null` if no responses).
  - Computes per-meal statistics in fixed order: `Breakfast`, `Lunch`, `Snacks`, `Dinner` (`average_rating` is `null` if `responses === 0`).
  - Lists meals with `average_rating < 2.5` in `meals_requiring_attention`.
  - Flags comments matching hygiene keywords (`insect`, `hair`, `dirty`, `spoiled`, `bug`, `worm`, `fly`, `utensil`, `cockroach`, `mold`, `rotten`, `unclean`, `unhygienic`, `stale`, etc.) in `hygiene_concerns`.
  - Aggregates non-hygiene comments with `rating <= 3` into `top_complaints` (up to 3, sorted by mention count descending).
- **`Respond Warden Report`**: Returns the structured JSON summary.

---

## API Reference

> Replace `<N8N_BASE_URL>` with your n8n instance URL (e.g., `http://localhost:5678/webhook` for production webhooks or `/webhook-test` when testing in the n8n editor).

### POST `/webhook/mess-feedback`

Submit a single student's meal rating and optional comment.

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `roll_number` | `string` | Yes | Student roll number (trimmed and lowercased automatically). |
| `meal` | `string` | Yes | One of `Breakfast`, `Lunch`, `Snacks`, or `Dinner` (case-insensitive). |
| `rating` | `integer \| string` | Yes | Whole number from `1` to `5` (both `4` and `"4"` are accepted). |
| `comment` | `string` | No | Optional feedback comment about the meal. |
| `date` | `string` (`YYYY-MM-DD`) | No | Date of the meal; defaults to current date in `Asia/Kolkata`. |

#### Example Request

```bash
curl -X POST "<N8N_BASE_URL>/mess-feedback" \
  -H "Content-Type: application/json" \
  -d '{
    "roll_number": "4MC23AI001",
    "meal": "Lunch",
    "rating": 2,
    "comment": "Sambar was watery",
    "date": "2026-11-01"
  }'
```

#### Example Responses

- **Accepted**
  ```json
  {
    "status": "accepted",
    "message": "Feedback recorded successfully."
  }
  ```
- **Duplicate**
  ```json
  {
    "status": "duplicate",
    "message": "The same student already submitted feedback for that meal on that date."
  }
  ```
- **Rejected**
  ```json
  {
    "status": "rejected",
    "message": "Invalid or missing information."
  }
  ```

---

### POST `/webhook/mess-report`

Generate the daily mess summary report for the warden.

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `date` | `string` (`YYYY-MM-DD`) | No | Target date for the report; defaults to current date in `Asia/Kolkata`. Also accepts `?date=YYYY-MM-DD` as a query parameter. |

#### Example Request

```bash
curl -X POST "<N8N_BASE_URL>/mess-report" \
  -H "Content-Type: application/json" \
  -d '{
    "date": "2026-11-01"
  }'
```

#### Example Response

```json
{
  "date": "2026-11-01",
  "total_responses": 20,
  "overall_rating": 3.15,
  "meals": [
    { "meal": "Breakfast", "responses": 5, "average_rating": 4 },
    { "meal": "Lunch", "responses": 6, "average_rating": 2.17 },
    { "meal": "Snacks", "responses": 4, "average_rating": 4 },
    { "meal": "Dinner", "responses": 5, "average_rating": 2.8 }
  ],
  "meals_requiring_attention": ["Lunch"],
  "top_complaints": [
    { "complaint": "Cold food", "mentions": 4 },
    { "complaint": "Watery sambar", "mentions": 3 },
    { "complaint": "Undercooked rice", "mentions": 2 }
  ],
  "hygiene_concerns": [
    "Hair found in lunch curry."
  ]
}
```

---

## Google Sheets Schema

Create a Google Sheet with a tab named **`Sheet1`** and add the following header row in Row 1:

| `roll_number` | `meal` | `rating` | `comment` | `date` | `status` | `message` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

## Setup & Import Instructions

1. **Create the Google Sheet**:
   - Create a new Google Spreadsheet with a sheet tab named `Sheet1`.
   - Add the header columns listed in [Google Sheets Schema](#google-sheets-schema).
2. **Import the Workflow into n8n**:
   - Open your n8n instance.
   - Click **Import from File** (or **Workflows → Add Workflow → Import from File**) and select [`final_ciphers.json`](./final_ciphers.json).
3. **Configure Google Sheets Credentials & Document**:
   - Open the three Google Sheets nodes:
     - `Read Sheet For Dup Check`
     - `Google Sheets Store`
     - `Get row(s) in sheet`
   - Select your own **Google Sheets OAuth2** credential in each node.
   - Update the **Document** (`documentId`) and **Sheet** (`Sheet1`) to point to your newly created spreadsheet.
4. **Activate & Test**:
   - Toggle the workflow **Active** in n8n to enable the production webhook URLs (`/webhook/mess-feedback` and `/webhook/mess-report`).
   - Send test requests using the `curl` commands in the [API Reference](#api-reference).

---

## Validation & Business Rules

- **Timezone**: Missing or empty dates default to `Asia/Kolkata` (`YYYY-MM-DD`).
- **Roll Number**: Required; surrounding whitespace and casing are ignored (`" 4MC23AI001 "` → `"4mc23ai001"`).
- **Meal**: Case-insensitive match against `Breakfast`, `Lunch`, `Snacks`, and `Dinner`.
- **Rating**: Must be a whole number between `1` and `5`.
- **Deduplication**: Only one `"accepted"` feedback entry per `(roll_number, meal, date)` combination is stored.
- **Report Calculations**:
  - Only `"accepted"` rows for the requested date are included.
  - All 4 meals are always returned in fixed order; unrated meals return `average_rating: null`.
  - Averages are rounded to 2 decimal places; meals below `2.5` are flagged in `meals_requiring_attention`.
