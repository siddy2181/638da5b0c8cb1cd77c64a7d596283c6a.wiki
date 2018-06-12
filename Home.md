# Getting Started

Smart Queue is a priority queuing application to make the process of placing and servicing a work order request efficient. 

# Welcome to efficient work order servicing!

### Catogory
#### Employee
- [Add Service Request](#AddRequest)
- [Check Wait Time](#CheckWaitTime)
- [Check Request Status](#CheckRequestStatus)
#### Service Work
- [View All Orders](#ViewAll)
- [Highest Priority Order](#HighestPriority)
- [Delete Work Order](#deleteOrder)


## Employee
This is the home page, where you land as an employee to do the following:
### Add Service Request

To add a service request, first route to `localhost:3000`, then click on "Add Service Request" button. You need to enter the id. If you input something wrong, you'll get notified at the top of the page, or if you add a request successfully, you'll be notified with a success message. 

A field that needs your notice:
- Work Order ID: Has to be a positive numeric value up to int64. 
![HomeScreen](https://gfycat.com/DishonestGloriousIbizanhound)

![Alt Text](https://gfycat.com/DigitalTameHarpyeagle)

### Check Wait Time

Click on the  Get average wait time button in the check wait time division. It opens up a Modal to display the average wait time of the first placed request
 


### Check Request Status

To check the position of your work order, click the Work Order Status Button, You need to enter the id. If you input something wrong, 
you'll get notified at the top of the page if your work request is present it displays the Id and position of the work order.

A field that needs your notice:
- Work Order ID: Has to be a positive numeric value up to int64. And it should be present in the list of placed work orders.
  


## Service Work

Head to "Service Work" page by clicking on the link in the top Navbar
### View All Orders
A table with all the available orders is displayed spanning the page sorted by ids. 



### Highest Priority Order
 Click on the "Highest Priority Work Order" button. It gets the It that has stayed longest in the list and possesses the highest priority to work on and then removes it.



### Delete Work Order
You may delete a particular work order by clicking the "Delete" button in the row of that particular Id. 





