# FGO - Food Map Platform (API Design Specification)

> **Status:** Design Specification *(derived from [OVERVIEW.md](./OVERVIEW.md) and [FEATURES.md](./FEATURES.md))*  
> **Base URL (Local):** `http://localhost:3000/api/v1`  
> **WebSocket Namespace:** `ws://localhost:3000/ws`  
> **Transport & Format:** RESTful JSON over HTTPS + WebSocket (Socket.IO) for real-time mobile vendor tracking

---

## 1. Global Conventions & Standards

### 1.1 Authentication & Roles
Protected endpoints require a JWT Bearer token in the `Authorization` header:
```http
Authorization: Bearer <accessToken>
```

| Role | Description |
| :--- | :--- |
| `PUBLIC` | Unauthenticated visitors (browsing map, stores, menus, reviews) |
| `CUSTOMER` | Registered users (reviews, favorites, food tours, AI assistant, vendor upgrade request) |
| `VENDOR` | Approved store owners / mobile food vendors (manage stores, menus, hours, live GPS, reply to reviews) |
| `ADMIN` | Platform administrators (manage users, vendor upgrades, store visibility, review moderation, system dashboard) |

### 1.2 Standard Response Envelopes

#### Success (Single Resource / Action)
```json
{
  "success": true,
  "message": "Store retrieved successfully",
  "data": { ... },
  "timestamp": "2026-12-01T12:30:00.000Z"
}
```

#### Success (Paginated List)
Standard query parameters for list endpoints: `?page=1&limit=20&sortBy=createdAt&sortOrder=desc`.
```json
{
  "success": true,
  "message": "Stores retrieved successfully",
  "data": [ ... ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 84,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPreviousPage": false
  },
  "timestamp": "2026-12-01T12:30:00.000Z"
}
```

#### Error Response
```json
{
  "success": false,
  "statusCode": 400,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input validation failed",
    "details": [
      {
        "field": "email",
        "message": "must be a valid email address"
      }
    ]
  },
  "path": "/api/v1/auth/register",
  "timestamp": "2026-12-01T12:30:00.000Z"
}
```

| HTTP Status | Typical `error.code` | When Used |
| :---: | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Malformed request body, query params, or invalid business state |
| `401` | `UNAUTHORIZED` | Missing, expired, or invalid JWT access token |
| `403` | `FORBIDDEN` | Authenticated user lacks required role or resource ownership |
| `404` | `RESOURCE_NOT_FOUND` | Requested entity ID does not exist or is hidden |
| `409` | `CONFLICT` | Duplicate email, favorite already added, or conflicting state |
| `429` | `RATE_LIMIT_EXCEEDED` | Too many requests (especially AI or auth endpoints) |

---

## 2. Endpoint Reference & Examples

---

### Module 1: Account & Profile Management (`FE01` — WBS `1.1`–`1.11`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `1.1` | `POST` | `/auth/register` | `PUBLIC` | Register a new customer account |
| `1.2` | `POST` | `/auth/login` | `PUBLIC` | Authenticate & issue access/refresh tokens |
| — | `POST` | `/auth/refresh` | `PUBLIC` | Exchange refresh token for a new access token |
| `1.3` | `POST` | `/auth/logout` | `CUSTOMER+` | Invalidate current refresh token / session |
| `1.4` | `POST` | `/auth/forgot-password` | `PUBLIC` | Send password reset OTP/link to email |
| `1.4` | `POST` | `/auth/verify-otp` | `PUBLIC` | Verify OTP code before password reset |
| `1.4` | `POST` | `/auth/reset-password` | `PUBLIC` | Complete password reset using verified token |
| `1.5` | `PATCH` | `/auth/change-password` | `CUSTOMER+` | Change password for signed-in user |
| `1.6` | `GET` | `/users/me` | `CUSTOMER+` | Get current user profile |
| `1.7` | `PATCH` | `/users/me` | `CUSTOMER+` | Update current user profile |
| `1.8` | `DELETE` | `/users/me` | `CUSTOMER+` | Soft-delete or deactivate own account |
| `1.9` | `POST` | `/vendor-upgrades` | `CUSTOMER` | Submit request to upgrade account to `VENDOR` |
| `1.10` | `GET` | `/admin/vendor-upgrades` | `ADMIN` | List vendor upgrade requests (filter by status) |
| `1.11` | `PATCH` | `/admin/vendor-upgrades/:requestId` | `ADMIN` | Approve or reject a vendor upgrade request |

#### Example — `1.2` Log In (`POST /api/v1/auth/login`)
**Request:**
```json
{
  "email": "foodie@fgo.vn",
  "password": "StrongPassword@123"
}
```
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900,
    "user": {
      "id": "usr_01J9X8K2M4",
      "fullName": "Nguyen Van A",
      "email": "foodie@fgo.vn",
      "role": "CUSTOMER",
      "avatarUrl": "https://cdn.fgo.vn/avatars/usr_01J9X8K2M4.jpg"
    }
  },
  "timestamp": "2026-12-01T12:30:00.000Z"
}
```

#### Example — `1.9` & `1.11` Vendor Upgrade Request
**Customer submits (`POST /api/v1/vendor-upgrades`):**
```json
{
  "businessName": "Banh Mi Xe Day Co Ba",
  "vendorType": "MOBILE",
  "phone": "0912345678",
  "description": "Mobile banh mi cart operating around Ninh Kieu Wharf",
  "identityDocumentUrl": "https://cdn.fgo.vn/docs/id_123.jpg"
}
```
**Admin reviews (`PATCH /api/v1/admin/vendor-upgrades/req_01J9Y1`):**
```json
{
  "decision": "APPROVED",
  "note": "Verified identity and vendor details"
}
```

---

### Module 2: Store Management (`FE02` — WBS `2.1`–`2.7`)

Supports both **`FIXED`** restaurants and **`MOBILE`** food vendors (carts, food trucks, street stalls).

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `2.1` | `POST` | `/stores` | `VENDOR` | Create a fixed or mobile store |
| `2.2`, `2.4`, `2.5` | `GET` | `/stores` | `PUBLIC` | View, search (`q`), and filter stores |
| `2.3` | `GET` | `/stores/:storeId` | `PUBLIC` | View full store details |
| `2.6` | `PATCH` | `/stores/:storeId` | `VENDOR` | Update own store profile/status |
| `2.7` | `DELETE` | `/stores/:storeId` | `VENDOR` | Delete own store |

#### Example — `2.1` Create Store (`POST /api/v1/stores`)
**Request:**
```json
{
  "name": "Banh Trang Tron Co Ut",
  "storeType": "MOBILE",
  "description": "Fresh rice paper salad cart near Can Tho University Gate B",
  "cuisineTags": ["Street Food", "Snacks"],
  "priceRange": {
    "minVnd": 15000,
    "maxVnd": 35000
  },
  "address": "3/2 Street, Xuan Khanh, Ninh Kieu, Can Tho",
  "location": {
    "lat": 10.029933,
    "lng": 105.770615
  },
  "phone": "0987654321",
  "coverImageUrl": "https://cdn.fgo.vn/stores/ut-cover.jpg"
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Store created successfully",
  "data": {
    "id": "str_01J9Z4P8",
    "ownerId": "usr_01J9X8K2M4",
    "name": "Banh Trang Tron Co Ut",
    "storeType": "MOBILE",
    "isActive": true,
    "isVisible": true,
    "isCurrentlyOpen": true,
    "ratingAvg": 0,
    "reviewCount": 0,
    "location": {
      "lat": 10.029933,
      "lng": 105.770615,
      "updatedAt": "2026-12-01T12:35:00.000Z"
    },
    "createdAt": "2026-12-01T12:35:00.000Z"
  },
  "timestamp": "2026-12-01T12:35:00.000Z"
}
```

#### Example — `2.2` / `2.4` / `2.5` List, Search & Filter Stores
```http
GET /api/v1/stores?q=banh+trang&storeType=MOBILE&isOpen=true&maxPrice=50000&minRating=4.0&page=1&limit=10
```

---

### Module 3: Menu Categories (`FE02` — WBS `3.1`–`3.6`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `3.1` | `POST` | `/stores/:storeId/menu-categories` | `VENDOR` | Create a menu category |
| `3.2`, `3.4` | `GET` | `/stores/:storeId/menu-categories` | `PUBLIC` | List or search (`?q=`) categories of a store |
| `3.3` | `GET` | `/stores/:storeId/menu-categories/:categoryId` | `PUBLIC` | View category details and item count |
| `3.5` | `PATCH` | `/stores/:storeId/menu-categories/:categoryId` | `VENDOR` | Update category name/display order |
| `3.6` | `DELETE` | `/stores/:storeId/menu-categories/:categoryId` | `VENDOR` | Delete a menu category |

#### Example — `3.1` Create Menu Category (`POST /api/v1/stores/str_01J9Z4P8/menu-categories`)
**Request:**
```json
{
  "name": "Signature Rice Paper Snacks",
  "description": "Best-selling street snacks",
  "displayOrder": 1
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Menu category created",
  "data": {
    "id": "cat_01J9Z5A1",
    "storeId": "str_01J9Z4P8",
    "name": "Signature Rice Paper Snacks",
    "description": "Best-selling street snacks",
    "displayOrder": 1
  },
  "timestamp": "2026-12-01T12:36:00.000Z"
}
```

---

### Module 4: Menu Items (`FE02` — WBS `4.1`–`4.7`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `4.1` | `POST` | `/stores/:storeId/menu-items` | `VENDOR` | Create a menu item |
| `4.2`, `4.4`, `4.5` | `GET` | `/stores/:storeId/menu-items` | `PUBLIC` | View, search (`?q=`), and filter (`categoryId`, `isAvailable`, `maxPrice`) items |
| `4.3` | `GET` | `/stores/:storeId/menu-items/:itemId` | `PUBLIC` | View menu item details |
| `4.6` | `PATCH` | `/stores/:storeId/menu-items/:itemId` | `VENDOR` | Update menu item details or availability |
| `4.7` | `DELETE` | `/stores/:storeId/menu-items/:itemId` | `VENDOR` | Delete a menu item |

#### Example — `4.1` Create Menu Item (`POST /api/v1/stores/str_01J9Z4P8/menu-items`)
**Request:**
```json
{
  "categoryId": "cat_01J9Z5A1",
  "name": "Banh Trang Tron Dac Biet",
  "description": "Mixed rice paper with quail eggs, dried beef, green mango, and sate",
  "priceVnd": 25000,
  "imageUrl": "https://cdn.fgo.vn/items/banh-trang-dac-biet.jpg",
  "isAvailable": true,
  "tags": ["Spicy", "Best Seller"]
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Menu item created",
  "data": {
    "id": "itm_01J9Z6B2",
    "storeId": "str_01J9Z4P8",
    "categoryId": "cat_01J9Z5A1",
    "name": "Banh Trang Tron Dac Biet",
    "priceVnd": 25000,
    "isAvailable": true,
    "tags": ["Spicy", "Best Seller"]
  },
  "timestamp": "2026-12-01T12:37:00.000Z"
}
```

---

### Module 5: Opening Hours Management (`FE02` — WBS `5.1`–`5.4`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `5.1` | `POST` | `/stores/:storeId/opening-hours` | `VENDOR` | Create opening hours schedule |
| `5.2` | `GET` | `/stores/:storeId/opening-hours` | `PUBLIC` | View store weekly opening hours |
| `5.3` | `PATCH` | `/stores/:storeId/opening-hours/:hoursId` | `VENDOR` | Update an opening hours entry |
| `5.4` | `DELETE` | `/stores/:storeId/opening-hours/:hoursId` | `VENDOR` | Remove an opening hours entry |

#### Example — `5.1` Create Opening Hours (`POST /api/v1/stores/str_01J9Z4P8/opening-hours`)
**Request:**
```json
{
  "dayOfWeek": "MONDAY",
  "openTime": "15:00",
  "closeTime": "22:30",
  "isClosed": false
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Opening hours saved",
  "data": {
    "id": "hrs_01J9Z7C3",
    "storeId": "str_01J9Z4P8",
    "dayOfWeek": "MONDAY",
    "openTime": "15:00",
    "closeTime": "22:30",
    "isClosed": false
  },
  "timestamp": "2026-12-01T12:38:00.000Z"
}
```

---

### Modules 6 & 7: Map, Location, Search & Discovery (`FE03` — WBS `6.1`–`6.5`, `7.1`–`7.6`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `6.1`, `6.3` | `GET` | `/map/stores` | `PUBLIC` | Fetch lightweight store markers within map bounding box (`neLat,neLng,swLat,swLng`) |
| — | `PATCH` | `/stores/:storeId/location` | `VENDOR` | Update live GPS coordinates for mobile vendor |
| `6.4` | `GET` | `/map/directions` | `PUBLIC` | Get route polyline, steps, distance, and duration between two points |
| `6.5` | `GET` | `/map/distance` | `PUBLIC` | Calculate distance & ETA from user's location to store(s) |
| `7.1`–`7.4` | `GET` | `/discovery/stores` | `PUBLIC` | Unified search by name (`q`), category (`category`), location (`district`/`lat,lng`), and filters |
| `6.2`, `7.5`, `7.6` | `GET` | `/discovery/nearby` | `PUBLIC` | Find nearby open/mobile/fixed stores within `radiusKm` of current GPS |

#### Example — `6.1` & `6.3` Map Markers (`GET /api/v1/map/stores?swLat=10.01&swLng=105.75&neLat=10.05&neLng=105.79&storeType=MOBILE`)
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Map markers retrieved",
  "data": [
    {
      "id": "str_01J9Z4P8",
      "name": "Banh Trang Tron Co Ut",
      "storeType": "MOBILE",
      "isCurrentlyOpen": true,
      "ratingAvg": 4.7,
      "location": {
        "lat": 10.029933,
        "lng": 105.770615,
        "updatedAt": "2026-12-01T12:40:00.000Z"
      }
    }
  ],
  "timestamp": "2026-12-01T12:40:05.000Z"
}
```

#### Example — `7.5` / `7.6` Nearby Search (`GET /api/v1/discovery/nearby?lat=10.030&lng=105.771&radiusKm=2.5&q=banh+mi`)
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Nearby stores retrieved",
  "data": [
    {
      "id": "str_01J9Z4P8",
      "name": "Banh Trang Tron Co Ut",
      "storeType": "MOBILE",
      "distanceMeters": 145,
      "estimatedWalkMinutes": 2,
      "ratingAvg": 4.7,
      "isCurrentlyOpen": true
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  },
  "timestamp": "2026-12-01T12:41:00.000Z"
}
```

#### Example — `6.4` Store Directions (`GET /api/v1/map/directions?originLat=10.030&originLng=105.771&destStoreId=str_01J9Z4P8&mode=MOTORBIKE`)
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Directions calculated",
  "data": {
    "distanceMeters": 820,
    "durationSeconds": 180,
    "mode": "MOTORBIKE",
    "polyline": "u~a~@_~ecS...",
    "steps": [
      { "instruction": "Head northeast on 3/2 Street", "distanceMeters": 450, "durationSeconds": 95 },
      { "instruction": "Turn right onto Mau Than Street", "distanceMeters": 370, "durationSeconds": 85 }
    ]
  },
  "timestamp": "2026-12-01T12:42:00.000Z"
}
```

---

### Module 8: Review Management (`FE04` — WBS `8.1`–`8.8`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `8.1`, `8.3` | `GET` | `/stores/:storeId/reviews` | `PUBLIC` | View & filter reviews (`rating`, `hasPhotos`, `sortBy`) |
| `8.2` | `GET` | `/reviews/:reviewId` | `PUBLIC` | View single review details |
| `8.6` | `POST` | `/stores/:storeId/reviews` | `CUSTOMER` | Create a new review with rating & photos |
| `8.7` | `PATCH` | `/reviews/:reviewId` | `CUSTOMER` | Update own review |
| `8.8` | `DELETE` | `/reviews/:reviewId` | `CUSTOMER` | Delete own review |
| `8.4` | `POST` | `/reviews/:reviewId/replies` | `VENDOR` / `CUSTOMER+` | Reply to a review (store owner response / discussion) |
| `8.5` | `GET` | `/reviews/:reviewId/replies` | `PUBLIC` | View replies on a review |

#### Example — `8.6` Create Review (`POST /api/v1/stores/str_01J9Z4P8/reviews`)
**Request:**
```json
{
  "rating": 5,
  "comment": "Super flavorful sate sauce and very friendly vendor!",
  "photoUrls": ["https://cdn.fgo.vn/reviews/rev_1.jpg"]
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Review submitted",
  "data": {
    "id": "rev_01J9ZA11",
    "storeId": "str_01J9Z4P8",
    "userId": "usr_01J9X8K2M4",
    "rating": 5,
    "comment": "Super flavorful sate sauce and very friendly vendor!",
    "photoUrls": ["https://cdn.fgo.vn/reviews/rev_1.jpg"],
    "createdAt": "2026-12-01T12:45:00.000Z"
  },
  "timestamp": "2026-12-01T12:45:00.000Z"
}
```

---

### Module 9: Favorite Store Management (`FE04` — WBS `9.1`–`9.6`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `9.1` | `POST` | `/favorites` | `CUSTOMER+` | Bookmark a store with optional personal note/tag |
| `9.2`, `9.4`, `9.5` | `GET` | `/favorites` | `CUSTOMER+` | View, search (`?q=`), and filter (`storeType`, `tag`) favorite stores |
| `9.3` | `GET` | `/favorites/:favoriteId` | `CUSTOMER+` | View details of a saved favorite entry |
| `9.6` | `DELETE` | `/favorites/:storeId` | `CUSTOMER+` | Remove a store from favorites |

#### Example — `9.1` Add Favorite Store (`POST /api/v1/favorites`)
**Request:**
```json
{
  "storeId": "str_01J9Z4P8",
  "tag": "Late-Night Snacks",
  "note": "Try extra dried beef"
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Store added to favorites",
  "data": {
    "id": "fav_01J9ZB22",
    "storeId": "str_01J9Z4P8",
    "tag": "Late-Night Snacks",
    "note": "Try extra dried beef",
    "createdAt": "2026-12-01T12:46:00.000Z"
  },
  "timestamp": "2026-12-01T12:46:00.000Z"
}
```

---

### Module 10: Food Tour Management (`FE05` — WBS `10.1`–`10.8`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `10.1` | `POST` | `/food-tours` | `CUSTOMER+` | Create a new multi-stop food tour |
| `10.4` | `GET` | `/food-tours` | `CUSTOMER+` | List user's food tours |
| `10.5` | `GET` | `/food-tours/:tourId` | `CUSTOMER+` | View food tour details, stops, estimated cost & duration |
| `10.2` | `PATCH` | `/food-tours/:tourId` | `CUSTOMER+` | Update tour metadata or reorder stops |
| `10.3` | `DELETE` | `/food-tours/:tourId` | `CUSTOMER+` | Delete a food tour |
| `10.6` | `POST` | `/food-tours/:tourId/stops` | `CUSTOMER+` | Add a store stop to a tour |
| `10.7` | `DELETE` | `/food-tours/:tourId/stops/:stopId` | `CUSTOMER+` | Remove a stop from a tour |
| `10.8` | `POST` | `/food-tours/:tourId/share` | `CUSTOMER+` | Generate/toggle a shareable public link/code for the tour |
| `10.8` | `GET` | `/food-tours/shared/:shareCode` | `PUBLIC` | View a publicly shared food tour |

#### Example — `10.1` Create Food Tour (`POST /api/v1/food-tours`)
**Request:**
```json
{
  "title": "Can Tho Evening Street Food Crawl",
  "description": "3-hour local snack route around Ninh Kieu",
  "stops": [
    {
      "storeId": "str_01J9Z4P8",
      "order": 1,
      "plannedDurationMinutes": 30,
      "estimatedBudgetVnd": 30000,
      "note": "Starter snack"
    },
    {
      "storeId": "str_01J9Z999",
      "order": 2,
      "plannedDurationMinutes": 45,
      "estimatedBudgetVnd": 60000,
      "note": "Main dish: Banh Xeo"
    }
  ]
}
```
**Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Food tour created",
  "data": {
    "id": "tur_01J9ZC33",
    "title": "Can Tho Evening Street Food Crawl",
    "totalStops": 2,
    "estimatedTotalBudgetVnd": 90000,
    "estimatedTotalDurationMinutes": 87,
    "shareCode": null,
    "stops": [
      {
        "id": "stp_01",
        "order": 1,
        "storeId": "str_01J9Z4P8",
        "storeName": "Banh Trang Tron Co Ut",
        "estimatedBudgetVnd": 30000
      },
      {
        "id": "stp_02",
        "order": 2,
        "storeId": "str_01J9Z999",
        "storeName": "Banh Xeo Mien Tay",
        "estimatedBudgetVnd": 60000
      }
    ]
  },
  "timestamp": "2026-12-01T12:50:00.000Z"
}
```

---

### Module 11: AI Features (`FE05` — WBS `11.1`–`11.8`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `11.1` | `POST` | `/ai/recommendations/stores` | `CUSTOMER+` | AI-recommended stores based on location, time & preferences |
| `11.2` | `POST` | `/ai/recommendations/foods` | `CUSTOMER+` | AI-recommended dishes tailored to tastes/budget |
| `11.3` | `POST` | `/ai/recommendations/tours` | `CUSTOMER+` | AI-recommended existing or curated food tours |
| `11.4` | `POST` | `/ai/tours/generate` | `CUSTOMER+` | Generate & route-optimize a custom multi-stop food tour plan |
| `11.5` | `POST` | `/ai/tours/estimate-cost` | `CUSTOMER+` | Estimate total meal & transport cost for a list of stops |
| `11.6` | `POST` | `/ai/tours/estimate-travel-time` | `CUSTOMER+` | Estimate total travel & dining time for a route |
| `11.7` | `POST` | `/ai/chat` | `CUSTOMER+` | Send message to conversational AI culinary assistant |
| `11.8` | `GET` | `/ai/chat/sessions` | `CUSTOMER+` | List past AI chat sessions |
| `11.8` | `GET` | `/ai/chat/sessions/:sessionId/messages` | `CUSTOMER+` | View message history of a chat session |

#### Example — `11.4` AI Generate Tour Plan (`POST /api/v1/ai/tours/generate`)
**Request:**
```json
{
  "startLocation": { "lat": 10.0341, "lng": 105.7875 },
  "availableMinutes": 150,
  "budgetVnd": 200000,
  "transportMode": "MOTORBIKE",
  "preferences": ["Street Food", "Local Specialties", "Dessert"],
  "includeMobileVendors": true
}
```
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "AI tour plan generated",
  "data": {
    "suggestedTitle": "Ninh Kieu Evening Local Bites",
    "estimatedTotalBudgetVnd": 165000,
    "estimatedTotalMinutes": 135,
    "totalDistanceMeters": 3400,
    "optimizedStops": [
      {
        "order": 1,
        "storeId": "str_01J9Z4P8",
        "storeName": "Banh Trang Tron Co Ut",
        "storeType": "MOBILE",
        "recommendedDish": "Banh Trang Tron Dac Biet",
        "estimatedCostVnd": 25000,
        "reason": "Open right now along your starting street and matches Street Food preference."
      },
      {
        "order": 2,
        "storeId": "str_01J9Z999",
        "storeName": "Banh Xeo Mien Tay",
        "storeType": "FIXED",
        "recommendedDish": "Banh Xeo Tom Thit",
        "estimatedCostVnd": 95000,
        "reason": "Iconic local specialty within 1.2 km."
      },
      {
        "order": 3,
        "storeId": "str_01J9Z777",
        "storeName": "Che Buoi Ninh Kieu",
        "storeType": "MOBILE",
        "recommendedDish": "Che Buoi",
        "estimatedCostVnd": 45000,
        "reason": "Light dessert near Ninh Kieu Wharf to end the route."
      }
    ]
  },
  "timestamp": "2026-12-01T12:52:00.000Z"
}
```

#### Example — `11.7` Chat With AI (`POST /api/v1/ai/chat`)
**Request:**
```json
{
  "sessionId": null,
  "message": "Where can I find hot street snacks near Ninh Kieu under 50k VND right now?",
  "userLocation": { "lat": 10.0341, "lng": 105.7875 }
}
```
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "AI response generated",
  "data": {
    "sessionId": "cht_01J9ZD44",
    "reply": "Near Ninh Kieu right now, I recommend checking out Banh Trang Tron Co Ut (around 25,000 VND, mobile cart currently open 450m away)...",
    "referencedStores": [
      {
        "id": "str_01J9Z4P8",
        "name": "Banh Trang Tron Co Ut",
        "storeType": "MOBILE",
        "distanceMeters": 450
      }
    ]
  },
  "timestamp": "2026-12-01T12:53:00.000Z"
}
```

---

### Modules 12, 13 & 14: System Administration & Moderation (`FE06` — WBS `12.1`–`14.2`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `12.1` | `GET` | `/admin/users` | `ADMIN` | List & filter platform users (`role`, `status`, `q`) |
| `12.2` | `PATCH` | `/admin/users/:userId/lock` | `ADMIN` | Lock a user account with reason |
| `12.2`, `12.3` | `PATCH` | `/admin/users/:userId/unlock` | `ADMIN` | Unlock a locked user account |
| `13.1` | `GET` | `/admin/stores` | `ADMIN` | List all stores including hidden/inactive ones |
| `13.2` | `PATCH` | `/admin/stores/:storeId/hide` | `ADMIN` | Hide a store from public map/discovery |
| `13.3` | `PATCH` | `/admin/stores/:storeId/unhide` | `ADMIN` | Restore visibility of a hidden store |
| `14.1` | `GET` | `/admin/reviews/moderation` | `ADMIN` | List flagged or pending reviews for moderation |
| `14.2` | `DELETE` | `/admin/reviews/:reviewId` | `ADMIN` | Delete an inappropriate review |

#### Example — `12.2` Lock User (`PATCH /api/v1/admin/users/usr_01J9X8K2M4/lock`)
**Request:**
```json
{
  "reason": "Repeated spam reviews violating community guidelines"
}
```
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "User account locked",
  "data": {
    "userId": "usr_01J9X8K2M4",
    "status": "LOCKED",
    "lockedAt": "2026-12-01T12:55:00.000Z"
  },
  "timestamp": "2026-12-01T12:55:00.000Z"
}
```

---

### Module 15: Statistics & Dashboard (`FE07` — WBS `15.1`–`15.11`)

| WBS | Method | Endpoint | Access | Description |
| :---: | :--- | :--- | :--- | :--- |
| `15.1` | `GET` | `/stats/me` | `CUSTOMER+` | Personal activity summary (reviews, tours, favorites) |
| `15.2` | `GET` | `/stats/me/favorites` | `CUSTOMER+` | Breakdown of favorite stores by category/type |
| `15.3` | `GET` | `/stats/me/food-tours` | `CUSTOMER+` | Food tour history & spending/distance stats |
| `15.4` | `GET` | `/stats/vendors/stores/:storeId` | `VENDOR` | Overall store performance summary |
| `15.5` | `GET` | `/stats/vendors/stores/:storeId/ratings` | `VENDOR` | Rating distribution (1–5 stars) & trends |
| `15.6` | `GET` | `/stats/vendors/stores/:storeId/visits` | `VENDOR` | Store view / direction click counts over time |
| `15.7` | `GET` | `/stats/vendors/stores/:storeId/popular-foods` | `VENDOR` | Most viewed/recommended menu items |
| `15.8` | `GET` | `/stats/admin/dashboard` | `ADMIN` | System-wide KPI overview |
| `15.9` | `GET` | `/stats/admin/users` | `ADMIN` | User growth & active user statistics |
| `15.10` | `GET` | `/stats/admin/vendors` | `ADMIN` | Vendor & store statistics (fixed vs. mobile) |
| `15.11` | `GET` | `/stats/admin/reviews` | `ADMIN` | Review volume, ratings & moderation statistics |

#### Example — `15.8` Admin System Dashboard (`GET /api/v1/stats/admin/dashboard?period=30d`)
**Response (`200 OK`):**
```json
{
  "success": true,
  "message": "System dashboard retrieved",
  "data": {
    "period": "30d",
    "totalUsers": 1420,
    "activeVendors": 185,
    "stores": {
      "total": 210,
      "fixed": 132,
      "mobile": 78
    },
    "totalFoodToursCreated": 490,
    "totalReviews": 3210,
    "pendingVendorUpgrades": 6,
    "flaggedReviews": 4
  },
  "timestamp": "2026-12-01T13:00:00.000Z"
}
```

---

## 3. Real-Time WebSocket Events (`/ws`)

Used primarily for **real-time GPS tracking of mobile food vendors** (`FE03` / `LI-4`), keeping customer maps synchronized without polling.

### Connection Handshake
```json
{
  "auth": {
    "token": "Bearer <accessToken>"
  }
}
```

### Events

| Direction | Event Name | Who | Purpose |
| :--- | :--- | :--- | :--- |
| `Client -> Server` | `map:subscribe` | `PUBLIC` / `CUSTOMER` | Subscribe to live updates inside a map viewport bounding box |
| `Client -> Server` | `vendor:location:update` | `VENDOR` | Stream mobile vendor's current GPS coordinates & open status |
| `Server -> Client` | `store:location:changed` | Subscribers | Broadcast updated coordinates of a moving mobile store |
| `Server -> Client` | `store:status:changed` | Subscribers | Broadcast when a vendor opens/closes (`isCurrentlyOpen`) |

#### Example — Mobile Vendor Pushes GPS (`vendor:location:update`)
```json
{
  "storeId": "str_01J9Z4P8",
  "lat": 10.030450,
  "lng": 105.771200,
  "heading": 45,
  "isCurrentlyOpen": true,
  "sentAt": "2026-12-01T13:02:15.000Z"
}
```

#### Example — Map Clients Receive Live Update (`store:location:changed`)
```json
{
  "storeId": "str_01J9Z4P8",
  "storeType": "MOBILE",
  "lat": 10.030450,
  "lng": 105.771200,
  "isCurrentlyOpen": true,
  "updatedAt": "2026-12-01T13:02:15.210Z"
}
```
