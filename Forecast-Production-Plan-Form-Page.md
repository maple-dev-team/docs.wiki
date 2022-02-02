### Objective

Create or edit Forecast Production Plan.

### Production Plan

#### Fields

* **Forecast Period**: Forecast Period selected.
* **Status**: current status of the Forecast Production Plan (New, In Progress, Submitted).
* **Created At**: date and time when the Forecast Production Plan was generated.
* **Submission Date**: date and time when the Forecast Production Plan was submitted.

#### Inputs

* **Stock Count**: Forecast Stock Count used to generate the Forecast Production Plan.
  *  _Rules_:
      1. Display only Forecast Stock Counts uploaded for the Forecast Period selected.
      2. Field is disabled for edition after the Production Plan is submitted.
  *  _Actions_: When value changes, checks if there is any Forecast Production Plan in progress for the Forecast Stock Count selected. If 
      there is, it brings the existing Forecast Production Plan to be edited.
* **Calculation Weeks**: number of weeks used to calculate the sales average on the Forecast Production Plan generation.*
  *  _Rules_: 
      1. Automatically filled with the default number of calculation weeks (if exists) for new Production Plans. Filled with saved value for 
         edit existing Production Plan.
      2. Field is disabled for edition before the Forecast Stock Count is selected.
      3. Field is disabled for edition after the Forecast Production Plan is submitted.

#### Actions

* **Back to List**: send back to the [Forecast Production Plans page](https://github.com/maple-dev-team/docs/wiki/Forecast-Production-Plans-Page) of the Forecast Period selected.
* **Generate Plan**: Saves information used to generate Forecast Production Plan, and generate list of items for this Production Plan. For existing Production Plans, the production plan information and the items generated will overwrite the information and items from previous generation actions. Any changes made after previous generation action will be lost.
  *  _Rules_: 
      1. Button is disabled before the Forecast Stock Count and Calculation Weeks fields are filled.
      2. Display warning confirmation message if it is not the first generation of the Production Plan.
* **Generate with Default Calculation Weeks**: Replaces the Calculation Weeks field value with the Default Calculation Weeks value and generate the Production Plan again. As the Generate Plan button, for existing Production Plans, it also overwrites the information and items from previous generation actions. Any changes made after previous generation action will also be lost.
  *  _Rules_: 
      1. Button is displayed only when the value of the Calculation Weeks field is different from the Default Calculation Weeks value.
      2. Display warning confirmation message if it is not the first generation of the Production Plan.
* **Save Calculation Weeks as Default**: Saves the current Calculation Weeks field value as the Default Calculation Weeks value.
  *  _Rules_: Button is displayed only when the value of the Calculation Weeks field is different from the Default Calculation Weeks value.
* **Download Template**: downloads a template spreadsheet with the columns that need to be present on the upload file. The rows are pre-filled with the SKU and suggested qty information of the list of items of the Forecast Production Plan.
  *  _Rules_: Button is displayed only after the Forecast Production Plan is generated.
* **Upload file**: validates and saves the information present on the file selected.
  *  _Rules_: 
      1. File must be a spreadsheet.
      2. Button is displayed only after the Forecast Production Plan is generated.
  *  _Upload Validation Rules_: file row information will be saved if the following rules are fulfilled
      1. Row must have the Sku column filled.
      2. Row Sku must exist on the list of Production Plan items.
* **Submit**: Freeze values of the Production Plan items with values on the time of the submission, creates production orders for the items that have Plan Type (Prio List, Confirmed Production, Delayed Plan) selected, and changes Production Plan status to "Submitted".
  *  _Rules_: Button is displayed only after the Forecast Production Plan is generated.

***

### Production Plan Items

This section of the page is only displayed after the Forecast Production Plan is created.

#### Table Columns

#### Table Inputs

***

### Production Plan Summary 

This section of the page is only displayed after the Forecast Production Plan is created.

#### Production Capacity Inputs

* **Number of Shifts**: number of machine shifts during the period.
  *  _Rules_:
      1. Automatically filled with the default number of shifts (if exists) for new Production Plans. Filled with saved value for 
         edit existing Production Plan.
      2. Field is disabled for edition after the Forecast Production Plan is submitted.
  *  _Actions_: Changes on the value will trigger a recalculation of the Total Production Capacity column of the Summary.
* **Performance (%)**: average percentage of the available total capacity that is used for production.
  *  _Rules_:
      1. Automatically filled with value calculated based on historical production data of the last 6 weeks for new Production Plans. Filled 
         with saved value for edit existing Production Plan.
      2. Field is disabled for edition after the Forecast Production Plan is submitted.
  *  _Actions_: Changes on the value will trigger a recalculation of the Total Production Capacity column of the Summary.

#### Table Rows

* **Planned # SKUs**: number of distinct SKUs.
* **Planned Qty**: total quantity of bottles.

#### Table Columns

* **Dates Columns**: One column is created for each day of the Forecast Period. For these columns the values are calculated based on the Production Plan items that have Plan Type (Prio List, Confirmed Production, Delayed Plan) selected and the same Production Planned Date as the column.
* **Total**: this column values are calculated considering both the Production Plan items that have Plan Type (Prio List, Confirmed Production, Delayed Plan) selected, and the Production Orders already on production.
* **Total Production Capacity**: For this column, the "Planned Qty" row represents the total production capacity for the period, calculated with the values inputted on the Number of Shifts and Performance fields.

***

### [Flow]()
![]()