### Objective

Make orders from supplier


### Inputs
* Receiving Type*
* Receiving Date*
* PO Number(s) / Transfer Number
* Location*

*Required field


### Rules

* All Possible Status:
  *  DRAFT - Only Local changes. 
  *  IN PROGRESS
  *  RECEIVED
  *  ALLOCATION DRAFT
  *  ALLOCATED


### Actions
* START
  * Update Status to IN PROGRESS
  * Lock in Location, PO(s)/Transfer, Expected Qty

* CHECK & FINISH
  * Check for variances, if variances give warning (show variances) and confirmation on finish
  * if confirmed, Update Status to RECEIVED else reset scanned values for items with variance > 0
  * if RECEIVED, set In Transit qty to On Hand