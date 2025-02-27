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