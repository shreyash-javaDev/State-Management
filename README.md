# State-Management
## Project Overview
This project is developed as part of the Week 6 Angular Advanced Assignment.
The application demonstrates the implementation of a Shopping Cart Module using Angular with proper state management, REST API integration, and lazy-loaded modules.
---
## Objective
- Build a Shopping Cart Module
- Implement State Management
- Consume REST APIs
- Optimize performance using Lazy Loading
- Follow clean coding standards and documentation
---

## Technologies Used

- Angular 20
- TypeScript
- HTML5
- CSS3
- Angular Router
- Angular HttpClient
- RxJS
- Bootstrap (Optional)

---

## Project Structure

```
shopping-cart-module/
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   ├── state/
│   │   │   ├── shared/
│   │   │   └── app.routes.ts
│   │   ├── assets/
│   │   └── environments/
│   │
│   ├── angular.json
│   ├── package.json
│   └── README.md
│
└── backend/
```

---

## Features

- Display Products
- Add Product to Cart
- Remove Product from Cart
- Update Quantity
- Calculate Total Price
- State Management using RxJS
- REST API Integration
- Lazy Loaded Modules
- Responsive UI

---

## State Management

The application uses RxJS BehaviorSubject for maintaining the cart state.

Operations include:

- Add Item
- Remove Item
- Update Quantity
- Clear Cart
- Calculate Total

State updates automatically across all subscribed components.

---

## REST API Integration

Angular HttpClient is used to consume backend REST APIs.

Example APIs:

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /products | Fetch Products |
| GET | /products/{id} | Get Product |
| POST | /cart | Add to Cart |
| PUT | /cart/{id} | Update Cart |
| DELETE | /cart/{id} | Remove Item |

---

## Lazy Loading

The Shopping Cart module is lazy loaded using Angular Router to improve application performance.

Example:

```
loadChildren: () =>
import('./shopping-cart/shopping-cart.module')
.then(m => m.ShoppingCartModule)
```

---

## Installation

Clone the repository

```
git clone <repository-url>
```

Navigate to the project

```
cd shopping-cart-module/frontend
```

Install dependencies

```
npm install
```

Run the project

```
ng serve
```

Open

```
http://localhost:4200
```

---

## Build

```
ng build
```

---

## Running Unit Tests

```
ng test
```

---

## Folder Description

| Folder | Purpose |
|----------|----------|
| components | UI Components |
| services | API Calls |
| models | Data Models |
| state | State Management |
| shared | Shared Components |
| assets | Images and Static Files |

---

## Future Improvements

- User Authentication
- Wishlist Feature
- Payment Integration
- Order History
- Product Search
- Product Filtering

---

## Learning Outcomes

Through this project, the following Angular concepts were implemented:

- Components
- Modules
- Routing
- Lazy Loading
- Services
- Dependency Injection
- HttpClient
- RxJS
- BehaviorSubject
- Observables
- State Management
- Data Binding
- Reactive Programming

---

## Author

**Name:** Shrey Sable

Week 6 – Angular Advanced Assignment

Shopping Cart Module

```

This README is suitable for submission to your mentor and documents the project structure, setup instructions, features, and technologies used in a professional format.
