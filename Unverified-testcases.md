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



### ✋ Dataset members filtering

**Prereqs:**

1. Create filter
2. Delete filter
3. Edit filter
4. Creating a new member matching the filter
5. Deleting a member matching the filter
6. Error msg
7. Checking filtration

**Execution:**

1. create a new dataset mask to find a dataset with multiple members. Right-click on the newly created mask in result we see "Apply Filter" menu item. click on the "Apply Filter" menu item. This will open the "Filter Children Elements" dialog with an input field and the "New filter:" label. enter filter values to limit the list of members, click OK. As a result, a new line "Filter:" with the specified filter will appear in the list of members and only those members that match the filter will be displayed.
2. Create a filter as in point 1. Right-click on the item "Filter: {filter}" that appears in the mask. The window that appears will have 2 items: delete and edit the filter. Click "Delete Filter". As a result, the filter is canceled, the list of members is displayed the same as before the filter was applied. 
3. Create a filter as in point 1. Right-click on the item "Filter: {filter}" that appears in the mask. The window that appears will have 2 items: delete and edit the filter. Click "Edit Filter".  This will open the "Filter Children Elements" dialog with an input field and the "New filter:" label and current filter value. Enter a new filter so that other members match it. click ok, as a result other members matching the current filter will be displayed.
4. Create a filter as in point 1. Сreate a member in the same dataset that the filter should display. After creating a new member, it will be displayed.
5. Create a filter as in point 1. Сreate a member in the same dataset that the filter should NOT display. After creating a new member, it will NOT be displayed.
6. Check next error msg
    * Try creating a filter longer than 8 characters. - "Member name must not exceed 8 characters.". Ok button is disabled.
    * Try creating a filter with illegal characters (0-9a-Z %*). - "Member name should contain only A-Z, a-z, 0-9, *, % or national characters. Ok button is disabled.
7. Check next filter types:
    * Full name match filter.
    * Filter with skipping 1 character (n%me )
    * Filter by the beginning of the name (na*)
    * Filter by the end of the name (*e )
    * Filter by the beginning and end (n*e )



- [ ] [Dataset members filtering](#-dataset-members-filtering). Related issue: [#350](https://github.com/zowe/zowe-explorer-intellij/issues/350)
