# Map Testing Guide

## 🔍 Issue Found and Fixed

The map was hidden because `.trip-map-section` had `display: none` in CSS. This has been fixed.

## ✅ How to Test the Map

### Step 1: Open the Application
1. Open your browser
2. Navigate to: `http://localhost:8001` (or `http://localhost:8000` if that's running)
3. Or simply open `index.html` directly in your browser

### Step 2: Generate an Itinerary
1. Enter a destination: **"Kyoto, Japan"** or **"Tokyo, Japan"**
2. Set Days: **3**
3. Set Travelers: **2**
4. Click **"Generate My Itinerary"**
5. Wait 2-3 seconds for the itinerary to load

### Step 3: Check Map Visibility

**Expected Results:**
- ✅ A **map pane** should appear on the **right side** of the screen
- ✅ The map should show a **real map** (OpenStreetMap tiles)
- ✅ You should see **red markers (pins)** on the map
- ✅ A **red route line** should connect the pins

### Step 4: Test Map Features

#### A. Map Pane Visibility
- [ ] Map pane is visible on the right side
- [ ] Map shows real street map (not blank/gray)
- [ ] Map has zoom controls (+/- buttons)

#### B. Pins and Routes
- [ ] Red markers appear on the map for each activity
- [ ] Click a pin → popup shows activity name and address
- [ ] Red line connects all pins in sequence

#### C. Day Selection
- [ ] Dropdown shows "Day 1", "Day 2", etc.
- [ ] Selecting different days updates the map
- [ ] Only pins for selected day are shown

#### D. Route List Below Map
- [ ] Scroll down in map pane
- [ ] See route list showing:
  - Transportation mode (🚶 Walk, 🚇 Metro, 🚌 Bus, 🚗 Car)
  - Travel time (e.g., "15 min")
  - Distance (e.g., "2.5 km")
  - "From → To" locations

#### E. Collapse/Show Functionality
- [ ] Click "Hide" button → map pane slides out
- [ ] "🗺️ Show Map" button appears
- [ ] Click "🗺️ Show Map" → map pane slides back in

## 🐛 Troubleshooting

### If Map Still Doesn't Show:

#### 1. Check Browser Console
- Press **F12** (or right-click → Inspect)
- Go to **Console** tab
- Look for any **red error messages**
- Common errors:
  - `L is not defined` → Leaflet library not loaded
  - `Cannot read property 'map'` → Map element not found
  - `tripMap is null` → Map container missing

#### 2. Check Network Tab
- In Developer Tools, go to **Network** tab
- Refresh the page
- Look for:
  - `leaflet.js` → Should load successfully (status 200)
  - `leaflet.css` → Should load successfully
  - Map tiles (`tile.openstreetmap.org`) → Should load

#### 3. Verify HTML Elements
Open browser console and run:
```javascript
// Check if map container exists
document.getElementById('tripMap')

// Check if map pane exists
document.getElementById('mapPane')

// Check if Leaflet is loaded
typeof L
```

Expected results:
- `tripMap` → Should return the div element
- `mapPane` → Should return the div element  
- `typeof L` → Should return "object" (not "undefined")

#### 4. Check CSS Visibility
In browser console, run:
```javascript
// Check if map pane is visible
const pane = document.getElementById('mapPane');
console.log('Display:', window.getComputedStyle(pane).display);
console.log('Visibility:', window.getComputedStyle(pane).visibility);
console.log('Transform:', window.getComputedStyle(pane).transform);
console.log('Has collapsed class:', pane.classList.contains('collapsed'));
```

Expected:
- Display: `flex`
- Visibility: `visible`
- Transform: `none` (or `matrix(...)`)
- Has collapsed class: `false`

#### 5. Manual Map Initialization Test
In browser console, run:
```javascript
// Try to initialize map manually
const mapEl = document.getElementById('tripMap');
if (mapEl && typeof L !== 'undefined') {
    const testMap = L.map(mapEl);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(testMap);
    testMap.setView([35.0116, 135.7681], 13); // Kyoto coordinates
    console.log('Map initialized manually - you should see it now!');
} else {
    console.error('Map element or Leaflet not available');
}
```

## 📋 Quick Test Checklist

After generating an itinerary, verify:

- [ ] **Map pane appears** on right side (fixed position)
- [ ] **Map shows real tiles** (not blank/gray)
- [ ] **Pins are visible** (red markers)
- [ ] **Route line connects pins** (red line)
- [ ] **Click pin shows popup** (name + address)
- [ ] **Day dropdown works** (changes map view)
- [ ] **Routes list shows** (below map)
- [ ] **Hide button works** (collapses map)
- [ ] **Show button appears** (when collapsed)
- [ ] **Show button works** (restores map)

## 🔧 Common Fixes

### Fix 1: Clear Browser Cache
- Press **Ctrl+Shift+R** (Windows/Linux) or **Cmd+Shift+R** (Mac)
- This forces a hard refresh

### Fix 2: Check Internet Connection
- Map tiles load from OpenStreetMap
- Need internet connection for map to work

### Fix 3: Verify Leaflet Library
- Check `index.html` line ~482-483
- Should have:
  ```html
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  ```

### Fix 4: Check Map Container Size
- Map container should have height: `340px`
- If height is 0, map won't render

## 📞 Still Not Working?

If map still doesn't show after all checks:

1. **Share browser console errors** (screenshot or copy text)
2. **Share browser name and version** (Chrome, Firefox, Safari, etc.)
3. **Check if you're using HTTPS** (some browsers block mixed content)
4. **Try a different browser** to rule out browser-specific issues

## ✅ Expected Visual Result

When working correctly, you should see:

```
┌─────────────────────────────────────────────────────────────┐
│  [Itinerary Content - Left Side]    │  [Map Pane - Right] │
│                                     │  ┌─────────────────┐ │
│  Day 1 Activities...                │  │ 🗺️ Trip Map     │ │
│  - Activity 1                       │  │ [Hide]          │ │
│  - Activity 2                       │  ├─────────────────┤ │
│                                     │  │ [Day Selector]  │ │
│                                     │  ├─────────────────┤ │
│                                     │  │ [Real Map with] │ │
│                                     │  │ [Pins & Routes] │ │
│                                     │  ├─────────────────┤ │
│                                     │  │ Route List:     │ │
│                                     │  │ 🚶 A → B (15min)│ │
│                                     │  │ 🚇 B → C (20min)│ │
│                                     │  └─────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

The map should be **fixed on the right side** and stay visible when scrolling the itinerary content.


