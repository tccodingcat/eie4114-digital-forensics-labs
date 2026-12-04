# EIE4114 Lab 2: Camera Identification with PRNU

I explored whether an image is consistent with a reference camera using photo-response non-uniformity (PRNU), a weak sensor-pattern signal. The goal was to interpret a comparison score rather than identify a camera from metadata alone.

## What I did

- Used the supplied Python implementation to derive a reference fingerprint from a set of photographs.
- Compared probe images with the reference and recorded Peak-to-Correlation Energy (PCE) scores.
- Compared how scene content and lighting affected the scores, and considered the difference between a candidate match and a weak result.

## What this demonstrates

A PRNU score is supporting evidence, not proof of source. The quality and variety of the reference and probe images affect how informative the comparison is.

The PRNU implementation was supplied for coursework; I did not author it. The implementation, photos and detailed scores are not included here.
