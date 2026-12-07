MATLAB QRS detection and PVC classification on the MIT-BIH Arrhythmia Database using a Butterworth filter, wavelet transform and template-based classifier. 99.6% sensitivity on test records.

Topics (tags, optional):

matlab ecg signal-processing wavelet-transform qrs-detection arrhythmia biomedical-engineering mit-bih

Longer description for the top of the README, if you want a paragraph:

This project automatically finds every heartbeat (R peak) in an ECG and
classifies which beats are premature ventricular contractions (PVCs). The
signal is band-pass filtered with a zero-phase Butterworth filter, passed
through a wavelet transform whose zero crossings mark R peaks, then
thresholded using a noise-based estimate so tall PVCs cannot mask normal
beats. A template-based classifier then labels PVCs using prematurity,
shape correlation, amplitude ratio and a per-record ectopic template.
Performance is scored against expert annotations on 9 development and
4 held-out test records, using sensitivity and positive predictive value.
