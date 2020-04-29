# Creating a FEDEFL Database in openLCA

These instructions describe starting a new openLCA database with the FEDEFL as the reference flow list.

1. Create a new openLCA database with just units and flow properties by right-clicking on the navigation pane and selecting **New database**.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image1.png?raw=true/950/400" />
</p>
</td></tr></table>

2. You will need to import the master version of the FEDEFL into your database. To do this you can download a JSON-LD file from the [Federal LCA Commons](lcacommons.gov). Select **elementary_flow_list** repository under the Federal_LCA_Commons Group/Repository.

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image2.png?raw=true" />
</td></tr></table>

3. Select **Download Respoitory as JSON-LD**

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image3.png?raw=true" />
</td></tr></table>

4. Once the FEDEFL is downloaded to your computer, navigate to your openLCA database, right-click on your open database and select **Import**

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image4a.png?raw=true" />
</td></tr></table>

5. Select **Other**, **Linked Data (JSON-LD)**. 

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image5.png?raw=true" />
</td></tr></table>

Select **Next** and navigate to your JSON-LD file location in Windows Explorer downloaded from the Federal LCA Commons website and click **Select Folder**. Files in the chosen location will appear in the openLCA import window. Select the master FEDEFL file and click **Finish** to begin the import process. It will take several minutes for the FEDEFL to import into your database.


6. Confirm that your flows have imported. An example of the FEDEFL flow folder structure in openLCA is shown below.

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image6.png?raw=true" />
</td></tr></table>

# Mapping a Dataset within openLCA

*Instructions created for openLCA version 1.10.2*

The Flow Mapping feature in openLCA allows users to map existing databases to standardized elementary flow lists. These instructions describe mapping to the Federal LCA Commons Elementary Flow List (FEDEFL) within openLCA. More detail on the FEDEFL background and structure can be found [here](https://cfpub.epa.gov/si/si_public_record_Report.cfm?dirEntryId=347251&Lab=NRMRL). These instructions explain mapping the openLCA reference flow list to the FEDEFL as an example. The stepwise approach to complete this mapping is as follows:

1. Start with your openLCA database with complete openLCA reference data. It is recommended that users save a copy of their database before the mapping for reference.

2. Before starting the mapping process, you can select a sample process to view elementary flows specified before the mapping. Remember this process and come back to check it after the mapping process is is complete to ensure the mapping was completed correctly.  

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image1.png?raw=true/950/400" />
</p>
</td></tr></table>

3. Have your JSON-LD file with the mapped flows ready. Instructions for creating these JSON-LD files are available on the project github site Wiki under [Mapping a Dataset](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/wiki/Getting-Started-with-FEDEFL#mapping-a-dataset). To generate a JSON-LD with the mappings ready for openLCA to the FEDEFL, see [Generate a JSON](Getting-Started-with-FEDEFL#generating-a-json-ld-file). 

***Note** A JSON-LD with the mappings ready for openLCA to the FEDEFL can also be downloaded on the [Federal Commons] webportal (https://www.lcacommons.gov). See [Creating a Database](FEDEFL-in-openLCA#creating-a-fedefl-database-in-openlca) for instructions on downloading a JSON-LD of the FEDEFL.*

Select **Tools**, **Flow Mapping (Experimental)**, **Open file**. Navigate to the JSON-LD file location within Windows Explorer and select **Open** in Windows Explorer.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image2.png?raw=true/950/400" />
</p>
</td></tr></table>

4. Select **Open mapping definition**. **Open mapping definition** should indicate the mapping file you have selected. Select **Okay**.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image3.png?raw=true/950/400" />
</p>
</td></tr></table>

5. The source system should be your existing openLCA database. You can select the source system by clicking the database icon. The target system should be your JSON-LD mapping file. You can select the target system by clicking on the paper icon.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image4.png?raw=true/950/400" />
</p>
</td></tr></table>

6. Click on the **Check Mappings** button to run a check on the mapping.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image5.png?raw=true/950/400" />
</p>
</td></tr></table>

7. When the checking is complete, the mapping status will appear in the first column. A green checkmark will indicate if the flow is in sync with the database and there is a successful mapping. Error messages will show if there is an issue with the mapping. 

For example, error messages will show for missing target UUIDs if the mapping file did not contain the correct FEDEFL flows.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image6.png?raw=true/950/400" />
</p>
</td></tr></table>

If a flow already exists in the database, you will also see a message indicating a flow mapping is not necessary.


***Note** Close-out any processes or methods you wish to apply the mapping to before continuing with step 8.*


8. To apply the mapping select **Flow mapping**, **Apply on database**.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image7.png?raw=true/950/400" />
</p>
</td></tr></table>

9. You can replace flows in processes, LCIA methods, and flows all in one step by checking the appropriate boxes. Select **Delete replaced and unused flows** to remove the new obsolete flows. 

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image8.png?raw=true/950/400" />
</p>
</td></tr></table>

***Note** that at least one process and/or LCIA method needs to be preloaded to this database for flows to be replaced. The mapping feature does not work if there are no processes or LCIA methods in the database.*

***Note** it may take several minutes to replace the flows, depending on the size of the database.*

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image9.png?raw=true/950/400" />
</p>
</td></tr></table>

10. Once the mapping is complete, the Flow mapping status will update. If you selected **Delete replaced and unused flows** then a successful mapping will show that the target mapping was applied to the source flow and removed.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image10.png?raw=true/950/400" />
</p>
</td></tr></table>

11. Users need to close and reopen a database to make sure that the flow mapping has been applied. Users should confirm that the mappings look correct in their processes and/or LCIA methods (*see below for modifications to example process from step 2*).

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Mapping_image11.png?raw=true/950/400" />
</p>
</td></tr></table>

***Note** The flow mapping will note delete any flow folders. Users can manually delete empty flow folders after mapping.*




