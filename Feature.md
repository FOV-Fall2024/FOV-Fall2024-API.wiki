# Restaurant Management System Overview

This project is a comprehensive Restaurant Management System built using ASP.NET Core and SignalR. It provides features for different roles such as Admin, Manager, Customer, and Staff, including real-time chat functionalities. The system includes a wide range of endpoints for managing restaurants, branches, users, food products, orders, and more.

## Features

**Authentication:** User login and logout with support for roles like Admin, Manager, Customer, and Staff.

**Real-Time Chat:** Integrated with SignalR for real-time communication.

**QR Code Integration:** Used for table management and attendance.

**Role-Based Access Control:** Different endpoints and functionalities are available based on user roles.

## Endpoints

### Authorize
- [x] **`/login`** - User login. (Finished)
- [x] **`/login`** - Employee login. (Finished)
- [x] **`/profile`** - View profile. (Finished)
- [x] **`/edit`** - Edit profile by user. (Finished)
- [x] **`/logout`** - User logout. (Finished)
- [ ] **`/forgetPassword`** - Reset password. (TODO)
- [x] **`/loginGoogle`** - User login via Google. (Finished)
- [ ] **`/loginFacebook`** - User login via Facebook. (In Progress)

### Admin
- **`/branch`** - Manage restaurant branches (Create, Read, Update, Delete).
  - **`GET /`** 
  - **`POST`** /{id}/inactive
  - **`POST`** /{id}/active
  - **`GET`** /{id}
- **`/users`** - Manage users (Create, Read, Update, Delete).
  - **`GET`** 
  - **`POST`** /{id}/inactive
  - **`POST`** /{id}/active
  - **`GET`** /{id} 
- **`/employees`** - Manage employees (Create, Read, Update, Delete).
  - **`GET`**
  - **`POST`**
  - **`PUT`** /{id}
  - **`POST`** /{id}/inactive
  - **`POST`** /{id}/active
  - **`GET`** /{id}
- **`/categories`** - Manage food categories (Create, Read, Update, Delete).
  - **`GET`**
  - **`POST`** /parent
  - **`POST`** /child
  - **`PUT`** /{id}
  - **`DELETE`** /{id}
  - **`GET`** /{id}
- **`/food`** - Manage food general products (Create, Read, Update, Delete).
  - **`GET`**
  - **`POST`**
  - **`PUT /{id}
  - **`POST /{id}/inactive
  - **`POST /{id}/active
  - **`GET /{id}
- **`/ingredient`** - Manage ingredients general (Create, Read, Update, Delete).
  - **`GET
  - **`POST
  - **`PUT /{id}
  - **`POST /{id}/inactive
  - **`POST /{id}/active
  - **`GET /{id}
- **`/attendance`** - Record attendance (Create, Read).
  - **`GET`**
  - **`POST`**
  - **`GET`** /{id}
- **`/schedule`** - Manage work schedules (Create, Read).
  - **`GET`**
  - **`GET`** /{id}
- **`/shift`** - Manage shifts (Create, Read, Update, Delete).
  - **`GET`**
  - **`PUT`** /{id}
  - **`GET`** /{id}
- **`/feedback`** - View customer feedback (Read).
  - **`GET`**
  - **`GET`** /{id}
- **`/statistic`** - View overall statistics (Read).
  - **`GET`**

### Manager of Branch ( Manager)
- **`/branch/{branchId}/user`** - Manage branch-specific users (Create, Read, Update, Delete).
  - **`GET /branch/{branchId}/table/{tableId}`** - Retrieve details of a specific table in the branch.
  - **`POST /branch/{branchId}/table`** - Create a new table in the branch.
  - **`PUT /branch/{branchId}/table/{tableId}`** - Update details of a specific table in the branch.
  - **`DELETE /branch/{branchId}/table/{tableId}`** - Delete a specific table from the branch.
  - **`GET /branch/{branchId}/table/{tableId}/qr`** - Generate and retrieve a QR code for a specific table in the branch.
- **`/branch/{branchId}/table/{tableId}`** - Manage tables in the branch, including QR code integration (Create, Read, Update, Delete).
- **`/branch/{branchId}/schedule/{userId}/attendance`** - Manage and record attendance for users with QR code scanning (Create, Read).
- **`/branch/{branchId}/category`** - Manage branch-specific categories (Create, Read, Update, Delete).
- **`/branch/{branchId}/ingredient`** - Manage branch-specific ingredients (Create, Read, Update, Delete).
- **`/branch/{branchId}/schedule`** - Manage branch-specific schedules (Create, Read, Update, Delete).
- **`/branch/{branchId}/attendance`** - Manage branch-specific attendance records (Create, Read).
- **`/branch/{branchId}/statistics`** - View branch-specific statistics.
- **`/branch/{branchId}/feedbacks`** - View feedback specific to the branch.
- **`/combos`** -  Combo Manager (Read).

### Customer
- **`/register`** - Register a new customer account.
- **`/order`** - Manage customer orders (Create, Read, Update, Delete).
- **`/order/{ordered}/payment`** - Process payment for an order.
- **`/member-points`** - Manage customer loyalty points. ???

- **`/feedback and rating`** - Submit feedback.
  - **`GET`**
  - **`POST`**
  - **`PUT`** /{id}
  - **`GET`** /{id}

### Staff
- **`/order`** - View customer orders (Read).

- **`/attendance`** - Record staff attendance.

## Real-Time Chat

The chat functionality is integrated using SignalR, allowing users to communicate in real-time. It includes tagging orders within messages for easy reference and displaying relevant order information directly in the chat.

## Getting Started

### Prerequisites
- .NET Core SDK
- PostgreSQL
- Docker (optional, for containerized deployment)

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-repo/restaurant-management-system.git
   cd restaurant-management-system
