These instructions are intended for maintainers who wish to rebuild the list after edits to the input files.

1. Check and update the flow list specs in [globals.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/fedelemflowlist/globals.py) to update `list_version` and that flow 
classes are correct.

2. Verify that all files for the flow classes are in input, including those beginning with the flow class name and ending with
'..Flowables.csv', '..FlowablePrimaryContexts.csv', and '..Flowables.csv', along with the two context files,
 `Contexts.csv` and `SecondaryPrimaryContexts.csv`.
 
3. Run the test script [test_input_files.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_input_files.py), to run a series of tests on these input files to make sure they
are valid. Proceed only if all tests pass.

4. Run the [flowlist.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/fedelemflowlist/flowlist.py) script.
 This will rewrite over the output/FedElemFlowListMaster.parquet. 

5. Run the test script [test_flow_list.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_flow_list.py)
 script to verify the integrity of the generated flow list.



