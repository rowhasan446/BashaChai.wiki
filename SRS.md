# Software Requirements Specification

for

Home rental service "BashaChai"



## Prepared By:

| Student Name          | Student ID   |
|-----------------------|--------------|
| Rownak Hasan Joy      | 2211792042   |
| Mahin Ahmed           | 2211772042   |
| Sajiah Islam Chowdhury| 2212447642   |
| Ahatesam Ahamed       | 2211735042   |

## Contents

- [Revision History](#revision-history) - 1
- [Introduction](#introduction) - 2
  - [1.1 Purpose](#11-purpose) - 2
  - [1.2 Intended Audience](#12-intended-audience) - 2
  - [1.3 Intended Use](#13-intended-use) - 2
  - [1.4 Product Scope](#14-product-scope) - 3
  - [1.5 Risk Definition](#15-risk-definition) - 3
- [Overall Description](#overall-description) - 4
  - [2.1 User Classes and Characteristics](#21-user-classes-and-characteristics) - 4
  - [2.2 User Needs](#22-user-needs) - 4
  - [2.3 Operating Environment](#23-operating-environment) - 5
  - [2.4 Constraints](#24-constraints) - 5
  - [2.5 Assumptions](#25-assumptions) - 5
- [Requirements](#requirements) - 6
  - [3.1 Functional Requirements](#31-functional-requirements) - 6
  - [3.2 Non-Functional Requirements](#32-non-functional-requirements) - 9
- [Appendix A](#appendix-a) - 11
- [Glossary](#glossary) - 11

---

## Revision History

| Revision | Dates    | Authors                  | Description |
|----------|----------|--------------------------|-------------|
| 1        | 17/10/25 | Mahin Ahmed              |             |
| 2        | 18/10/25 | Rownak Hasan Joy         |             |
| 3        | 19/10/25 | Sajiah Islam Chowdhury   |             |
| 4        | 20/10/25 | Ahatesam Ahamed          |             |

---

## Chapter 1

### Introduction

Finding reliable property listings in Bangladesh is challenging and time-consuming. People struggle to search for properties matching their budget and location, while owners face difficulty reaching potential renters. The lack of a centralized platform makes the process inefficient for both parties. "BashaChai" provides an online solution to simplify property listing, searching, and connecting, making transactions quick and convenient.

#### 1.1 Purpose

To create the "BashaChai" web application, which provides a simple platform for buying, selling, and renting properties in Bangladesh. The system will allow users to register as property owners or seekers and post property listings with details and images. Users can search and browse properties based on location, type, and budget using filtering options. The platform will include residential properties like flats and apartments, as well as commercial spaces and land. Users will be able to view property details and contact owners directly through the system. This application will connect property owners and seekers, making the property search and rental process easier and more efficient.

#### 1.2 Intended Audience

- **Developers**: Build and implement the specified features and user interface of BashaChai.
- **Project Testers**: Verify that all features work correctly and the system meets the requirements.
- **Marketing Department**: Understand the system's features to promote BashaChai.

#### 1.3 Intended Use

- **Developers**: Developers can use this SRS to understand what BashaChai is about, which features to focus on, what areas need improvement, and identify opportunities to add new property listing functionalities for future upgrades.
- **Project Testers**: Testers can use this SRS to test BashaChai according to the requirements. This makes testing more organized as testers can easily identify what to check and what errors or bugs to look for in the property listing and search features.
- **Marketing Department**: The marketing department can use this SRS to understand what they are promoting, what features BashaChai offers, and how these property listing and search features will benefit property owners and seekers.

#### 1.4 Product Scope

Basically this web based application is for tenants seeking rentals or owners listing properties, with a focus on university students needing hostels. This is a completely new application that we will build from scratch which will contain some features and will ease up the challenges in finding suitable accommodations.

**Benefits of this web application:**

1. Users can login/register as owner or tenant.
2. Owners can post/edit/delete rents.
3. Users can search and filter upon district/area/budget.
4. Dedicated segments for male and female student hostels.
5. Discounts for university students.
6. Virtual tours for properties.
7. Smart contract and payment integration (mocked).

**Objective of our web application is to:**

1. Provide an easy platform for home rentals.
2. Support students with tailored hostel options.

**Goals:**

1. Our goal is to simplify the rental search process.
2. We are providing a web service so that users can find accommodations quickly.
3. Users can get personalized filters and discounts to save time and money.

#### 1.5 Risk Definition

1. For unstable network connection, data loading or form submissions can be disrupted.
2. Too many server requests is not controllable for the browser.
3. Too much user data in local storage can cause performance issues.

---

## Chapter 2

### Overall Description

We are going to build a web-based application that will provide a useful platform for property rentals in Bangladesh. It will be a common platform for property seekers (renters) and property providers (owners or agents). Users can search for rental properties based on their preferences, while owners can list their properties with complete details. This is completely a new product and we are going to build it from scratch.

#### 2.1 User Classes and Characteristics

As our web based application aims to help people who are looking for rental homes or those who want to rent out their properties, tenants looking for affordable flats or plots can easily access this user-friendly application.

- User can be any property owner/house owner/flat owner
- User can be a tenant looking for residential properties
- User can be a student searching for affordable accommodation
- User can be a business owner looking for commercial spaces to rent

#### 2.2 User Needs

Property seekers will use this application to find suitable rental properties that match their budget and location preferences. They need to search and filter properties based on area, type, and price range to make informed decisions. Property owners will use this platform to list their available properties with details, images, and contact information to reach potential renters quickly. Both parties need an easy way to connect and communicate regarding property rentals through this platform.

#### 2.3 Operating Environment

The Operating environment for the project BashaChai is as listed below.

- Operating system: Any kind of OS which supports browsing such as Windows, macOS, or Linux.
- Database: MongoDB.
- Platform: Node.js with Express.js framework for backend; HTML, CSS, JavaScript for frontend.

#### 2.4 Constraints

- We have to develop the system using Node.js with the Express.js framework.
- The developed system must work in any modern operating environment that supports web browsers.
- The entire project we have to complete within a 2 months time span.

#### 2.5 Assumptions

- Users can read and write English.
- Users have devices that support internet service.
- Users have internet connection.
- Users are familiar with web browsing and can interact with website.

---

## Chapter 3

### Requirements

#### 3.1 Functional Requirements

1. **As a user**  
   I want to register or log in to the website  
   so that I can access the platform and use its features according to my role.  
   **Confirmation**  
   - Users must register by providing necessary information and selecting their role (Owner or Renter).  
   - After successful registration, users will receive confirmation and can log in using their credentials.  
   - The system will redirect users to their respective dashboards based on their role after login.

2. **As a user**  
   I want to search for rental properties within my budget and preferred area  
   so that I can find suitable properties that match my requirements.  
   **Confirmation**  
   - Users must be logged in as a Renter to access the search and filter features.  
   - The search page will display filter options including Area, Budget, Property Type (Apartment, House, Room, Commercial Space, etc.), and Minimum Beds.  
   - Each filter option will have a dropdown menu to select preferences such as areas (Dhanmondi, Banani, etc.), budget range (5,000 BDT to 50,000 BDT), property type, and number of bedrooms (1, 2, 3, 4+ beds).  
   - If properties match the selected criteria, they will be displayed on the results page for the user to view and select.

3. **As a user**  
   I want to search for properties that are available for sale  
   so that I can buy a property that matches my preferences and budget.  
   **Confirmation**  
   - Users must be logged in to access the property search features.  
   - The search page will display filter options including Search Area, Property Type, Minimum Beds, and Maximum Price.  
   - Users can select their preferred location from the dropdown menu (e.g., Dhanmondi, Banani, Gulshan, etc.).  
   - Users can select property type (Apartment, House, Commercial Space, Land, etc.) and specify minimum number of bedrooms.  
   - Users can set a maximum price limit to filter properties within their budget.  
   - After clicking the "Search" button, properties matching the selected criteria will be displayed on the results page.

4. **As a user**  
   I want to find hostel accommodations specifically for university students  
   so that I can choose suitable and affordable living options near my campus.  
   **Confirmation**  
   - Users must be logged in as a Renter to access the student hostel section.  
   - A dedicated section for student hostels will be available with separate categories for male and female accommodations.  
   - Student renters can view special discounted listings exclusive to university students.  
   - Users can filter hostels by location, price range, and gender-specific accommodations.  
   - Contact information for hostel owners will be provided for direct communication and booking inquiries.

5. **As a user**  
   I want to view reviews and ratings from previous tenants  
   so that I can make an informed decision before renting a property.  
   **Confirmation**  
   - Users must be logged in as a Renter to view property reviews and ratings.  
   - Each property listing will have a reviews section displaying feedback from previous tenants.  
   - Each review will display the reviewer's name (or username), rating (out of 5 stars), review text, and date posted.  
   - The system will display the total number of reviews for each property.

6. **As a user**  
   I want to contact the property owner or agent directly  
   so that I can ask questions or schedule a visit.  
   **Confirmation**  
   - User clicks the “Contact” or “Call” button on a property page.  
   - The system will show the contact form or phone number.  
   - After submitting a message, the owner receives an email notification.

7. **As a user**  
   I want to save my favorite property listings to a watchlist  
   so that I can easily access and review them later for comparison.  
   **Confirmation**  
   - Users must be logged in as a Renter to access the watchlist or favorites feature.  
   - Renters can save any property listing by clicking the "Save" or "Add to Favorites" button on the property card or detail page.  
   - Saved properties will be stored in a dedicated "My Favorites" or "Watchlist" section in the renter's dashboard.  
   - Renters can view all their saved properties anytime by accessing the favorites section from their dashboard.  
   - Renters can remove properties from their favorites list by clicking the "Remove" or "Unfavorite" button.

8. **As a property owner**  
   I want to submit detailed information about my property through a listing form  
   so that I can advertise my property to potential renters or buyers on the platform.  
   **Confirmation**  
   - Owners must be logged in to access the "List your property" feature.  
   - The form will require property type selection (Rent or Sale).  
   - Owners must provide basic information: property title, description, and category (Flat, House, Room, Commercial Space, etc.).  
   - Owners must specify location details: Division, District, Area, and complete address.  
   - Owners must enter property specifications: number of bedrooms, bathrooms, total area (sqft), and floor number.  
   - Owners must set the rent amount (BDT per month) or sale price.  
   - Owners must upload at least one property image; multiple images can be added.  
   - Owners can add amenities: parking, security, internet, gas, electricity, furnished status, and pet-friendly options.  
   - Owners must provide contact information: phone number and email address.  
   - After submission, the property will appear in search results immediately.  
   - Owners can view, edit, or delete their listing from the "My Properties" dashboard section.

9. **As a property owner**  
   I want to see the distances of nearby places from my desired apartment like school, university, hospital and restaurants.  
   **Confirmation**  
   - The property detail page will include a "Nearby Places" section showing important locations around the property.  
   - The system will display nearby schools, universities, hospitals, restaurants, and other essential facilities with their approximate distance.  
   - This feature will be visible to all users viewing the property details, whether logged in or not.

#### 3.2 Non-Functional Requirements

**Performance Requirements:**
- The system must handle large numbers of property listings without any errors or crashes.
- Response time for any user action on the web application must take no longer than 3 seconds to display results on the screen.

**Security Requirements:**
- The system will use a secure database to protect user and property information.
- Regular users can only view property listings, while owners can edit or delete only their own listings.

**Error Handling:**
- The browser must handle expected or unexpected errors in a way that prevents any data loss.

**Safety Requirements:**
- The system must not cause any harm to users during use.

---

## Appendices

## Appendix A

### Glossary

**SRS**: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**Database**: Browser feature to store data in MongoDB.

**Tailwind CSS**: A utility-first CSS framework for rapid UI development.

**MVP**: Minimum Viable Product, the basic version of the application with core features.