## Objective
Make specific adjustments in the warehouse.

## Notes
* The main difference from the system perspective of stock counting is the ability to create availability
* Add to Stock or Replace stock types
* Variance for Add type is the input **qty**. Variance for Replace type is the input **qty - on hand**.
* It should not be possible to **void** the stock adjustment of the **Replace stock** type, when there is already a new stock adjustment that has the **product**.
* Possible Status:
  * In progress
  * Adjusted
  * Voided



### [Flow](https://raw.githubusercontent.com/maple-dev-team/docs/main/files/Stock%20Adjustment%402x.png?token=ACDLJLQIZSLTGBLLMYHQA53BVYMW4)
![Flow](https://github.com/maple-dev-team/docs/blob/f06147417e2e31de1db752fb9f90631661165d86/files/Stock%20Adjustment@2x.png)


### Comments