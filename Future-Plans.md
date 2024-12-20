### **Big Feature Plan: Add Quranic Verse and Explanation of the Day**

#### **Description**
This feature integrates the **QuraanEnc API** to display a daily Quranic verse along with its translation, explanation, and footnote. Users can toggle between the "Verse of the Day" and "Hadeeth of the Day" on the same page. The project will also be rebranded to encompass both Quran and Sunnah, reflecting the expanded scope.

---

### **Feature Subtasks**

#### **1. Backend Enhancements**
1. **Integrate QuraanEnc API**:
   - Add a new backend endpoint (`/daily-verse`) to fetch the Quranic verse, translation, explanation, and footnote using the QuraanEnc API.
   - Persist the verse data for the day in the `data/data-persistance.json` file to minimize redundant API calls.

2. **Update Data Persistence Logic**:
   - Extend the JSON structure to include both Hadeeth and Quranic content:
     ```json
     {
         "current_index": 0,
         "last_updated": "YYYY-MM-DD",
         "last_hadeeth": {...},
         "last_verse": {...}
     }
     ```

3. **Add Toggle Mechanism**:
   - Add logic to determine whether to return Hadeeth or Quranic data based on a request parameter or toggle action.

---

#### **2. Frontend Enhancements**
1. **Add Toggle Button**:
   - Create a toggle button at the top of the page:
     - Default: Show "Verse of the Day."
     - On toggle: Switch to "Hadeeth of the Day" and vice versa.

2. **Design Content Section**:
   - Update the React app to dynamically display either the Hadeeth or Quranic content based on the toggle.
   - Ensure both sections are styled consistently.

3. **Create New Page or Component (Optional)**:
   - If toggling feels cluttered, create a new React page or route (`/verse-of-the-day`) to show Quranic content.

---

#### **3. UI/UX Enhancements**
1. **Update Project Branding**:
   - Change the title and branding across the app to reflect both Quran and Sunnah:
     - Update title: "Daily Quran & Sunnah" or "Daily Guidance."
     - Update UI elements, including headers and navigation links.

2. **Responsive Design**:
   - Ensure seamless toggling and content display on both desktop and mobile views.

3. **Loading States**:
   - Add spinners or placeholder content for fetching Quranic verses, similar to Hadeeth content.

---

#### **4. Project Reorganization**
1. **Update Repository Name**:
   - Rename the repository to something like `DailyQuranAndSunnah`.
2. **Refactor Code**:
   - Structure the project to reflect the dual focus:
     ```
     backend/
     ├── daily_hadeeth.py
     ├── daily_verse.py
     └── app.py
     frontend/
     ├── components/
     │   ├── HadeethContent.js
     │   ├── VerseContent.js
     │   ├── ToggleButton.js
     ├── App.js
     └── App.css
     ```

---

#### **5. Testing**
1. **Backend Testing**:
   - Test the `/daily-verse` endpoint to ensure correct data fetching and caching.
   - Validate that toggling between Hadeeth and Quranic data works as intended.

2. **Frontend Testing**:
   - Test the toggle button and navigation flow.
   - Ensure both Hadeeth and Quranic sections display correctly.

3. **Cross-Browser and Device Testing**:
   - Verify compatibility across major browsers and devices.

---

#### **6. Deployment**
1. **Update Deployment Settings**:
   - Ensure both the backend (e.g., Render) and frontend (e.g., Vercel) are updated with the new feature.
2. **Post-Deployment Validation**:
   - Test the live site to confirm both Quranic and Hadeeth content works seamlessly.

---

### **New Project Name as well to consider**

