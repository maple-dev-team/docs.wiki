### Objective

Make orders from supplier


### Inputs
* PO Number*
* Location*

*Required field


### Overview

* All Possible Status:
  *  DRAFT - Only Local changes.
  *  IN PROGRESS -
  *  PARTIALLY RECEIVED - 
  *  RECEIVED - 
  *  VOIDED - 


* START
  * Update Status to IN PROGRESS
  * Validate that all Product Qty should be greater then 0
  * Update Stock Movement ON_ORDER qty from Purchases qty

* RECEIVE
  * Redirect and create new receiving (draft) form with this PO selected

### Shipment Info
* CONFIRM SHIPMENT
  * Decrease ON_ORDER qty and increase IN_TRANSIT qty
  * (Send warning if no tracking number?)

### Payment Info
* CONFIRM PAYMENT
  * Some sort of Xero accounting results?
  * Show PO as payed
  * alert if status not payed near invoice due date?
### Editing Rules/Fields

* It is only possible to edit the purchase when it is in draft

* On the Purchases detail:
* Qty Receiving (Label only)
* Receiving data (Label only)
* Qty
* Price
* Discount
* Total (Tax, Qty, Discount, Price)
* Ref?
* PAYMENT INFO
* SHIPMENT & DELIVERY INFO
* ETA Based on supplier lead time (or supplier product lead time if available)

### Future Changes
* Bin Removal


### [Flow](https://raw.githubusercontent.com/maple-dev-team/docs/4805b1108503f4b635543002010465814fe9615e/files/Purchase.png?token=ACDLJLVLAGKMAXLPNHTM2YTBWJ24I)
![Flow](https://github.com/maple-dev-team/docs/blob/4805b1108503f4b635543002010465814fe9615e/files/Purchase.png)


### [Status](https://raw.githubusercontent.com/maple-dev-team/docs/8eeba85d709e4dc48e4ff7c6e56eb561e409f632/files/PurchaseStatus.png?token=ACDLJLWQ7JWWCQIP7CCWVVTBWJ462)
![Status](https://github.com/maple-dev-team/docs/blob/8eeba85d709e4dc48e4ff7c6e56eb561e409f632/files/PurchaseStatus.png)

