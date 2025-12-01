# Trading System Pine Script Setup Guide

## Overview
This guide provides instructions for setting up the Advanced Trading System Pine Script in TradingView.

## Installation Steps

### 1. Creating the Script in TradingView
1. Go to TradingView.com and log in to your account
2. Click on "Pine Editor" in the top navigation bar
3. Click "New" to create a new script
4. Copy and paste the entire content of the Pine Script file into the editor
5. Click "Add to Chart" to apply it to your current chart

### 2. Configuring the Script
After adding the script to your chart, you can configure it through the "Settings" panel:

#### General Settings
- **Enable Trading Signals**: Toggle to show/hide buy/sell signals
- **Show Target Levels**: Toggle to display target and stop loss levels
- **Show Information Labels**: Toggle to show probability and analysis labels
- **Show Analysis Table**: Toggle to show the real-time analysis table
- **Enable Risk Management**: Toggle to show risk management recommendations

#### Risk Management Settings
- **Capital Amount**: Set your trading capital (default: 1000)
- **Risk Percentage**: Set percentage of capital to risk per trade (default: 2%)

#### Timeframe Settings
- **Average Candles per Move**: Adjust estimation of move duration (default: 20)

### 3. Setting Up Alerts

To set up alerts for trading signals:

1. Click on the bell icon next to the script name on your chart
2. Create the following alerts:
   - **Long Entry Alert**: Triggered when `BUY Signal` condition is met
   - **Short Entry Alert**: Triggered when `SELL Signal` condition is met
   - **TP1 Reached Alert**: Triggered when first target is reached
   - **TP2 Reached Alert**: Triggered when second target is reached
   - **TP3 Reached Alert**: Triggered when third target is reached
   - **Stop Loss Alert**: Triggered when stop loss is hit

### 4. Using the Trading System

#### Understanding the Visual Elements
- **Green Triangle**: Long entry signal (buy)
- **Red Triangle**: Short entry signal (sell)
- **Gray Lines**: Bollinger Bands (Upper, Middle, Lower)
- **Colored Lines**: EMA indicators (9, 21, 50, 200)
- **Green Horizontal Lines**: Target levels (TP1, TP2, TP3)
- **Red Horizontal Line**: Stop Loss level

#### Analysis Table Information
The top-right table shows:
- Bullish/Bearish probability percentages
- Confidence level
- Estimated time to reach targets
- Signal strength
- Recommended position size

#### Risk Management Information
When a signal appears, the system calculates:
- Recommended position size based on risk parameters
- Risk amount in currency
- Risk/reward ratio

## Important Notes

### Performance Considerations
- The script works best on 15m, 1h, and 4h timeframes
- For best results, use on liquid markets (BTC, ETH, major forex pairs)
- Adjust the "Average Candles per Move" setting based on your timeframe

### Risk Disclaimer
- This script is for educational purposes only
- Always use proper risk management
- Never risk more than you can afford to lose
- Past performance does not guarantee future results

### Customization Options
- Adjust EMA periods in the script if needed
- Modify scoring weights for different market conditions
- Change Bollinger Bands settings to adjust target calculations

## Troubleshooting

### Common Issues
- If signals don't appear, check that "Enable Trading Signals" is turned on
- If alerts don't trigger, verify the alert conditions in your TradingView alerts dashboard
- For performance issues, try reducing the number of displayed elements

### Verification Steps
1. Confirm Pine Script version is set to v6
2. Check that all inputs are properly configured
3. Verify the script compiles without errors in the Pine Editor