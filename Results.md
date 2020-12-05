## Scenario Completion 

| Scenario | Time to Complete |
|----------|------------------|
| One      | 314,700          |
| Two      | 682,165          |
| Three    | 564,400          |
| Four     | 813,500          |

<sub>(average of 10 runs, in nanoseconds)</sub>

On average, the set of 40 processes took longer to complete when my_malloc/my_free were used over malloc/free. This difference in time might be because our implementation could suffer from fragmentation as processes are leaving and entering the system, occasionally leaving behind holes that are too small to fit the next process in the ready queue even when total memory could allow for the process to enter if the open space was grouped together. This extra step of having to move processes to a waiting queue to check them later is overhead compared to the allocation strategy the malloc library likely uses. 

The my_malloc function uses first fit allocation, meaning that each time a process is up to possibly be added to a processor, the function loops through the memory space to try to find a hole suitable for its memory requirements. To simulate this process in C++, we used an array of integers, 0 meaning a kb of memory that isn't in use, 1 being a kb of memory that is in use. Each call to my_malloc would travel the "memory" array, noting the beginning and end of an unoccupied space in memory. Our memory space is also considerably smaller in some of these applications, creating more possibilities of processes made to wait and also creating the possibility that processes may be too large to enter the system at any point.

An interesting statistic we noted while compiling the data was that the time to complete the simulation would sometimes show a rather large variation. This happened more frequently with the use of malloc/free than with my_malloc/my_free. We also were surprised by scenario 3's shorter average time than scenario 2's, but after evaluating the output, it seemed the waiting queue wasn't used frequently if at all due to the pretty average memory requirement size across the generated processes. This only became more of a difference when greatly reducing the memory space to 1MB. 

<sub>(Seeds used for random number generator: 0, 360, 420, 97, 249, 230, 208, 449, 405, 50)</sub>

## The Processes

The 40 processes' memory requirements and service times were randomly generated via two methods. To fall within the allotted 10MB of memory total among the processes, a loop iterated through the processes, adding a random number between 1-100 until reaching a total of 10000. The final process in the loop is adjusted if the total exceeds 10000 when the loop exits. This gave us a fairly even measure of memory, keeping close to an even 250 averaged to 40 processes. The service time was more straightforward as it was chosen from the given range using random number generation. The average service time after generating the list with a seed of 1 was 5436613935517. All of the random number generation was handled by the [Mersenne Twister 19937 generator](http://www.cplusplus.com/reference/random/mt19937/).