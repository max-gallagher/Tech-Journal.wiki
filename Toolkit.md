<pre>
echo off
:TKT
set /p TKTNUM=What is the ticket number for this report? (e.g. 0001):
ECHO You entered: "%TKTNUM%"
set /p CHKTKT=Is this correct? (y/n)
If /i "%CHKTKT%"=="n" goto :TKT
cls


:USR
set /p USRNAME=Enter the userID authenticated at the time of the incident (e.g. bmookie):
ECHO You entered: "%USRNAME%"
set /p USR=Is this correct? (y/n)
If /i "%USR%"=="n" goto :USR
cls

 
REM Create location to save results
mkdir %TKTNUM%-%COMPUTERNAME%-Results
set resultsDir=%TKTNUM%-%COMPUTERNAME%-Results

REM Run commands to collect system information.
echo "Collecting Running Processes"
tasklist /svc /FO CSV > "%resultsDir%\tasklist.csv"

REM echo "Collecting network statistics"
REM netstat -an > "%resultsDir%\netstat.txt"

echo "Collecting network statistics"
cports\cports.exe /scomma "%resultsDir%\csports.csv"

echo "Collecting network statistics"
browsinghistoryview\browsinghistoryview.exe /scomma "%resultsDir%\browsinghistoryview.csv"

echo "Collecting network statistics"
ofview\openedfilesview.exe /scomma "%resultsDir%\openedfilesview.csv"

echo "Collecting network statistics"
usbdeview\usbdeview.exe /scomma "%resultsDir%\usbdeview.csv"

echo "Collecting network statistics"
pstools\pslist.exe pslist

echo "Collecting network statistics"
pstools\psinfo64.exe -h -s

echo "Collection Complete"
pause

</pre>