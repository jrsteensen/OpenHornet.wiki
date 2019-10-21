1. Ensure Origin is set to the upper left or bottom left corner of the board.
1. File>Plot from board (.kicad_pcb).
1. Configure Plot Dialog to match Figure 1. Press “Plot”, then press “Generate Drill File”. 
1. Configure Drill Files Generation Dialog to match Figure 2. Press “Drill File”.
1. Press “Close” on each dialog.
1. Navigate to “gerbers” folder.
1. Rename the “* -Edge.Cuts.gm1” file to “.gbr” extension.
1. Add all gerber and drill files to a ZIP file within the “gerbers” directory denoting the board name (i.e. “ABSIS_NANO_IO.zip”).

![](https://github.com/jrsteensen/OpenHornet/blob/master/images/GerberPlotDialogSettings.png)
<br>__Figure 1:__ _Plot Dialog Settings_

![](https://github.com/jrsteensen/OpenHornet/blob/master/images/GerberDrillFilesGenerationSettings.png)
<br>__Figure 2:__ _Drill File Generation Settings_
