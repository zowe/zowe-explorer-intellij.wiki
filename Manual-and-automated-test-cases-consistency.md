This page provides a description of a regression test suite for the plugin

## Some instructions

There is a regression test suite exists for the plugin. To mark the consistency between manual and automated regression test cases, some indications are applied:

* $${\color{orange} this \space text \space means \space that \space the \space steps \space are \space present \space in \space manual \space test \space suite \space and \space are \space missing \space in \space automated \space test \space suite}$$

## Regression test suite

### Allocate data sets

1. Click with the right mouse button on any working set
2. Click **New** -> **Dataset**
3. Input desired valid parameters into a data set allocation window and click OK.
4. Create datasets of each of the formats:

   * F
   * FB
   * V
   * VA
   * VB
   * $${\color{orange} U }$$

5. Use dataset organizations:
   - Partitioned (PO)
   - Sequential (PS)
   - Partitioned Extended (PO-E)
   - Dataset parameters
   - Allocation unit = 80
   - Primary allocation = 10
   - Secondary allocation = 1
   - Directory = 1
   - LRECL = 3200 if Format is "F" else 80
   - Block size = 3200
   - Average block Length = 0

### Allocating data sets with invalid parameters

1. Check all fields interface validation:

   * Try to input invalid data set name
   * $${\color{orange}Try \space to \space input \space text \space or \space special \space chars \space into \space numeric \space fields}$$

2. Try to create data set with invalid combination of parameters (fill several different here):

   1) Record format: V Record length: 1 Block size: 0
   2) Record format: FB Record length: 255 Block size: 1
   3) Record format: F Record length: 80 Block size: 1
   4) Record format: VB Record length: 2 Block size: 1


3. $${\color{orange}Try \space to \space create \space data \space set \space with \space invalid \space combination \space and \space valid \space dataset \space and \space member \space name \space of \space parameters \space (fill \space several \space different \space here).}$$

   1) $${\color{orange}preset: \space custom \space dataset, \space Record \space format: \space V \space Record \space length: \space 1}$$
   2) $${\color{orange}preset: \space sequential \space dataset, \space Record \space format: \space V \space Record \space length: \space 1}$$
   3) $${\color{orange}preset: \space PDS \space dataset, \space Record \space format: \space V \space Record \space length: \space 1}$$
   4) $${\color{orange}preset: \space PDS \space with \space empty \space member \space dataset, \space Record \space format: \space V \space Record \space length: \space 1}$$
   5) $${\color{orange}preset: \space PDS \space with \space sample \space JCL \space member \space dataset, \space Record \space format: \space V \space Record \space length: \space 1}$$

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

### Create member in partitioned data set

1. $${\color{orange}Click \space with \space the \space right \space mouse \space button \space on \space any \space library \space type \space data \space set. \space Click \space New \space -> \space Member. \space Enter \space the \space new \space member \space name \space and \space click \space ok.}$$
2. $${\color{orange}Try \space to \space create \space members \space with \space invalid \space names \space (too \space long, \space start \space with \space digit, \space contain \space incorrect \space chars).}$$

### Verify data sets and members properties

1. $${\color{orange}Right \space click \space on \space dataset \space -> \space Properties}$$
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

### Copy/Cut/Paste - Sequential, PDS, Member

1. $${\color{orange}Right \space click \space on \space the \space member \space -> \space Click \space copy \space (or \space Choose \space member \space -> \space Click \space CTRL \space + \space C)}$$
2. $${\color{orange}Right \space click \space on \space the \space another \space dataset \space -> \space Click \space paste \space (or  \space Choose \space another \space dataset \space -> \space Click \space CTRL \space + \space V).}$$
3. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Skip \space for \space All.}$$
4. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Overwrite \space for \space All.}$$
5. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Skip.}$$
6. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Overwrite.}$$
7. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Use \space new \space name.}$$
8. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder.}$$
9. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Skip \space for \space All.}$$
10. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Overwrite \space for \space All.}$$
11. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Skip.}$$
12. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Overwrite.}$$
13. $${\color{orange}Repeat \space step \space 1 \space by \space copying \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Decide \space for \space Each \space -> \space Use \space new \space name.}$$
14. $${\color{orange}Repeat \space steps \space 1-12 \space for \space sequential \space dataset.}$$
15. $${\color{orange}Repeat \space steps \space 7-12 \space for \space PDS.}$$
16. $${\color{orange}Repeat \space steps \space 1-14 \space for \space CUT.}$$
17. $${\color{orange}Repeat \space steps \space 1-15 \space for \space multiple \space files.}$$
18. $${\color{orange}Repeat \space 2 \space for \space local \space file \space and \space choose \space Decide \space for \space Each \space -> \space Use \space new \space name}$$
19. $${\color{orange}Do \space copy \space non \space pds \space dataset \space to \space dataset \space with \space member \space name \space same \space to \space non \space pds \space (dataset \space ZOSMFAD.TEST \space and \space member \space name \space TEST). \space then \space choose \space "Decide \space for \space Each \space -> \space use \space new \space name"}$$
20. $${\color{orange}Repeat \space steps \space 1-16 \space in \space cross-system \space case}$$

### Drag&Drop - Sequential, PDS, Member

1. $${\color{orange}Drag \space a \space member \space to \space another \space dataset. \space Click \space Yes.}$$
2. $${\color{orange}Drag \space a \space member \space to \space another \space dataset. \space Click \space No \space (or \space close \space the \space window).}$$
3. $${\color{orange}Drag \space a \space member \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Yes \space -> \space Skip \space for \space All.}$$
4. $${\color{orange}Drag \space a \space member \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Yes \space -> \space Overwrite \space for \space All.}$$
5. $${\color{orange}Drag \space a \space member \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Skip.}$$
6. $${\color{orange}Drag \space a \space member \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Overwrite.}$$
7. $${\color{orange}Drag \space a \space member \space to \space the \space dataset \space that \space already \space has \space a \space member \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Use \space new \space name.}$$
8. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder. \space Click \space Yes.}$$
9. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder. \space Click \space No \space (or \space close \space the \space window).}$$
10. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Yes \space -> \space Skip \space for \space All.}$$
11. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Yes \space -> \space Overwrite \space for \space All.}$$
12. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Skip.}$$
13. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Overwrite.}$$
14. $${\color{orange}Drag \space a \space member \space to \space the \space USS \space folder \space that \space already \space has \space a \space file \space with \space the \space same \space name. \space Click \space Yes \space -> \space Decide \space for \space Each \space -> \space Use \space new \space name.}$$
15. $${\color{orange}Repeat \space steps \space 1-14 \space for \space sequential \space dataset.}$$
16. $${\color{orange}Repeat \space steps \space 8-14 \space for \space PDS.}$$
17. $${\color{orange}Repeat \space steps \space 1-16 \space for \space multiple \space files.}$$

### Files Explorer - Sorting

1. $${\color{orange}Check \space sorting \space by:}$$
  - $${\color{orange}name}$$
  - $${\color{orange}modification \space date}$$
  - $${\color{orange}type}$$
2. $${\color{orange}When \space sorting, \space the \space loading \space element \space is \space displayed \space instead \space of \space the \space data.}$$

### Open datasets and members for view

1. $${\color{orange}Use \space previously \space created \space WS \space with \space valid \space mask}$$
2. $${\color{orange}Open \space Sequental \space data \space set \space for \space view. \space Try \space to \space input \space something}$$
3. $${\color{orange}Open \space member \space of \space partitioned \space data \space set. \space Input \space something}$$
4. $${\color{orange}Try \space to \space open \space alias}$$

### Open datasets and members for edit

1. $${\color{orange}Edit \space sequential \space data \space set}$$
2. $${\color{orange}Edit \space member \space of \space partitioned \space data \space set}$$
3. $${\color{orange}Edit \space two \space members \space with \space the \space same \space name \space and \space close}$$

### Copy/Cut/Paste - PDS/PDSE

1. $${\color{orange}Copy \space member \space / \space USS \space file \space / \space local \space file \space to \space a \space PDS \space dataset}$$
2. $${\color{orange}Copy \space member \space / \space USS \space file \space / \space local \space file \space to \space a \space PDS/E \space dataset}$$
3. $${\color{orange}Do \space copy \space / \space cut \space member \space / \space USS \space file \space / \space local \space file \space to \space a \space PDS \space dataset}$$
4. $${\color{orange}Do \space copy \space / \space cut \space member \space / \space USS \space file \space / \space local \space file \space to \space a \space PDS/E \space dataset}$$

### Validation of input into fields for dataset allocation

1. $${\color{orange}For \space numeric \space fields, \space check \space messages \space for:}$$
   - $${\color{orange}values \space outside \space the \space int \space range}$$
   - $${\color{orange}check \space messages \space for \space non-numeric \space values}$$
2. $${\color{orange}Enter \space the \space correct \space dataset \space names. \space with \space excess \space length, \space starting \space with \space numbers, \space with \space special \space characters}$$

### Validation of interrupt messages

1. $${\color{orange}Interrupt \space actions \space under \space dataset:}$$
   - $${\color{orange}allocate \space like}$$
   - $${\color{orange}migrate}$$
   - $${\color{orange}rename}$$
   - $${\color{orange}delete}$$
   - $${\color{orange}submit}$$
2. $${\color{orange}Interrupt \space creating \space a \space new \space tso \space connection}$$
3. $${\color{orange}Interrupt \space creating \space during \space a \space check \space of \space a \space new \space connection}$$

### TSO console

1. $${\color{orange}Create \space a \space TSO \space Session}$$
2. $${\color{orange}Open \space a \space TSO \space Console}$$
3. $${\color{orange}Enter \space TSO \space commands: \space Allocate, \space Delete, \space Rename}$$
4. $${\color{orange}Click \space Cancel \space command \space (PA1)}$$
5. $${\color{orange}Submit \space pull \space and \space sleep \space Rexx \space scripts}$$

## Consistency tracking

To track the consistency of the test suite, the next list is used:
- [ ] [Allocate data sets](#Allocate-data-sets). Related issue: [#282](https://github.com/zowe/zowe-explorer-intellij/issues/282)
- [ ] [Allocating data sets with invalid parameters](#Allocating-data-sets-with-invalid-parameters). Related issue: [#284](https://github.com/zowe/zowe-explorer-intellij/issues/284)
- [ ] [Create member in partitioned data set](#Create-member-in-partitioned-data-set). Related issue: [#285](https://github.com/zowe/zowe-explorer-intellij/issues/285)
- [ ] [Verify data sets and members properties](#Verify-data-sets-and-members-properties). Related issue: [#286](https://github.com/zowe/zowe-explorer-intellij/issues/286)
- [ ] [Copy/Cut/Paste - Sequential, PDS, Member](#copycutpaste---sequential-pds-member). Related issue: [#288](https://github.com/zowe/zowe-explorer-intellij/issues/288)
- [ ] [Drag&Drop - Sequential, PDS, Member](#dragdrop---sequential-pds-member). Related issue: [#297](https://github.com/zowe/zowe-explorer-intellij/issues/297)
- [ ] [Files Explorer - Sorting](#files-explorer---sorting). Related issue: [#298](https://github.com/zowe/zowe-explorer-intellij/issues/298)
- [ ] [Open datasets and members for view](#open-datasets-and-members-for-view). Related issue: [#299](https://github.com/zowe/zowe-explorer-intellij/issues/299)
- [ ] [Open datasets and members for edit](#open-datasets-and-members-for-edit). Related issue: [#300](https://github.com/zowe/zowe-explorer-intellij/issues/300)
- [ ] [Copy/Cut/Paste - PDS/PDSE](#copycutpaste---pdspdse). Related issue: [#301](https://github.com/zowe/zowe-explorer-intellij/issues/301)
- [ ] [Validation of input into fields for dataset allocation](#validation-of-input-into-fields-for-dataset-allocation). Related issue: [#302](https://github.com/zowe/zowe-explorer-intellij/issues/302)
- [ ] [Validation of interrupt messages](#validation-of-interrupt-messages). Related issue: [#303](https://github.com/zowe/zowe-explorer-intellij/issues/303)
- [ ] [TSO console](#tso-console). Related issue: [#304](https://github.com/zowe/zowe-explorer-intellij/issues/304)
