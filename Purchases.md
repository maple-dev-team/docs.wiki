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


### [Flow](https://raw.githubusercontent.com/maple-dev-team/docs/4805b1108503f4b635543002010465814fe9615e/files/Purchase.png?token=ACDLJLVLAGKMAXLPNHTM2YTBWJ24I)
![Flow](https://github.com/maple-dev-team/docs/blob/4805b1108503f4b635543002010465814fe9615e/files/Purchase.png)


### [Status](https://raw.githubusercontent.com/maple-dev-team/docs/5c56ce29f2fca0d71579726e37c9245b66c57eb8/files/PurchaseStatus%402x%20(1).png?token=ACDLJLSHDZ3DK7ELSFLTR33BWJ3LQ)
![Status](https://github.com/maple-dev-team/docs/blob/5c56ce29f2fca0d71579726e37c9245b66c57eb8/files/PurchaseStatus@2x%20(1).png)

