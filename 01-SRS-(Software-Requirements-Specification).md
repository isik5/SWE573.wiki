# **Automation for a Food Coop at Bogazici University**

## 1. Summary 
### 1.1 Project Overview
       
A web app for managing a food Coop at Bogazici University. This web app will be built with Java in Spring Framework, Tomcat and MySQL.
The details of the project can be found in [Piazza](https://piazza.com/boun.edu.tr/spring2016/swe573/resources).

### 1.2 Purpose and Scope of this Specification

The purpose of this documentation is to address the requirements related to the Food Coop at Bogazici University. The Food Coop is a web-based software offering a product catalog, ordering, accounting, inventory management and job scheduling features.

## 2. Software Description
### 2.1 Sign Up

Joining Boun Food Coop shall be user friendly and secure. There are 2 kind of memberships available. 

### 2.1.1 Customer Membership

* Customer Members can create a profile page and give information about themselves.
* Customer Members can set privacy settings, change their profile page status to public or private. 
* Customer Members must be able to comment on items with experiences, recipes.
* Customer Members must able to rate item quality on a 5 star scale.
* Customer Members have lots of duties, as in helping to identify producers, selling / packaging / stocking items.
* Customer Members should be able to go to the system, see what work volunteers are needed for and be able to
  volunteer for that work. The description, deadline, and status of the work should be visible.
* Customer Members must be able to see the producers, items and their properties, the items they bought, and
announcement
* Customer Members have to pay 100 TL for the membership fee in cash.
* Customer Members need to have a small training before being a volunteer seller.
* Customer Members can choose their shopping session time.


### 2.1.2 Producer Membership  

* Producer Members can create a profile page and give information about themselves. They may be individuals or groups   (i.e. other cooperatives) Producer Members can customize their profile with a logo, contact details, and a detailed  company description.
* Producer Members can set privacy settings, change their profile page status to public or private.
* Producer Members must able to upload products for sale in the store.
* Producer Members have to pay 100 TL for the membership fee in cash.

### 2.2 Items Catalog

* Food items and some other clothing, cosmetics etc. can be found at the Boun Food Coop.
* Items sold may be based on weight, size, or quantity.
* Each item has a description that gives information about the item, its size, its price, category, and producer. 
* Each item gives information about how it was produced, such as organic, free range.
* An image of the item can be uploaded to the store for customers to see.
* Items must be rated by the customer members after they purchased it.
* Items must be categorized. (cheese, fruit etc.)

### 2.3 Schedule

The admin page lets an administrator create new ordering cycles by specifying a start date and time, shopping start, shopping end and delivery day.

* Start signifies the start of the shopping session.
* Shopping Start and Shopping End control when a user can and cannot shop for that shopping session. Adding items to the shopping cart outside of the shopping start and shopping end date range is forbidden.


### 2.4 Shopping Cart

* A one-click add-to-cart system will be used.
* Customer Members(also the volunteers) can change the quantity the customer and non-customer members wish to purchase or delete the product from the cart so that the price can be computed.

### 2.5 Selling Products

*  Producer Members set their own prices, units and quantity available.

### 2.6 Managing Inventory

A producer member can see the details of each order have been made and products they've sold in the store.

* The system must track the stock and sales, in order to know what items remain.
* The system can also track the most popular product, most frequent customer or the customer member who spent the most.
* A reporting system must show graphs associated with sales, items over a user defined time range.

### 2.7 Admin Panel

* Admin must manage users and their permissions. 
* Admin must reset the password for a user when needed.
* Admin must create and edit Shopping Sessions.
* Admin can see all the orders of a shopping session.
* Admin must set the prices of the products. 
* Admin shall send notifications to all members.

### 2.8 About

* There must be a place that describes the cooperative (About Us).