# FGO - Food Map Platform (Project Overview)

> **Full Project Title:** AI-Powered Culinary Map Platform with Mobile & Fixed Food Locations, Route Optimization, and Experience Recommendation  
> **Source Document:** [Report 1 - Project Introduction.docx](./Report%201%20-%20Project%20Introduction.docx) *(Cantho, October 2026)*

---

## 1. Project Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | FGO - Food Map Platform |
| **Project Code** | `SEP490_` |
| **Group Name** | `SEP490_FGO` |
| **Software Type** | Website & Mobile App |
| **Supervisor** | Quách Luyl Đa (Lecturer — `daql@fe.edu.vn`) |

---

## 2. Software Product Vision

For **food enthusiasts, tourists, and local diners** who want to discover mobile food vendors and unique dining locations, the **AI-Powered Culinary Map Platform (FGO)** is a **web and mobile application** that provides real-time location tracking, personalized food recommendations, and intelligent food tour planning.

Unlike existing platforms that focus primarily on fixed locations, food delivery, or basic navigation, FGO integrates **mobile street vendors, fixed restaurants, crowdsourced hidden food spots, and an AI assistant** into a single ecosystem. By helping users discover, plan, and enjoy culinary experiences more efficiently, the platform aims to become a comprehensive solution for modern food exploration.

---

## 3. Product Background & Business Opportunity

### Challenges Addressed
- **Hard-to-Track Mobile Vendors & Hidden Spots:** Consumers increasingly want to explore diverse culinary experiences—from traditional restaurants to mobile food vendors, food trucks, street carts, and hidden local eateries. Because mobile vendors frequently change locations throughout the day and unique local spots are rarely publicized, discovering them is difficult.
- **Inefficient Multi-Stop Food Trip Planning:** Many food enthusiasts combine dining with sightseeing, shopping, or local exploration. Planning a multi-stop food journey currently forces users to switch across multiple apps to search for places and manually organize routes, wasting time and causing attractive local spots to be missed.
- **Gaps in Existing Platforms:** Platforms such as Google Maps, Foody, ShopeeFood, and GrabFood primarily serve fixed-location businesses, delivery logistics, or general-purpose navigation. They lack real-time tracking for nomadic street vendors, personalized food tour optimization, and interactive AI culinary assistance.

### Business Opportunity
With rising demand for food discovery and culinary tourism, FGO bridges this market gap by unifying mobile vendors, fixed restaurants, and community-contributed locations on one interactive map. Real-time GPS tracking, AI-powered dish and tour recommendations, and route optimization enhance the dining experience for users while helping small and mobile vendors gain visibility and attract more customers.

---

## 4. Reference & Existing Systems Analysis

To inform system design and feature differentiation, four existing platforms were analyzed:

| Platform | Primary Focus | Key Strengths | Key Limitations Compared to FGO |
| :--- | :--- | :--- | :--- |
| **Foody** (`shopeefood.vn`) | Community food directory & reviews | Extensive venue database, rich user-generated reviews/photos, multi-criteria search, curated collections | Fixed-address businesses only; no real-time mobile vendor tracking; no multi-stop food tour route optimization |
| **ShopeeFood** (`shopeefood.vn`) | On-demand food delivery | Fast delivery, large merchant network, group carts, live courier GPS & e-wallet/voucher integration | Delivery-centric rather than on-site exploration; no food tour planning; does not support transient mobile street vendors |
| **GrabFood** (`grab.com/vn/food`) | Super-app food delivery & dine-out deals | Reliable courier fleet, context-aware ordering, ML dispatch batching, cashless payments & GrabRewards | Prioritizes delivery over in-person street food discovery; no multi-stop food tour optimization or live mobile cart tracking |
| **Google Maps** (`maps.google.com`) | Global mapping & turn-by-turn navigation | Industry-leading geospatial accuracy, live traffic, Street View, massive POI database, saved lists | Built strictly for static coordinates; cannot track moving street vendors; general-purpose tool without AI meal-sequence/budget food tour planning |

### System Details & Actors Referenced
- **Foody:** Customer/Reviewer, Restaurant Owner, Administrator — multi-criteria search, 5-dimension ratings (location, price, food quality, service, ambiance), themed collections, nearby GPS discovery.
- **ShopeeFood:** Customer, Restaurant Partner, Delivery Driver, Administrator — itemized menu customization, real-time order/courier tracking, ShopeePay/card payments & stackable vouchers, merchant portal.
- **GrabFood:** Customer, Merchant, Delivery Driver, Administrator — time/history-aware suggestions, ML order batching & ETAs, e-wallet & loyalty integration, GrabMerchant suite.
- **Google Maps:** Users & Local Guides, Business Owners, Administrator — multimodal turn-by-turn routing, viewport cuisine filtering, crowdsourced photos/Street View, custom map pin lists.

---

## 5. Project Scope & Major Features

### Project Scope
FGO provides a web and mobile platform for discovering both **mobile food vendors** and **fixed dining locations**. Core capabilities include real-time vendor location tracking, food and venue search, AI-powered recommendations, multi-stop food tour route optimization, community contributions, reviews and ratings, and a conversational AI culinary assistant.

### Major Features (`FE01` – `FE07`)

#### `FE01` — Authentication & Profile Management
Mitigates security risks with robust identity verification while giving users control over personal data and vendor upgrade requests.
- **Functions:** Register, Log In / Log Out, Forgot / Verify / Change Password, Manage Profile Data, Account Deletion, Vendor Upgrade Operations.

#### `FE02` — Store Management
Centralizes vendor operations with intuitive tools to set up store profiles, organize menus, and broadcast operating hours.
- **Functions:**
  - Store Management (Create, View, Update, Delete)
  - Menu Category & Item Management
  - Opening Hours Management

#### `FE03` — Map, Search & Discovery
Solves spatial orientation challenges with an interactive map, real-time GPS positioning, and precise search/filtering tools.
- **Functions:**
  - Map & Location Services (View Map, Current Location, Store Markers, Directions, Calculate Distance)
  - Search & Discovery (Search by Name / Category / Location, Filter Results, Nearby Search)

#### `FE04` — Customer Engagement (Reviews & Favorites)
Improves transparency around food quality through public feedback and lets users bookmark preferred dining spots.
- **Functions:**
  - Review Management (View, Reply, Create, Update, Delete)
  - Favorite Store Management (Add, View, Update, Search, Filter, Remove)

#### `FE05` — AI Features & Food Tour Management
Eliminates manual trip planning by using AI to generate context-aware recommendations, optimize routes, and manage multi-stop itineraries.
- **Functions:**
  - Food Tour Management (Create, Update, Add/Remove/Reorder Stops, Estimate Budget/Duration, Share)
  - AI Assistant (Recommend Stores/Foods/Tours, Generate Plans, Optimize Routes, Estimate Cost/Time, Chat Interface)

#### `FE06` — System Administration & Moderation
Ensures platform integrity and policy compliance by equipping administrators with user, vendor, store, and content moderation tools.
- **Functions:**
  - User, Vendor & Store Administration (View Lists, Lock/Unlock Users, Approve/Reject Vendors, Hide/Unhide Stores)
  - Review Moderation (View Pending Reviews, Delete Inappropriate Content)

#### `FE07` — Statistics & Dashboard
Provides users, vendors, and administrators with actionable insights into activity, store performance, and platform-wide trends.
- **Functions:**
  - Personal, Favorite Store, and Food Tour Statistics
  - Vendor & System Analytics (Store Ratings/Visits, Popular Foods, System Dashboard, User/Vendor Statistics)

---

## 6. Limitations & Exclusions (`LI-1` – `LI-6`)

The initial release explicitly excludes or has the following constraints:

1. **LI-1 — No In-App Food Delivery:** The system does not provide delivery services; users must physically visit the vendor's location to purchase and pick up food.
2. **LI-2 — No Online Payments:** Direct online payment processing and digital wallet integrations are not supported in the initial release; payments are settled directly with vendors outside the platform.
3. **LI-3 — No Reservations or Pre-Ordering:** Table booking, seat reservations, and meal pre-ordering are not supported for either fixed restaurants or mobile carts.
4. **LI-4 — GPS & Connectivity Dependency:** Real-time mobile vendor location accuracy and timeliness depend on the vendor device's GPS signal and internet connectivity; continuous tracking cannot be guaranteed offline or in poor-signal areas.
5. **LI-5 — Advisory Nature of AI Suggestions:** AI-generated dish recommendations and food tour itineraries are suggestions derived from available data and algorithms, and may not match every user's subjective tastes, dietary restrictions, or personal preferences.
6. **LI-6 — Pilot Geographic Coverage:** Initial deployment is limited to selected pilot areas; nationwide and international coverage are excluded from the initial release.

---

## 7. Project Team & Supervisor

### Project Team (`SEP490_FGO`)

| Full Name | Role | Email | Mobile |
| :--- | :--- | :--- | :--- |
| Nguyễn Thị Thanh Nguyên | Leader | `nguyennttca181645@fpt.edu.vn` | `0983303957` |
| Trần Tuấn Kiệt | Member | `Kiettt.ce190871@gmail.com` | `0333099841` |
| Lê Tuấn Kiệt | Member | `kietltce191226@gmail.com` | `0898497019` |
| Phạm Thị Tuyết Nhung | Member | `nhungptt.ce190544@gmail.com` | `0816011477` |
| Nguyễn Phát Tài | Member | `tainp.ce190506@gmail.com` | `0344315372` |

### Supervisor

| Full Name | Role | Email | Mobile |
| :--- | :--- | :--- | :--- |
| Quách Luyl Đa | Lecturer | `daql@fe.edu.vn` | `0976703075` |
