# Battery Warranty Claims Dashboard

A single-page dashboard for staff to view and update battery warranty claims. Built for the Megamp internship technical task (Software).

## Live Demo

 https://isiri056.github.io/megamp-warranty-dashboard/
 
## About

When a customer's battery fails, a warranty claim is raised and moves through fixed stages: New, Inspection, then Approved or Rejected. This page lets staff see the claims, search and filter them, and move each one to its next stage.

## Features

- 15 made-up sample claims stored inside the page (no backend)
- Summary cards for Total Claims, New, Inspection, Approved, and Rejected, updating instantly
- Search by claim number or serial, plus Status filter, Location filter, and Sort (`Newest`, `Oldest`, `Claim No`)
- Action button moves a claim to its next stage: New to Inspection, then Approve or Reject; closed claims cannot change
- Shows the first 5 claims by default with a "Show all" / "Show less" toggle
- Responsive layout, keyboard-friendly focus outlines, and labelled inputs

## Claim data format

```json
{
  "claimNo": "WC-1001",
  "serial": "MB12-240518-0042",
  "model": "MB-12V-100Ah",
  "city": "Mysuru",
  "date": "2026-11-28",
  "status": "Inspection"
}
```

`status` is one of `New`, `Inspection`, `Approved`, `Rejected`.

## How it works

- `claims` holds the 15 sample claim objects in memory, and `STATUS_FLOW` defines the allowed stage transitions (`New` to `Inspection`, `Inspection` to `Approved` or `Rejected`).
- `getFilteredClaims()` filters `claims` by search query, status, and location, and `sortClaims()` sorts a copy by date or claim number.
- `advanceClaim()` validates the transition against `STATUS_FLOW`, updates the claim's status, and calls `render()`.
- `render()` calls `renderCards()` and `renderTable()` (with `renderActions()` and `formatDisplayDate()`) to redraw the summary cards, header count, and table rows.

## Files

- `index.html`: the dashboard (HTML, CSS and vanilla JavaScript, no libraries)
- `proposal.pdf`: one-page backend proposal
- `notes.txt`: what I would add with more time, and AI tools used

## Run locally

Download or clone the repo and open `index.html` in a browser. No install or build step.

## Backend proposal (summary)

- Hosting on Azure (Static Web Apps, App Service, PostgreSQL)
- Main tables: `claims`, `batteries`, `claim_history`, `users`, `roles`
- Roles (`Viewer`, `Technician`, `Approver`, `Admin`) enforced by the API

See `proposal.pdf` for details.

## Author

Isiri H S, RNS Institute of Technology.
