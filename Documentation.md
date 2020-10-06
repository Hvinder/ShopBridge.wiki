# ShopBridge
A simple web application to help track your Inventory

## Application Overview
### Mobile View
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPhone%206_7_8%20Plus)%20(1).png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPhone%206_7_8%20Plus).png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPhone%206_7_8%20Plus)%20(2).png?raw=true" width="250px">

### Tablet View
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPad).png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPad)%20(1).png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory(iPad)%20(2).png?raw=true" width="250px">

### Desktop View
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory.png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory%20(1).png?raw=true" width="250px">
<img src="https://github.com/Hvinder/HostedFiles/blob/main/localhost_4200_inventory%20(2).png?raw=true" width="250px">

## Components
### Items Form
User can add Item name, Item description and Item price in the form. Optionally, adding Item image is also supported.

### Inventory
User can view all the items in the Inventory as cards.

***

The cards layout will depend on screen resolution of the user device. Supported layouts are:
* Single column (Mobile)
* Two columns (Tablet)
* Three columns (Desktop & larger)

***

The cards show two action buttons:
* View: Opens the Item details page showing all the available item details including description
* REMOVE: Removes the item from Inventory!

## Frontend
This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 8.1.2.

***

Most of the UI components are from [Angular Material](https://material.angular.io/).

***

[RxJS](https://github.com/ReactiveX/rxjs) operators and concepts such as `Observable` are used to get data from API asynchronously.

***

Angular core concepts such as routing (parameterised) and services are also used.

***

### Project Structure
<img src="https://github.com/Hvinder/HostedFiles/blob/main/Screenshot%20from%202020-10-05%2022-15-30.png?raw=true" width="500px">

## Backend
This project uses [mockAPI](https://mockapi.io) for REST APIs.

### Schema for REST APIs
<img src="https://github.com/Hvinder/HostedFiles/blob/main/mockapi.io_projects_5f761fe3fdffe3001637f8db%20(1).png?raw=true" width="500px">

### JSON Structure
```json
// Mock Object
{
  "objectId": "1",
  "name": "Power Bank",
  "description": "For emergency Power",
  "price": "50",
  "id": 43,
  "image": null
}
```
### API endpoints
* `GET /items` Get all items in Inventory
* `GET /items/:id` Get a specific item from Inventory
* `POST /items/:id` Add / Update an item
* `DELETE /items/:id` Remove a specific item from Inventory

## Installation & Usage
```bash
git clone https://github.com/Hvinder/ShopBridge.git
cd ShopBridge
npm install
ng serve
```
## Working Demo
[https://hvinder.github.io/ShopBridge/inventory](https://hvinder.github.io/ShopBridge/inventory)
