<p align="center">
  <img src="images/university-logo.png" alt="South East University Logo" width="130">
</p>

# Extended Use Case Descriptions  
**Home Rental Service “BashaChai”**

---

## Table of Contents
1. [Register](#register)  
2. [Login](#login)  
3. [View Properties](#view-properties)  
4. [Search/Filter Properties](#searchfilter-properties)  
5. [View Property Images](#view-property-images)  
6. [Review Properties](#review-properties)  
7. [Contact Owner](#contact-owner)  
8. [Add Favorite Properties](#add-favorite-properties)  
9. [Search Student Housing](#search-student-housing)  
10. [View Hostel/Apartment Details](#view-hostelapartment-details)  
11. [Apply Student Discount](#apply-student-discount)  
12. [Provide Contact Info](#provide-contact-info)  
13. [Add Properties](#add-properties)  
14. [Upload Property Images](#upload-property-images)  
15. [Edit/Delete Properties](#editdelete-properties)  
16. [Update Property](#update-property)  
17. [View Reviews of Tenant](#view-reviews-of-tenant)  

---

## Register

| **Actor** | Tenant, Student, Property Owner |
|-----------|----------------------------------|
| **Scenario** | A new user visits BashaChai.com → registration form (name, email, password, role) → submits → system validates and creates account → confirmation message/email sent. |
| **Exception** | Invalid/missing info, server/database error. |
| **Precondition** | Internet access, can read/fill form. |
| **Postcondition** | **Success**: Account created, user can log in. **Fail**: Error shown. |

---

## Login

| **Actor** | Tenant, Student, Property Owner |
|-----------|----------------------------------|
| **Scenario** | User enters credentials → system verifies → redirects to dashboard. |
| **Exception** | Wrong credentials, server timeout. |
| **Precondition** | User is registered, stable internet. |
| **Postcondition** | **Success**: Dashboard access. **Fail**: Retry prompt. |

---

## View Properties

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario** | Logged-in user views list of properties with rent, location, photos → clicks for details. |
| **Exception** | No properties, slow image load. |
| **Precondition** | Logged in, properties in DB. |
| **Postcondition** | **Success**: Listings displayed. **Fail**: Empty result. |

---

## Search/Filter Properties

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario samo** | User enters price, location, facilities → system filters and shows matching results. |
| **Exception** | No matches, server error. |
| **Precondition** | Property data exists, internet. |
| **Postcondition** | **Success**: Matching properties. **Fail**: No results. |

---

## View Property Images

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario** | User clicks property → system shows uploaded images. |
| **Exception** | No/corrupted images, load failure. |
| **Precondition** | Images uploaded. |
| **Postcondition** | **Success**: Images shown. **Fail**: “Not available”. |

---

## Review Properties

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario** | After renting, user submits review → system saves and displays under listing. |
| **Exception** | Empty review, DB error. |
| **Precondition** | User rented property. |
| **Postcondition** | **Success**: Review saved. **Fail**: Retry. |

---

## Contact Owner

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario** | User clicks “Contact Owner” → form opens → message sent → owner receives. |
| **Exception** | Send failure, invalid info. |
| **Precondition** | Logged in, owner contact active. |
| **Postcondition** | **Success**: Message delivered. **Fail**: Retry. |

---

## Add Favorite Properties

| **Actor** | Tenant, Student |
|-----------|------------------|
| **Scenario** | User adds property to favorites → stored for later access. |
| **Exception** | Already favorited, save error. |
| **Precondition** | Logged in. |
| **Postcondition** | **Success**: In favorites. **Fail**: Error. |

---

## Search Student Housing

| **Actor** | Student |
|-----------|----------|
| **Scenario** | Student selects “Student Housing” → system shows student-only listings. |
| **Exception** | No listings, filter error. |
| **Precondition** | Logged in as Student. |
| **Postcondition** | **Success**: Listings shown. **Fail**: “No listings”. |

---

## View Hostel/Apartment Details

| **Actor** | Student |
|-----------|----------|
| **Scenario** | Student clicks listing → full details (rent, facilities, reviews, images). |
| **Exception** | Incomplete data, server error. |
| **Precondition** | Property in DB. |
| **Postcondition** | **Success**: All details. **Fail**: “Not available”. |

---

## Apply Student Discount

| **Actor** | Student |
|-----------|----------|
| **Scenario** | Student views discounted property → system verifies status → applies discount. |
| **Exception** | Invalid code, verification fail. |
| **Precondition** | Property offers discount. |
| **Postcondition** | **Success**: Discount applied. **Fail**: Denial. |

---

## Provide Contact Info

| **Actor** | Tenant, Student, Property Owner |
|-----------|----------------------------------|
| **Scenario** | Contact initiated → system securely shares limited contact info. |
| **Exception** | Privacy block, send failure. |
| **Precondition** | Contact request made. |
| **Postcondition** | **Success**: Info exchanged. **Fail**: Error. |

---

## Add Properties

| **Actor** | Property Owner |
|-----------|-----------------|
| **Scenario** | Owner fills form (details + images) → submits → property listed. |
| **Exception** | Incomplete data, upload fail. |
| **Precondition** | Logged in & verified. |
| **Postcondition** | **Success**: Listed. **Fail**: Fix errors. |

---

## Upload Property Images

| **Actor** | Property Owner |
|-----------|-----------------|
| **Scenario** | Owner uploads images → system links to property. |
| **Exception** | Large file, wrong format. |
| **Precondition** | Property exists. |
| **Postcondition** | **Success**: Linked. **Fail**: Error. |

---

## Edit/Delete Properties

| **Actor** | Property Owner |
|-----------|-----------------|
| **Scenario** | Owner edits or deletes listing → system updates/removes. |
| **Exception** | Not found, update error. |
| **Precondition** | Logged in. |
| **Postcondition** | **Success**: Updated/removed. **Fail**: Error. |

---

## Update Property

| **Actor** | Property Owner |
|-----------|-----------------|
| **Scenario** | Owner changes rent/description → system saves. |
| **Exception** | Invalid input, save error. |
| **Precondition** | Property exists. |
| **Postcondition** | **Success**: Updated. **Fail**: Retry. |

---

## View Reviews of Tenant

| **Actor** | Property Owner |
|-----------|-----------------|
| **Scenario** | Owner views tenant feedback on their properties. |
| **Exception** | No reviews, load error. |
| **Precondition** | Reviews exist. |
| **Postcondition** | **Success**: Reviews shown. **Fail**: “No reviews”. |

---

**End of Extended Use Cases**