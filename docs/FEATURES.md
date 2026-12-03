# FGO - Food Map Platform (Features & Functional Breakdown)

> **Source Document:** [Report 2 – Project Management Plan.docx](./Report%202%20%E2%80%93%20Project%20Management%20Plan.docx) *(CanTho, October 2026)*  
> **Related Overview:** [OVERVIEW.md](./OVERVIEW.md)

---

## 1. Functional Scope Summary

Based on the Work Breakdown Structure (WBS) in Report 2, the **FGO - Food Map Platform** comprises **15 functional modules** and **95 individual functions**, totaling **143 man-days** of estimated feature effort (142 man-days across sub-items; Module 5 header lists 5 man-days while its 4 sub-items sum to 4 man-days).

- **Complexity Distribution (95 Functions):**
  - **Simple:** 67 functions
  - **Medium:** 20 functions
  - **Complex:** 8 functions

| # | Module Name | Mapped High-Level Feature | Functions | Est. Effort (man-days) |
| :---: | :--- | :--- | :---: | :---: |
| 1 | [Account & Profile Management](#1-account--profile-management) | `FE01` — Authentication & Profile Management | 11 | 16 |
| 2 | [Store Management](#2-store-management) | `FE02` — Store Management | 7 | 9 |
| 3 | [Menu Categories](#3-menu-categories) | `FE02` — Store Management | 6 | 8 |
| 4 | [Menu Items](#4-menu-items) | `FE02` — Store Management | 7 | 8 |
| 5 | [Opening Hours Management](#5-opening-hours-management) | `FE02` — Store Management | 4 | 5 *(4)* |
| 6 | [Map & Location](#6-map--location) | `FE03` — Map, Search & Discovery | 5 | 14 |
| 7 | [Search & Discovery](#7-search--discovery) | `FE03` — Map, Search & Discovery | 6 | 12 |
| 8 | [Review Management](#8-review-management) | `FE04` — Customer Engagement | 8 | 10 |
| 9 | [Favorite Store Management](#9-favorite-store-management) | `FE04` — Customer Engagement | 6 | 6 |
| 10 | [Food Tour Management](#10-food-tour-management) | `FE05` — AI Features & Food Tour Management | 8 | 12 |
| 11 | [AI Features](#11-ai-features) | `FE05` — AI Features & Food Tour Management | 8 | 24 |
| 12 | [User Administration](#12-user-administration) | `FE06` — System Administration & Moderation | 3 | 3 |
| 13 | [Store Administration](#13-store-administration) | `FE06` — System Administration & Moderation | 3 | 3 |
| 14 | [Review Moderation](#14-review-moderation) | `FE06` — System Administration & Moderation | 2 | 2 |
| 15 | [Statistics & Dashboard](#15-statistics--dashboard) | `FE07` — Statistics & Dashboard | 11 | 11 |
| | **Total** | **`FE01` – `FE07`** | **95** | **143** *(142 sub-items)* |

---

## 2. Detailed Feature Breakdown (WBS)

### 1. Account & Profile Management
> **High-Level Feature:** `FE01` — Authentication & Profile Management | **Total Effort:** 16 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 1.1 | Register Account | Medium | 2 |
| 1.2 | Log In | Complex | 3 |
| 1.3 | Log Out | Simple | 1 |
| 1.4 | Forgot Password | Medium | 2 |
| 1.5 | Change Password | Simple | 1 |
| 1.6 | View Profile | Simple | 1 |
| 1.7 | Update Profile | Simple | 1 |
| 1.8 | Delete Account | Medium | 2 |
| 1.9 | Register as Vendor | Simple | 1 |
| 1.10 | View Upgrade Request List | Simple | 1 |
| 1.11 | Review Upgrade Request | Simple | 1 |

---

### 2. Store Management
> **High-Level Feature:** `FE02` — Store Management | **Total Effort:** 9 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 2.1 | Create Store | Medium | 2 |
| 2.2 | View Stores | Simple | 1 |
| 2.3 | View Store Details | Simple | 1 |
| 2.4 | Search Stores | Simple | 1 |
| 2.5 | Filter Stores | Simple | 1 |
| 2.6 | Update Store | Medium | 2 |
| 2.7 | Delete Store | Simple | 1 |

---

### 3. Menu Categories
> **High-Level Feature:** `FE02` — Store Management | **Total Effort:** 8 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 3.1 | Create Menu Category | Medium | 2 |
| 3.2 | View Menu Categories | Simple | 1 |
| 3.3 | View Menu Category Details | Simple | 1 |
| 3.4 | Search Menu Categories | Simple | 1 |
| 3.5 | Update Menu Category | Simple | 1 |
| 3.6 | Delete Menu Category | Medium | 2 |

---

### 4. Menu Items
> **High-Level Feature:** `FE02` — Store Management | **Overall Complexity:** Simple | **Total Effort:** 8 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 4.1 | Create Menu Item | Medium | 2 |
| 4.2 | View Menu Item | Simple | 1 |
| 4.3 | View Menu Item Details | Simple | 1 |
| 4.4 | Search Menu Items | Simple | 1 |
| 4.5 | Filter Menu Items | Simple | 1 |
| 4.6 | Update Menu Item | Simple | 1 |
| 4.7 | Delete Menu Item | Simple | 1 |

---

### 5. Opening Hours Management
> **High-Level Feature:** `FE02` — Store Management | **Total Effort:** 5 man-days *(sub-items sum to 4 man-days)*

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 5.1 | Create Opening Hours | Simple | 1 |
| 5.2 | View Opening Hours | Simple | 1 |
| 5.3 | Update Opening Hours | Simple | 1 |
| 5.4 | Delete Opening Hours | Simple | 1 |

---

### 6. Map & Location
> **High-Level Feature:** `FE03` — Map, Search & Discovery | **Total Effort:** 14 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 6.1 | View Map | Complex | 4 |
| 6.2 | View Current Location | Medium | 2 |
| 6.3 | Show Store Marker | Medium | 2 |
| 6.4 | View Store Direction | Complex | 4 |
| 6.5 | Calculate Distance | Medium | 2 |

---

### 7. Search & Discovery
> **High-Level Feature:** `FE03` — Map, Search & Discovery | **Total Effort:** 12 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 7.1 | Search Store By Name | Simple | 1 |
| 7.2 | Search Store By Category | Simple | 1 |
| 7.3 | Search Store By Location | Complex | 4 |
| 7.4 | Filter Search Results | Simple | 1 |
| 7.5 | View Nearby Stores | Medium | 2 |
| 7.6 | Nearby Search | Complex | 3 |

---

### 8. Review Management
> **High-Level Feature:** `FE04` — Customer Engagement (Reviews & Favorites) | **Total Effort:** 10 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 8.1 | View Reviews | Simple | 1 |
| 8.2 | View Review Details | Simple | 1 |
| 8.3 | Filter Reviews | Simple | 1 |
| 8.4 | Reply to Review | Medium | 2 |
| 8.5 | View Review Replies | Simple | 1 |
| 8.6 | Create Review | Simple | 1 |
| 8.7 | Update Review | Simple | 1 |
| 8.8 | Delete Review | Medium | 2 |

---

### 9. Favorite Store Management
> **High-Level Feature:** `FE04` — Customer Engagement (Reviews & Favorites) | **Total Effort:** 6 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 9.1 | Add Favorite Store | Simple | 1 |
| 9.2 | View Favorite Store | Simple | 1 |
| 9.3 | View Favorite Store Details | Simple | 1 |
| 9.4 | Search Favorites | Simple | 1 |
| 9.5 | Filter Favorites | Simple | 1 |
| 9.6 | Remove Favorite Store | Simple | 1 |

---

### 10. Food Tour Management
> **High-Level Feature:** `FE05` — AI Features & Food Tour Management | **Total Effort:** 12 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 10.1 | Create Food Tour | Medium | 2 |
| 10.2 | Update Food Tour | Medium | 2 |
| 10.3 | Delete Food Tour | Medium | 2 |
| 10.4 | View Food Tour | Simple | 1 |
| 10.5 | View Food Tour Details | Simple | 1 |
| 10.6 | Add Stop To Tour | Simple | 1 |
| 10.7 | Remove Stop From Tour | Simple | 1 |
| 10.8 | Share Food Tour | Medium | 2 |

---

### 11. AI Features
> **High-Level Feature:** `FE05` — AI Features & Food Tour Management | **Total Effort:** 24 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 11.1 | AI Recommend Stores | Simple | 1 |
| 11.2 | AI Recommend Foods | Simple | 1 |
| 11.3 | AI Recommend Food Tour | Simple | 1 |
| 11.4 | AI Generate Tour Plan | Complex | 4 |
| 11.5 | AI Estimate Cost | Medium | 2 |
| 11.6 | AI Estimate Travel Time | Medium | 2 |
| 11.7 | Chat With AI | Complex | 6 |
| 11.8 | View Chat History | Complex | 7 |

---

### 12. User Administration
> **High-Level Feature:** `FE06` — System Administration & Moderation | **Total Effort:** 3 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 12.1 | View User List | Simple | 1 |
| 12.2 | Lock/Unlock User | Simple | 1 |
| 12.3 | Unlock User | Simple | 1 |

---

### 13. Store Administration
> **High-Level Feature:** `FE06` — System Administration & Moderation | **Total Effort:** 3 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 13.1 | View Store List | Simple | 1 |
| 13.2 | Hide Store | Simple | 1 |
| 13.3 | Unhide Store | Simple | 1 |

---

### 14. Review Moderation
> **High-Level Feature:** `FE06` — System Administration & Moderation | **Total Effort:** 2 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 14.1 | View Reviews For Moderation | Simple | 1 |
| 14.2 | Delete Inappropriate Review | Simple | 1 |

---

### 15. Statistics & Dashboard
> **High-Level Feature:** `FE07` — Statistics & Dashboard | **Total Effort:** 11 man-days

| ID | Function | Complexity | Est. Effort (man-days) |
| :---: | :--- | :---: | :---: |
| 15.1 | View Personal Statistics | Simple | 1 |
| 15.2 | View Favorite Store Statistics | Simple | 1 |
| 15.3 | View Food Tour History | Simple | 1 |
| 15.4 | View Store Statistics | Simple | 1 |
| 15.5 | View Store Rating Statistics | Simple | 1 |
| 15.6 | View Store Visit Statistics | Simple | 1 |
| 15.7 | View Popular Food Statistics | Simple | 1 |
| 15.8 | View System Dashboard | Simple | 1 |
| 15.9 | View User Statistics | Simple | 1 |
| 15.10 | View Vendor Statistics | Simple | 1 |
| 15.11 | View Review Statistics | Simple | 1 |

---

## 3. Core End-to-End User Workflows (Acceptance Scope)

From the Acceptance Testing scope defined in Report 2, the platform's features must support the following complete user workflows across **Web** and **Mobile**:

1. **User Onboarding & Profile:** Users registering, logging in, and managing their profiles (including requesting vendor upgrades).
2. **Map & Discovery:** Users discovering fixed restaurants and mobile food vendors through interactive maps, GPS location, and search/filtering functions.
3. **Store & Menu Exploration:** Users viewing store information, menus, reviews, and ratings, and saving favorite stores.
4. **Food Tour Planning:** Users creating, customizing (adding/removing stops), and sharing multi-stop food tours.
5. **AI Culinary Assistance:** Users receiving AI-powered store, dish, and food tour recommendations, cost/time estimates, and interactive AI chat support.
6. **Vendor Operations:** Vendors managing their stores, menu categories/items, and operating hours, and replying to customer reviews.
7. **Platform Administration:** Administrators managing users, reviewing vendor upgrade requests, controlling store visibility, and moderating inappropriate reviews.

---

## 4. Planned Tech Stack & Quality Targets (From Report 2)

### Planned Technical Areas (Training Plan)
- **Web Frontend:** Next.js, React
- **Mobile App:** Flutter
- **Backend:** NestJS & Microservices
- **Databases & Messaging:** PostgreSQL, MongoDB, Redis, RabbitMQ
- **Communication & DevOps:** RESTful API & WebSocket, Docker & Docker Compose, Git & GitHub Actions

### Feature Verification & Coverage Targets
| Testing Stage | Target Coverage | Focus |
| :--- | :---: | :--- |
| **Reviewing** | `100%` | Review all functional requirements and system design documents |
| **Unit Testing** | `≥ 80%` | Individual functions, input validation, and business logic |
| **Integration Testing** | `≥ 90%` | Interactions across Auth, Store/Menu, Map/GPS, AI/Tours, Reviews, and Stats |
| **System Testing** | `100%` | Full functional & non-functional verification (compatibility, performance, security, error handling) |
| **Acceptance Testing** | `100%` | End-to-end workflows against all defined acceptance criteria |
