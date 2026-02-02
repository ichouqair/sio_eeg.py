# SIO EEG Algorithm

This repository provides a local Python algorithm to transform EEG signals
(EDF format) into SIO-based EEG traces y_i(t).

No EEG data is uploaded or shared. All processing is local.

## Usage

1. Install Python 3.10+
2. Install dependencies:
   pip install -r requirements.txt
3. Run:
   python sio_eeg.py --edf your_file.edf
