### Objective

Make orders from supplier


### Inputs
* PO Number*
* Location*

*Required field


### Rules

* All Possible Status:
  *  DRAFT - Only Local changes. 
  *  AWAITING PAYMENT  - Replace IN_PROGRESS.
  *  AWAITING SHIPMENT - 
  *  AWAITING DELIVERY
  *  PARTIALLY RECEIVED - 
  *  RECEIVED - 
  *  VOIDED - 


* START
  * Update Status to AWAITING_PAYMENT
  * Validate that all Product Qty should be greater then 0
  * Update Stock Movement ON_ORDER qty from Purchases qty

* CONFIRM PAYMENT
  * Update Status to AWAITING_SHIPMENT
  * (Perhaps in future add option for receipt?)

* CONFIRM SHIPMENT
  * Update Status to AWAITING_DELIVERY
  * Decrease ON_ORDER qty and increase IN_TRANSIT qty
  * (Send warning if no tracking number?)
* RECEIVE
  * Redirect and create new receiving (draft) form with this PO selected


### Rule

* It is only possible to edit the purchase when it is in draft

* On the Purchases detail:
* Qty Receiving (Label only)
* Receiving data (Label only)
* Qty
* Price
* Discount
* Total (Tax, Qty, Discount, Price)
* Ref?


### [Flow](https://github.com/maple-dev-team/docs/blob/3237d4b87e0d96c587c8961934010cac6c44e466/files/Purchase.png)
![Flow](https://github.com/maple-dev-team/docs/blob/3237d4b87e0d96c587c8961934010cac6c44e466/files/Purchase.png)


