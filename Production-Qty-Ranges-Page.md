### Objective

Display list of Production Qty Ranges, which is used on the forecast production plan to get the production batch size of each item according to the product bottle size and the average sales qty.

### Overview

#### Table Columns

* **Bottle Size**: Product bottle size.
* **Batch Size**: Batch size name.
* **Batch Size Volume**: Batch size volume in ml.
* **Bottles Qty**: Quantity of bottles with the row bottle size that can be produced with the row batch size volume.
  *  _Rules_: Formula = Batch Size Volume / Bottle Size.
* **Avg Sales Lower Range**: Lower value of the Average Sales Range, for which the row batch size is selected to be produced.
* **Avg Sales Upper Range**: Upper value of the Average Sales Range, for which the row batch size is selected to be produced.

#### Table Filters

The data can be filtered by the fields:

* Bottle Size
* Batch Size


#### Page Actions

* **Create**: Redirects to the [Forecast Period Form page](https://github.com/maple-dev-team/docs/wiki/Forecast-Period-Form-Page) where the user can create a new Forecasting Period.
* **Table Row - Edit**: Redirects to the [Forecast Period Form page](https://github.com/maple-dev-team/docs/wiki/Forecast-Period-Form-Page) sending the id of the Forecasting Period of the table row selected to be loaded.
* **Table Row - Delete**: delete the Forecasting Period of the table row selected.
  *  _Rules_: Show delete button if the Forecasting Period has no production plan created.