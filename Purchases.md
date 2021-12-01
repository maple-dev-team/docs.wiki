### Objective

Make orders from supplier


### Inputs
* PO Number**
* Location**

** Required field


### Rules

* Status:
  *  DRAFT - Only Local changes. 
  *  AWAITING_PAYMENT  - Same as IN_PROGRESS
  *  AWAITING_SHIPMENT - 
  *  AWAITING_DELIVERY
  *  PARTIALLY_RECEIVED - 
  *  RECEIVED - 
  *  VOIDED - 



* ON START ACTION
  * Update Status to AWAITING_PAYMENT
  * Validate that all Product Qty should be greater then 0
  * Update Stock Movement ON_ORDER qty from Purchases qty



