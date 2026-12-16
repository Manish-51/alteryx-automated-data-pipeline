# Drop-in agent pipeline for Alteryx

## How the automatic part works
1. Put your CSV files in the folder  data\inbox  (delete the sample files first).
2. Open Alteryx_Agent_Pipeline.yxmd and press Ctrl+R.
   The Input tool reads EVERY .csv in that folder (it uses the pattern inbox\*.csv), so new files are picked up with no changes.
3. Results are written to the output folder.

Files must have these columns: OrderID, CustomerID, OrderDate, Category, Quantity, UnitPrice, Status.
Customer names and regions come from data\customers.csv.

## Make it run without pressing Run
- Alteryx Designer: Windows Task Scheduler running  "C:\Program Files\Alteryx\bin\AlteryxEngineCmd.exe" "<path>\Alteryx_Agent_Pipeline.yxmd"
  (the exact install path may differ; see your Alteryx folder). Use a daily or hourly trigger.
- Alteryx Server / Cloud: upload the workflow and add a schedule.

## Upload-button version (Analytic App)
Needs Alteryx Designer; takes about 5 minutes:
1. File > New Analytic App.
2. Interface tool palette > drag in "File Browse". In its settings set Label "Upload file", File type CSV.
3. Drag in an "Action" tool. Set it to "Update Value" for the Input tool's file path:
   choose the File Browse as the input and on the right select the Input Data tool > File Path, replace the whole value.
4. Connect File Browse -> Action (the Action tool connects to the Input Data tool's file).
5. Save as .yxwz. Run it with the Run As Analytic App button (the app window asks for the file, then runs every stage).
On Alteryx Server or Cloud the same app shows as a web form with an upload button.
