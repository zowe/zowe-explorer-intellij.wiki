This page contains all the possible testcases that potentially could be included in the main regression suite later

# Example

To introduce a new test case, it should have:
1. Concise title (e.g: \# Test some feature provides some functionality)
2. Prerequisites to be able to complete the test manually
3. Step by step description of how to execute the test to reproduce the functionality
4. Expected results (either after some actions or at the end of the suite)

### Block synchronization of the same data set in 2 connections

1) Create two masks for the same PDS or PDSE dataset, there should be many members (preferably more than 10)
2) Call refresh on both
3) After that, select both datasets in different masks and do a refresh
Expected results:
When attempting to call synchronization for the second time, after the first attempt has not completed, a message is displayed stating that this action is prohibited.

expected text:

![image](https://github.com/user-attachments/assets/7308a492-6625-49cc-84d9-497d5ec1006d)

Synchronization is in Progress

You can't perform this action on the file
{DATASET NAME} because this file or dependent
files are currently being synchronized
