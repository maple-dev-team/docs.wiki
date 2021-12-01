### Objective

Make orders from supplier


### Notes

* Status:
  *  DRAFT - Only Local changes. 
  *  IN_PROGRESS - 
  *  AWAITING_PAYMENT - 
  *  AWAITING_DELIVERY - 
  *  PARTIALLY_RECEIVED - 
  *  RECEIVED - 
  *  VOIDED - 



* ON START ACTION (AWAITING_PAYMENT?)
  * Update Status to IN_PROGRESS
  * Validate that all Product Qty should be greater then 0
  * Update Stock Movement ON_ORDER qty from Purchases qty



