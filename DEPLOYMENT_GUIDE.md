# Deployment & Multi-Supervisor Sync Guide (v2.2.0)
**Ethiopian Military Hospital – Trauma Preparedness Unit Performance System**  
**Developed by Dr. Andualem Shewangizaw (MD) © 2026**

---

## Part 1: Publish to GitHub Pages (Phone or PC – Zero Subfolders!)
1. Extract `EthiopianMilitaryHospital-TPU-v2.2-Complete-GitHub-PWA.zip`.
2. Open your GitHub repository (e.g., `Andualemshewngizaw2026`) → click **+** / **Add file → Upload files**.
3. Select **all 27 extracted files** (no folders needed!) and click **Commit changes**.
4. Go to **Settings → Pages** → **Deploy from a branch** → select **main** and **/ (root)** → click **Save**.
5. Wait ~1 minute and open your live `https://<username>.github.io/<repo>/` URL.

---

## Part 2: Enable Shared Multi-Supervisor Live Sync
So that every supervisor sees all attendance, daily activities, and assessments whenever they open or refresh with internet:

### Option A (Fastest – Free): Firebase Realtime Database
1. Go to [console.firebase.google.com](https://console.firebase.google.com) → **Create Project** → **Build → Realtime Database → Create Database**.
2. Copy your database URL (`https://your-project-default-rtdb.firebaseio.com`).
3. Log in to your TPU app as `admin` → **Settings & Sync Backup**:
   - **Central Database Provider:** `Firebase Realtime Database`
   - **Hospital Unit Code:** `MIL-HOSP-TPU-01`
   - **Sync Endpoint URL:** paste your Firebase URL
   - Click **Save & Test Sync Connection**.
4. Click **Copy Link** under **Share With Other Supervisors**.

### Option B (Free Cloud PostgreSQL): Supabase
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor**, paste the contents of `supabase_setup.sql`, and click **Run**.
3. Copy your **Project URL** and **`anon` key** from **Project Settings → API** and enter them in **Settings & Sync Backup**.

### Option C: Local Hospital PC Server (Wi-Fi / LAN)
Run inside the extracted folder on a hospital Windows/Linux PC:
```bash
npm install
npm start
```
Open `http://<hospital-pc-ip>:4000` from any supervisor phone or PC on the same hospital Wi-Fi.

---

## Part 3: Remove Demo Data & Invite Real Supervisors
1. Log in as `admin` (`admin123`), click **🔑** to set a private Admin password.
2. Open **Settings & Sync Backup**:
   - Click **🗑️ Clear Fictional Demo Data** (keeps your Admin account and any real accounts you created).
   - Uncheck **Show Quick Demo Login Buttons** and click **Save Branding & Security**.
3. Open **User Management → + Create Custom Supervisor** to add each real supervisor, then click **Copy Invite** to send their login credentials and 1-click auto-sync app link via WhatsApp or Telegram.
