This page provides a description of a regression test suite for the plugin

## Some instructions

There is a regression test suite exists for the plugin. To mark the consistency between manual and automated regression test cases, some indications are applied:

* $${\color{orange}\textsf{this\ text\ means\ that\ the\ steps\ are\ present\ in\ manual\ test\ suite\ and\ are\ missing\ in\ automated\ test\ suite}}$$
* ✅ - the testcase is automated
* 🔁 - automation is in progress
* ✋ - the testcase is still manual

To define a new test in this page, it should contain such sections as:
1. **Prereqs** - the prerequisites for the test to be completed successfully
2. **Execution** - the test execution steps to achieve expected results
3. **Expected results** - the expected results of the test execution

## Regression test suite

### ✅ Allocate data sets

**Prereqs:** 
- a mask for the related datasets is created (e.g. <HLQ>.*).

**Execution:**
1. Click with the right mouse button on any working set
2. Click **New** -> **Dataset**
3. Input desired valid parameters into a data set allocation window and click OK.
4. Create datasets of each of the formats:

   * F
   * FB
   * V
   * VA
   * VB
   * $${\color{orange}\textsf{U\ (should\ be\ handled\ separately\ later)}}$$

5. Use dataset organizations:

   - Partitioned (PO)
   - Sequential (PS)
   - Partitioned Extended (PO-E)
   - Dataset parameters
   - Allocation unit = TRK $${\color{orange}\textsf{/\ CYL}}$$
   - Primary allocation = 10
   - Secondary allocation = 1
   - Directory = 1
   - LRECL = 3200 if Format is "F" else 80
   - Block size = 3200
   - Average block Length = 0

**Expected results:**
- after the refresh on the mask is triggered, it should show the list of the newly created datasets

### ✅ Allocating data sets with invalid parameters

1. Check all fields interface validation:

   * Try to input invalid data set name
   * Try to input texе or special chars into numeric fields

2. Try to create data set with invalid combination of parameters (fill several different here):

   1) Record format: V Record length: 1 Block size: 0
   2) Record format: FB Record length: 255 Block size: 1
   3) Record format: F Record length: 80 Block size: 1
   4) Record format: VB Record length: 2 Block size: 1


3. Try to create data set with invalid combination and valid dataset and member name of parameters (fill several different here).

   1) preset: custom dataset, Record format: V Record length: 1
   2) preset: sequential dataset, Record format: V Record length: 1
   3) preset: PDS dataset, Record format: V Record length: 1
   4) preset: PDS with empty member dataset, Record format: V Record length: 1
   5) preset: PDS with sample JCL member dataset, Record format: V Record length: 1

4. Check next field config:

| # | DSN | Org | Unit | Prim Alloc | Sec Alloc | Dir | RecFM | LRECL | Blksz | Avg Blk Len |
| - | - | - | - | - | - | - | - | - | - | - |
| 1 | A23456789.A | PO | TRK | 10 | 1 | 1 | FB | 80 | 3200 | 0 |
| 2 | A23.A23 | PO | TRK | -2 | 0 | 1 | FB | 80 | 3200 | 0 |
| 3 | A23.A23 | PO | TRK | 10 | 0 | 0 | FB | 80 | 3200 | 0 |
| 4 | A23.A23 | PO | TRK | 10 | 0| 1 | FB | 0 | 3200 | 0 |
| 5 | A23.A23 | PO | TRK | 10 | -10 | 1 | FB | 80 | 3200 | 0 |
| 6 | A23.A23 | PO | TRK | 10 | 0 | 1 | FB | 80 | -1 | 0 |
| 7 | A23.A23 | PO | TRK | 10 | 0 | 1 | FB | 80 | 3200 | -1 |

### ✋ Create member in partitioned data set

1. $${\color{orange}\textsf{Click\ with\ the\ right\ mouse\ button\ on\ any\ library\ type\ data\ set.\ Click\ New\ ->\ Member.\ Enter\ the\ new\ member\ name\ and\ click\ ok.}}$$
2. $${\color{orange}\textsf{Try\ to\ create\ members\ with\ invalid\ names\ (too\ long,\ start\ with\ digit,\ contain\ incorrect\ chars).}}$$

### ✋ Verify data sets and members properties

1. $${\color{orange}\textsf{Right\ click\ on\ dataset\ ->\ Properties}}$$
2. Create:
   1. Dataset:
      - DsOrg: PS, Alloc unit: TRK, RECFM: VB, LRECL: 255
   2. Member:
      - Name: TESTM, vers: 1, mod: 0, c4date: 2015/08/12, m4date: 2015/08/12, cnorc: 22, inorc: 22, mnorc: 0, mtime: 05:48, msec: 43, user: IBMUSER, sclm: N
   3. USS file:
      - Name: testFile, mode: -rwxr--rw-, size: 20, uid: 0, user: ZOSMFAD, gid: 1, group: OMVSGRP, mtime: 2015-11-24T02:12:04
   4. USS directory
      - Name: testFolder, mode: drwxr--rw-, size: 888, uid: 0, user: ZOSMFAD, gid: 1, group: OMVSGRP, mtime: 2013-05-07T11:23:08
3. Call and check property for the member
4. Call and check property for the dataset
5. Call and check property for the USS file
6. Call and check property for the USS dir

### ✋ Copy/Cut/Paste - Sequential, PDS, Member

1. $${\color{orange}\textsf{Right\ click\ on\ the\ member\ ->\ Click\ copy\ (or\ Choose\ member\ ->\ Click\ CTRL\ +\ C)}}$$
2. $${\color{orange}\textsf{Right\ click\ on\ the\ another\ dataset\ ->\ Click\ paste\ (or \ Choose\ another\ dataset\ ->\ Click\ CTRL\ +\ V).}}$$
3. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Skip\ for\ All.}}$$
4. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Overwrite\ for\ All.}}$$
5. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Skip.}}$$
6. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Overwrite.}}$$
7. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Use\ new\ name.}}$$
8. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder.}}$$
9. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Skip\ for\ All.}}$$
10. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Overwrite\ for\ All.}}$$
11. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Skip.}}$$
12. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Overwrite.}}$$
13. $${\color{orange}\textsf{Repeat\ step\ 1\ by\ copying\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Decide\ for\ Each\ ->\ Use\ new\ name.}}$$
14. $${\color{orange}\textsf{Repeat\ steps\ 1-12\ for\ sequential\ dataset.}}$$
15. $${\color{orange}\textsf{Repeat\ steps\ 7-12\ for\ PDS.}}$$
16. $${\color{orange}\textsf{Repeat\ steps\ 1-14\ for\ CUT.}}$$
17. $${\color{orange}\textsf{Repeat\ steps\ 1-15\ for\ multiple\ files.}}$$
18. $${\color{orange}\textsf{Repeat\ 2\ for\ local\ file\ and\ choose\ Decide\ for\ Each\ ->\ Use\ new\ name}}$$
19. $${\color{orange}\textsf{Do\ copy\ non\ pds\ dataset\ to\ dataset\ with\ member\ name\ same\ to\ non\ pds\ (dataset\ ZOSMFAD.TEST\ and\ member\ name\ TEST).\ then\ choose\ "Decide\ for\ Each\ ->\ use\ new\ name"}}$$
20. $${\color{orange}\textsf{Repeat\ steps\ 1-16\ in\ cross-system\ case}}$$

### ✋ Drag&Drop - Sequential, PDS, Member

1. $${\color{orange}\textsf{Drag\ a\ member\ to\ another\ dataset.\ Click\ Yes.}}$$
2. $${\color{orange}\textsf{Drag\ a\ member\ to\ another\ dataset.\ Click\ No\ (or\ close\ the\ window).}}$$
3. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Yes\ ->\ Skip\ for\ All.}}$$
4. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Yes\ ->\ Overwrite\ for\ All.}}$$
5. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Skip.}}$$
6. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Overwrite.}}$$
7. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ dataset\ that\ already\ has\ a\ member\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Use\ new\ name.}}$$
8. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder.\ Click\ Yes.}}$$
9. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder.\ Click\ No\ (or\ close\ the\ window).}}$$
10. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Yes\ ->\ Skip\ for\ All.}}$$
11. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Yes\ ->\ Overwrite\ for\ All.}}$$
12. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Skip.}}$$
13. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Overwrite.}}$$
14. $${\color{orange}\textsf{Drag\ a\ member\ to\ the\ USS\ folder\ that\ already\ has\ a\ file\ with\ the\ same\ name.\ Click\ Yes\ ->\ Decide\ for\ Each\ ->\ Use\ new\ name.}}$$
15. $${\color{orange}\textsf{Repeat\ steps\ 1-14\ for\ sequential\ dataset.}}$$
16. $${\color{orange}\textsf{Repeat\ steps\ 8-14\ for\ PDS.}}$$
17. $${\color{orange}\textsf{Repeat\ steps\ 1-16\ for\ multiple\ files.}}$$

### ✋ Files Explorer - Sorting

1. $${\color{orange}\textsf{Check\ sorting\ by:}}$$
   - $${\color{orange}\textsf{name}}$$
   - $${\color{orange}\textsf{modification\ date}}$$
   - $${\color{orange}\textsf{type}}$$
2. $${\color{orange}\textsf{When\ sorting,\ the\ loading\ element\ is\ displayed\ instead\ of\ the\ data.}}$$

### ✋ Open datasets and members for view

1. $${\color{orange}\textsf{Use\ previously\ created\ WS\ with\ valid\ mask}}$$
2. $${\color{orange}\textsf{Open\ Sequental\ data\ set\ for\ view.\ Try\ to\ input\ something}}$$
3. $${\color{orange}\textsf{Open\ member\ of\ partitioned\ data\ set.\ Input\ something}}$$
4. $${\color{orange}\textsf{Try\ to\ open\ alias}}$$

### ✋ Open datasets and members for edit

1. $${\color{orange}\textsf{Edit\ sequential\ data\ set}}$$
2. $${\color{orange}\textsf{Edit\ member\ of\ partitioned\ data\ set}}$$
3. $${\color{orange}\textsf{Edit\ two\ members\ with\ the\ same\ name\ and\ close}}$$

### ✋ Copy/Cut/Paste - PDS / PDS/E

1. $${\color{orange}\textsf{Copy\ member\ /\ USS\ file\ /\ local\ file\ to\ a\ PDS\ dataset}}$$
2. $${\color{orange}\textsf{Copy\ member\ /\ USS\ file\ /\ local\ file\ to\ a\ PDS/E\ dataset}}$$
3. $${\color{orange}\textsf{Do\ copy\ /\ cut\ member\ /\ USS\ file\ /\ local\ file\ to\ a\ PDS\ dataset}}$$
4. $${\color{orange}\textsf{Do\ copy\ /\ cut\ member\ /\ USS\ file\ /\ local\ file\ to\ a\ PDS/E\ dataset}}$$

### ✋ Validation of input into fields for dataset allocation

1. $${\color{orange}\textsf{For\ numeric\ fields,\ check\ messages\ for:}}$$
   - $${\color{orange}\textsf{values\ outside\ the\ int\ range}}$$
   - $${\color{orange}\textsf{check\ messages\ for\ non-numeric\ values}}$$
2. $${\color{orange}\textsf{Enter\ the\ correct\ dataset\ names:}}$$
   - $${\color{orange}\textsf{with\ excess\ length}}$$
   - $${\color{orange}\textsf{starting\ with\ numbers}}$$
   - $${\color{orange}\textsf{with\ special\ characters}}$$

### ✋ Validation of interrupt messages

1. $${\color{orange}\textsf{Interrupt\ actions\ under\ dataset:}}$$
   - $${\color{orange}\textsf{allocate\ like}}$$
   - $${\color{orange}\textsf{migrate}}$$
   - $${\color{orange}\textsf{rename}}$$
   - $${\color{orange}\textsf{delete}}$$
   - $${\color{orange}\textsf{submit}}$$
2. $${\color{orange}\textsf{Interrupt\ creating\ a\ new\ tso\ connection}}$$
3. $${\color{orange}\textsf{Interrupt\ creating\ during\ a\ check\ of\ a\ new\ connection}}$$

### ✋ TSO console

1. $${\color{orange}\textsf{Create\ a\ TSO\ Session}}$$
2. $${\color{orange}\textsf{Open\ a\ TSO\ Console}}$$
3. $${\color{orange}\textsf{Enter\ TSO\ commands:\ Allocate,\ Delete,\ Rename}}$$
4. $${\color{orange}\textsf{Click\ Cancel\ command\ (PA1)}}$$
5. $${\color{orange}\textsf{Submit\ pull\ and\ sleep\ Rexx\ scripts}}$$

### ✋ Delete multiple files / folders / datasets

1. $${\color{orange}\textsf{Try\ delete\ invalid\ combination:}}$$
   1. $${\color{orange}\textsf{dataset\ /\ member\ and\ USS\ file}}$$
   2. $${\color{orange}\textsf{dataset\ /\ member\ and\ working\ set}}$$
   3. $${\color{orange}\textsf{dataset\ /\ member\ and\ USS\ folder}}$$
   4. $${\color{orange}\textsf{sequential\ dataset\ and\ member}}$$
   5. $${\color{orange}\textsf{USS\ file\ and\ non-ancestor\ folder}}$$
   6. $${\color{orange}\textsf{USS\ file\ and\ workspace}}$$
   7. $${\color{orange}\textsf{USS\ folder\ and\ workspace\ }}$$
   8. $${\color{orange}\textsf{member\ and\ non\ parent\ dataset}}$$
2. $${\color{orange}\textsf{Try\ delete\ valid\ combinations:}}$$
   1. $${\color{orange}\textsf{several\ members\ /\ datasets}}$$
   2. $${\color{orange}\textsf{several\ USS\ files\ /\ folder}}$$
   3. $${\color{orange}\textsf{file\ and\ ancestor\ folder}}$$
   4. $${\color{orange}\textsf{several\ working\ sets}}$$
   5. $${\color{orange}\textsf{member\ and\ parent\ dataset}}$$

### ✋ Add valid connection

1. $${\color{orange}\textsf{Go\ to\ File\ ->\ Settings\ ->\ Zowe\ Explorer}}$$
2. $${\color{orange}\textsf{In\ z/OSMF\ Connections\ click\ +}}$$
3. Set fields with valid data:
   - Connection name: Z23D
   - Connection URL: https://test.com:10443
   - Username: zosmf
   - Password: *****
   - Accept self-signed certificates: V
4. Click OK
5. Repeat step 3 adding several spaces after URL / $${\color{orange}\textsf{user}}$$ / $${\color{orange}\textsf{password}}$$ (? - not sure if we should check password triming)
6. $${\color{orange}\textsf{Add\ connection\ with\ the\ same\ URL}}$$
7. Add connection using "+" in the explorer view
8. Repeat 1-3 with too long name (200 "b")

### ✋ Add invalid connection

1. $${\color{orange}\textsf{Add\ connection\ with\ invalid\ URL:}}$$
   - https://test.com:10444
   - https://test1.com:10443
2. $${\color{orange}\textsf{Click\ OK}}$$
3. $${\color{orange}\textsf{Add\ connection\ with\ invalid\ (non-existent,\ invalid\ by\ RACF\ -\ e.g.\ personal)\ credentials}}$$
4. Add connection with self-signed certificate and unchecked "Accept self-signed SSL certiаficates"
5. Try to add connection with incorrect URL, e.g. zzz
6. $${\color{orange}\textsf{Add\ connection\ with\ very\ long\ name}}$$
7. Add 2 connections with the same name

### ✋ Edit existing connection

1. $${\color{orange}\textsf{Get\ existing\ connection\ with\ correct\ information,\ edit\ name,\ username,\ password\ (one\ field\ in\ one\ time)}}$$
2. Get connection with invalid information - change it to correct
3. Edit connection URL: correct to incorrect and back
4. $${\color{orange}\textsf{Change\ value\ of\ "Accept\ self-signed\ SSL\ certificates"}}$$
5. Change value of "Accept self-signed SSL certificates" from unchecked to checked

### ✋ Delete connection

1. Delete connection that has unique URL
2. $${\color{orange}\textsf{Delete\ connection\ that\ shares\ URL}}$$
3. Delete connection with assigned working sets
4. Delete connection with assigned JES working sets
5. Delete connection with assigned working sets and JES working sets
6. $${\color{orange}\textsf{Delete\ all\ connections}}$$

### ✋ Create a working set with valid masks

1. In Files Explorer view click "+", select "Working Set"
2. Create a working set with masks:
   - TEST\.\*, test1\.\*, TEST\.IJM\@\., TEST\*, WWW\.\*, TEST\.IJM\@, mask with maximal length of 44 chars, test.\*\*, test.\@\#\%, test.\@\#\%.\*, test
   - mask: /u, /u/<your user>, /etc/ssh, etc///ssh, /uuu

### ✋ Check name and masks validation in working set (z/OS datasets)

1. $${\color{orange}\textsf{Create\ a\ working\ set\ with\ very\ long\ name\ (200\ symbols)}}$$
2. Add a string to a working set name field: WS1
3. $${\color{orange}\textsf{Try\ create\ a\ working\ set\ without\ a\ mask}}$$
4. Try to add several masks and check the error after Ok is clicked:
   - two identical masks
   - mask with an HLQ started with a number ("1test.*")
   - mask with special characters, except @,#,$,- ("test.{!")
   - mask with an HLQ part that is more than 8 chars ("test.A23456789.")
   - mask with a length more than 44 chars
   - mask ended with dot ("TEST.")
   - mask with incorrect asterisks amount ("zosmfad.***")

### ✋ Edit working set

**Prereqs:**

1. Create a valid connection
2. Create an invalid connection
3. Create a working set 1 with a valid connection and masks: "$ZOS_USERID.*", "", "zosmfad.**", ".@#%"
4. Create a working set 2 with a valid connection and masks: "zosmfad", "z\os", "zosmfad.**"
5. Create a working set 3 with a valid connection and no masks

**Execution:**

1. Add a new mask
   - Open Settings with the toolbar button, select Working Sets tab
   - Select working set 1, click Edit
   - In the dialog, add a new mask "/u/zosmfad"
   - Exit Settings, check that the new mask appears in the Zowe Explorer window
   - Using a context menu, try to add a new mask with the same value as the already created one
   - Check that it is impossible, and the error message appears
2. Delete a mask
   - Open Settings with the toolbar button, select Working Sets tab
   - Select working set 1, click Edit
   - Delete the newly created mask
   - Exit Settings, check that the new mask does not appear in the Zowe Explorer window anymore
3. $${\color{orange}\textsf{Delete\ all\ masks}}$$
   - $${\color{orange}\textsf{Open\ Settings\ with\ the\ toolbar\ button,\ choose\ Working\ Sets\ tab}}$$
   - $${\color{orange}\textsf{Choose\ working\ set\ 1,\ click\ Edit}}$$
   - $${\color{orange}\textsf{Delete\ all\ masks\ from\ the\ working\ set,\ click\ Ok}}$$
   - $${\color{orange}\textsf{Exit\ Settings,\ check\ that\ there\ are\ no\ any\ masks\ in\ the\ Zowe\ Explorer\ window\ under\ the\ specified\ working\ set}}$$
4. Change connection from valid to invalid
   - Open Settings with the toolbar button, select Working Sets tab
   - Select working set 2, click Edit
   - Change the connection of the working set to the invalid one, save
   - Exit Settings, in the Zowe Explorer, reveal the working set masks list, open any mask
   - Check that the correct error message appears
5. Change connection from invalid to valid
   - Open Settings with the toolbar button, select Working Sets tab
   - Select working set 2, click Edit
   - Change the connection of the working set to the valid one, save
   - Exit Settings, in the Zowe Explorer, reveal the working set masks list, open any mask
   - Check that the datasets or files list appears
6. Edit a working set from context menu
   - Click the right mouse button on the working set 2, select Edit
   - Add a new mask "/u/zosmfad", click Ok
   - Check that the mask is added in the Zowe Explorer view
7. Rename the working set
   - Click the right mouse button on the working set 2, select Rename
   - Set the same name as the working set 3, check that error appears
   - Change the name to a new unique one, click Ok
   - Check that the name is changed in the Zowe Explorer view

### ✋ Delete working set

**Prereqs:**

1. Create a connection 1
2. Create a connection 2
3. Create a working set 1 with a connection 1 and a mask for datasets
4. Create a working set 2 with a connection 2
5. Create a working set 3 with a connection 2

**Execution:**
1. Delete the working set 1 from a context menu, check the working set is deleted both in the Zowe Explorer view and settings
2. $${\color{orange}\textsf{Delete\ all\ the\ rest\ working\ sets,\ check\ they\ are\ deleted\ both\ in\ the\ Zowe\ Explorer\ view\ and\ settings}}$$
3. $${\color{orange}\textsf{Create\ 3\ working\ sets\ associated\ with\ a\ connection\ 2,\ delete\ the\ first\ one\ and\ the\ last\ one,\ check\ they\ are\ deleted\ and\ the\ remaining\ one\ is\ still\ there}}$$

### ✋ Password change

**Prereqs:**

1. Create a valid connection 1 on a z/OS < 2.5
2. Create a valid connection 2 on a z/OS >= 2.5

**Execution:**

1. $${\color{orange}\textsf{Open\ the\ connection\ 1\ Edit\ dialog,\ check\ that\ there\ is\ no\ functionality\ to\ change\ a\ password}}$$
2. $${\color{orange}\textsf{Open\ the\ connection\ 2\ Edit\ dialog,\ change\ the\ password\ of\ the\ user's\ password\ to\ an\ invalid\ one,\ check\ that\ the\ error\ appears}}$$
3. $${\color{orange}\textsf{Change\ the\ password\ to\ the\ correct\ one,\ check\ that\ the\ change\ is\ successful}}$$

### ✋ Create a directory (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask

**Execution:**

1. Create a new USS directory with rwxr--rw- and a valid name, check that the folder is created and the mask is refreshed
2. Try to create a USS directory with an incorrect name (e.g. "invalid/name" or 256 chars long), check that the errors appear
3. Try to create a USS directory that has the same name as an already created file or folder, check that the error appears
4. $${\color{orange}\textsf{Try\ to\ create\ a\ USS\ directory\ in\ a\ path\ without\ write\ permissions,\ check\ that\ the\ error\ appears}}$$

### ✋ Create a file (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask

**Execution:**

1. Create a new USS file with rwx-rw-r-- and a valid name, check that the file is created and the mask is refreshed
2. Try to create a USS file with an incorrect name (e.g. "invalid/name" or 256 chars long), check that the errors appear
3. Try to create a USS file that has the same name as an already created file or folder, check that the error appears
4. $${\color{orange}\textsf{Try\ to\ create\ a\ USS\ file\ in\ a\ path\ without\ write\ permissions,\ check\ that\ the\ error\ appears}}$$
5. $${\color{orange}\textsf{Create\ a\ USS\ file,\ try\ to\ create\ a\ USS\ file\ with\ the\ same\ name,\ check\ that\ the\ error\ appears}}$$

### ✋ View a file (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask

**Execution:**

1. $${\color{orange}\textsf{Open\ a\ USS\ file\ with\ read-write\ permissions,\ check\ that\ the\ content\ is\ displayed\ and\ is\ editable}}$$
2. $${\color{orange}\textsf{Open\ a\ USS\ file\ with\ read\ permissions,\ check\ that\ the\ content\ is\ displayed\ and\ is\ not\ editable}}$$
3. $${\color{orange}\textsf{Try\ to\ open\ a\ USS\ file\ without\ any\ permissions,\ check\ that\ the\ error\ appears}}$$

### ✋ Edit a file (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a file with some content

**Execution:**

1. $${\color{orange}\textsf{Create\ a\ file\ with\ rwxrw-r--,\ add\ some\ content\ in\ it,\ save}}$$
2. $${\color{orange}\textsf{Create\ a\ file\ with\ r--r--r--,\ try\ to\ add\ some\ content,\ check\ that\ an\ error\ message\ appears}}$$
3. $${\color{orange}\textsf{Create\ a\ file\ without\ any\ permissions,\ try\ to\ add\ some\ content,\ check\ that\ an\ error\ message\ appears}}$$
4. $${\color{orange}\textsf{Change\ the\ file's\ permissions\ to\ rwxrw-r--,\ add\ some\ content\ and\ save\ it,\ reopen\ the\ file,\ check\ that\ the\ content\ is\ correct}}$$

### ✋ Encoding (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a file with some content

**Execution:**

1. $${\color{orange}\textsf{Create\ a\ file\ 1\ with\ rwxrw-r--,\ add\ some\ content\ in\ it,\ save}}$$
2. $${\color{orange}\textsf{Open\ the\ file's\ properties,\ change\ it's\ encoding\ with\ "Change"\ to\ some\ encoding\ with\ visible\ changes\ on\ the\ content,\ open\ the\ file,\ check\ that\ the\ encoding\ changes\ took\ effect}}$$
3. $${\color{orange}\textsf{Reopen\ the\ file\ 1,\ check\ that\ the\ encoding\ changes\ are\ still\ in\ effect}}$$
4. $${\color{orange}\textsf{Create\ a\ file\ 2\ with\ rwxrw-r--,\ add\ some\ content\ in\ it,\ save}}$$
5. $${\color{orange}\textsf{Open\ the\ file's\ properties,\ change\ it's\ encoding\ with\ "Reload"\ to\ some\ encoding\ with\ visible\ changes\ on\ the\ content,\ open\ the\ file,\ check\ that\ the\ encoding\ changes\ took\ effect}}$$
6. $${\color{orange}\textsf{Reopen\ the\ file\ 2,\ check\ that\ the\ encoding\ changes\ are\ still\ in\ effect}}$$
7. $${\color{orange}\textsf{Change\ the\ encoding\ of\ the\ file\ 2\ to\ the\ previous\ one,\ check\ that\ the\ content\ is\ the\ same\ as\ before\ the\ change}}$$

### ✋ File and directory properties (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a folder (r--r--r--) and a file with some content in it

**Execution:**

1. $${\color{orange}\textsf{Check\ the\ folder\ permissions,\ check\ that\ only\ permissions\ could\ be\ changed}}$$
2. $${\color{orange}\textsf{Open\ the\ folder,\ check\ the\ file\ permissions,\ check\ that\ only\ permissions\ could\ be\ changed}}$$
3. $${\color{orange}\textsf{Repeat\ the\ first\ two\ parts\ with\ different\ permission\ combinations}}$$

### ✋ Rename (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a folder (rwxrw-r--), a folder with the same permissions inside of the first one, and a file with some content in it

**Execution:**

1. $${\color{orange}\textsf{Set\ "auto-sync"\ to\ checked}}$$
2. $${\color{orange}\textsf{Open\ the\ file,\ try\ to\ rename\ it,\ check\ that\ rename\ functions\ correctly,\ reopen\ the\ file,\ check\ the\ content\ is\ the\ same}}$$
3. $${\color{orange}\textsf{Set\ "auto-sync"\ to\ unchecked}}$$
4. $${\color{orange}\textsf{Open\ the\ file,\ try\ to\ rename\ it,\ check\ that\ rename\ functions\ correctly,\ check\ the\ Sync\ dialog\ appears,\ choose\ "not\ to\ sync",\ reopen\ the\ file,\ check\ the\ content\ is\ the\ same}}$$
5. $${\color{orange}\textsf{Open\ the\ file,\ try\ to\ rename\ it,\ check\ that\ rename\ functions\ correctly,\ check\ the\ Sync\ dialog\ appears,\ choose\ "to\ sync",\ reopen\ the\ file,\ check\ the\ content\ is\ the\ same}}$$
6. $${\color{orange}\textsf{Try\ to\ rename\ the\ internal\ folder,\ check\ the\ folder\ is\ renamed}}$$
7. $${\color{orange}\textsf{Try\ to\ rename\ the\ external\ folder,\ check\ the\ folder\ is\ renamed\ and\ the\ content\ of\ the\ folder\ is\ the\ same}}$$
8. $${\color{orange}\textsf{Try\ to\ rename\ the\ file\ to\ the\ same\ name\ as\ the\ internal\ folder\ has,\ check\ it\ is\ impossible,\ repeat\ the\ same\ with\ the\ folder}}$$
9. $${\color{orange}\textsf{Try\ to\ rename\ the\ external\ folder\ while\ the\ file\ is\ open\ in\ editor,\ check\ the\ functionality\ is\ correct}}$$

### ✋ Permissions (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a folder (r-xr-xr-x) and a file (r-xr-xr-x) with some content in it

**Execution:**

1. $${\color{orange}\textsf{Check\ that\ it\ is\ not\ possible\ to\ create\ a\ file\ in\ the\ folder\ with\ read\-only\ and\ execute\ permissions}}$$
2. $${\color{orange}\textsf{Change\ the\ folder\ permissions\ to\ \-wx\-wx\-wx\,\ check\ that\ it\ is\ not\ possible\ to\ list\ the\ folder\ with\ write\-only\ and\ execute\ permissions}}$$
3. $${\color{orange}\textsf{Change\ the\ folder\ permissions\ to\ rwxrw\-r\-\-}}$$
4. $${\color{orange}\textsf{Check\ that\ it\ is\ not\ possible\ to\ change\ the\ file\ content\ with\ read\-only\ and\ execute\ permissions}}$$
5. $${\color{orange}\textsf{Change\ the\ file\ permissions\ to\ \-wx\-wx\-wx\,\ check\ that\ it\ is\ not\ possible\ to\ open\ the\ file\ with\ write\-only\ and\ execute\ permissions}}$$

### ✋ Copy file & folder (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a folder (rwxrw-r--) and a file (rwxrw-r--) with some content in it
3. Create another folder (rwxrw-r--) and another file (rwxrw-r--) with some content in it
4. Create another folder (rwxrw-r--) and a file (rwxrw-r--) with the same name as the second one with some content in it

**Execution:**

1. $${\color{orange}\textsf{Right\-click\ on\ the\ first\ file\,\ choose\ \"Copy\"\ in\ the\ context\ menu\,\ right\-click\ on\ the\ second\ folder\,\ choose\ \"Paste\"\ in\ the\ context\ menu\,\ check\ that\ the\ first\ file\ is\ copied\ from\ the\ first\ folder\ to\ the\ second\ one\ and\ did\ not\ disappear\ from\ the\ first\ one}}$$
2. $${\color{orange}\textsf{Change\ the\ content\ of\ the\ first\ file\,\ try\ to\ do\ the\ same\ action\ as\ in\ the\ first\ point\,\ check\ that\ the\ correct\ conflicts\ resolution\ mechanism\ is\ provided\,\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ file\ is\ copied\ the\ same\ way\,\ open\ it\ in\ the\ second\ folder,\ check\ that\ the\ content\ is\ changed\ respectively}}$$
3. $${\color{orange}\textsf{Repeat\ the\ second\ point\,\ but\ choose\ \"Decide\ for\ each\"\,\ then\ \"Skip\"\,\ check\ that\ in\ the\ second\ folder\ the\ content\ of\ the\ file\ is\ not\ changed}}$$
4. $${\color{orange}\textsf{Try\ to\ copy\ the\ first\ file\ to\ the\ first\ directory\ \(recursive\ copy\)\,\ in\ the\ \"Conflicts\ resolution\"\ dialog\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ content\ of\ the\ file\ is\ not\ changed}}$$
5. $${\color{orange}\textsf{Repeat\ the\ fifth\ point\,\ choose\ \"Decide\ for\ each\"\,\ choose\ \"Use\ new\ name\"\,\ check\ that\ the\ file\ is\ copied\ with\ a\ new\ name\ and\ the\ same\ content\ as\ the\ original\ one}}$$
6. $${\color{orange}\textsf{Copy\ the\ second\ folder\ files\ to\ the\ third\ one\,\ check\ that\ the\ correct\ conflicts\ resolution\ mechanism\ is\ provided\,\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ third\ folder\ now\ contains\ the\ files\ from\ the\ second\ one\ and\ the\ original\ one\,\ that\ was\ in\ the\ third\ folder\ before\ the\ copy}}$$
7. $${\color{orange}\textsf{Change\ the\ content\ of\ the\ files\ in\ the\ second\ folder\,\ repeat\ the\ sixth\ point\,\ but\ choose\ \"Decide\ for\ each\"\ and\ choose\ one\ \"Skip\"\ and\ one\ \"Overwrite\"\,\ check\ the\ \"Skip\"\ option\ do\ not\ change\ the\ content\ of\ the\ same\ file\ in\ the\ third\ folder\,\ and\ the\ \"Overwrite\"\ does\ the\ change}}$$

### ✋ Move + D&D file & folder (USS)

**Prereqs:**

1. Create a valid connection, a working set and a USS mask
2. Create a folder (rwxrw-r--) and a file (rwxrw-r--) with some content in it
3. Create another folder (rwxrw-r--) and another file (rwxrw-r--) with some content in it
4. Create another folder (rwxrw-r--) and a file (rwxrw-r--) with the same name as the second one with some content in it

**Execution:**

1. $${\color{orange}\textsf{Right\-click\ on\ the\ first\ file\,\ choose\ \"Cut\"\ in\ the\ context\ menu\,\ right\-click\ on\ the\ second\ folder\,\ choose\ \"Paste\"\ in\ the\ context\ menu\,\ check\ that\ the\ first\ file\ is\ copied\ from\ the\ first\ folder\ to\ the\ second\ one\ and\ disappear\ from\ the\ first\ one}}$$
2. $${\color{orange}\textsf{Recreate\ the\ first\ file\,\ try\ to\ do\ the\ same\ action\ as\ in\ the\ first\ point\,\ check\ that\ the\ correct\ conflicts\ resolution\ mechanism\ is\ provided\,\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ file\ is\ moved\ the\ same\ way\,\ open\ it\ in\ the\ second\ folder\,\ check\ that\ the\ content\ is\ changed\ respectively}}$$
3. $${\color{orange}\textsf{Repeat\ the\ second\ point\,\ but\ choose\ \"Decide\ for\ each\"\,\ then\ \"Skip\"\,\ check\ that\ in\ the\ second\ folder\ the\ content\ of\ the\ file\ is\ not\ changed}}$$
4. $${\color{orange}\textsf{Try\ to\ move\ the\ first\ file\ to\ the\ first\ directory\ \(recursive\ move\)\,\ in\ the\ \"Conflicts\ resolution\"\ dialog\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ content\ of\ the\ file\ is\ not\ changed}}$$
5. $${\color{orange}\textsf{Repeat\ the\ fifth\ point\,\ choose\ \"Decide\ for\ each\"\,\ choose\ \"Use\ new\ name\"\,\ check\ that\ the\ file\ is\ moved\ with\ a\ new\ name\ and\ the\ same\ content\ as\ the\ original\ one}}$$
6. $${\color{orange}\textsf{Move\ the\ second\ folder\ files\ to\ the\ third\ one\ using\ \"Drag\ and\ Drop\"\ mechanism\,\ check\ that\ the\ correct\ conflicts\ resolution\ mechanism\ is\ provided\,\ choose\ \"Overwrite\ for\ all\"\,\ check\ that\ the\ third\ folder\ now\ contains\ the\ files\ from\ the\ second\ one\ and\ the\ original\ one\,\ that\ was\ in\ the\ third\ folder\ before\ the\ copy}}$$
7. $${\color{orange}\textsf{Create\ new\ files\ in\ the\ second\ folder\,\ repeat\ the\ sixth\ point\,\ but\ choose\ \"Decide\ for\ each\"\ and\ choose\ one\ \"Skip\"\ and\ one\ \"Overwrite\"\,\ check\ the\ \"Skip\"\ option\ do\ not\ change\ the\ content\ of\ the\ same\ file\ in\ the\ third\ folder\,\ and\ the\ \"Overwrite\"\ does\ the\ change}}$$
7. $${\color{orange}\textsf{Using\ \"Drag\ and\ Drop\"\ mechanism\,\ move\ the\ first\ folder\ to\ the\ third\ one\,\ check\ that\ the\ first\ folder\ is\ fully\ moved\ as\ the\ internal\ folder\ of\ the\ third\ one\,\ and\ the\ content\ of\ the\ files\ in\ the\ first\ folder\ stayed\ the\ same}}$$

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


## Consistency tracking

To track the consistency of the test suite, the next list is used:
- [x] [Allocate data sets](#-Allocate-data-sets). Related issue: [#282](https://github.com/zowe/zowe-explorer-intellij/issues/282)
- [x] [Allocating data sets with invalid parameters](#-Allocating-data-sets-with-invalid-parameters). Related issue: [#284](https://github.com/zowe/zowe-explorer-intellij/issues/284)
- [ ] [Create member in partitioned data set](#-Create-member-in-partitioned-data-set). Related issue: [#285](https://github.com/zowe/zowe-explorer-intellij/issues/285)
- [ ] [Verify data sets and members properties](#-Verify-data-sets-and-members-properties). Related issue: [#286](https://github.com/zowe/zowe-explorer-intellij/issues/286)
- [ ] [Copy/Cut/Paste - Sequential, PDS, Member](#-copycutpaste---sequential-pds-member). Related issue: [#288](https://github.com/zowe/zowe-explorer-intellij/issues/288)
- [ ] [Drag&Drop - Sequential, PDS, Member](#-dragdrop---sequential-pds-member). Related issue: [#297](https://github.com/zowe/zowe-explorer-intellij/issues/297)
- [ ] [Files Explorer - Sorting](#-files-explorer---sorting). Related issue: [#298](https://github.com/zowe/zowe-explorer-intellij/issues/298)
- [ ] [Open datasets and members for view](#-open-datasets-and-members-for-view). Related issue: [#299](https://github.com/zowe/zowe-explorer-intellij/issues/299)
- [ ] [Open datasets and members for edit](#-open-datasets-and-members-for-edit). Related issue: [#300](https://github.com/zowe/zowe-explorer-intellij/issues/300)
- [ ] [Copy/Cut/Paste - PDS / PDS/E](#-copycutpaste---pdspdse). Related issue: [#301](https://github.com/zowe/zowe-explorer-intellij/issues/301)
- [ ] [Validation of input into fields for dataset allocation](#-validation-of-input-into-fields-for-dataset-allocation). Related issue: [#302](https://github.com/zowe/zowe-explorer-intellij/issues/302)
- [ ] [Validation of interrupt messages](#-validation-of-interrupt-messages). Related issue: [#303](https://github.com/zowe/zowe-explorer-intellij/issues/303)
- [ ] [TSO console](#-tso-console). Related issue: [#304](https://github.com/zowe/zowe-explorer-intellij/issues/304)
- [ ] [Delete multiple files / folders / datasets](#-delete-multiple-files--folders--datasets). Related issue: [#305](https://github.com/zowe/zowe-explorer-intellij/issues/305)
- [ ] [Add valid connection](#-add-valid-connection). Related issue: [#306](https://github.com/zowe/zowe-explorer-intellij/issues/306)
- [ ] [Add invalid connection](#-add-invalid-connection). Related issue: [#307](https://github.com/zowe/zowe-explorer-intellij/issues/307)
- [ ] [Edit existing connection](#-edit-existing-connection). Related issue: [#308](https://github.com/zowe/zowe-explorer-intellij/issues/308)
- [ ] [Delete connection](#-delete-connection). Related issue: [#312](https://github.com/zowe/zowe-explorer-intellij/issues/312)
- [ ] [Create a working set with valid masks](#-create-a-working-set-with-valid-masks). Related issue: [#313](https://github.com/zowe/zowe-explorer-intellij/issues/313)
- [ ] [Check name and masks validation in working set (z/OS datasets)](#-check-name-and-masks-validation-in-working-set-zos-datasets). Related issue: [#314](https://github.com/zowe/zowe-explorer-intellij/issues/314)
- [ ] [Edit working set](#-edit-working-set). Related issue: [#329](https://github.com/zowe/zowe-explorer-intellij/issues/329)
- [ ] [Delete working set](#-delete-working-set). Related issue: [#330](https://github.com/zowe/zowe-explorer-intellij/issues/330)
- [ ] [Password change](#-password-change). Related issue: [#331](https://github.com/zowe/zowe-explorer-intellij/issues/331)
- [ ] [Create a directory (USS)](#-create-a-directory-uss). Related issue: [#332](https://github.com/zowe/zowe-explorer-intellij/issues/332)
- [ ] [Create a file (USS)](#-create-a-file-uss). Related issue: [#333](https://github.com/zowe/zowe-explorer-intellij/issues/333)
- [ ] [View a file (USS)](#-view-a-file-uss). Related issue: [#334](https://github.com/zowe/zowe-explorer-intellij/issues/334)
- [ ] [Edit a file (USS)](#-edit-a-file-uss). Related issue: [#335](https://github.com/zowe/zowe-explorer-intellij/issues/335)
- [ ] [Encoding (USS)](#-encoding-uss). Related issue: [#336](https://github.com/zowe/zowe-explorer-intellij/issues/336)
- [ ] [File and directory properties (USS)](#-file-and-directory-properties-uss). Related issue: [#337](https://github.com/zowe/zowe-explorer-intellij/issues/337)
- [ ] [Rename (USS)](#-rename-uss). Related issue: [#341](https://github.com/zowe/zowe-explorer-intellij/issues/341)
- [ ] [Permissions (USS)](#-permissions-uss). Related issue: [#347](https://github.com/zowe/zowe-explorer-intellij/issues/347)
- [ ] [Copy file & folder (USS)](#-copy-file--folder-uss). Related issue: [#348](https://github.com/zowe/zowe-explorer-intellij/issues/348)
- [ ] [Move + D&D file & folder (USS)](#-move--dd-file--folder-uss). Related issue: [#349](https://github.com/zowe/zowe-explorer-intellij/issues/349)
- [ ] [Dataset members filtering](#-dataset-members-filtering). Related issue: [#350](https://github.com/zowe/zowe-explorer-intellij/issues/350)