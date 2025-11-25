# CodeAlpha_Stock_Portfolio_Tracker
The Stock Portfolio Tracker is a Python-based project developed as part of the CodeAlpha Python Development Internship. This tool allows users to record, track, and analyze their stock investments. It helps users monitor holdings, calculate gains or losses, and maintain an organized view of their portfolio.

Features

Add, update, and delete stock entries

Track number of shares, buy price, and current price

Calculate total investment value

Calculate profit or loss for each stock

Display full portfolio summary

Simple command-line interface

Beginner-friendly code structure

Technologies Used

Python 3.13

Optional: CSV or JSON file for storing portfolio data

Optional: Requests library for live price fetching (if implemented)

Project Structure
Stock_Portfolio_Tracker/
├── portfolio_tracker.py    Main program file
├── portfolio_data.json     Optional saved portfolio data
└── README.md               Documentation

How to Run the Program

Install Python 3.13.

Download or clone the project.

Navigate to the project folder.

Run the program using:

python portfolio_tracker.py

How It Works

Users can input stock information such as ticker, number of shares, and purchase price.

The program stores and displays this data.

Calculations such as total cost, current value, and profit or loss are automatically performed.

Data may be saved locally depending on the implementation.

Example Usage
Enter stock symbol: AAPL
Enter number of shares: 10
Enter buy price: 150
Enter current price: 170

Stock added successfully.

Portfolio Summary:
AAPL - Shares: 10 - Buy Price: 150 - Current Price: 170 - Profit: 200

Learning Outcomes

This project demonstrates:

File handling (JSON/CSV)

Data structures such as dictionaries and lists

User input handling

Basic financial calculations

Clean and modular Python programming
