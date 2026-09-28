# AstraView an Overview

Dhruva Space's AstraView is a Space-based Imagery Services solution developed to meet the needs of organisations based on three paradigms: resolution, revisit, and cost. AstraView offers seamless access to a vast array of satellite imagery, providing a cost-effective, high-resolution, and quick-turnaround solution for any end user.

![Mail_Invite](https://github.com/mounika0806/sample_api_documentation/blob/main/Mail_Invite.png)



<img width="661" height="430" alt="Password_creation" src="https://github.com/user-attachments/assets/878cb599-fdf2-44b5-9bae-ca5d4e80720c" />


# Getting Started

Welcome to the platform! Follow this simple 3-step guide to activate your account and log in for the first time.

---

### Step 1: Accept Your Email Invitation
Before logging in, you must verify your access via email.

1. Open your regular email inbox.
2. Look for an email with the subject line **"Invitation to join the platform"**.
3. Open the email and click the **Activation Link** inside.

> **Can't find the email?** Check your **Spam** or **Promotions** folder if it does not appear in your main inbox within a few minutes.

<img width="661" height="430" alt="Mail_Invite" src="https://github.com/user-attachments/assets/14909ee7-c010-4068-97e9-49977a123eaf" />

---

### Step 2: Create Your Password
Once you click the link, you will be automatically redirected to our secure password creation page.

1. Type a strong, unique password into the **New Password** field.
2. Re-enter the exact same password into the **Confirm Password** field.
3. Click the **Activate Account** button.

*Tip: Choose a password that includes a mix of letters, numbers, and symbols to keep your account safe.*

<img width="661" height="430" alt="Password_Creation" src="https://github.com/user-attachments/assets/20ed151e-9721-4a6b-a9be-a1efbe165de6" />

---

### Step 3: Log In to Your Account
Now that your account is active, you can access the platform at any time.

1. Go directly to the main **[Login Page](https://dev.astraview.in/)**.
2. Enter your registered **Email Address**.
3. Enter your newly created **Password**.
4. Click the **Sign In** button to access your dashboard.

---
# Satellite Imagery Services

Our platform offers three primary ways to acquire satellite imagery: **Archive Search**, **Tasking**, and **Feasibility Analysis**. Use this guide to understand how each service works and when to use them.

---

## Archive Search
Archive Search helps you find existing, historical satellite imagery from our comprehensive vendor collections.

### When to use Archive
* **Past Data:** Use this to quickly locate and view images that have already been captured over your Area of Interest (AOI).
* **Cost-Effective:** Ideal when you do not need real-time, live images and want to utilize existing historical records.

---

## Tasking the Satellite
Tasking is the process of requesting a satellite to capture **brand-new imagery** of a specific location at a future date. Unlike Archive Search, tasking schedules a fresh, upcoming acquisition.

### When to use Tasking
* **No Recent Data:** No recent archive imagery currently exists for your target area.
* **Future Window:** You need fresh imagery captured within a specific, upcoming timeframe.
* **Custom Specs:** You require specific spectral bands, custom resolutions, or exact capture angles.
* **Weather Constraints:** You need Radar imagery that penetrates through clouds (such as SAR imagery via Capella Space).

---

##  Feasibility Analysis
A Feasibility Analysis lets you check whether a specific satellite vendor can successfully image your location within your requested time window **before** you place a paid tasking order. 

> **Important:** Running a feasibility analysis prevents you from accidentally placing orders for areas or times that a vendor cannot physically serve.

### When to use Feasibility
* **High-Priority Orders:** Always run this before placing a high-priority or high-cost tasking order.
* **Challenging Environments:** Essential when imaging difficult locations (like polar regions) or tight, narrow time windows.
* **Angle Verification:** Use this to verify if a SAR vendor can cover your exact Area of Interest (AOI) at your required capture angle.

# Dashboard & Interface Guide

Learn how to navigate the platform dashboard, use the powerful search tools, and define your Area of Interest (AOI) on the map.

---

## Dashboard Overview

The top navigation bar provides quick access to your account utilities:
* **Order:** Track your current and past imagery purchases.
* **Gallery:** View and browse your downloaded satellite assets.
* **Cart:** Review items before finalizing your purchase.
* **Support Tickets:** Get technical assistance or report an issue.
* **Saved Areas:** Access your library of stored geographical boundaries.
* **Monitoring:** Track ongoing imaging schedules over your target sites.
* **Logout:** Securely exit your session.

---

## How to Perform a Search

Follow these four steps to locate your target satellite imagery:

### Step 1: Define Where to Search
Choose how you want to pinpoint your location:
* **Target:** Select this option to type a city, region, or landmark name directly into the search bar.
* **Lon Lat:** Select this option to enter precise latitude and longitude coordinates.

### Step 2: Select When to Search
Filter your timeframe based on your data needs:
* **Archive:** Search for pre-existing, historical imagery.
* **Tasking:** Request a brand-new satellite capture window.
* **Custom:** Specify a custom historical date range.

### Step 3: Choose Who Provides the Data
1. Click the **Provider** dropdown menu.
2. Select your preferred satellite image vendor from the list.

### Step 4: Configure How to View
* **2D / 3D Toggle:** Switch your map perspective between flat 2D and topographical 3D view.
* **Basemap Style:** Switch your structural background layout between **Aerial** (satellite terrain view) or **Road** (street map view).

---

## Map Drawing Tools

Use the mapping tools to manually mark out your Area of Interest (AOI) or Point of Interest (POI).

### Draw a Polygon (Custom Shape)
1. Click the **Draw Polygon** icon.
2. Click on the map to place your first corner point.
3. Click additional points across the map to outline your custom shape.
4. **Double-click** your final point to close and complete the polygon.

### Draw a Rectangle
1. Click the **Draw Rectangle** icon.
2. Click and hold your left mouse button on the map to set your starting corner.
3. Drag the cursor diagonally to size your box.
4. **Release the mouse button** to complete the shape.

### Saving an Area
* Simply **Right-click** on your drawn AOI/POI on the map to save it directly to your **Saved Areas** library.

---

## Uploading Area Files

If you already have geographical boundary files prepared, you can upload them directly into the platform instead of drawing them.

### Step 1: Select Your Upload Option
Click the **Upload file** button on the screen and choose your method based on your volume requirements:

| Upload Type | Max Capacity | Supported Provider & Service |
| :--- | :--- | :--- |
| **Normal Upload** | Up to 10 areas | Any satellite provider (Archive & Tasking) |
| **Bulk Upload** | Up to 150 areas | **Vantor** provider only (**Tasking** service only) |

### Step 2: Prepare Your File
Ensure your local spatial data matches one of these three accepted file formats:
* `.kml`
* `.kmz`
* `.zip` *(**For Shapefiles:** You must compress your `.shp`, `.shx`, and `.dbf` files together into a single `.zip` folder before uploading).*

### Step 3: Choose and Submit
1. Browse your computer and select your prepared file.
2. Confirm the upload to render the boundaries onto your dashboard map.

[admin@dhruvaspace.com](mailto:admin@dhruvaspace.com)

