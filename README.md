# Jal Sarthi ![College Project](https://img.shields.io/badge/type-College%20Project-purple)
## An IoT-Based Smart Water Quality Monitoring System with Fault-Tolerant Offline Buffering and Multi-Node Fleet Management Using ESP32 and Firebase

> Lab testing tells you what your water was like three days ago. Jal Sarthi tells you what it's like right now — and keeps telling you even when the Wi-Fi doesn't.

---

## Executive Summary

Routine water quality assessment is critical in regions facing contamination, limited supply, and restricted laboratory access. Jal Sarthi is an inexpensive, multi-parameter IoT monitoring system using an ESP32 microcontroller to measure turbidity, total dissolved solids (TDS), and temperature at the point of use. 

The system integrates edge-level trimmed-mean filtering, multi-point calibration, and a fault-tolerant offline buffer to ensure reliable operation under unstable network conditions. Processed sensor readings are transmitted via HTTPS to a Google Firebase Cloud Firestore database and visualized through a Flutter-based mobile application. The app supports real-time monitoring, historical trend analysis, multi-device management, and predictive drift alerts.

Jal Sarthi is designed from the ground up for two deployment tiers:
- **Single-node household use** — individual unit monitoring for families or office rooms.
- **Multi-node institutional fleet management** — centralized monitoring across multiple water purifiers (e.g., RO filtration units) from a single admin interface.

---

## The Problem

In India, unsafe water causes an estimated **35.2 deaths per 100,000 people annually** — more than three times the global average. In institutional and urban settings, widely deployed Reverse Osmosis (RO) purification units experience silent membrane fouling, UV lamp degradation, and filter saturation without any feedback mechanism reaching either the end user or the maintenance team. 

Periodic laboratory testing is accurate but slow; by the time results are delivered, the contamination event could already be over, or a new one could have started. It is impractical for catching rapid turbidity spikes after monsoon runoff or tracking how a borewell's TDS drifts over a season.

Existing IoT water-monitoring attempts suffer from three recurring gaps:
1. **Single-parameter tunnel vision** — monitoring turbidity or pH alone cannot provide a comprehensive water quality profile.
2. **Hard dependency on the network** — the moment Wi-Fi drops, the device goes dark and the gap in the historical data is permanent.
3. **Absent or inadequate calibration discipline** — raw analog readings get mapped to quality metrics using rough guesswork rather than empirically measured curves.

Jal Sarthi addresses all three gaps in a low-cost package designed for long-term, unsupervised point-of-use deployment.

---

## Key Features & Contributions

- **Multi-Parameter Sensing** — Simulataneous measurement and classification of turbidity, TDS, and temperature.
- **On-Device Edge Processing** — Trimmed-mean filtering and thermal calibration compensation executed on the ESP32 prior to cloud transmission.
- **Fault-Tolerant Offline Buffering** — 24-hour local logging on the ESP32's LittleFS filesystem with automatic, chronological cloud synchronization upon reconnection.
- **Scalable Cloud Architecture** — Unified Firestore database structure supporting multi-node fleets out of the box with zero schema changes.
- **Mobile-First Visualization** — Flutter application providing real-time dashboards, historical line charts, offline indicators, and QR-code-based device onboarding.
- **Predictive Drift Alerting** — A Firebase Cloud Function running daily linear regression on 7-day TDS and turbidity trends to detect degrading filters before hard thresholds are crossed.
- **Public Transparency Layer** — An enclosure-mounted secondary QR code linking to a public web page showing the device's live status without requiring app installation.

---

## System Architecture

Jal Sarthi’s architecture is engineered around the principle of **strict layer separation**. By decoupling data acquisition, edge computation, cloud storage, and visualization, the system remains modular, easy to debug, and resilient to failure.

### 1. The Four-Layer Data Pipeline

Table 1 below maps the detailed components and functions of each architectural layer:

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Layer</th>
      <th style="padding: 10px;">Primary Components</th>
      <th style="padding: 10px;">Key Edge & Cloud Responsibilities</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>1. Sensing</b></td>
      <td style="padding: 10px;">DS18B20 waterproof probe, phototransistor-based optical turbidity sensor, dual-prong graphite TDS sensor</td>
      <td style="padding: 10px;">Continuous monitoring of raw physical, chemical (conductive), and thermal indicators within the point-of-use water stream.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>2. Edge Processing</b></td>
      <td style="padding: 10px;">ESP32 MCU (Dual-Core, 240 MHz)</td>
      <td style="padding: 10px;">12-bit ADC digitization, on-device trimmed-mean noise rejection, temperature-compensated TDS calculation, local anomaly classification, and LittleFS wear-leveled logging.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>3. Cloud Management</b></td>
      <td style="padding: 10px;">Firebase Firestore, Firebase Cloud Functions, Firebase Hosting</td>
      <td style="padding: 10px;">Real-time structured document storage, Firebase Hosting public micro-views, daily linear regression drift detection, and Firebase Cloud Messaging (FCM) notifications.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>4. Mobile Visualization</b></td>
      <td style="padding: 10px;">Flutter App (Cross-platform Android & iOS)</td>
      <td style="padding: 10px;">Unified fleet dashboard, interactive historical charts (via <code>fl_chart</code>), Provider-based local state management, and built-in QR-based device registration.</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 1. Four-layer system architecture: components and responsibilities.</b></p>

</div>

<p align="center">
  <img src="docs\media\jal_sarthi_single_node_architecture_corrected.png" width="600" alt="Jal Sarthi Single-Node Architecture"/>
  <br/>
  <em>Figure 1: Single-node system architecture, sensing-to-app telemetry pipeline</em>
</p>

---

### 2. Deployment Tiers: Single-Node vs. Multi-Node Fleet Management

Jal Sarthi is designed to scale dynamically from individual home environments to campus-wide monitoring configurations with no architectural modifications.

#### Tier A: Single-Node Household Topology
In this configuration, a standalone hardware node is mounted directly onto a domestic water filtration unit or municipal intake. 

* **Direct Dashboard Ingestion**: The node continuously writes to its specific document under the Firestore `/devices/` collection. The client app establishes a direct stream to this document to render the live safety card.
* **Alerting Boundary**: Push notifications are sent directly to the registered owner's mobile device if thresholds are crossed.

#### Tier B: Multi-Node Institutional Fleet Topology
For offices, campuses, and industrial water grids, Jal Sarthi functions as a centralized fleet monitoring system. Multiple nodes operate in parallel, feeding into a single organization dashboard.

* **Centralized Fleet Management**: The app queries the `/devices` collection filtering by the organization's owner token, presenting a unified roll-up view showing the online, anomaly, and warning statuses of all nodes.
* **On-the-Fly QR Onboarding**: Administrators can add nodes instantly by scanning their device QR codes, registering new hardware IDs in the Firestore directory with zero schema modification or firmware compiling.
* **Centralized Trend Analytics**: While the edge nodes handle high-frequency sensor filtering, a background Cloud Function aggregates data from all active nodes to perform linear regression analysis, identifying gradual filter degradation trends across the entire campus.

<p align="center">
  <img src="docs\media\jal_sarthi_multinode_architecture.png" width="600" alt="Jal Sarthi Multi-Node Fleet Architecture Diagram"/>
  <br/>
  <em>Figure 2: Multi-node fleet architecture, parallel ingestion to centralized dashboard</em>
</p>

---

### 3. Sensor Scope Rationale

> [!NOTE]  
> **Engineering Priority: Zero-Maintenance Hardware Footprint**
> Jal Sarthi deliberately restricts its sensor suite to physical and thermal indicators (conducting solids, optical clarity, temperature), completely excluding chemical probes (such as pH glass electrodes, dissolved oxygen, or residual chlorine sensors).
> 
> * **The pH Maintenance Trap**: Standard pH probes require constant wet storage in conditioning solutions, manual buffer calibration, and suffer from electrode aging, requiring replacement every 3–6 months. Deploying these in unsupervised, long-term environments leads to silent failures and false alerts.
> * **Targeted Detection**: Physical and thermal indicators require only seasonal physical cleaning and are highly resilient. This configuration is highly effective at detecting the most common point-of-use contamination events in urban settings:
>   - **Monsoon Mud Ingress**: Flagged via sharp spikes in optical turbidity.
>   - **Sediment/Silt Intrusion**: Detected by simultaneous rise in both turbidity and TDS.
>   - **Aquifer/Borewell Mineral Shifts**: Monitored through gradual, long-term TDS shifts.
>   - **RO Filter Degradation**: Identified through gradual upward trends in TDS, indicating filter membrane saturation or breach.

---

### 4. Software & Data Flow Methodology

The firmware is organized around five sequential stages executed on a continuous, non-blocking loop:

1. **Data Acquisition** — Sensors are read on a high-frequency 2-second cycle for immediate feedback and live UI streams.
2. **Edge Processing** — Trimmed-mean filtering is performed to eliminate transient noise, and temperature-compensation algorithms are applied to TDS readings.
3. **Anomaly Classification** — Calibrated values are checked against rule-based thresholds to calculate safety flags and classification indexes.
4. **Connectivity Check** — Wi-Fi network integrity is verified. If online, the averaged values are pushed via HTTPS; if offline, data is redirected.
5. **Synchronization** — When Wi-Fi reconnects, buffered entries are retrieved chronologically from LittleFS and synced to Firestore.

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Event</th>
      <th style="padding: 10px;">Interval</th>
      <th style="padding: 10px;">Destination</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Sensor sampling + filtering</td>
      <td style="padding: 10px;">Every 2 seconds</td>
      <td style="padding: 10px;">Live UI display</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Running average computed</td>
      <td style="padding: 10px;">Every 30 seconds</td>
      <td style="padding: 10px;">Cloud upload (if online) / buffer (if offline)</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Buffer entry written</td>
      <td style="padding: 10px;">Every 2 minutes</td>
      <td style="padding: 10px;">LittleFS (offline storage)</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Buffer capacity</td>
      <td style="padding: 10px;">720 entries = 24 hours</td>
      <td style="padding: 10px;">LittleFS circular buffer</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 2. Data timing summary — firmware event intervals and data destinations.</b></p>

</div>

---

## Hardware Layer

The monitoring node is built around an ESP32 for its dual-core processor, 12-bit ADC, integrated Wi-Fi, and low-power capabilities.

### Pin Configuration

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Sensor</th>
      <th style="padding: 10px;">Parameter</th>
      <th style="padding: 10px;">Signal Type</th>
      <th style="padding: 10px;">ESP32 Pin</th>
      <th style="padding: 10px;">Interface / Library</th>
      <th style="padding: 10px;">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>DS18B20</b></td>
      <td style="padding: 10px;">Temperature</td>
      <td style="padding: 10px;">Digital</td>
      <td style="padding: 10px;"><b>GPIO 18</b></td>
      <td style="padding: 10px;">OneWire / DallasTemp</td>
      <td style="padding: 10px;">Thermal indicators & TDS correction</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>Turbidity Probe</b></td>
      <td style="padding: 10px;">Clarity</td>
      <td style="padding: 10px;">Analog</td>
      <td style="padding: 10px;"><b>GPIO 35</b></td>
      <td style="padding: 10px;">12-bit ADC (ADC1_CH7)</td>
      <td style="padding: 10px;">Suspended particle measurement</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>TDS Probe</b></td>
      <td style="padding: 10px;">Dissolved Solids</td>
      <td style="padding: 10px;">Analog</td>
      <td style="padding: 10px;"><b>GPIO 34</b></td>
      <td style="padding: 10px;">12-bit ADC (ADC1_CH6)</td>
      <td style="padding: 10px;">Conductivity-based TDS estimation</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 3. Sensor pin configuration and interface specifications.</b></p>

</div>

<p align="center">
  <img src="docs/media/prototype-breadboard.png" height="300" alt="Hardware prototype on breadboard"/>
  <img src="docs/media/connection-diagram.png" height="300" alt="Connection diagram showing ESP32 wiring to sensors"/>
  <br/>
  <em>Figure 3: (Left) Early breadboard prototype with ESP32 and three sensors. (Right) Electrical connection diagram showing GPIO pin wiring, pull-up resistors, and ADC input channels.</em>
</p>

### Bill of Materials (approximate retail cost, India)
The system is optimized for low cost, allowing household deployment at a fraction of the cost of commercial alternatives:

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Component</th>
      <th style="padding: 10px;">Estimated Cost (INR)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">ESP32 Development Board</td>
      <td style="padding: 10px;">₹400–500</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">DS18B20 Waterproof Temperature Sensor</td>
      <td style="padding: 10px;">₹150–200</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Analog Turbidity Sensor Module</td>
      <td style="padding: 10px;">₹300–400</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Analog TDS Sensor Module</td>
      <td style="padding: 10px;">₹350–450</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">IP65 ABS Waterproof Enclosure</td>
      <td style="padding: 10px;">₹250–350</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Miscellaneous (wires, resistors, PCB)</td>
      <td style="padding: 10px;">₹150–200</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>Total Hardware Cost</b></td>
      <td style="padding: 10px;"><b>~₹1,600–2,100 (~USD 20–25)</b></td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 4. Bill of Materials — approximate retail cost in India.</b></p>

</div>

The components are housed inside a waterproof IP65 ABS enclosure rated for -20°C to +85°C, ensuring durability in hot and humid conditions near outdoor tanks or under kitchen sinks.

---

## Edge Intelligence: Calibration & Filtering

### Trimmed-Mean Filtering
Raw analog readings from low-cost optical and conductivity sensors suffer from high-frequency noise caused by electrical jitter, ADC quantization, and particulate fluctuations. The ESP32 mitigates this by running an on-device trimmed-mean filtering algorithm:

1. Collects **N = 20** samples at 5 ms intervals (100 ms total window).
2. Sorts the samples in ascending order.
3. Discards the **k = 2** highest and lowest outliers.
4. Averages the remaining 16 samples.

$$\tilde{x} = \frac{1}{n - 2k} \sum_{i=k+1}^{n-k} x_i$$

This filter strips out transient spikes (such as glare reflection or electrical hum) without the lag associated with deep moving averages. It yields a **~30% reduction in short-term variance** over raw measurements, keeping readings stable.

<p align="center">
  <img src="docs/media/jal-sarthi-reading-pipeline.png" width="600" alt="Edge Reading Pipeline — from raw ADC to calibrated output"/>
  <br/>
  <em>Figure 4: End-to-end reading pipeline — from raw ADC acquisition through trimmed-mean filtering, calibration compensation, anomaly classification, and cloud/buffer routing.</em>
</p>

### Turbidity Calibration: Voltage to TU

The optical turbidity sensor output is inversely proportional to clarity. A five-point calibration dilution series is used as anchors, spanning from RO water (relative TU = 0) to heavily muddy water (relative TU = 100). A second-order polynomial curve is fit to the data:

$$TU = a \cdot V^2 + b \cdot V + c$$

To run efficiently on the ESP32, the firmware uses piecewise-linear interpolation across these calibrated anchor points instead of evaluating the polynomial directly. This is computationally cheaper and avoids numerical instability at voltage extremes.


<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Sample</th>
      <th style="padding: 10px;">Dilution Ratio</th>
      <th style="padding: 10px;">TU (Sensor-Relative)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 1</td>
      <td style="padding: 10px;">Pure RO Water</td>
      <td style="padding: 10px;">0</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 2</td>
      <td style="padding: 10px;">75% RO / 25% Muddy</td>
      <td style="padding: 10px;">25</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 3</td>
      <td style="padding: 10px;">50% RO / 50% Muddy</td>
      <td style="padding: 10px;">50</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 4</td>
      <td style="padding: 10px;">25% RO / 75% Muddy</td>
      <td style="padding: 10px;">75</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 5</td>
      <td style="padding: 10px;">Pure Muddy Water</td>
      <td style="padding: 10px;">100</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 5. Five-point turbidity calibration dilution series.</b></p>

</div>


> [!WARNING]
> **Turbidity Calibration Scope Note:** This calibration produces sensor-relative Turbidity Units (TU), not standard Formazin Nephelometric Units (NTU). The TU scale is specific to the optical geometry of this low-cost sensor. The classification thresholds represent early-warning indicators rather than regulatory limits.

### TDS Calibration with Thermal Compensation

The TDS sensor measures electrical conductivity (EC), which increases with temperature. Raw voltages are first compensated to a standard 25°C reference:

$$V_{25} = \frac{V_{\text{raw}}}{1 + \gamma(T - 25)}$$

Where:
- $V_{\text{raw}}$ is the raw voltage ($V_{\text{raw}} = \text{ADC} \cdot \frac{V_{\text{ref}}}{\text{ADC}_{\text{max}}}$)
- $T$ is the temperature in °C from the DS18B20
- $\gamma$ is the temperature coefficient (0.02, representing 2% per °C)

The temperature-compensated voltage $V_{25}$ is then translated into TDS using a linear calibration model derived from reference solutions:

$$\text{TDS (ppm)} = \alpha \cdot V_{25} + \beta$$

The coefficients $\alpha$ (slope) and $\beta$ (intercept) are hardcoded into the firmware, eliminating systemic offsets from standard factory defaults.

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Sample</th>
      <th style="padding: 10px;">Reference Meter (ppm)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 1</td>
      <td style="padding: 10px;">~50 ppm</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 2</td>
      <td style="padding: 10px;">~150 ppm</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 3</td>
      <td style="padding: 10px;">~300 ppm</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 4</td>
      <td style="padding: 10px;">~500 ppm</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Solution 5</td>
      <td style="padding: 10px;">~750 ppm</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 6. TDS calibration reference solutions.</b></p>

</div>

> [!WARNING]
> **TDS Calibration Scope Note:** The linear model is fit against reference-meter EC values and may not generalize to water bodies with substantially different ionic composition (e.g., high-magnesium borewell water) than the calibration solutions used. TDS readings are EC-derived estimates, not gravimetric measurements.

### Temperature Calibration

The DS18B20 is a factory-calibrated digital sensor with a specified accuracy of ±0.5 °C across the 0–70 °C range. Preliminary testing confirmed readings within this tolerance against a reference thermometer with no systematic offset. No post-correction polynomial is applied. The sensor's 12-bit resolution mode is used, giving 0.0625 °C resolution.

---

## Resilience: Offline-First Design

To survive unstable network environments, the firmware runs a three-tier offline resilience strategy:

1. **Time-Regulated Buffering**
   - Raw samples are read every 2 seconds for live UI update streams (never persisted).
   - Running averages are calculated and uploaded every 30 seconds if online.
   - Pre-averaged consolidated records are written to a circular buffer on the local filesystem every 2 minutes if offline.
2. **Buffer Memory Math**
   - Each entry size is **20 bytes** (4 bytes timestamp, 4 bytes turbidity TU, 4 bytes TDS, 4 bytes temperature, 1 byte anomaly level, 3 bytes padding).
   - Jal Sarthi allocates **14.1 KB** on the ESP32's LittleFS flash partition to store up to **720 entries**, representing **24 hours of continuous offline data logs**.
   - LittleFS is selected over standard NVS due to its built-in flash wear leveling. Once the buffer is full, the oldest records are overwritten (circular queue).
3. **Automatic Synchronization**
   - When Wi-Fi is restored, the ESP32 uploads the buffered logs in chronological order. 
   - A `source` tag is added to the document (`"source": "live"` vs `"source": "buffer"`), allowing the Flutter app to visually distinguish real-time data from recovered historical blocks.

---

## Cloud Architecture & Database Schema

The database backend is built on Firebase Cloud Firestore.

### Firestore Document Structure
Each physical node registers its parameters under a unique `deviceId`.

#### Device Metadata Document (`/devices/{deviceId}`):
```json
{
  "device_id": "esp32_node_001",
  "name": "RO Filter Corridor A",
  "location": {
    "facility": "Engineering Block",
    "floor": "Ground Floor",
    "unit_id": "RO-Unit-03"
  },
  "registered_by": "uid_firebase_user_owner",
  "last_seen": 1705312200000,
  "firmware_version": "2.0.0",
  "calibration_version": "v2",
  "latest": {
    "turbidity": 2.4,
    "tds": 128.5,
    "temperature": 24.8,
    "safe": true,
    "quality": "Excellent"
  }
}
```

#### Reading Subcollection Document (`/devices/{deviceId}/readings/{readingId}`):
```json
{
  "timestamp": 1705312200000,
  "turbidity_tu": 2.4,
  "tds_ppm": 128.5,
  "temperature_c": 24.8,
  "anomaly_level": 0,
  "anomaly_label": "No anomaly detected",
  "source": "live",
  "calibration_version": "v2"
}
```

### Multi-Node Scalability & QR Onboarding
New node onboarding is scanning-driven. Enclosures carry two distinct QR codes:
1. **Device Registration QR** — Scanned within the Flutter app to append the user's UID to `/devices/{deviceId}` and launch real-time Firestore listeners.
2. **Public Status QR** — Links directly to a Firebase Hosting micro-app at `https://{project}.web.app/device/{deviceId}`. Any guest or member of the public can scan it to view live safety metrics without downloading the mobile application.

### Predictive Drift Alerting
A Firebase Cloud Function runs on a daily schedule to detect gradual filter fouling:
- It pulls the last 7 days of readings for each active device.
- It fits a linear regression trend line ($y = mx + c$) to the TDS and turbidity timeseries independently.
- If the trend slope $m$ indicates a consistent upward drift (e.g. $+15\text{ ppm/day}$) over 7 days, a Cloud Message (FCM) is pushed to the device owner's app warning of imminent filter failure. This triggers warnings *before* any hard drinking-water thresholds are crossed.

---

## Mobile Application

The Flutter application (utilizing Provider state management, `cloud_firestore` streams, and `fl_chart` for graphs) serves as the primary visual client.

### Features
- **Live Telemetry Dashboard** — Color-coded indicators showcasing current safety index, turbidity, TDS, and temperature.
- **Historical Charting** — Detailed historical lines across configurable ranges (24 hours, 7 days, 30 days).
- **Fleet View** — Overview of all nodes registered to a facility, showing online status, latest values, and active warnings.
- **Onboarding Scanner** — Built-in camera QR scanner to add new ESP32 nodes to the user's account.
- **Push Notifications** — Integrated FCM handlers for threshold breaches and predictive drift warnings.

<p align="center">
  <img src="docs/media/app-dashboard.png" width="400" alt="Flutter App — live telemetry dashboard with anomaly status card"/>

  <em>Figure 5: Flutter app live telemetry dashboard showing real-time turbidity, TDS, and temperature with color-coded anomaly status card</em>
</p>

---

## Anomaly Classification

The system assigns one of four anomaly levels to each measurement cycle based on the calibrated turbidity and TDS readings. Temperature is used as an environmental integrity indicator rather than a primary classification driver: abnormally high temperature suggests solar tank heating or insulation failure, which degrades TDS thermal compensation accuracy and should flag the reading for scrutiny.

**Regulatory reference context (not directly comparable to TU scale):**

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Parameter</th>
      <th style="padding: 10px;">Desirable Limit</th>
      <th style="padding: 10px;">Permissible Limit</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Turbidity</td>
      <td style="padding: 10px;">1 NTU</td>
      <td style="padding: 10px;">5 NTU</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">TDS</td>
      <td style="padding: 10px;">500 ppm</td>
      <td style="padding: 10px;">2000 ppm</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;">Temperature</td>
      <td style="padding: 10px;">10–25 °C</td>
      <td style="padding: 10px;">Up to 40 °C</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 7. BIS IS 10500:2012 drinking water quality regulatory limits (for contextual reference only).</b></p>

</div>

> [!WARNING]
> Turbidity values are in sensor-relative TU, not NTU. TU thresholds were determined empirically from muddy-water dilution calibration and are not numerically equivalent to BIS IS 10500 or WHO regulatory NTU limits. These thresholds function as early-warning indicators only. TDS values are EC-derived estimates calibrated against a reference meter.

<div align="center">

<table width="100%" style="text-align: center; border-collapse: collapse;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc;">
      <th style="padding: 10px;">Anomaly Level</th>
      <th style="padding: 10px;">Turbidity (Relative TU)</th>
      <th style="padding: 10px;">TDS (ppm)</th>
      <th style="padding: 10px;">Temperature (°C)</th>
      <th style="padding: 10px;">Recommended Action</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>0 — No Anomaly</b></td>
      <td style="padding: 10px;">≤ 5 TU</td>
      <td style="padding: 10px;">≤ 300 ppm</td>
      <td style="padding: 10px;">10°C – 35°C</td>
      <td style="padding: 10px;">Safe baseline. Continue routine monitoring.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>1 — Minor Deviation</b></td>
      <td style="padding: 10px;">5 – 25 TU</td>
      <td style="padding: 10px;">300 – 600 ppm</td>
      <td style="padding: 10px;">35°C – 40°C</td>
      <td style="padding: 10px;">Monitor trend; retest if persistent; monitor filter degradation.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>2 — Physical Anomaly</b></td>
      <td style="padding: 10px;">25 – 75 TU</td>
      <td style="padding: 10px;">600 – 1000 ppm</td>
      <td style="padding: 10px;">40°C – 50°C</td>
      <td style="padding: 10px;">Investigate RO unit; laboratory test recommended.</td>
    </tr>
    <tr style="border-bottom: 1px solid #ddd;">
      <td style="padding: 10px;"><b>3 — Significant Anomaly</b></td>
      <td style="padding: 10px;">&gt; 75 TU</td>
      <td style="padding: 10px;">&gt; 1000 ppm</td>
      <td style="padding: 10px;">&gt; 50°C or &lt; 10°C</td>
      <td style="padding: 10px;">DO NOT USE. Inspect system immediately; laboratory testing required.</td>
    </tr>
  </tbody>
</table>

<p style="margin-top: 10px;"><b>Table 8. System anomaly classification thresholds and recommended user actions.</b></p>

</div>

**TDS threshold rationale:** The Level 0 upper bound is set at 300 ppm — 40% below the BIS IS 10500:2012 desirable limit of 500 ppm. This conservative margin is intentional: it provides an early-warning window for filter fouling detection before regulatory limits are approached, which is the primary use case for RO unit monitoring.

**Temperature as integrity flag:** A temperature reading in the Level 2 or 3 range does not necessarily indicate chemical contamination — it indicates that the physical environment of the water storage may be compromising the accuracy of other sensor readings and warrants physical inspection. In multi-node deployments, a sustained temperature rise across multiple units in the same facility is a stronger signal than an isolated spike.

---

## Conclusion

Jal Sarthi presents a complete, end-to-end IoT water quality monitoring system validated at the single-node level, with a software-complete multi-node architecture ready for field deployment. The system demonstrates that a sub-₹2,100 hardware assembly can deliver continuous, fault-tolerant physical water quality monitoring with cloud synchronization, mobile visualization, and predictive drift alerting — capabilities that previously required either expensive commercial instruments or fragile cloud-dependent IoT systems lacking offline resilience.

The three core engineering contributions that differentiate this system from prior work are:

1. **On-device signal integrity** — Trimmed-mean filtering and multi-point calibration with temperature compensation produce stable, calibrated readings before any data leaves the ESP32, making cloud-side data immediately usable for classification and trend analysis without further processing.

2. **Fault-tolerant offline architecture** — The two-tier buffering strategy (LittleFS circular buffer + automatic chronological sync) ensures 24 hours of uninterrupted data logging under network failure — a gap that prior systems leave entirely unaddressed.

3. **Scalable fleet architecture** — The Firestore data model, QR-based onboarding, and Firebase Cloud Function drift detection are designed from the start for multi-node deployment, making the system viable for institutional settings where centralized monitoring of multiple RO units is the actual operational need.

> [!NOTE]
> This prototype serves as an early-warning anomaly detection tool and does not replace chemical or microbiological laboratory testing for regulatory potability compliance.

---

## Limitations & Future Scope

### Limitations

1. **Sensor-Relative Turbidity Scale** — Turbidity calibration uses muddy-water dilutions rather than certified Formazin standards, producing a sensor-specific TU scale that is not numerically comparable to NTU regulatory limits. Anomaly thresholds are empirical indicators, not regulatory benchmarks.

2. **EC-to-TDS Conversion Dependency** — The TDS sensor measures electrical conductivity; conversion to ppm uses an empirically calibrated linear model that may not generalize to water bodies with substantially different ionic composition (e.g., high-magnesium borewell water) than the calibration solutions used.

3. **Indoor Validation Only** — System validation is confined to controlled indoor testing with three water sample types. Environmental performance under outdoor conditions (sunlight interference on turbidity sensor, temperature cycling, humidity), multi-node RF interference, and long-term sensor drift have not been experimentally characterized.

4. **Chemical and Microbiological Blind Spot** — The system cannot detect pH deviation, residual chlorine, bacterial contamination, heavy metals, or dissolved organic compounds. It is scoped to physical and thermal indicators only — a deliberate design constraint, not an oversight.

5. **Cloud Dependency for Advanced Features** — Historical trend charts, anomaly history, and drift alerting all require active cloud connectivity. Offline mode supports live sensor display only.

6. **Single-Node Physical Validation** — Multi-node fleet management is software-complete but has not been validated across simultaneous physical nodes. Behavior under concurrent multi-node writes, fleet dashboard refresh latency at scale, and Cloud Function execution under multi-device load are untested.

### Future Scope

1. **Certified Turbidity Calibration** — Replacing muddy-water dilution anchors with certified Formazin or StablCal turbidity standards would produce an NTU-calibrated scale directly comparable to BIS IS 10500 and WHO limits, enabling the system to function as a regulatory early-warning tool.

2. **Multi-Node Field Validation** — Deploy 3–5 nodes simultaneously in an institutional setting (e.g., college campus RO units) to validate fleet dashboard behavior, Cloud Function drift detection across concurrent devices, role-based access control, and localized alert threshold management.

3. **Chemical Parameter Integration** — Add ruggedized industrial-grade pH and dissolved oxygen probes to the sensing layer. The existing ESP32 edge architecture and Firestore data model accommodate additional sensor fields without structural changes.

4. **Machine Learning on Historical Data** — With sufficient historical readings accumulated across deployed nodes, cloud-side ML models (LSTM for TDS trend forecasting, isolation forest for anomaly detection) could replace the current linear regression drift detection with models that learn device-specific and seasonal patterns.

5. **Low-Power & Off-Grid Deployment** — Integrating solar charging with a LiPo battery and switching from Wi-Fi to LoRaWAN or NB-IoT would enable deployment in rural and agricultural settings without mains power or broadband internet.

6. **Predictive Maintenance Automation** — Extend the Firebase Cloud Function to generate automated maintenance reports (filter replacement recommendations based on TDS slope, UV lamp health estimates based on turbidity drift pattern) and push them directly to facility maintenance teams.
