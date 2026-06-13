# RyeApp — Google Play coin shop setup

Package name (must match everywhere): **`com.ryeapp.rye_app`**

Firebase project: **`ryeapp-411a6`**

---

## 1. Play Console basics

1. Create the app at [Google Play Console](https://play.google.com/console) (if not created yet).
2. Complete **App content** (privacy policy URL, data safety, target audience).
3. Set up **Payments profile** (Monetize → Monetization setup).
4. Upload a build to **Internal testing** first — in-app products do not work until the app exists on a track.

Build an Android App Bundle:

```powershell
cd "C:\Users\BABY DRAGON\Projects\RyeApp"
flutter build appbundle --release
```

Upload `build\app\outputs\bundle\release\app-release.aab` to **Testing → Internal testing → Create release**.

> For production you need a real **upload keystore**, not the debug key in `build.gradle.kts`. Internal testing can use your first upload while you set up signing.

---

## 2. Create consumable in-app products

Go to **Monetize → Products → In-app products → Create product**.

Type: **Consumable** (coins can be bought again).

Create **all 10** products with these **exact Product IDs** (case-sensitive):

| Product ID | Name (suggested) | Default price (PHP) | Coins credited |
|------------|------------------|---------------------|----------------|
| `rye_coins_welcome` | Welcome pack | ₱19 | 250 |
| `rye_coins_40` | Starter | ₱9 | 80 |
| `rye_coins_100` | Boost | ₱19 | 200 |
| `rye_coins_200` | Plus | ₱49 | 520 |
| `rye_coins_500` | Value | ₱99 | 1,100 |
| `rye_coins_1000` | Pro | ₱199 | 2,400 |
| `rye_coins_299` | Premium | ₱299 | 3,650 |
| `rye_coins_499` | Deluxe | ₱499 | 6,250 |
| `rye_coins_799` | Elite | ₱799 | 10,250 |
| `rye_coins_999` | Ultimate | ₱999 | 13,200 |

For each product:

1. Set **Status** to **Active**.
2. **Pricing** → set base price in PHP (or your currency); enable other countries as needed.
3. Save.

The app shows **localized prices** from Play (`ProductDetails.price`). Fallback hints in code use PHP.

---

## 3. License testers (test purchases)

**Setup → License testing**

Add Gmail accounts that will test purchases (your own email). They can buy without being charged real money.

---

## 4. Install from Play (required for billing)

Install RyeApp from the **Internal testing** opt-in link — not a USB debug APK.

1. **Testing → Internal testing → Testers** → add your Gmail / email list.
2. Copy the **opt-in URL** and open it on your phone.
3. Install **RyeApp** from the Play Store listing.

Billing often fails on sideloaded debug builds.

---

## 5. Link Play Console to Firebase (purchase verification)

Your server function `creditCoinPurchase` verifies purchases with the **Google Play Developer API**.

### A. In Google Play Console

1. **Setup → API access**
2. Link to Google Cloud project **`ryeapp-411a6`** (or create link).
3. Under **Service accounts**, grant access to the Firebase/GCP service account used by Cloud Functions, or create a dedicated service account.
4. Grant permissions: **View financial data** (or at minimum access to verify purchases / **Admin (all permissions)** for the service account used by Functions).

### B. In Google Cloud Console

1. Open [IAM & Admin → Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts?project=ryeapp-411a6).
2. Use the default Compute service account or create one for Play API.
3. Ensure Play Console invited that account with the right role.

### C. Deploy function (if not already)

```powershell
cd "C:\Users\BABY DRAGON\Projects\RyeApp\functions"
npm run build
cd ..
firebase deploy --only "functions:creditCoinPurchase"
```

If verification fails, logs show: *"Could not verify purchase with Google Play. Link your Play Console service account."*

**Dev-only bypass** (never in production): set Cloud Functions env `SKIP_PLAY_VERIFY=true`.

---

## 6. App Check (production)

Coin purchases call Cloud Functions. For release builds:

1. Firebase Console → **App Check** → register Android app.
2. Use **Play Integrity** provider (release).
3. For debug builds, add **Debug token** from logcat (`DebugAppCheckProvider`).

---

## 7. Verify in the app

1. Sign in on a device with a **license tester** account.
2. Open **Coin shop** (Wall/Discover **+** button).
3. Confirm packs show **real Play prices** (not only ₱ fallbacks).
4. Buy **Starter** (`rye_coins_40`) — test purchase.
5. You should see **Coins added** and balance increase.

If products are missing, the shop shows which `rye_coins_*` IDs are not found.

---

## 8. International countries

**Monetize → Products** → each product → **Pricing** → **Manage country availability** → enable target countries.

Play converts prices automatically; the app spend-power line uses live FX + user country.

---

## Apple App Store (later)

Same product IDs as consumable IAP in App Store Connect. Server today verifies **Android only** (`play_verify.ts`). iOS needs Apple receipt verification before going live on iOS.
