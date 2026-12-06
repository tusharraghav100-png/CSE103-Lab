CSE103 Lab 2 — Bash Shell Scripting
Student: Tushar Raghav
Course: CSE103
University: K.R. Mangalam University
Questions covered: 2.4, 2.5, and 2.6
Overview
This lab record covers Bash scripting fundamentals and practical automation tasks:
- Question 2.4: Variables, output, for loops, while loops, conditionals, functions, and command-line arguments.
- Question 2.5: Timestamped compressed backups, organising files by extension, and generating a system health report.
- Question 2.6: Debugging common Bash errors, using trace mode, correcting scripts, and applying defensive scripting practices.
Requirements
Run the scripts in a Bash-compatible Linux environment, such as:
- Linux
- Ubuntu
- Windows Subsystem for Linux (WSL)
The system should provide standard utilities used by the scripts, including tar, du, df, free, ps, awk, grep, and cut.
Running the scripts
Open a Bash terminal and navigate to the lab directory:
cd ~/cse103_lab/LAB2/
Make a script executable before running it:
chmod +x script_name.sh
./script_name.sh
Question 2.4
./script1_hello.sh
./script2_loops.sh
./script3_functions.sh 7 11 15 23
./script3_functions.sh
Question 2.5
./script4_backup.sh
ls -lh ~/cse103_backups/
cat ~/cse103_backups/backup.log

./script5_organizer.sh ~/Downloads
ls -la ~/Downloads/

./script6_sysreport.sh
./script6_sysreport.sh > system_report.txt
Caution: The file organiser moves files into extension-named folders inside the target directory. Test it on a directory containing sample files before using it on important files.
Question 2.6
bash buggy_script.sh
bash -x buggy_script.sh 2>&1 | head -30

./fixed_script.sh

./defensive_script.sh
./defensive_script.sh ghost.txt
./defensive_script.sh students.txt
Important notes
- Some output is dynamic. Dates, timestamps, file sizes, CPU and memory information, disk usage, process lists, and uptime will differ between systems and executions.
- The backup script stores archives in ~/cse103_backups/ and keeps the three most recent backups.
- The file organiser uses ~/Downloads by default if no directory argument is supplied.
- The defensive script demonstrates three cases: no argument, a missing file, and a valid file.
- The example students.txt file can be created with:
printf "Alice\nBob\nCharlie\n" > students.txt
Files
The accompanying PDF, CSE103_LAB2_Shell_Scripting_Record_Tushar_Raghav.pdf, contains the full lab write-up, scripts, representative outputs, observations, and conclusion.
End of README
