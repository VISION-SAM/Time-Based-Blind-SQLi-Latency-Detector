# Time-Based Blind SQLi Latency Detector

A custom Python automation tool designed to identify Time-Based Blind SQL Injection vulnerabilities by analyzing HTTP response elapsed times and network latency spikes.

Unlike generic scanners that fail when a payload successfully stalls the database beyond the application's maximum timeout window, this tool explicitly handles network `ReadTimeout` exceptions, ensuring that severe database delays are accurately categorized as successful exploit triggers rather than standard network drops.

## Features
* **Dynamic Baselining:** Automatically requests the target endpoint to establish a normal response time baseline before injecting payloads.
* **Timeout Exception Handling:** Prevents script crashes and correctly flags maximum-delay triggers (e.g., payloads causing >7s delays).
* **Targeted Injection:** Uses custom `TrackingId` cookies to bypass standard parameter scanning and target backend session handlers.
* **Payload Variety:** Supports diverse database sleep commands (e.g., PostgreSQL `pg_sleep()`, Microsoft SQL `WAITFOR DELAY`).

## Installation

    git clone [https://github.com/VISION-SAM/SOC-Automation-Scripts.git](https://github.com/VISION-SAM/SOC-Automation-Scripts.git)
    cd SOC-Automation-Scripts
    pip install -r requirements.txt

## Usage
Pass the target URL and the required tracking ID to the script.

    python3 latency_detector.py -u "[http://example.com/target-endpoint](http://example.com/target-endpoint)" -t "xyz123tracking"

## Usage Guide Command

| Flag | Long Flag     | Required                | Description |
| :-------- | :------- | :------------------------- | :-----------|
| -u | --url | Yes | URL to test the HTTP response time |
| -t | --trackingid | Yes | Current Tracking ID |
| -h | --help | No | Displays the automated help menu overview. |

## Example Output

```plaintext
============================================================
Http response time testing in progress for [http://example.com](http://example.com)
============================================================

Baseline Responses time :  0.154 seconds

Evaluating Time Delays Across Payloads:
------------------------------------------------------------
'; IF (1=1) WAITFOR DELAY '0:0:5'-- : 0.162 seconds
'||pg_sleep(5)-- : 5.014 seconds
 [💥] POTENTIAL BLIND SQLi DETECTED (Significant Delay Triggered)
----------------------------------------
```


## Running the Analyzer 
To execute a scan against a local log file, open your terminal and run:
    
    python log_analyzer.py -f access.log

## Disclaimer
This tool is built for authorized penetration testing and educational purposes only. Ensure you have explicit permission before scanning any target environments.