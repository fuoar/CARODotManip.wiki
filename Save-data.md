```mermaid
graph TD
AutoSave --> AutoSaveOn & AutoSaveOff;
AutoSaveOff --> NothingSaved("Data not auto-saved");

AutoSaveOn --> Continuous & Experiment;


Continuous --> NothingSaveable;

Experiment --> StoppedExp("Stopped expt") & NotStoppedExp("Completed expt");

StoppedExp --> NothingSaved;

NotStoppedExp --> Saved;

NothingSaved -->|Click Save| Saved("Data saved");
```