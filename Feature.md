* **Default**
/login
/logout
* **Admin**
/branch (CRUD) - restaurant
/users (CRUD)
/categories (CRUD)
/food (CRUD) - product
/ingredient (CRUD)
/attendence (CR)
/schedule (CR) - /shift (CRUD)
/feedback (R)
/statistic (R)
* **Manager of branch**
/branch/{branchId}/user (CRUD)
/branch/{branchId}/table/{tableId} (CRUD) - Include QR in it
/branch/{branchId}/schedule/{userId}/attendence - Attendence with QR code per day
/branch/{branchId}/category (CRUD)
/branch/{branchId}/ingredient (CRUD)
/branch/{branchId}/schedule (CRUD)
/branch/{branchId}/attendance (CR)
/branch/{branchId}/statistics
/branch/{branchId}/feedbacks
* **Customer**
/register
/order (CRUD)
/order/{orderId}/payment 
/member-points
/feedback
/rating
* **Staff**
/order (R)
/attendence