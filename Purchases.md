### Objective

Make orders from supplier


### Notes

* Status:
  *  DRAFT - Only Local changes. 
  *  AWAITING_PAYMENT (IN_PROGRESS) - 
  *  AWAITING_SHIPMENT - 
  *  PARTIALLY_RECEIVED - 
  *  RECEIVED - 
  *  VOIDED - 



* ON START ACTION
  * Update Status to AWAITING_PAYMENT
  * Validate that all Product Qty should be greater then 0
  * Update Stock Movement ON_ORDER qty from Purchases qty



