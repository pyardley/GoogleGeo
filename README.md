# GoogleGeo — Google Maps API Postman Collection

A [Postman](https://www.postman.com/) collection for testing the **Google Maps Platform** APIs, covering Geocoding, Places (New), and Routes.

---

## Collection Overview

The collection is organised into three folders and uses a single collection-level variable for authentication:

| Variable     | Default Value         | Description                       |
| ------------ | --------------------- | --------------------------------- |
| `{{APIKey}}` | `YOUR GOOGLE API KEY` | Your Google Maps Platform API key |

---

## API Endpoints

### 1. Geocoding

| Request       | Method | URL                                                 |
| ------------- | ------ | --------------------------------------------------- |
| **GeoCoding** | `GET`  | `https://maps.googleapis.com/maps/api/geocode/json` |

Converts a human-readable address into geographic coordinates (latitude / longitude).

**Query Parameters**

| Parameter | Example Value                                  |
| --------- | ---------------------------------------------- |
| `address` | `1600+Amphitheatre+Parkway,+Mountain+View,+CA` |
| `key`     | `{{APIKey}}`                                   |

**Example request URL**

```
https://maps.googleapis.com/maps/api/geocode/json?address=1600+Amphitheatre+Parkway,+Mountain+View,+CA&key={{APIKey}}
```

---

### 2. Places (New API)

Both Places requests authenticate via request headers rather than query parameters.

**Common Headers**

| Header             | Value                                |
| ------------------ | ------------------------------------ |
| `X-Goog-API-Key`   | `{{APIKey}}`                         |
| `X-Goog-FieldMask` | `places.location,places.displayName` |

#### 2a. SearchNearby

| Request          | Method | URL                                                    |
| ---------------- | ------ | ------------------------------------------------------ |
| **SearchNearby** | `POST` | `https://places.googleapis.com/v1/places:searchNearby` |

Searches for places within a circular area defined by a centre point and radius.

**Request Body (JSON)**

```json
{
  "locationRestriction": {
    "circle": {
      "center": {
        "latitude": 51.5074,
        "longitude": -0.1278
      },
      "radius": 25000.0
    }
  },
  "maxResultCount": 20
}
```

#### 2b. SearchText

| Request        | Method | URL                                                  |
| -------------- | ------ | ---------------------------------------------------- |
| **SearchText** | `POST` | `https://places.googleapis.com/v1/places:searchText` |

Searches for places matching a free-text query (e.g. a postcode or place name).

**Request Body (JSON)**

```json
{
  "textQuery": "MK5 6HX",
  "maxResultCount": 1
}
```

---

### 3. Routes

Both Routes requests authenticate via request headers and return the route duration.

**Common Headers**

| Header             | Value             |
| ------------------ | ----------------- |
| `X-Goog-Api-Key`   | `{{APIKey}}`      |
| `X-Goog-FieldMask` | `routes.duration` |

#### 3a. DriveTime

| Request       | Method | URL                                                         |
| ------------- | ------ | ----------------------------------------------------------- |
| **DriveTime** | `POST` | `https://routes.googleapis.com/directions/v2:computeRoutes` |

Computes driving duration between two coordinates.

**Request Body (JSON)**

```json
{
  "origin": {
    "location": {
      "latLng": { "latitude": 52.025, "longitude": -0.7584 }
    }
  },
  "destination": {
    "location": {
      "latLng": { "latitude": 51.5155, "longitude": -0.1419 }
    }
  },
  "travelMode": "DRIVE"
}
```

#### 3b. PublicTransportTime

| Request                 | Method | URL                                                         |
| ----------------------- | ------ | ----------------------------------------------------------- |
| **PublicTransportTime** | `POST` | `https://routes.googleapis.com/directions/v2:computeRoutes` |

Computes public-transport (transit) duration between two coordinates.

**Request Body (JSON)**

```json
{
  "origin": {
    "location": {
      "latLng": { "latitude": 52.025, "longitude": -0.7584 }
    }
  },
  "destination": {
    "location": {
      "latLng": { "latitude": 51.5155, "longitude": -0.1419 }
    }
  },
  "travelMode": "TRANSIT"
}
```

---

## Costing

Google Maps Platform operates on a **Pay-As-You-Go** model with a **$200 recurring monthly credit** that automatically offsets your costs. As long as your total usage across _all_ Maps APIs stays under that $200 value, you won't be charged.

### Geocoding API Pricing

| Detail                  | Value                               |
| ----------------------- | ----------------------------------- |
| Cost per 1,000 requests | **$5.00**                           |
| Cost per single request | **$0.005**                          |
| Monthly free credit     | **$200.00**                         |
| Free requests per month | **$200 ÷ $0.005 = 40,000 requests** |

> **Once you exceed 40,000 requests in a single month you will be billed at $0.005 per additional request.**

### Quick Cost Examples

| Monthly Requests | Cost                              |
| ---------------- | --------------------------------- |
| 10,000           | $0 (covered by free credit)       |
| 40,000           | $0 (exactly uses the $200 credit) |
| 50,000           | $50 (10,000 extra × $0.005)       |
| 100,000          | $300 (60,000 extra × $0.005)      |

> **Note:** The $200 credit is shared across _all_ Google Maps Platform APIs (Places, Routes, Geocoding, etc.). If you use multiple APIs the free allowance is split between them.

---

## Getting Your API Key

### Prerequisites

- A Google account
- A Google Cloud project with billing enabled

### Step 1 — Open the Credentials Page

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Click the **Navigation Menu** (☰ — the three horizontal lines in the top-left corner).
3. Hover over **APIs & Services** and select **Credentials**.

### Step 2 — Create the API Key

1. At the top of the Credentials page, click **+ CREATE CREDENTIALS**.
2. Select **API key** from the dropdown menu.
3. A dialog box will appear with your new key (e.g. `AIzaSy...`). **Copy this key**, but don't close the window yet.

### Step 3 — Restrict Your Key (Crucial)

> Leaving a key "unrestricted" is like leaving your credit card on a sidewalk. If someone finds the key in your code, they can use your $200 credit.

Click **Edit Settings** (or the pencil icon) on your new key to set these two restrictions:

#### A. Application Restrictions

This tells Google **who** is allowed to use the key.

| Use Case                 | Restriction Type   | Value                                              |
| ------------------------ | ------------------ | -------------------------------------------------- |
| Postman / Server testing | **IP addresses**   | Your computer's public IP (Google "what is my IP") |
| Website                  | **HTTP referrers** | Your domain, e.g. `https://yourwebsite.com/*`      |

#### B. API Restrictions

This tells Google **what** the key can do.

1. Select **Restrict key**.
2. In the dropdown, check the boxes for only the APIs you need:
   - **Geocoding API**
   - **Places API (New)**
   - **Routes API**
3. Click **Save**.

### Step 4 — Enable the Required APIs

Make sure each API is enabled in your project:

1. Navigate to **APIs & Services → Library**.
2. Search for and enable:
   - Geocoding API
   - Places API (New)
   - Routes API

### Step 5 — Configure the Collection in Postman

1. Import [`GoogleGeo.postman_collection.json`](GoogleGeo.postman_collection.json) into Postman.
2. Open the collection's **Variables** tab.
3. Replace the `APIKey` value (`YOUR GOOGLE API KEY`) with the key you copied in Step 2.
4. **Save** the collection.

### Step 6 — Verify

Send the **GeoCoding** request. Your final URL should look like:

```
https://maps.googleapis.com/maps/api/geocode/json?address=Paris&key=AIzaSyYourActualKeyHere
```

A successful response will return a JSON object containing `status: "OK"` and the geocoded results.

---

## Setting Quotas

Setting quotas for the **Places API (New)** and **Directions API** follows the same logic as the Geocoding API, but with one key difference: these APIs often have multiple "sub-quotas" because they perform different types of tasks (like searching vs. getting details).

### 1. Set Quotas for Places API (New)

The "New" version of the Places API is granular. You should limit the specific types of requests you plan to use.

1. In the Google Cloud Console, navigate to **APIs & Services → Quotas**.
2. Click the **"All Google Maps Platform APIs"** dropdown at the top.
3. Select **Places API (New)**.
4. You will see several rows. Find and edit the following (click the **Pencil icon** on the right):
   - **`SearchNearbyRequest` per day** — Set to `500` (useful for "find gas stations near me").
   - **`SearchTextRequest` per day** — Set to `500` (useful for "find pizza in London").
   - **`GetPlaceRequest` per day** — Set to `500` (useful for getting a specific shop's phone number/hours).
5. Click **Save** for each.

### 2. Set Quotas for Directions API

The Directions API is simpler and usually only has one main daily bucket.

1. Click the API dropdown at the top again.
2. Select **Directions API**.
3. Find the row labelled **"Requests per day"**.
4. Click the **Pencil icon**.
5. Set the value to `1000`.
   > **Tip:** Directions are billed at $5.00 per 1,000. A 1k daily limit puts you at 30k requests/month ($150), leaving you $50 of your free credit for other things.
6. Click **Save**.

### 3. Recommended Daily Limits

To stay comfortably under the **$200/month free credit** while using all three APIs:

| API              | Recommended Daily Limit | Estimated Monthly Cost |
| ---------------- | ----------------------- | ---------------------- |
| **Geocoding**    | 1,000                   | $150.00                |
| **Directions**   | 200                     | $30.00                 |
| **Places (New)** | 100                     | ~$17.00\*              |
| **Total**        |                         | **$197.00 (Safe!)**    |

> \*Places (New) pricing varies by Field Mask (the data you request), so 100/day is a very safe starting point.

### Verifying Your Quotas

Once quotas are set, click the **Metrics** tab (just above "Quotas" on the left sidebar). This shows a graph of your actual usage. If you see your requests hitting a flat line at the top of the graph, your quota is working correctly.

---

## License

This collection is provided as-is for educational and testing purposes.
