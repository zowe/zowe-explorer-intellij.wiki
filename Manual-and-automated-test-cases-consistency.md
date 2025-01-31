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

## Consistency tracking

To track the consistency of the test suite, the next list is used:
- [ ] [Allocate data sets](#Allocate-data-sets). Related issue: [#282](https://github.com/zowe/zowe-explorer-intellij/issues/282)

