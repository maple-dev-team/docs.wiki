### Objective

Create or edit Forecast Period, and upload of sales data and stock count after the Forecast Period is created.

### Create/Edit Forecast Period

#### Inputs

* **Name**: Name used to identify the Forecast Period.*
  *  _Rules_: Name must be unique.
* **Forecast Period (Start Date and End Date)**: dates when the Forecast Period starts and ends.*
  *  _Rules_: 
      1. Start and End Dates can't coincide with the date ranges (start date to end date) of Forecast Periods previously created.  
      2. Field is disabled for edition after the Forecast Period is created.

*_Required field_

#### Actions

* **Back to List**: returns to [Forecast Periods page](https://github.com/maple-dev-team/docs/wiki/Forecast-Periods-Page).
* **Start Forecast Plan**: Create a new Forecast Period with the information inputted.  
* **Save**: Save the fields changes on the Forecast Period selected.

### Sales Tab 

#### Inputs

* **Template Locations**: list of the locations that will be included on the downloaded Template file.
  *  _Rules_: Allow multiple locations to be selected.

#### Actions

* **Download Template**: downloads a template spreadsheet with the columns that need to be present on the upload file. The columns are of the template file change according to the list of locations selected at the Template Locations field.
  *  _Rules_: Button active when at least one location is selected. 
* **Upload file**: validates and saves the information present on the file selected. The information uploaded will overwrite the information previously uploaded for the same Forecast Period.
  *  _Rules_: File must be a spreadsheet.
  *  _Upload Validation Rules_: file row information will be saved if the following rules are fulfilled
      1. Row must have the Sku column filled.
      2. Row Sku must exist on the system.
      3. Columns names other than Sku must be Location names that exist on the system (columns represent the sales qty on the 
        location with the same name of the column name).


#### Sales Section

##### Description

This section displays the information saved from the file uploaded.

##### Table Columns

* **Product**: full name of the product.
* **Location Columns**: product sales qty on the location with the same name as the column.
* **Total**: sum of the product sales qty of all locations. 

##### Table Filters

The table can be filtered by the following product fields:
* SKU
* Product Name
* Brand
* Flavor
* Variant
* Size
* Strength

##### Actions

* **Export**: export the table data (all pages) filtered by the filters currently selected.

#### Sales Summary Section

##### Description

This section displays a summary of the information saved from the file uploaded.

##### Table Columns

* **Location**: location name.*
* **# SKU**: number of distinct skus uploaded for the location.*
* **Total Qty**: sum of the sales qty of all the products for the location.*

*_Row with Location value "TOTAL" represents the sum of the values for all the locations on the table._


### Stock Tab


### [Flow](https://github.com/maple-dev-team/docs/blob/main/files/Forecast-Period-Form-Process.png?raw=true)
![Forecast Period Form Process](https://github.com/maple-dev-team/docs/blob/3b8c45bec920b5191a70493b15d1aeadf51c196e/files/Forecast-Period-Form-Process.png)

#### [Upload Data Process](https://github.com/maple-dev-team/docs/blob/main/files/Upload-Stock-Data.png?raw=true)
![Upload Data Process](https://github.com/maple-dev-team/docs/blob/3b8c45bec920b5191a70493b15d1aeadf51c196e/files/Upload-Stock-Data.png)

#### [Upload Live Count Process](https://github.com/maple-dev-team/docs/blob/main/files/Upload-Live-Count-Process.png?raw=true)
![Upload Live Count Process](https://github.com/maple-dev-team/docs/blob/3b8c45bec920b5191a70493b15d1aeadf51c196e/files/Upload-Live-Count-Process.png)