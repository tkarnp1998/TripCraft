# TripCraft Verification Checklist

## 🚀 How to Run the Application

1. **Start the server** (if not already running):
   ```bash
   cd TripCraft
   python3 -m http.server 8000
   ```

2. **Open in browser**:
   - Navigate to: `http://localhost:8000`
   - Or open `index.html` directly in your browser

---

## ✅ Verification Steps

### 1. Map Section - Real Map with Pins and Routes

**Test Steps:**
1. Enter a destination (e.g., "Kyoto, Japan" or "Tokyo, Japan")
2. Fill in trip details (days, travelers, etc.)
3. Click "Generate My Itinerary"
4. Wait for itinerary to load

**Expected Results:**
- ✅ A **real map** (OpenStreetMap) appears in a **fixed panel on the right side** of the window
- ✅ Map shows **destination pins** (red markers) for each activity/restaurant
- ✅ A **route line** (red/pink colored) connects the pins in sequence
- ✅ Map is **interactive** - you can zoom, pan, and click on pins

**Verify:**
- [ ] Map loads with real street map tiles (not just an illustration)
- [ ] Pins are visible on the map
- [ ] Route line connects all pins in order
- [ ] Map is positioned on the right side of the screen

---

### 2. Collapsible Map Pane

**Test Steps:**
1. After itinerary is generated, look at the map pane on the right
2. Click the "Hide" button at the top of the map pane

**Expected Results:**
- ✅ Map pane **slides out** to the right (collapses)
- ✅ Button text changes to "Show"
- ✅ Clicking "Show" brings the map pane back

**Verify:**
- [ ] Map pane collapses smoothly
- [ ] Map pane expands smoothly when shown again
- [ ] Button text updates correctly

---

### 3. Day Selection for Map

**Test Steps:**
1. In the map pane, find the "Day view" dropdown
2. Select different days from the dropdown
3. Also try clicking the day tabs below (Day 1, Day 2, etc.)

**Expected Results:**
- ✅ Map **updates** to show only pins/routes for the selected day
- ✅ Route list below map updates for that day
- ✅ Day selection syncs between dropdown and day tabs

**Verify:**
- [ ] Selecting Day 1 shows only Day 1 activities
- [ ] Selecting Day 2 shows only Day 2 activities
- [ ] Map updates when switching days
- [ ] Day tabs and map dropdown stay in sync

---

### 4. Destination Pin Click - Show Name and Address

**Test Steps:**
1. Click on any **pin/marker** on the map

**Expected Results:**
- ✅ A **popup appears** showing:
  - Activity/restaurant **name** (bold)
  - **Address** below the name

**Verify:**
- [ ] Clicking a pin shows a popup
- [ ] Popup displays the destination name
- [ ] Popup displays the address

---

### 5. Suggested Routes Below Map

**Test Steps:**
1. Scroll down in the map pane to see the routes section
2. Look at the route list below the map

**Expected Results:**
- ✅ Routes are displayed in a **list below the map**
- ✅ Each route shows:
  - **Transportation mode icon** (🚶 Walk, 🚇 Metro, 🚌 Bus, 🚗 Car)
  - **From → To** locations
  - **Transportation mode** (Walk/Metro/Bus/Car)
  - **Travel time** in minutes
  - **Distance** in kilometers

**Verify:**
- [ ] Routes appear below the map
- [ ] Each route shows: "Location A → Location B"
- [ ] Transportation mode is displayed (Walk, Metro, Bus, or Car)
- [ ] Travel time is shown (e.g., "15 min")
- [ ] Distance is shown (e.g., "2.5 km")
- [ ] Icons match the transportation mode

---

### 6. Cost Estimation in Itinerary

**Test Steps:**
1. Scroll to the itinerary section (below the map)
2. Look at any activity or restaurant card

**Expected Results:**
- ✅ Each activity/restaurant card shows:
  - **"Est. $XX"** or cost estimate
  - Cost appears in the activity meta row

**Verify:**
- [ ] Cost is displayed for activities (e.g., "Est. $15")
- [ ] Cost is displayed for restaurants (e.g., "Est. $35")
- [ ] Free activities show "Est. $0" or similar

---

### 7. Reservation Status in Itinerary

**Test Steps:**
1. Look at activity/restaurant cards in the itinerary
2. Check the reservation status

**Expected Results:**
- ✅ Each card shows either:
  - **"Required reservation"** (if booking needed)
  - **"Walk-in only"** (if no reservation needed)
- ✅ Status appears in the activity meta row

**Verify:**
- [ ] "Required reservation" appears for activities that need booking
- [ ] "Walk-in only" appears for activities that don't need booking
- [ ] Status is clearly visible on each card

---

### 8. Booking Links for Reservations

**Test Steps:**
1. Find an activity/restaurant that shows "Required reservation"
2. Look for a "Book" link

**Expected Results:**
- ✅ A **"Book" link** appears next to "Required reservation"
- ✅ Clicking the link **opens a new tab** with the booking website
- ✅ Link only appears when reservation is required

**Verify:**
- [ ] "Book" link appears for activities requiring reservation
- [ ] "Book" link does NOT appear for "Walk-in only" activities
- [ ] Clicking "Book" opens booking website in new tab
- [ ] Link is styled differently (usually blue/underlined)

---

### 9. Special Events - Add to Itinerary

**Test Steps:**
1. Look for the "Special Events During Your Trip" banner (yellow/golden section)
2. Click the "✨ Include in Plan" button on an event

**Expected Results:**
- ✅ Button text changes to **"✓ Added • Remove"**
- ✅ Event is **automatically added** to the itinerary (check Day tabs)
- ✅ Event appears on the **map** as a new pin
- ✅ Event appears in the **route list**

**Verify:**
- [ ] Button changes to "✓ Added • Remove" when clicked
- [ ] Event appears in the itinerary for that day
- [ ] Event appears on the map
- [ ] Event appears in routes

---

### 10. Special Events - Remove from Itinerary

**Test Steps:**
1. Click "✓ Added • Remove" button on an event that was already added

**Expected Results:**
- ✅ Button text changes back to **"✨ Include in Plan"**
- ✅ Event is **removed** from the itinerary
- ✅ Event **disappears** from the map
- ✅ Event **disappears** from routes

**Verify:**
- [ ] Button changes back to "✨ Include in Plan"
- [ ] Event is removed from itinerary
- [ ] Event pin disappears from map
- [ ] Event is removed from routes

---

### 11. Map Recenter Button

**Test Steps:**
1. Pan/zoom the map to a different area
2. Click the "Recenter" button in the map pane controls

**Expected Results:**
- ✅ Map **zooms and pans** to fit all pins for the current day
- ✅ All pins are visible in the viewport

**Verify:**
- [ ] Recenter button works
- [ ] Map adjusts to show all pins
- [ ] All pins are visible after recentering

---

## 🐛 Common Issues to Check

### If Map Doesn't Load:
- [ ] Check browser console for errors (F12 → Console)
- [ ] Verify internet connection (map tiles load from OpenStreetMap)
- [ ] Check if Leaflet library loaded (look for `L` object in console)

### If Pins Don't Show:
- [ ] Check if activities have coordinates in the data
- [ ] Verify map is initialized (check console for errors)
- [ ] Try switching days to refresh the map

### If Routes Don't Calculate:
- [ ] Check browser console for JavaScript errors
- [ ] Verify activities have valid coordinates
- [ ] Ensure at least 2 activities exist for a route

### If Costs Don't Show:
- [ ] Check if activity data includes `cost` or `priceLevel`
- [ ] Verify the rendering function is called
- [ ] Check browser console for errors

---

## 📝 Quick Test Scenario

**Complete Flow:**
1. Enter "Kyoto, Japan" as destination
2. Set 3 days, 2 adults
3. Click "Generate My Itinerary"
4. ✅ Map appears on right with pins
5. ✅ Click a pin → see name and address
6. ✅ Scroll down in map pane → see routes with transport modes
7. ✅ Check itinerary cards → see costs and reservation status
8. ✅ Click "✨ Include in Plan" on an event → event added
9. ✅ Click "✓ Added • Remove" → event removed
10. ✅ Change day in dropdown → map updates
11. ✅ Click "Hide" on map → map collapses
12. ✅ Click "Show" → map expands

---

## 🎯 Summary of Changes

✅ **Real map** (OpenStreetMap via Leaflet) instead of SVG illustration  
✅ **Fixed right-side map pane** (collapsible)  
✅ **Day-by-day map view** with dropdown selector  
✅ **Clickable pins** showing destination name and address  
✅ **Route suggestions** below map with transport modes and travel times  
✅ **Cost estimates** on all activity/restaurant cards  
✅ **Reservation status** ("Required reservation" or "Walk-in only")  
✅ **Booking links** for activities requiring reservations  
✅ **Special events** can be added/removed from itinerary automatically  

---

## 📞 Need Help?

If something doesn't work:
1. Open browser Developer Tools (F12)
2. Check the Console tab for errors
3. Check the Network tab to see if resources load
4. Share the error messages for troubleshooting


