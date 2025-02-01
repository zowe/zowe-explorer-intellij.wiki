This page provides a description of a regression test suite for the plugin

## Some instructions

There is a regression test suite exists for the plugin. To mark the consistency between manual and automated regression test cases, some indications are applied:
```diff
- this text means that the steps are present in manual test suite and are missing in automated test suite
+ this text means that the steps are present in automated test suite and are missing in manual test suite
```

## Regression test suite

### Allocate data sets

1. Click with the right mouse button on any working set
2. Click **New** -> **Dataset**
3. Input desired valid parameters into a data set allocation window and click OK.
4. Create datasets of each of the formats:
```diff
F
FB
V
VA
VB
- U
```


```diff
+ 5. Use dataset organizations: 
+   - Partitioned (PO)
+   - Sequential (PS)
+   - Partitioned Extended (PO-E)
+   - Dataset parameters
+   - Allocation unit = 80
+   - Primary allocation = 10
+   - Secondary allocation =1
+   - Directory = 1
+   - LRECL= 3200 if Format is "F" else  80
+   - Block size = 3200
+   - Average block Length = 0
```

### Allocating data sets with invalid parameters

1. Check all fields interface validation:

   * Try to input invalid data set name
```diff
-   * Try to input text or special chars into numeric fields
```

2. Try to create data set with invalid combination of parameters (fill several different here):

   1) Record format: V Record length: 1 Block size: 0
   2) Record format: FB Record length: 255 Block size: 1
   3) Record format: F Record length: 80 Block size: 1
   4) Record format: VB Record length: 2 Block size: 1

```diff
- 3. Try to create data set with invalid combination and valid dataset and member name of parameters (fill several different here).
- 
-    1) preset: custom dataset, Record format: V Record length: 1 
-    2) preset: sequential dataset, Record format: V Record length: 1 
-    3) preset: PDS dataset, Record format: V Record length: 1 
-    4) preset: PDS with empty member dataset, Record format: V Record length: 1
-    5) preset: PDS with sample JCL member dataset, Record format: V Record length: 1

+ 4. Check next field config:
+ 
+ | # | DSN| Org | Prim Alloc | Sec Alloc | Dir | RecFM | LRECL | Blksz | Avg Blk Len |
+ | - | - | - | - | - | - | - | - | - | - |
+ | 1 | A23456789.A | PO | TRK | 10 | 1 | 1 | FB | 80 | 3200 | 0 |
+ | 2 | A23.A23 | PO | TRK | -2 | 0 | 1 | FB | 80 | 3200 | 0 |
+ | 3 | A23.A23 | PO | TRK | 10 | 0 | 0 | FB | 80 | 3200 | 0 |
+ | 4 | A23.A23 | PO | TRK | 10 | 0 | 1 | FB | 0 | 3200 | 0 |
+ | 5 | A23.A23 | PO | TRK | 10 | -10 | 1 | FB | 80 | 3200 | 0 |
+ | 6 | A23.A23 | PO | TRK | 10 | 0 | 1 | FB | 80 | -1 | 0 |
+ | 7 | A23.A23 | PO | TRK | 10 | 0 | 1 | FB | 80 | 3200 | -1 |
```

## Consistency tracking

To track the consistency of the test suite, the next list is used:
- [ ] [Allocate data sets](#Allocate-data-sets). Related issue: [#282](https://github.com/zowe/zowe-explorer-intellij/issues/282)
- [ ] [Allocating data sets with invalid parameters](#Allocating-data-sets-with-invalid-parameters). Related issue: [#284](https://github.com/zowe/zowe-explorer-intellij/issues/284)

