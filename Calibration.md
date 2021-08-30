By default LeanHRPT calibrates all visible channels on NOAA, MetOp and FengYun, currently there is no method of disabling this<sup>[1](#footnotes)</sup>.

## AVHRR

The AVHRR is divided into two separate ranges, where 0-25% is 0-500 counts on visible channels but 0-12.5% on SWIR (this is why uncalibrated 321 on MetOp doesn't look right, calibration fixes this). Because of the two separate ranges, two sets of calibration coefficients are needed so called "High" and "Low" with a cutoff point somewhere around 500 (the dividing marker).

The latest coefficients can be found at https://www.ospo.noaa.gov/Products/ppp/notices.html. 

## VIRR

The VIRR is simply calibrated by doing linear brightness correction.

## MSU-MR

LeanHRPT does not currently support calibration the MSU-MR's visible channels.

---
#### Footnotes
1. Putting an empty `calibration.ini` next to the executable will technically disable it.