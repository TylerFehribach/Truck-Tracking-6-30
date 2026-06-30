# Truck Tracking / PlantTrack Demo

A simple browser-based trailer and pallet tracking demo designed to show how barcode scanning can improve internal material visibility, trailer loading accuracy, and audit tracking.

This project is a proof-of-concept for tracking pallets as they are loaded onto trailers, unloaded from trailers, and searched later by trailer ID, pallet ID, employee, location, or scan history.

## What This App Does

The app allows a user to:

- Open or identify a trailer/load
- Scan or manually enter pallet IDs
- Load pallets onto a trailer
- Unload pallets from a trailer
- Track trailer contents
- Search by trailer, pallet, employee, location, or action
- View open trailers
- View loaded trailers
- View unloaded pallets
- View audit history
- Drill down into trailer and pallet details
- Export audit records to CSV
- Print a trailer/load report

## Home Screen Workflows

The home screen includes three main workflows:

### Track Trailer

Use this to search for a trailer, pallet, employee, location, or scan event.

This view can show:

- Trailer contents
- Trailer summary
- Audit history

### Load Trailer

Use this workflow to:

1. Scan or enter a trailer ID
2. Scan or enter pallet IDs
3. Review the load
4. Close the trailer

### Unload Trailer

Use this workflow to:

1. Select a trailer
2. Scan pallets off the trailer
3. Record the unload reason
4. Record the destination/location
5. Review what remains on the trailer

## Dashboard Drilldowns

The top dashboard metrics are clickable:

### Open Trailers

Shows trailers that are currently open and available for more scans.

### Loaded Trailers

Shows trailers that currently have pallets loaded. You can drill into each trailer to see pallet-level detail.

### Unloaded Pallets

Shows pallets that have been unloaded or removed from trailers.

### Audit Events

Shows every timestamped event recorded by the app, including:

- Trailer opened
- Pallet loaded
- Pallet unloaded
- Trailer closed
- Duplicate blocked
- Failed unload attempts

## Barcode Scanning

The app supports:

- Manual entry
- Standard scanner barcode input
- Camera-based scanning
- QR code scanning

The camera scanner works best when the site is hosted through HTTPS, such as GitHub Pages.

## Barcode Format

Example trailer/load IDs:

```text
TR-A100
TR-B200
TR-C300
TR-D400
```

Example pallet IDs:

```text
PAL-A001
PAL-A002
PAL-A003
PAL-B001
PAL-B002
PAL-C001
PAL-C002
PAL-C003
```

## Suggested Demo Flow

1. Open the website.
2. Click **Load Trailer**.
3. Enter or scan `TR-C300`.
4. Enter or scan:
   - `PAL-C001`
   - `PAL-C002`
   - `PAL-C003`
5. Click **Review Load**.
6. Click **Close Trailer**.
7. Return to the home screen.
8. Click **Loaded Trailers**.
9. Drill into `TR-C300`.
10. Go to **Track Trailer** and search `TR-C300`.

## Duplicate Protection

The app prevents the same pallet from being loaded onto two trailers at the same time.

For example, if `PAL-C001` is already loaded on `TR-C300`, trying to load it again will trigger a blocked duplicate warning.

## Audit Trail

Every major action creates a timestamped audit event.

Audit events include:

- Time
- Action
- Trailer ID
- Pallet ID
- Location or dock door
- Employee
- Note or reason

This creates a basic chain-of-custody record for trailer and pallet movement.

## Current Technical Setup

This is a single-page web app built with:

- HTML
- CSS
- JavaScript

The barcode/camera scanner uses the ZXing browser library through a CDN.

No backend database is currently connected. Data is stored in the browser session while the page is open.

## Production Considerations

For a real company implementation, this concept would likely need:

- User login
- Permanent database storage
- Admin permissions
- Barcode label standards
- Dock door/location barcodes
- Trailer/location master data
- Exception handling
- Supervisor overrides
- Reporting dashboard
- SAP, WMS, or TMS integration

## Recommended Pilot Use Case

A good first pilot would be one outbound dock area.

Example:

```text
Dock doors 10-14
```

Track only:

- Trailer ID
- Pallet ID
- Door/location
- Employee
- Timestamp
- Loaded/unloaded status

The first goal should be simple:

> Know exactly what pallets are on each trailer.

## GitHub Pages Setup

To host this with GitHub Pages:

1. Make sure the main app file is named exactly:

```text
index.html
```

2. Make sure `index.html` is in the root/main folder of the repository.

3. Go to:

```text
Settings → Pages
```

4. Set:

```text
Source: Deploy from a branch
Branch: main
Folder: / root
```

5. Save and wait for GitHub Pages to publish.

Your site should then be available at a URL like:

```text
https://your-username.github.io/your-repo-name/
```

## Important File Naming Note

GitHub Pages requires the homepage file to be named:

```text
index.html
```

## Status

This project is currently a working proof-of-concept/demo, not a production system.

It is intended to demonstrate how internal trailer and pallet visibility could work using barcode scanning and a simple guided workflow.

