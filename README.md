
# GA4 Real-time Campaign & Conversion Tracker (BigQuery)

This project provides a production-ready BigQuery SQL script for monitoring **GA4 Intraday** data. It specifically addresses the "missing attribution" issue where conversion events (like wallet connects) often lack campaign parameters in the raw export.

## 🚀 Features
* **UAE Timezone Alignment:** Timestamps are converted to `Asia/Dubai` for local business reporting.
* **Session-Scoped Attribution:** Uses first-touch session attribution via Window Functions (`FIRST_VALUE`) to ensure conversion events are correctly attributed to the landing campaign.
* **Unique User Conversions:** Implements strict `COUNT(DISTINCT)` logic to track unique wallet connections per user ID.
* **Modern Schema:** Utilizes the `collected_traffic_source` record for cleaner, more efficient traffic analysis.

## 📊 Dimensions & Metrics
* **Dimensions:** Hour of Day (UAE), Campaign, Source, Medium.
* **Metrics:** Unique Visitors, Total Page Views, Unique Users who Connected Wallet.

## 🛠️ How to Use
1. **Prerequisites:** Ensure you have a GA4 property with BigQuery Export (Streaming/Intraday) enabled.
2. **Setup:** Replace the table ID in the `FROM` clause with your own: 
   `` `your-project.analytics_123456789.events_intraday_*` ``.
3. **Visualization:** This query is optimized for **Looker Studio**'s "Custom Query" connector.

## 🧠 Logic Breakdown
The script uses a Common Table Expression (CTE) to "fill down" campaign information. Since GA4 only attaches UTMs to specific events (like `session_start`), this query carries that metadata across every event in the user's session to ensure `connect_wallet` events are never reported as `(direct)`.
