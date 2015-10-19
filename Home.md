# Welcome to the Data-Quality wiki!

ARM Data Quality (DQ) is stored in two formats that work well with automated software; embedded and report. Embedded DQ is stored in an accompanying filed named with a prepened 'qc_' or linked to the data field using Climate and Forecast ancillary_variables attribute. These fields are typically bit-packed to efficiently store multiple quality control tests in a single variable (vs. having many different fields, a much more difficult thing to automate). Many scientist have complained about the decision to store quality information in a bit-packed field and the difficulty in getting the information. There is a lot of confusion about how to extract the information using powers of 2 or other methods. If you are using this mental model, throw it out. There is a much better way.

All scientific computer languages (i.e. IDL, Matlab, Python, R, ...) have built in functions/tools to perform the bulk of the work. It is not even necessary to fully understand why the software works, or how it works. Here we have provided example code in many languages you are welcome to copy/paste.

## IDL
