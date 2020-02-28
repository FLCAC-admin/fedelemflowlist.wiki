The flow list mappings can be revised by adding to or editing the
mapping files used to associate the flow list with other datasets. Edits
to these files will update the flow list once it is rebuilt. This
process must be done through forking and a pull request.
See [Contributing](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/wiki/Contributing).

We recommend these steps:

1.  Read the [EPA
    Report](https://cfpub.epa.gov/si/si_public_search_results.cfm?simpleSearch=0&showCriteria=2&searchAll=elementary+flows&TIMSType=Published+Report&dateBeginPublishedPresented=07%2F31%2F2019)
    describing how the flows and contexts are defined.

2.  Identify the appropriate dataset for the flows you want to map or
    edit.

3.  Identify the [mapping
    file](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/fedelemflowlist/flowmapping) that
    needs to be updated, or create a new mapping file if it is a new
    source. Identify the flow you would like to update in the mapping
    file. If that flow is not present in the mapping file but is
    associated with records in the dataset being mapped, you will need
    to add a new line for that flow.

4.  If adding a new flowable, enter information as a new record in the
    mapping file in fields for which you have data. If you are editing
    an existing flow mapping, identify the record and edit the data
    accordingly.

5.  For all source flows, determine the TargetFlowName, TargetFlowContext, and TargetUnit from
    the FlowList, and add them to the mapping file. (see note below)

6.  Run the [add_uuid_to_flowmapping](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/scripts/add_uuid_to_flowmappings.py)
    script to automatically lookup and add the Target FlowUUID.

7.  Run the [test_flow_mapping](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_flow_mappings.py) to
    be sure your edits or new mapping file(s) are valid.

8.  After verifying that the mapping files are valid with the new flow
    mapping, create the pull request to be reviewed by one of the
    list [maintainers](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/wiki/People#maintainers).
    Please describe the reason for your change.

Please consult a [maintainer](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/wiki/People#maintainers) if
you would like to suggest other flow list changes.

Note: To assist with creating or updating flow mappings, users can generate a csv output file for all existing flow mappings in the FEDEFL using the [get_all_mappings.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/scripts/get_all_mappings.py) script. This script can help identify flowable names and their contexts that may exist in source datasets already mapped to FEDEFL flowables. This is useful when trying to map a new dataset, allowing users to match the FEDEFL flowable based on the many existing ‘SourceFlowName’ entries which may match what is in the new dataset, reducing the time and effort required to do an accurate mapping.

The script uses the csv mapping files housed within the [flowmapping](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/fedelemflowlist/flowmapping) folder and creates a new csv in the output folder as ‘All_Mappings.csv’. The output file is in the standard mapping format with each of the source datasets identified in the first column.

