# Battery Warranty Claims Dashboard

A single-page dashboard for staff to view and update battery warranty claims. Built for the Megamp internship technical task (Software).

## Live demo

https://isiri056.github.io/megamp-warranty-dashboard/

## About

When a customer's battery fails, a warranty claim is raised and moves through fixed stages: New, Inspection, then Approved or Rejected. This page lets staff see all claims, search and filter them, and move each one to its next stage.

## Features

- 15 made-up sample claims stored inside the page (no backend needed)
- Status panel showing the total and the count in each stage, updating instantly
- Claims table with search by claim number or serial, and a status filter
- Action button moves a claim to its next stage (New to Inspection, then Approve or Reject); closed claims cannot change
- Responsive layout with accessible labels and focus outlines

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

## Files

- `index.html`: the dashboard (HTML, CSS and vanilla JavaScript, no libraries)
- `proposal.pdf`: one-page backend proposal (Azure, PostgreSQL, tables, roles)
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
