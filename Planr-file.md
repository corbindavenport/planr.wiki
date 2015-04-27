##Introduction
Planr allows exporting the user's current tasks as a Planr data file, with the file extension `.plnr`. The MIME type is identified as `text/planr`, and a charset of `UTF-8`. There is currently one version of the Planr file format.

##Format
Planr files have three lines:

    1
    "Task 2","Task 1"
    "Task 3"

The first line is the data file version, in this case 1. This identifies the format of the file for Planr to parse. The second line is the tasks for today, with every task in quotations and separated by commas. The third line is the tasks for tomorrow, in the same format.