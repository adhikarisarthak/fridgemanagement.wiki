# Fridge Management Automation Software

* Kyaw Min Thu
* Nayan Pai
* Sarthak Adhikari
* Triet Nguyen
* Yichao Hao
## Preface
The Fridge Management Automation software is designed to simplify and streamline fridge management tasks. It offers a user-friendly interface and powerful features for efficiently organizing food items. Users can easily add items, categorize them, track expiration dates, and monitor quantities to reduce waste and optimize storage. The search and filter capabilities allow quick access to specific items, while notifications and reminders keep users informed about expirations and low stock levels. The software aims to enhance users' fridge management experience, saving time and promoting smarter choices regarding food inventory.

## Goals
The goal of the Fridge Management Software is to streamline and optimize fridge inventory management, reducing waste and promoting efficient usage.
## Introduction
The Fridge Management Automation software is designed to simplify and streamline fridge management tasks. It offers a user-friendly interface and powerful features for efficiently organizing food items. Users can easily add items, categorize them, track expiration dates, and monitor quantities to reduce waste and optimize storage. The search and filter capabilities allow quick access to specific items, while notifications and reminders keep users informed about expirations and low stock levels. The software aims to enhance users' fridge management experience, saving time and promoting smarter choices regarding food inventory.
## Milestones
### Project Proposal and Requirements
To submit project proposal and requirement
### Design
To Define Layout, and framework for the sketch design of the software
### Implementation
To submit a rapid prototype of a working version of the software
### Sprint 1
To add functionalities to the user interface
### Sprint 2
To complete the project with the documentation for the final version.
## Glossary
* Users
* Fridge
* Fridge Items
* Categories
* Expiry Date
## Scenarios / User Stories
### Adding a new Item:
The user opens the fridge management app and selects the "Add Item" option.
The user enters the details of the new item, such as the name, quantity, expiration date, and category.
The user confirms the addition; the item is now in the fridge inventory.
### Checking Expiration Dates:
The user opens the fridge management app and views the list of items in their fridge.
The user selects an item and checks its expiration date to determine if it is still fresh.
Based on the expiration date, the user decides whether to use the item soon or discard it to avoid wastage.
### Searching for Specific Item: 
The user opens the fridge management app and accesses the search function.
The user enters the name or category of the item they are looking for.
The app displays a list of matching items, helping the user quickly locate the desired item in the fridge.
### Monitoring Quantity Levels:
The user opens the fridge management app and selects the "Quantity Tracking" section.
The user views the list of items and their quantities in the fridge.
If the quantity of an item is low, the user receives a notification or reminder to restock the item.
### Removing an Expired Item:
The user opens the fridge management app and reviews the items with approaching or expired expiration dates.
The user selects an expired item and removes it from the fridge inventory.
The app updates the inventory, removing the item from the list and adjusting the quantity accordingly.
### Accessing Inventory on Multiple Devices:
User installs the fridge management app on their smartphone and tablet.
User logs in with their account credentials on both devices.
The app synchronizes the inventory data, allowing users to access and manage their fridge inventory across multiple devices seamlessly.
### Generating a Shopping List:
The user opens the fridge management app and selects the "Generate Shopping List" option.
The app analyzes the current inventory, identifies low items, and generates a comprehensive shopping list.
User reviews the shopping list and can save it for future reference or use it as a guide for grocery shopping.
## System Requirements and Specifications
### Functional Requirements
* Add Item:
  * Users can easily add new items to the inventory system, providing details such as name, category, quantity, and expiration date.
* Categorize Item: 
  * Items can be organized into categories, enabling efficient sorting and management of inventory based on user-defined categories.
* Expiration Date Tracking: 
  * The system tracks and notifies users about item expiration dates, facilitating timely usage or removal.
* Quantity Tracking: 
  * Users can accurately track item quantities, receive notifications for low stock, and update quantities as needed.
* Search and Filter: 
  * Users can search and filter inventory items by name, category, and other attributes for quick and efficient access.
* Notification and Reminders:
  * Users receive notifications and reminders for upcoming or expired items with customizable settings and preferred notification methods.
* Remove and Archive:
  * Users can easily remove items from the inventory, with the system archiving deleted items for historical reference and potential restoration.
* Sync across Devices:
  * Inventory data is seamlessly synchronized across multiple devices, allowing users to access and manage inventory from various platforms.
### Non-Functional Requirements
* Performance: 
  * The system should deliver fast response times, ensuring smooth and responsive user interactions, even with large inventories or high user concurrency.
* Usability: 
  * The user interface should be intuitive, user-friendly, and visually appealing, promoting ease of use and minimizing user learning curve.
* Reliability: 
  * The system should be highly reliable, with minimal downtime or disruptions, ensuring users can access and manage their fridge inventory anytime.
* Security: 
  * The system should implement robust security measures to protect user data and ensure confidentiality, integrity, and availability. It should include secure authentication, data encryption, and access controls.
* Scalability: 
  * The system should be able to handle a growing number of users, larger inventories, and increasing data volumes without compromising performance or user experience.
* Compatibility: 
  * The system should be compatible with various devices, browsers, and platforms, ensuring a consistent and seamless experience across different environments.
* Accessibility: 
  * The system should adhere to accessibility guidelines, making it accessible to users with disabilities. It should include keyboard navigation support, alternative image text, and sufficient color contrast.
* Maintainability: 
  * The system should be easy to maintain and update, with well-structured code, clear documentation, and modularity. It should support future enhancements, bug fixes, and system updates.
* Data Backup and Recovery: 
  * The system should have reliable backup mechanisms to ensure data integrity and provide a means for data recovery in case of a system failure or data loss.
* Performance Efficiency:
  * To ensure efficient performance and cost-effectiveness, the system should optimize resource usage, minimizing network bandwidth, CPU, and memory requirements.
* Internationalization and Localization: 
  * The system should support multiple languages and cultural preferences, allowing users to interact with the application in their preferred language and format.
* Compliance: 
  * The system should comply with relevant industry standards, regulations, and privacy laws, ensuring the protection of user data and adherence to legal requirements.
### UI Appearance Requirements
* The user opens the fridge management app and selects the "Generate Shopping List" option.
* The app analyzes the current inventory, identifies low items, and generates a comprehensive shopping list.
* User reviews the shopping list and can save it for future reference or use it as a guide for grocery shopping.

## System Architecture
### Models
Define the data models that represent the entities in the fridge management system, such as Fridge, FridgeItem, User, etc. Use Django's ORM to define relationships between the models and handle database operations.
### Views
Implement the views, which receive requests from the user interface, process the data, and return appropriate responses. Views interact with the models to retrieve or update data and render the templates.
### Templates
Create HTML templates that define the structure and layout of the user interface. Templates can use Django's template language to generate content and interact with the views dynamically.
### URL Configurations
Define URL patterns in the Django URL configuration file, which maps URLs to specific views. This enables routing requests from the user interface to the appropriate views.
### Business Logic
Implement the business logic of the fridge management system within the views. This includes handling user authentication, data validation, manipulation, and integration with external services or APIs.
### Static and Media Files
Manage static files like CSS, JavaScript, and images in the project's static directory. Additionally, handle user-uploaded files like images through Django's media handling capabilities.
### Database
Configure the database settings in Django's settings file, specifying the database engine (PostgreSQL) and connection details.
### Deployment
Deploy the Fridge Management software on a production server, considering scalability, performance, security, and other deployment considerations. Use Django's deployment best practices, including configuring web servers like Nginx or Apache.


## System Models
### Context Diagrams
Add Item: 
### Process Diagrams
Add Item:
### Class Hierarchy Diagrams
Add Item:
### Aggregation Diagrams
Add Item: 
### Use Case Diagrams
Add Item:
### Sequence Diagrams
Add Item:
### State Machine Diagrams
Add Item: 
## Appendix
### Appendix I: 
Add Item:
### Appendix II: 
Add Item: 
