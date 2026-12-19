# Recommended Workflow
1. **Draft in a Notebook:** Test the `wfdb` streaming and filtering logic in a notebook (`notebooks/01_data_exploration.ipynb`).
2. **Refactor into `src/`:** Once the code works, move the clean functions into `src/data_loader.py` and `src/model.py`.
3. **Import `src` into Notebooks:** In your final evaluation notebook, simply import your clean modules:
   
   `from src.data_loader import load_patient_data`

   `from src.model import ECG_1DCNN`

This keeps your notebook clean and readable while making your core codebase fully runnable from the command line (e.g. `python src/train.py`)

# Build Steps
1. **Load the records.** The wfdb library reads each record and ite beat annotations straight from PhysioNet, so there is nothing to download by hand. Each recording is sampled at 360 Hz.
2. **Filter the signal.** Apply a 0.5 to 40 Hz band-pass filter to remove baseline wnader from breathing and high-frequency noise.
3. **Cut out indivial beats.** Around every annotated R-peak, take about 0.25 seconds before and 0.45 seconds after. That gives each heartbeat as a fixed-length window.
4. **Map labels to the AAMI classes.** Group the annotation symbols into the five standard classes: N (normal), S (supraventricular), V(ventricular), F(fusion), Q(unknown). Leave out the four records from patients with pacemakers (102, 104, 107 and 217) as the standard recommends.
5. **Split by patient.** Use the standard inter-patient split from de Chazal et al: 22 records for training (DS1) and 22 different patients for testing (DS2). This one decision
   
## Gitignore

temp/ - trailing slash: ignore a folder and everything inside

wildcards for many files at once

*.tmp - all .tmp files

!important.tmp - make an exception for a file
