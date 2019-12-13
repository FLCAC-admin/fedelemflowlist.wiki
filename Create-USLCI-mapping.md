# Instructions for Creating the FlowMapping specifically for USLCI

The USLCI mappings were created based on separate context and flowable mappings, along with
manual overrides for cases where automated flowable-context mappings would not like to desired mappings

1. Run the script [extract_mapping_data_from_Excel](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/scripts/extract_mapping_data_from_Excel.py)
2. Run the script [build_USLCI_mapping](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/scripts/build_USLCI_mapping.py)
3. Flow the last two steps in [Creating or Editing FlowMappings](Creating-or-Editing-FlowMappings) to test and commit.
