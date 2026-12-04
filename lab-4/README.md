# EIE4114 Lab 4: Firefox Browser Forensics

I compared what could be recovered from normal and private Firefox sessions in a controlled Windows 11 VM. The four runs were Normal S1, Normal S2, Private S1 and Private S2.

## What I did

- Started each run from the same VMware baseline and used Firefox Portable on a separate NTFS evidence disk.
- Acquired E01 images with FTK Imager and examined them in Autopsy. I cross-checked the saved case results against available CSV exports and recorded the acquisition hashes.
- Compared browser records with files that remained on disk, including downloaded files and their Windows Internet Zone markers.

## Key finding

The normal baseline retained detailed browser records. Clearing normal-mode data and using private mode reduced the browser artifacts recorded in the cases, but downloaded files and some origin metadata remained. An artifact absent from an Autopsy result is not proof that it never existed, and the two browsing scripts used different activities, so their counts do not measure a precise removal rate.
