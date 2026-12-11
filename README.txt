LEARNTRACK — VS CODE / JAVASCRIPT EDITION
Plain black-and-white local learning analytics system

SETUP ON WINDOWS
1. Extract the ZIP completely. Keep the SQLite database with server.js.
2. Install Node.js 22.13 or newer (prefer a supported LTS): https://nodejs.org/
3. Install Visual Studio Code: https://code.visualstudio.com/
4. Open VS Code > File > Open Folder > select the extracted LearnTrack_VSCode folder.
5. Open Terminal > New Terminal. Run: node -v
6. Run: node server.js
7. Open http://127.0.0.1:8765 in your browser. Keep the terminal running.
   Alternative: press F5 and select Run LearnTrack if prompted.
8. Log in as teacher / Teacher123! or admin / Admin123!
9. Press Ctrl+C in the terminal to stop. No Python, npm install, XAMPP or internet
   connection required once Node.js and VS Code are installed.

FILES
server.js — JavaScript server, HTML templates, database queries, analytics and routing.
style.css — grayscale interface and print styles.
learntrack.sqlite3 — original sample database, with 12 learners and 72 weekly records.
package.json — npm start and npm test shortcuts.
.vscode/launch.json — VS Code debugger configuration.
test.js, TEST_RESULTS.txt — automated workflow test and output.
README.txt — instructions. Keep a backup of the database before editing or replacing it.

DEMO
1. Log in and open Dashboard: class KPIs, weekly trend, classifications, insights.
2. Students: add DEMO-001, alias Demo Learner, section DEMO.
3. Learning records: add week 1 for this learner, grade 72, attendance 7/10,
   activities 6/10. Use a subject of your choice.
4. Dashboard: filter to DEMO. Show 72%, 70%, 60%, Needs support, and recommendations.
5. Edit the same record: grade 92, attendance 10/10, activities 10/10.
6. Dashboard: filter to DEMO again and show On track. Explain that analytics are calculated.
7. Reports: filter to DEMO and download CSV. Sign in as admin to demonstrate Users.

ANALYTICS
Grade = arithmetic mean of weekly percentage scores (equal weight per record).
Attendance = total attended / total scheduled x 100.
Activity completion = total completed / total assigned x 100.
Needs support: any grade <75, attendance <80, activities <75.
Needs monitoring: not Needs support, but any grade <85, attendance <90, activities <90.
On track: all targets met. No records: Insufficient data. Proposed thresholds only.

PRESENTATION SCRIPT
Our system is LearnTrack, a Learning Analytics application. It uses JavaScript and Node.js
for the backend, HTML and CSS for the interface, and SQLite to store learning records.
We calculate grades, attendance and activity completion to identify learners who may need
support. When records change, our analytics and recommendations change automatically.
The system supports teacher judgment and does not predict future failure.

TESTING AND LIMITATIONS
Run node test.js to execute workflow tests against a temporary database copy. Tested on
Node.js 22.16.0 in Linux, not on your Windows PC. Node's SQLite module may print an
experimental warning; this is not a failed test. Open the app in a browser and rehearse.
The original database is included; if deleted it is NOT automatically recreated. Restore
it from your original ZIP backup. Sample data are synthetic; do not claim real findings.
Teacher and administrator share the dataset. Local demo only, not for public hosting
or sensitive real student data. Manual data entry supported; CSV import, password reset,
student access and teacher-specific data restrictions are not included.
