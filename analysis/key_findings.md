
# Key Analytical Findings

## Project: Fraud Transactions Analytics

## 1. Financial Exposure

- Fraud value: TZS 461 million.
- Fraud transactions: 710.
- Fraud rate: 1.18%.
- Fraud value share: 5.32%.

Fraud represents a relatively small proportion of transaction volume but a disproportionately larger share of total transaction value.

## 2. Transaction Type Analysis

- SEND_MONEY: 440 fraudulent transactions.
- CASH_OUT: 270 fraudulent transactions.
- CASH_OUT: approximately TZS 290 million in fraud value.
- SEND_MONEY: approximately TZS 170 million in fraud value.

CASH_OUT accounts for fewer fraudulent transactions but a higher financial exposure.

## 3. Time-Based Fraud Risk

Transactions occurring between midnight and 6 AM exhibit an 11-times higher fraud rate compared with transactions occurring during the remaining hours of the day.

This finding highlights a significant difference in fraud incidence across transaction time periods.

### Business Implications

- Strengthen monitoring during the midnight–6 AM window.
- Investigate unusual overnight transaction behaviour.
- Evaluate whether additional transaction verification is warranted during higher-risk periods.

## 4. Wallet Depletion

The dashboard reports:
- Drained Share of Fraud Rate: 54.5%.
- Fraud Share of Drained: 20.8%.

These measures require their underlying calculation definitions for full interpretation.

## 5. Fraud Categories

The analysis examines four fraud categories:

- Mule Cash Out
- SIM Swap Takeover
- Social Engineering Scam
- Structuring / Agent Collusion

The dashboard compares fraud transactions and drained frauds across these categories.

## 6. Business Implications

The analysis highlights areas for further investigation:

- Review high-value CASH_OUT activity.
- Examine overnight transaction monitoring.
- Investigate patterns associated with wallet depletion.
- Assess fraud exposure across different fraud categories.
- Prioritise suspicious transaction segments for investigation.

## Data Disclaimer

This project uses simulated financial transaction data for educational and portfolio demonstration purposes. It does not represent actual financial institution records or real customer transactions.



