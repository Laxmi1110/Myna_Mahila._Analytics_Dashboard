# Myna Mahila: Women's Health Chatbot Analytics Dashboard

An interactive Power BI dashboard that analyzes user growth, engagement and chatbot performance for **Myna Mahila**, a women's health platform available on Android, Web and WhatsApp. It shows who is using the platform, what users ask the chatbot, and where the chatbot needs improvement.

## Dashboard Preview

![Home](images/home.png)
![Overview](images/overview.png)
![Chatbot Analysis](images/chatbot_analysis.png)

## Objectives

- Track user growth and engagement across platforms and states
- Measure how well the chatbot answers user queries
- Find the health topics where queries are escalated or left unanswered
- Turn usage data into insights the team can act on

## Dashboard Pages

### 1. Home
Branded landing page with navigation buttons to the other pages.

### 2. Overview
User and engagement metrics.
- **KPI cards:** Total Events (1,379), Registered Users (120), Answered Rate (74.44%), Return Visits (126), Avg Interactions per User (3.75)
- **Visuals:** Users by State, Events by Type and Platform, New Users by Month
- **Slicers:** signup date and state

### 3. Chatbot Analysis
Chatbot performance metrics.
- **KPI cards:** Total Interactions (450), Answered % (74.44%), Escalated % (13.33%), Unanswered % (12.22%), Chatbot Users (119)
- **Visuals:** Topics by Response Status, Response Status by Month, Topic Share, Top Unanswered Topics, Interactions Trend, Decomposition Tree (where escalations come from)
- **Slicers:** interaction date and state

## Key Insights

- Maharashtra has the most users (56 of 120), followed by Andhra Pradesh (30) and Karnataka (22).
- The chatbot answers about 74% of queries. About 13% are escalated and 12% go unanswered.
- Menstrual health and General health have the most unanswered queries, so they are the first topics to improve.
- Users interact with the chatbot about 3.75 times on average, and there are 126 return visits.

## Data Model

The dashboard uses three tables:

| Table | Description |
|---|---|
| `users` | Registered users with state and signup date |
| `events` | App activity (event name, timestamp, platform, session) |
| `chatbot_interactions` | Chatbot queries with topic, response status and timestamp |

Tables are connected through `user_id`.

## DAX Measures

```DAX
Total Interactions = COUNTROWS(chatbot_interactions)

Answered % =
DIVIDE(
    CALCULATE(COUNTROWS(chatbot_interactions), chatbot_interactions[response_status] = "Answered"),
    COUNTROWS(chatbot_interactions)
)

Escalated % =
DIVIDE(
    CALCULATE(COUNTROWS(chatbot_interactions), chatbot_interactions[response_status] = "Escalated"),
    COUNTROWS(chatbot_interactions)
)

Unanswered % =
DIVIDE(
    CALCULATE(COUNTROWS(chatbot_interactions), chatbot_interactions[response_status] = "Unanswered"),
    COUNTROWS(chatbot_interactions)
)

Return Visits =
CALCULATE(COUNTROWS(events), events[event_name] = "return_visit")

Month Year = FORMAT(chatbot_interactions[interaction_timestamp], "MMM YYYY")
```

## Tools and Techniques

- Power BI Desktop
- DAX (measures and calculated columns)
- Data modeling across 3 tables
- Slicers, page navigation, decomposition tree, custom theme and branding

## How to Use

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop.
3. Use the navigation buttons to switch pages, and the slicers to filter by date and state.

## Author

**Laxmi Gupta**
B.Tech CSE (AI & ML), Quantum University, Roorkee
GitHub: [Laxmi1110](https://github.com/Laxmi1110)

Feedback is welcome!
