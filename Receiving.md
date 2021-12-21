### Objective
Receive incoming stock


### Inputs
* Receiving Type*
* Receiving Date*
* PO Number(s) / Transfer Number (Filter by supplier/location/PO Status -In Transit)
* Location*

*Required field


### Rules

* All Possible Status:
  *  DRAFT - Only Local changes. 
  *  IN PROGRESS
  *  RECEIVED


### Actions
* SYNC PO(s)/Transfer
  * Remove all & Sync OR Add& ignore current
  * Prefill Expected qtys with PO order qtys
* START (Only by warehouse admin)
  * Update Status to IN PROGRESS
  * Lock in Location, PO(s)/Transfer, Expected Qty

* CHECK & FINISH
  * Check for variances, if variances give warning (show variances) and confirmation on finish
  * if confirmed, Update Status to RECEIVED else reset scanned values for items with variance > 0
  * if RECEIVED, set In Transit qty to On Hand

### [Flow](https://github.com/maple-dev-team/docs/blob/main/files/Receiving.png?raw=true)
![Flow](https://github.com/maple-dev-team/docs/blob/f10a71915d35d204ad09c2048dff76e862127909/files/Receiving.png)
