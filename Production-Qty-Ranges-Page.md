### Objective

Display list of Production Qty Ranges, which is used on the forecast production plan to get the production batch size of each item according to the product bottle size and the average sales qty.

### Overview

#### Table Columns

* **Name**: Name selected by the user to identify the Forecasting Period.
* **Author**: Name of the user that created the Forecasting Period.
* **Start Date**: Date when the Forecasting Period starts.
* **End Date**: Date when the Forecasting Period ends.

#### Table Filters

* **Period Type**: Select if you will filter the table by Start Date or End Date of the Forecasting Period.*
* **Date Range** (Start Date - End Date): Date range in which search the Period Type selected.*

*_Both filters need to be filled to filter the table data by date. If one these two filters is empty, the data will not be filtered._

#### Page Actions

* **Create**: Redirects to the [Forecast Period Form page](https://github.com/maple-dev-team/docs/wiki/Forecast-Period-Form-Page) where the user can create a new Forecasting Period.
* **Table Row - Edit**: Redirects to the [Forecast Period Form page](https://github.com/maple-dev-team/docs/wiki/Forecast-Period-Form-Page) sending the id of the Forecasting Period of the table row selected to be loaded.
* **Table Row - Delete**: delete the Forecasting Period of the table row selected.
  *  _Rules_: Show delete button if the Forecasting Period has no production plan created.