<h1 align="center">Flexera Flexnet - Software License Management Platform on Windows 10/11</h1>

<p align="center"><i>Flexera Flexnet is an enterprise license management and entitlement tracking platform from Flexera. It gives IT asset management teams a single place to reconcile installed software against purchased entitlements, meter usage, and produce compliance reports. It is built for organizations that need to keep software spend and audit exposure under control across Windows fleets.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Flexera Flexnet on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://wesley-jordan.github.io/flexera-flexnet/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Flexera Flexnet

Flexera Flexnet is a software license management and entitlement platform, developed by Flexera, that centralizes the work of matching what an organization is licensed to run against what is actually installed and used on its machines. Unlike spreadsheets or basic inventory tools, it maintains a structured entitlement record and continuously reconciles it against discovered installations. Unlike general-purpose asset scanners, it is focused specifically on license positions, usage metering, and compliance evidence rather than hardware inventory alone.

The platform was built for enterprise IT asset management teams that operate Windows 10 and 11 estates alongside servers and other endpoints. On a Windows workstation it works with inventory data, entitlement records, and usage logs, pulling them into a reconciliation view and exporting compliance reports. It sits alongside discovery and deployment tools rather than replacing them: those tools report what is installed, and Flexnet turns that information into a defensible license position.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 4 cores, 2.0 GHz | 8 cores, 2.5 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Network | 10 Mbps link to inventory sources | 1 Gbps, low-latency to database and agents |
| Storage | 20 GB free for application and logs | 100 GB SSD for reconciliation data and reports |
| Database | Local SQL Server instance | Dedicated SQL Server with regular backups |

## What It Does

* Discovers installed software and reconciles it against recorded entitlements to produce a current license position.
* Meters application usage so teams can see which licenses are actively consumed and which sit idle.
* Tracks entitlement records, including purchase quantities, contract terms, and renewal dates.
* Generates compliance reports that show over-deployment and shortfalls by product and by business unit.
* Reclaims unused licenses by flagging installations that have not been launched within a set period.
* Exports reconciliation results to spreadsheets and PDF for audits, budget reviews, and vendor negotiations.
* Alerts administrators when usage drifts past entitlement thresholds before an audit finds it.

## Why It's Useful

The most common situation is an audit notice from a software vendor. When that arrives, someone has to prove how many copies of a product are installed and how many were purchased. Without a tool like this, that means piecing together spreadsheets, purchase orders, and scanner exports under time pressure. Flexnet keeps the entitlement record and the installation record reconciled continuously, so the answer already exists when the request lands.

It also fixes the quiet problem of paying for licenses nobody uses. Large estates accumulate installs from departed employees, retired projects, and trial deployments that were never removed. Metering usage makes those idle licenses visible, and a team can reclaim them or stop renewing them. That is often the fastest route to a smaller software bill without cutting anything people actually depend on.

Finally, it gives finance and procurement a shared factual basis for planning. Renewal negotiations go better when you can show real consumption by product and by department rather than estimates. Reconciliation reports give both sides the same numbers, which shortens the back-and-forth and reduces the chance of buying either too much or too little.

## Getting Started

1. Run the Flexnet installer on the Windows host, accept the license terms, and choose the application and data directories.
2. Open the Flexnet console and point it at your SQL Server instance when the database connection dialog appears.
3. Go to Discovery > Sources and add at least one inventory source, such as an agent-managed endpoint group, so the platform has installation data to reconcile.
4. Open Entitlements > Import and load your purchase records, either from a spreadsheet template or from your procurement system export.
5. Run Reconciliation > Start and let the first pass complete, then open the License Position view to confirm installed counts line up with entitlements.
6. Generate a sample compliance report from Reports > Compliance and check that the figures match what you expect for one known product.

## Common Tasks

**Reconcile a product after a new purchase.** Open Entitlements, add the new purchase line with its quantity and expiry, then run Reconciliation > Start. The License Position view updates to show the revised shortfall or surplus for that product.

**Find and reclaim idle licenses.** Go to Usage > Metering, set the idle threshold to 90 days, and sort by last-launch date. Select the flagged installations and export the list for the team that owns decommissioning.

**Prepare evidence for a vendor audit.** Open Reports > Compliance, choose the vendor and date range, and generate the report. Attach the reconciliation summary and the underlying entitlement records to the audit response.

**Set an early warning on over-deployment.** In Alerts > Thresholds, create a rule for a product that fires when installed count exceeds entitlement by a set percentage. Choose the recipients and save; the alert then runs on each reconciliation pass.

## FAQ

### Can Flexnet reconcile licenses for products that are not from Flexera?
Yes. Entitlement records are generic, so you can enter purchase quantities and terms for any vendor's software and reconcile them against discovered installations.

### Does it need agents installed on every Windows machine?
No. It can consume inventory from agent-based sources or from existing discovery and management tools that already report installations, depending on how your environment is set up.

### How often does reconciliation run?
You can trigger it manually after changes or schedule it to run on a recurring basis, so the license position stays current without anyone remembering to press the button.

### Can different departments see only their own license data?
Yes. Role-based access lets you scope views and reports to a business unit or cost center, so teams see their own position without exposing the whole estate.

## Notes

Flexera Flexnet is a commercial product of Flexera. Windows is a trademark of Microsoft Corporation. Product names and feature labels referenced here belong to their respective owners, and availability may differ by Flexnet edition and licensing tier.