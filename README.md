
# Wi-Fi Network Monitor & Signal Analyzer

## 1. Project Overview

Wi-Fi Network Monitor & Signal Analyzer is a Java-based desktop application that scans nearby Wi-Fi networks, monitors their signal strength, analyzes signal quality, and stores network information for historical analysis.

The application provides a graphical dashboard to help users understand and compare nearby wireless networks.

## 2. Project Objectives

- Detect nearby Wi-Fi networks.
- Measure and analyze Wi-Fi signal strength.
- Classify networks based on signal quality.
- Monitor changes in network signals.
- Store network history in a CSV file.
- Display network statistics through charts.
- Provide a user-friendly desktop interface.

## 3. Features

### Network Scanning
- Detect nearby Wi-Fi networks.
- Display SSID and security type.
- Estimate signal strength in dBm.

### Signal Analysis
- Analyze signal strength.
- Classify networks into four quality levels:
  - Excellent
  - Good
  - Fair
  - Weak

### Automatic Monitoring
- Scan networks automatically.
- Detect newly available networks.
- Identify disappeared networks.
- Detect signal-strength changes.

### Network History
- Save scan records in CSV format.
- Store date and time.
- Store SSID, signal strength, quality, and security type.
- Maintain historical network records.

### Data Visualization
- Signal strength comparison chart.
- Historical signal chart.
- Signal quality distribution chart.

### Desktop Dashboard
- Total Networks card.
- Strongest Signal card.
- Average Signal card.
- Refresh Networks button.
- View Networks button.
- Signal Chart button.
- Signal History button.
- Signal Quality button.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Java | Main programming language |
| JDK 27 | Java development environment |
| IntelliJ IDEA | Integrated Development Environment |
| Maven | Project and build management |
| Java Swing | Desktop graphical interface |
| Java AWT | GUI components and drawing |
| CSV | Network history storage |
| Windows Netsh | Wi-Fi network scanning |

## 5. Development Environment

- Operating System: Windows
- Programming Language: Java
- JDK Version: 27
- IDE: IntelliJ IDEA
- Build Tool: Apache Maven

## 6. Project Structure

```text
WiFiNetworkMonitor
│
├── pom.xml
├── README.md
├── wifi_network_history.csv
│
└── src
    └── main
        └── java
            └── wifi
                └── monitor
                    ├── Main.java
                    ├── NetworkScanner.java
                    ├── SignalAnalyzer.java
                    ├── WiFiMonitor.java
                    ├── WiFiNetwork.java
                    ├── WindowsNetworkScanner.java
                    ├── NetworkHistory.java
                    ├── SignalChart.java
                    ├── SignalHistoryChart.java
                    ├── SignalQualityChart.java
                    └── WiFiDashboard.java
```

## 7. Installation and Execution

### Requirements

- Windows operating system.
- JDK 27 installed.
- IntelliJ IDEA installed.
- Apache Maven available.

### Step 1: Clone or Download the Project

Download the project to your computer.

### Step 2: Open the Project

Open the project folder in IntelliJ IDEA.

### Step 3: Compile the Project

Open the IntelliJ terminal and execute:

```powershell
mvn clean compile
```

### Step 4: Run the Application

Execute:

```powershell
mvn exec:java
```

### Step 5: Use the Dashboard

After launching the application, use the dashboard buttons to scan networks, view statistics, and analyze signal information.

## 8. Signal Quality Classification

| Signal Strength | Quality |
|---|---|
| -50 dBm or higher | Excellent |
| -51 to -60 dBm | Good |
| -61 to -70 dBm | Fair |
| Below -70 dBm | Weak |

Note: Signal strength values are estimated from Windows-reported signal percentages.

## 9. Data Storage

The application stores network information in:

`wifi_network_history.csv`

Each record contains:

- Date and Time
- SSID
- Signal Strength (dBm)
- Signal Quality
- Security Type

## 10. Testing

The following features have been tested:

- Wi-Fi network scanning.
- Network information display.
- Dashboard statistics.
- Signal strength chart.
- Signal history chart.
- Signal quality chart.
- CSV history storage.
- Automatic network monitoring.

All listed tests have passed during development.

## 11. Limitations

- Designed primarily for Windows.
- Uses Windows Netsh commands for scanning.
- Signal strength in dBm is estimated, not directly measured.
- Network availability depends on the computer's Wi-Fi adapter.
- Historical charts depend on previously recorded CSV data.

## 12. Future Improvements

- Add real-time dashboard updates.
- Add network filtering and searching.
- Improve historical data visualization.
- Export reports in PDF format.
- Add network security analysis.
- Improve the interface design.
- Support additional operating systems.

## 13. Conclusion

The Wi-Fi Network Monitor & Signal Analyzer project demonstrates the use of Java programming, object-oriented design, network scanning, signal analysis, CSV file handling, automatic monitoring, and graphical data visualization.

It provides a practical desktop tool for observing nearby Wi-Fi networks and understanding their signal performance.

---

**Project Name:** Wi-Fi Network Monitor & Signal Analyzer

**Language:** Java

**IDE:** IntelliJ IDEA

**JDK:** 27

