# Question 1: IDE Setup and Debugging
This folder contains the documentation and practical evidence
for MPJ Express IDE setup, debugger integration,
multicore execution and remote debugging.

The working directory determines where the MPJ Express application starts execution and where it searches for files.

In Eclipse, the working directory was left at its default setting. The MPJ Express program executed successfully without any working-directory errors.

A working-directory error can occur when the application starts from an incorrect folder and cannot locate required files.

Solution: Open Run Configurations, select the application, navigate to the Arguments tab, and check the Working directory setting. If necessary, select the correct project directory.
