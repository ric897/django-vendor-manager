# Vendor & Contract Management Dashboard

## Overview

A Django internal tool for tracking vendor relationships, contract terms, renewal dates, and spend. Gives Finance, Legal, and Procurement a single pane of glass into every third-party agreement the company holds.

## Purpose

Companies accumulate vendors fast — SaaS tools, cloud providers, consultants, office suppliers. Without centralized tracking, contracts auto-renew at unfavorable terms, budgets silently overrun, and nobody knows who owns the relationship. This tool fixes that.

## Core Features

### Vendor Registry
- **Central vendor directory**: Name, category, primary contact, account manager, and relationship owner
- **Categorization**: Group vendors by type (SaaS, Infrastructure, Professional Services, Hardware, etc.)
- **Risk tagging**: Flag vendors by data sensitivity level (handles PII, SOC2 status, etc.)
- **Notes and history**: Free-form notes log for tracking conversations, issues, and decisions

### Contract Management
- **Contract records**: Store key terms — start date, end date, auto-renewal clause, cancellation window, payment terms
- **Document storage**: Upload signed contracts, amendments, SOWs, and MSAs
- **Renewal calendar**: Dashboard view of all upcoming renewals sorted by date
- **Auto-reminders**: Email/Slack alerts at configurable intervals before renewal (e.g., 90, 60, 30 days)

### Spend Tracking
- **Budget allocation**: Assign annual/quarterly budgets per vendor or category
- **Spend logging**: Record invoices and payments against contracts
- **Alerts**: Notify stakeholders when spend exceeds thresholds (75%, 90%, 100% of budget)
- **Reports**: Exportable spend-by-vendor and spend-by-category reports

### Approval Workflows
- **New vendor onboarding**: Requestor submits vendor + justification, routed to Finance/Legal for approval
- **Renewal approvals**: Auto-generated approval requests before contract renewals
- **Role-based access**: Procurement can edit, department heads can approve, everyone else can view their vendors

## Technical Direction

- **Auth**: Django auth with role-based permissions (Admin, Finance, Procurement, Viewer)
- **Models**: `Vendor`, `Contract`, `Amendment`, `Invoice`, `Budget`, `ApprovalRequest`, `Document`
- **Async tasks**: Celery for renewal reminders, budget alerts, and digest emails
- **API**: DRF for potential integrations with accounting software (QuickBooks, Xero)
- **Admin**: Heavy use of Django admin for back-office data management

## Project Structure

```
vendormanager/       # Django project settings
apps/
  vendors/           # Vendor profiles and categorization
  contracts/         # Contract records, terms, and documents
  spend/             # Budget tracking, invoices, and alerts
  approvals/         # Approval workflows for new vendors and renewals
templates/           # HTML templates
static/              # CSS, JS, images
```

## Development

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
