# EIE4114 Lab 1: File Carving and Forensic Imaging

I used a forensic disk image to investigate what files can be recovered when the filesystem no longer provides a usable reference. The lab compared information available in image metadata with what can be inferred directly from file bytes.

## What I did

- Examined JPEG metadata and compared it with observations from the underlying file bytes.
- Investigated whether an embedded image could be extracted from the supplied Word and PDF examples. The different container structures made a simple byte-range extraction work in one case but not the other.
- Used Autopsy to inspect carved files and documented a case where a damaged header prevented regular signature-based recovery.
- Reviewed forensic imaging and why a content hash is useful for integrity verification.

## What this demonstrates

File signatures help locate candidates, but a signature match alone does not prove an export is complete or that it has the expected provenance. I documented both the recovery result and the reason some data could not be recovered.
