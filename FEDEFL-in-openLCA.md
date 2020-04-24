# Creating a FEDEFL Database in openLCA

These instructions describe starting a new openLCA database with the FEDEFL as the reference flow list.

1. Create a new openLCA database with just units and flow properties by right-clicking on the navigation pane and selecting **New database**.

<table><tr><td>
<p align="center">    
    <img width = "950" height = "400" src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image1.png?raw=true/950/400" />
</p>
</td></tr></table>

2. You will need to import the master version of the FEDEFL into your database. To do this you can download a JSON-LD file from the Federal LCA Commons website (lcacommons.gov). Select **elementary_flow_list repository** under the Federal_LCA_Commons Group/Repository.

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

Select **Next** and navigate to your JSON-LD file location in Windows Explorerdownloaded from the Federal LCA Commons website and click **Select Folder**. Files in the chosen location will appear in the openLCA import window. Select the master FEDEFL file and click **Finish** to begin the import process. It will take several minutes for the FEDEFL to import into your database.

6. Confirm that your flows have imported. An example of the FEDEFL flow folder structure in openLCA is shown below.

<table><tr><td>
    <img src="https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/wiki/assets/Database_image6.png?raw=true" />
</td></tr></table>

# Mapping a Dataset within openLCA

*Instructions created for openLCA version 1.10.2*

The Flow Mapping feature in openLCA allows users to map existing databases to standardized elementary flow lists. These instructions describe mapping to the Federal LCA Commons Elementary Flow List (FEDEFL) within openLCA. More detail on the FEDEFL background and structure can be found [here](https://cfpub.epa.gov/si/si_public_record_Report.cfm?dirEntryId=347251&Lab=NRMRL). These instructions explain mapping the openLCA reference flow list to the FEDEFL as an example. The stepwise approach to complete this mapping is as follows: 

