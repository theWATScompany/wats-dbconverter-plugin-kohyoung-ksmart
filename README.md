# Koh Young KSMART AOI Plugin

A plugin for the [WATS DB Converter Host](https://github.com/theWATScompany/wats-dbconverter-host) that reads Koh
Young AOI results from the machine's SQL Server databases and sends them to WATS as test and repair reports.

## Integration Details

| Property | Value |
|----------|-------|
| **Category** | WATS DB Converter Host plugin |
| **Vendor** | Koh Young |
| **Equipment** | AOI, with or without KSMART (detected automatically) |
| **Source** | The AOI's SQL Server databases (main database and the weekly `KY_Result_*` databases) |
| **Package** | `Virinco.WATS.DBConverterHost.KohYoung.KSMART-<version>.zip` |
| **Requires** | WATS DB Converter Host 1.0.1 or later |
| **Reports** | Test reports (UUT) per PCB, repair reports (UUR) from the operator's review |

## About

A scan (`TB_AOIPCB` row) covers a whole panel. For each PCB on the panel that has a barcode:

| Report | When |
|---|---|
| AOI test report (UUT) | When the scan is saved. Serial = the PCB's barcode, status = the AOI result for that PCB, one step per component, a count of the flagged components, and the PCB's position on the panel. |
| Repair report (UUR) | When the operator has reviewed a PCB the AOI failed and confirmed the defect. One failure per defect, under the WATS repair code for its defect name (see [Repair codes](#repair-codes)). Needs `ProcessCodeRepair`. |
| "No failure found" repair + second run | When the operator passed a PCB the AOI failed (a false call): a repair report with the "No failure found" code and a passing second AOI run. |

Bad-marked PCBs and PCBs whose barcode wasn't read are not sent. The part number and revision come from the AOI
program name (`PCBModel`), the station from `MachineID`, the operator from the scan's user, the batch from `Lot`.

The PCBs, components and defects are read from the scan's result database (`KY_Result_<year><week>`, named in
`TB_AOIPCB.ResultDBName`). The AOI software creates these itself, one per week, and lists them in `TB_ResultDB`. This
works the same with or without the KSMART tables (`TB_PcbToKsmart`).

## Getting Started

* [What is WATS?](https://wats.com)
* [WATS Documentation](https://support.wats.com)
* [WATS DB Converter Host](https://github.com/theWATScompany/wats-dbconverter-host)

## Download

Download the plugin package from the
[Releases](https://github.com/theWATScompany/wats-dbconverter-plugin-kohyoung-ksmart/releases/latest) page. The host
is released separately: [WATS DB Converter Host releases](https://github.com/theWATScompany/wats-dbconverter-host/releases/latest).

## Requirements

- WATS DB Converter Host **1.0.1 or later**. On an older host the plugin can leave the host's window blank (white).
- A database login with read access to the AOI's main database **and** its `KY_Result_*` result databases.
- For repair reports: a repair type in WATS whose repair codes are named after the AOI's defect names (see
  [Repair codes](#repair-codes)).

## Installation

1. Install the [WATS DB Converter Host](https://github.com/theWATScompany/wats-dbconverter-host/releases/latest).
2. In the host, open **Plugins** and install `Virinco.WATS.DBConverterHost.KohYoung.KSMART-<version>.zip`.
3. **Database:** add a connection with `SqlServer`, `SqlDatabase` (the AOI's main database) and a SQL login or Windows
   login. `TrustServerCertificate` is on by default for self-signed SQL Server certificates.
4. **Jobs:** add a *KSMART · AOI inspections* job, set the settings below, and start it.
5. Optional: run *KSMART · Preview part numbers* first to check the part numbers. It sends nothing.

## Job settings

| Setting | Default | Meaning |
|---|---|---|
| `ProcessCodeAoiTop` / `ProcessCodeAoiBottom` | 55 / 56 | WATS process codes for top- and bottom-side scans. |
| `ProcessCodeRepair` | *(empty)* | WATS repair type code for the repair reports. Empty: no repair reports are sent. A code that isn't in WATS is logged as a warning. |
| `FalseCallRepairCode` | *(empty)* | Repair code for false calls. Empty: the repair type's code of failure type "No failure found". |
| `UnknownRepairCode` | *(empty)* | Repair code for a defect with no matching repair code in WATS, or with no defect type from the AOI. Empty: such scans are not sent, and can be reuploaded from the job history once the code exists in WATS. |
| `ReviewLookbackDays` | 7 | How far back to look for reviews finished after the AOI result was sent. 0 turns it off. |
| `MinRecordAgeMinutes` | 1 | Only read scans at least this old, so half-saved scans are skipped. |
| `TimestampOffsetHours` | 0 | Hours added to all database timestamps (time zone correction). |
| `PartNumberPattern` / `PartNumberFormat` / `RevisionPattern` | *(empty)* | Build the part number from the program name. Empty: the program name is split at its last dash (`PCB-1000-3.0` → part number `PCB-1000`, revision `3.0`). Example rule: pattern `^(?<a>\d+)-(?<b>\d+)`, format `{a}_{b}` makes `100-2000-3.0` into `100_2000`. |
| `WeeklyDbServer` / `WeeklyDbUser` / `WeeklyDbPassword` | *(empty)* | Only when the result databases are on another server or need another login. |

The *KSMART · Debug · top N per Side* job sends the newest N scans per side once, without moving the live job's
position. Useful for a first check.

## Repair codes

The plugin has no defect names or repair codes of its own; both come from your setup:

1. **Defect name:** each defect's type number is looked up in the AOI's defect types (`TB_DefectType` in the main
   database, re-read every hour), so the names set up on your AOI are used. A number the table doesn't name, or every
   number if the table can't be read, is called `Defect <number>` (e.g. `Defect 30000005`) and logged as a warning.
2. **Repair code:** the defect name is matched against the selectable repair codes of the repair type set in
   `ProcessCodeRepair`. A code matches when its description is the defect name, or starts with it followed by a space
   or `_` (defect `Bridge` matches `Bridge` or `Bridge solder short`). Name your WATS repair codes after your AOI's
   defect names.
3. **No match:** logged as a warning, and the defect is recorded under `UnknownRepairCode`. Without that setting the
   scan's repair report is not sent; add the code in WATS and reupload the record from the job history.

False calls use the repair type's code of failure type *No failure found*, or the code named in `FalseCallRepairCode`.

## Upgrading from 1.0.0

Version 1.0.0 came built into a Koh Young-specific host installer. Install the WATS DB Converter Host 1.0.1 or later
over it (it replaces the old installer and keeps your connections and jobs), then install this plugin package.

Plugin name, job kinds and the job position are unchanged, so existing jobs continue where they stopped. The reports
change shape: one report per PCB (serial from the PCB barcode) instead of one per scan, and the database login needs
access to the `KY_Result_*` databases. Set `ProcessCodeRepair` to get repair reports.

## Troubleshooting

### The host's window is blank (white) after installing the plugin

The host is older than 1.0.1. Install the latest
[WATS DB Converter Host](https://github.com/theWATScompany/wats-dbconverter-host/releases/latest), then open it again.

### The job stops at one scan and logs an error

The scan's result database (`KY_Result_<year><week>`) can't be read, for example because it has been archived or the
login has no access to it. The job waits at that scan instead of skipping it. Give the login access, restore the
database, or start the job on more recent scans.

### No repair reports, or a repair report is not sent

- Check that `ProcessCodeRepair` is set to a repair type code that exists in WATS.
- The **Logs** view names each defect without a matching repair code. Add the code to the repair type (or set
  `UnknownRepairCode`), then reupload the record from the job history.

### Other issues

Contact support@wats.com and attach the host's log files (**Logs** → *Open folder*).

## Resources

- [GitHub Repository](https://github.com/theWATScompany/wats-dbconverter-plugin-kohyoung-ksmart)
- [WATS DB Converter Host](https://github.com/theWATScompany/wats-dbconverter-host)
- [WATS Documentation](https://support.wats.com)

## License

See [LICENSE](LICENSE.md) for details.
