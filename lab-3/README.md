# EIE4114 Lab 3: Image Forgery Detection

I evaluated whether a model could flag an inconsistency between a photo's visual appearance and the ISO speed and exposure time reported in its EXIF metadata. I also examined what the model got wrong and why that matters in a forensic setting.

## What I did

- Worked through two notebooks and compared a supplied pretrained checkpoint with two student-model runs.
- Reported accuracy, precision, recall, F1 and AUC, and reviewed false positives and false negatives.
- Examined how blur, mixed lighting and exposure edits affected decisions, and considered EXIF Flash as a possible additional cue.

## Result and limitation

The pretrained model reached 80% accuracy and 0.96 AUC on the lab evaluation reported for it. Both student models reached 60% accuracy on the ten self-collected test images. These are small, lab-specific results, not evidence that the model generalizes or that a single prediction proves tampering.
