# Welcome to the tankoh2 wiki!

## Roadmap
### Optimization
* improve hoop layer shift opt
* calculate bending
* include bending in optimization
* include thickness distribution in optimiztaion (if bending is not sufficient)

### Allowables
* Fatigue

### Loads
* Thermal Load
* Hydrostatic Pressure
* Operational Loads



## Winding Integration
### Issues
TODO: check all issues below - might be resloved by now
* Ausgabe "drin1" in VesselConverter.buildAxShellModell
* Materialdaten werden auf die 6. Nachkommastelle gerundet in die json-Datei geschrieben → bei sehr kleinen Wert wird der Materialparameter als "0"   abgespeichert, Bsp.: Wärmeausdehnung in Faserrichtung mit -2,83 E-7
    Workaround: Daten in json File bearbeiten
* update name/id in json file
* im ExampleSkript wird liner.saveLiner("vessel_1.liner") zum speichern der Liner-Geometrie verwendet; der Befehl heißt aber liner.saveToFile("vessel_1.liner")
* export Design → beim Runden der Lagendicke mehr Nachkommastellen vorsehen

@sfreund-DLR: also review mail from 23.10.2021

### Wish List
* Methode, die den Namen von Liner, Tank etc. anpassen kann; geht bisher nur über Modifikation der exportieren json-Datei
* Friction-Regeler und General Information (Polar Opening etc.) in einwem Fenster sichtbar zur leichteren Anpassung des Friticion Werts mit dem Ziel, eine spezielle Polöffnung zu erreichen
* class method writeVessel3DSolidBuildScript im AbaqusVesselScriptGenerator, mit der Option TIE-/Kontaktbedingungen zwischen den Lagen im FE-Modell
* FEM-Export mit UMAT und eigenen Properties
