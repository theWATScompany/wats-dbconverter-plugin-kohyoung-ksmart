# Changelog

## [2.0.0] - 2026-12-01

First release as a separate plugin package. Version 1.0.0 came built into a Koh Young-specific host installer; the
plugin now installs into the WATS DB Converter Host 1.0.1 or later.

### Added
- Repair reports (UUR) when the operator has reviewed a failed PCB and confirmed the defect, one failure per defect.
  Set the repair type in `ProcessCodeRepair`.
- False calls (the operator passed a PCB the AOI failed): a "No failure found" repair report and a passing second run.
- Settings `FalseCallRepairCode`, `UnknownRepairCode` and `ReviewLookbackDays`.
- Part number rule (`PartNumberPattern`, `PartNumberFormat`, `RevisionPattern`) and a *Preview part numbers* job that
  sends nothing.

### Changed
- One test report per PCB on the panel (serial from the PCB barcode) instead of one per scan, read from the scan's
  result database (named in `TB_AOIPCB.ResultDBName`). The database login needs access to those databases.
- Defect names come from the AOI's own defect types (`TB_DefectType`).
- Requires WATS DB Converter Host 1.0.1 or later.
