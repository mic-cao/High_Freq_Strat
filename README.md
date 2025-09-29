# High-Frequency Execution Strategy

## Overview
A high-frequency trading execution algorithm that adapts to **market microstructure features** to outperform passive benchmarks like TWAP. The strategy dynamically scores buy/sell signals and executes trades in real time with fallback logic for robustness.

## Key Features
- **Feature-driven execution**: momentum, volatility-to-spread, order flow, order book imbalance, spread, time pressure  
- **Adaptive scoring**: rolling-window optimization with weighted linear scores  
- **Early execution**: most trades completed in the first 24s of each minute  
- **Robust fallback**: guarantees 1 buy + 1 sell per minute  

## Results
- **40%–130% tighter spreads** vs. TWAP across AAPL, AMZN, GOOG, INTC, MSFT  
- **INTC**: +130.9% improvement  
- **GOOG**: +70.6% improvement, strongest in high-spread environments  

## Methodology
1. Compute real-time microstructure features  
2. Generate buy/sell scores via weighted linear combination  
3. Execute best trade per minute with fallback rule  
4. Optimize weights using rolling train/test windows  
5. Evaluate vs. TWAP benchmark spread  

## Tech Stack
- Python (pandas, numpy, matplotlib)  
- Order book data (AAPL, AMZN, GOOG, INTC, MSFT)  

## Authors
Kexin Deng · Yichen Gao · Dora Xu · Michael Cao
