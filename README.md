[walmart-README (1).md](https://github.com/user-attachments/files/35951312/walmart-README.1.md)
# Walmart Weekly Sales Planner

**What to push, when to wait, and which departments are slipping.**

An interactive sales dashboard built on Walmart's weekly sales data: **45 stores, 81 departments, 143 weeks
(Feb 2010 to Oct 2012)**. It forecasts sales, flags the departments and stores that are losing money, tells you
when to stock up and when to hold back, and writes talking points for the KPI meeting.

No install, no server, no internet needed: download the file and double-click it to open it in your browser.

![Dashboard overview](images/dashboard.png)

## What's in this repo

| File | What it is |
|---|---|
| [`walmart-sales-planner.html`](walmart-sales-planner.html) | The main dashboard, with the Walmart data built in. |
| [`forecast-any-csv.html`](forecast-any-csv.html) | The same forecasting engine for **your own data**: upload any CSV with a date column and a sales column to get a forecast, alerts and actions. Needs about a year of history. |
| [`walmart-weekly.json`](walmart-weekly.json) | The Walmart data summed into weekly totals per department and per store. |

## What the dashboard shows

- **What the data says:** the headline findings in plain words.
- **Which departments moved the number:** the departments behind the overall change.
- **Where to look first:** departments losing the most sales vs last year and vs what their own history predicted.
- **When to sell, when to wait:** dated *push* windows (stock up, staff up, sell at full price) and *wait* windows (keep inventory lean, delay big buys).
- **Typical year:** each month compared with the underlying trend, so Thanksgiving and Christmas peaks are visible.
- **Scorecard:** last 13 weeks vs the same weeks last year, vs forecast, and the yearly trend.
- **Business functions vs KPI targets:** sales, demand planning, pricing and store KPIs measured from the data. You can load your own KPI rows from a CSV.
- **Planner:** pick a store or department for a briefing with the reasons, the actions and talking points for the KPI meeting.
- **Ask the analyst:** click the pink button (bottom right) and ask things like *"what's the problem?"*, *"why is it down?"*, *"compare store 4 and 14"* or *"how do we boost sales?"*. It answers from the data and marks the chart, and it works offline. Type `help` to see what it understands. Free-form questions answered by Claude only work in the [online version](https://claude.ai/artifact/2BHWGTNKyGkDtUMYmvgavH).

![Which departments moved the number, and where to look first](images/problem-departments.png)

![When to sell, when to wait](images/push-wait.png)

## How it works

- **Model:** each series (company, department or store) is modelled as weekly sales = level + trend × time + a 52-week seasonal pattern. Each week's seasonal value is the average of that same week in past years, so holiday spikes are captured exactly. It's fitted by least squares, so every number can be explained.
- **Push and wait:** a push window is a run of weeks forecast above the trend by more than a threshold; a wait window is a run below it. Each action is dated "lead time" weeks before its window starts.
- **Problem departments:** for every department, the dashboard measures the dollar and percent change in the last 13 weeks vs the same weeks last year, its trend, and how far it fell short of a forecast built without those weeks. A department is flagged **Problem** if it's losing money vs last year and is down more than 5% on either measure. It's flagged **Watch** if it shows one softer warning sign.
- **Accuracy:** the last 13 weeks are held out, forecast and compared with what really happened (MAPE), so the accuracy figure is out-of-sample.

## Data

Kaggle: [Walmart Recruiting: Store Sales Forecasting](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting).
Store-level sales were summed into one weekly series per department and per store. Negative weeks (returns) are kept, and
weeks where a department sold nothing count as zero.

## Limitations

- Walmart published department **numbers, not names**, so departments are labelled by number.
- "Now" is the last week in the data (Oct 26, 2012), and all dates are planned from then.
- Markdowns, prices, weather, CPI and fuel prices are in the dataset but not in the model yet. They're the next step for explaining *why* a department slipped.

## Online versions

- Walmart Sales Planner: https://claude.ai/artifact/2BHWGTNKyGkDtUMYmvgavH
- Sales Forecast Planner (any CSV): https://claude.ai/artifact/4rDR51jS76u9kdnq6ASC5S
