### Objective
Receive incoming stock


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


### Actions
* START (Only by warehouse admin)
  * Update Status to IN PROGRESS
  * Lock in Location, PO(s)/Transfer, Expected Qty

* CHECK & FINISH
  * Check for variances, if variances give warning (show variances) and confirmation on finish
  * if confirmed, Update Status to RECEIVED else reset scanned values for items with variance > 0
  * if RECEIVED, set In Transit qty to On Hand

### [Flow](https://github.com/maple-dev-team/docs/blob/main/files/Receiving.png?raw=true)
![Flow](https://github.com/maple-dev-team/docs/blob/135e7f7b41fced3b90a43b9a07a9adea44a9e850/files/Receiving.png)
