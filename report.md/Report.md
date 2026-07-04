# Trader Performance vs Market Sentiment Analysis Report

## Methodology

This project analyzes the relationship between Bitcoin market sentiment and trader performance by combining historical trading data with the Bitcoin Fear & Greed Index.

The datasets were first cleaned by checking for missing values, duplicate records, and inconsistent data types. Date columns were converted into a common format to enable merging based on the trading date. After merging the datasets, additional features such as daily profit and loss (PnL), trade frequency, average trade size, and win rate were calculated.

Exploratory Data Analysis (EDA) was then performed using statistical summaries and visualizations to compare trader behavior during Fear and Greed market conditions.

---

## Key Insights

- Traders showed different trading behavior under Fear and Greed market conditions.
- Trade frequency varied across different sentiment periods, indicating that market sentiment influences trading activity.
- Average Closed PnL changed with market sentiment, suggesting that trader performance is affected by overall market psychology.
- Higher leverage was associated with greater variation in trading outcomes, increasing both potential profits and risks.
- Trade size and trading volume also differed between Fear and Greed periods.

---

## Strategy Recommendations

Based on the analysis, the following recommendations are suggested:

1. Reduce leverage during Fear periods to limit downside risk.
2. Increase position size only after confirming favorable market sentiment.
3. Focus on disciplined risk management rather than increasing trade frequency during volatile market conditions.
4. Monitor market sentiment before opening large positions, as sentiment provides useful context for trading decisions.
5. Combine sentiment indicators with technical analysis to improve trading accuracy instead of relying on sentiment alone.

---

## Conclusion

The analysis demonstrates that market sentiment has a measurable relationship with trader behavior and trading performance. Incorporating sentiment indicators such as the Bitcoin Fear & Greed Index into trading strategies can support better decision-making, improved risk management, and more informed position sizing. Although market sentiment should not be used as the sole indicator for trading decisions, it can serve as a valuable complementary signal when combined with sound analytical techniques.