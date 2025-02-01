This page provides a description of a regression test suite for the plugin

## Some instructions

There is a regression test suite exists for the plugin. To mark the consistency between manual and automated regression test cases, some indications are applied:

* $${\color{orange} this \space text \space means \space that \space the \space steps \space are \space present \space in \space manual \space test \space suite \space and \space are \space missing \space in \space automated \space test \space suite}$$
* $${\color{green} this \space text \space means \space that \space the \space steps \space are \space present \space in \space automated \space test \space suite \space and \space are \space missing \space in \space manual \space test \space suite}$$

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

5. $${\color{green}Use \space dataset \space organizations:}$$
   - $${\color{green}Partitioned \space (PO)}$$
   - $${\color{green}Sequential \space (PS)}$$
   - $${\color{green}Partitioned \space Extended \space (PO-E)}$$
   - $${\color{green}Dataset \space parameters}$$
   - $${\color{green}Allocation \space unit \space = \space 80}$$
   - $${\color{green}Primary \space allocation \space = \space 10}$$
   - $${\color{green}Secondary \space allocation \space = \space 1}$$
   - $${\color{green}Directory \space = \space 1}$$
   - $${\color{green}LRECL \space = \space 3200 \space if \space Format \space is \space "F" \space else \space 80}$$
   - $${\color{green}Block \space size \space = \space 3200}$$
   - $${\color{green}Average \space block \space Length \space = \space 0}$$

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

4. $${\color{green}Check \space next \space field \space config:}$$

| $${\color{green}\\#}$$ | $${\color{green}DSN}$$ | $${\color{green}Org}$$ | $${\color{green}Prim \space Alloc}$$ | $${\color{green}Sec \space Alloc}$$ | $${\color{green}Dir}$$ | $${\color{green}RecFM}$$ | $${\color{green}LRECL}$$ | $${\color{green}Blksz}$$ | $${\color{green}Avg \space Blk \space Len}$$ |
| - | - | - | - | - | - | - | - | - | - |
| $${\color{green}1}$$ | $${\color{green}A23456789.A}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}1}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}3200}$$ | $${\color{green}0}$$ |
| $${\color{green}2}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}-2}$$ | $${\color{green}0}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}3200}$$ | $${\color{green}0}$$ |
| $${\color{green}3}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}0}$$ | $${\color{green}0}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}3200}$$ | $${\color{green}0}$$ |
| $${\color{green}4}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}0}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}0}$$ | $${\color{green}3200}$$ | $${\color{green}0}$$ |
| $${\color{green}5}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}-10}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}3200}$$ | $${\color{green}0}$$ |
| $${\color{green}6}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}0}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}-1}$$ | $${\color{green}0}$$ |
| $${\color{green}7}$$ | $${\color{green}A23.A23}$$ | $${\color{green}PO}$$ | $${\color{green}TRK}$$ | $${\color{green}10}$$ | $${\color{green}0}$$ | $${\color{green}1}$$ | $${\color{green}FB}$$ | $${\color{green}80}$$ | $${\color{green}3200}$$ | $${\color{green}-1}$$ |

### Create member in partitioned data set

1. $${\color{orange}Click \space with \space the \space right \space mouse \space button \space on \space any \space library \space type \space data \space set. \space Click \space New \space -> \space Member. \space Enter \space the \space new \space member \space name \space and \space click \space ok.}$$
2. $${\color{orange}Try \space to \space create \space members \space with \space invalid \space names \space (too \space long, \space start \space with \space digit, \space contain \space incorrect \space chars).}$$

### Verify data sets and members properties

1. $${\color{orange}Right \space click \space on \space dataset \space -> \space Properties}$$
2. $${\color{green}Create:}$$
   1. $${\color{green}Dataset:}$$
      - $${\color{green}DsOrg: \space PS, \space Alloc \space unit: \space TRK, \space RECFM: \space VB, \space LRECL: \space 255}$$
   2. $${\color{green}Member:}$$
      - $${\color{green}Name: \space TESTM, \space vers: \space 1, \space mod: \space 0, \space c4date: \space 2015/08/12, \space m4date: \space 2015/08/12, \space cnorc: \space 22, \space inorc: \space 22, \space mnorc: \space 0, \space mtime: \space 05:48, \space msec: \space 43, \space user: \space IBMUSER, \space sclm: \space N}$$
   3. $${\color{green}USS file:}$$
      - $${\color{green}Name: \space testFile, \space mode: \space -rwxr--rw-, \space size: \space 20, \space uid: \space 0, \space user: \space ZOSMFAD, \space gid: \space 1, \space group: \space OMVSGRP, \space mtime: \space 2015-11-24T02:12:04}$$
   4. $${\color{green}USS \space directory}$$
      - $${\color{green}Name: \space testFolder, \space mode: \space drwxr--rw-, \space size: \space 888, \space uid: \space 0, \space user: \space ZOSMFAD, \space gid: \space 1, \space group: \space OMVSGRP, \space mtime: \space 2013-05-07T11:23:08}$$
3. $${\color{green}Call \space and \space check \space property \space for \space the \space member}$$
4. $${\color{green}Call \space and \space check \space property \space for \space the \space dataset}$$
5. $${\color{green}Call \space and \space check \space property \space for \space the \space USS \space file}$$
6. $${\color{green}Call \space and \space check \space property \space for \space the \space USS \space dir}$$

## Consistency tracking

To track the consistency of the test suite, the next list is used:
- [ ] [Allocate data sets](#Allocate-data-sets). Related issue: [#282](https://github.com/zowe/zowe-explorer-intellij/issues/282)
- [ ] [Allocating data sets with invalid parameters](#Allocating-data-sets-with-invalid-parameters). Related issue: [#284](https://github.com/zowe/zowe-explorer-intellij/issues/284)
- [ ] [Create member in partitioned data set](#Create-member-in-partitioned-data-set). Related issue: [#285](https://github.com/zowe/zowe-explorer-intellij/issues/285)
- [ ] [Verify data sets and members properties](#Verify-data-sets-and-members-properties). Related issue: [#286](https://github.com/zowe/zowe-explorer-intellij/issues/285)
