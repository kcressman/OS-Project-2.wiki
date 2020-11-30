# OS Project 2

### Group 2 3: Keila C and Sam F

<br>The following will be a simulation comparing C++ malloc() and free() to our own my_malloc() and my_free() functions. The first scenario will use the original 2 system calls. The second scenario will implement the First Fit algorithm to handle memory management using 10MB. Scenario three and four are similar to scenario 2 but differ in memory. One using only 5MB and the other using 1MB which will cause some processes to never enter the system. The final output will show the completion time in nanoseconds starting once the first process enters the system. After the setup is complete, it will simulate a scheduler that assigns processes to processors only if the memory is available.