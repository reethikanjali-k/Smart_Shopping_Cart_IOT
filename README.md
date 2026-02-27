# 🛒 Smart Shopping Cart with AWS IoT & Predictive Analytics
## 📋 Project Overview

This project is an end-to-end IoT-based Smart Shopping System designed to eliminate checkout queues and provide real-time retail insights. The system uses an ESP32 microcontroller to handle item scanning (RFID), syncs data via AWS IoT Core (MQTT), and performs deep statistical analysis and predictive modeling on the resulting consumer data.

## ✨ Key Features
Hardware Integration: ESP32-based system using RFID for item detection and a 16x2 LCD for real-time cost display.

Cloud Connectivity: Real-time data publishing to AWS IoT Core using MQTT protocol for centralized inventory tracking.

Automated Billing: Instant addition/removal of items with automatic total price calculation.

## 🛠️ Tech Stack
Hardware: ESP32, RFID (RC522), LCD (16x2), WiFi/MQTT.

Cloud: AWS IoT Core.

Data Analysis: Python (Pandas, NumPy, Scikit-Learn, Scipy).

Programming: C++ (Arduino IDE) for hardware; Python (Jupyter) for analysis.

## 📂 Project Structure
smart_shopping_cart.ino: Firmware for the ESP32 including WiFi/AWS connection logic.

Shopping_cart.csv: The primary dataset generated from the IoT device (Device ID, Item, Price, Quantity).

Smart_shopping_cart.ipynb: Complete data science workflow (Cleaning, EDA, Hypothesis Testing, and ML Models).

Smart Shopping Cart.pdf: Detailed project documentation and objective overview.

## Conclusion:
This project demonstrates a successful integration of IoT hardware and advanced data analytics to solve a real-world retail problem. By leveraging the ESP32 and AWS IoT Core, I created a system that not only automates the billing process but also captures high-quality consumer data. The subsequent analysis in Python proved that retail data collected via IoT can be used for significant predictive modeling and hypothesis testing, offering retailers a path toward data-driven inventory management and enhanced customer experiences.



