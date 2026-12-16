![Tridev · Data Science — an observatory under a moving night sky](./night-sky.svg)

I’m Tridev, a data science undergraduate in India. I’m looking for a **remote data analyst or data science internship**. I like starting with a small question I can test in a few lines of code.

### [RetailIQ · Seven data projects](https://github.com/tridevx4-a11y/retailiq)

Why did sales rise **40%** while gross profit fell **25%**? This AI-assisted practice portfolio follows 20,561 simulated orders from raw data to a dashboard, a churn model and a stock forecast.

[Explore the dashboard](https://github.com/tridevx4-a11y/retailiq/tree/main/02-dashboard) · [Check the SQL](https://github.com/tridevx4-a11y/retailiq/blob/main/01-sales/margins.sql) · [Try the assistant](https://github.com/tridevx4-a11y/retailiq/tree/main/07-assistant)

### What I’m practicing

![Python for scripting, SQL for joining tables, and pandas for cleaning data](./toolkit.svg)

### Two stars, three sightings. How many rows?

Imagine a tiny observing log. You spotted Vega on Monday and Tuesday, and Sirius only on Tuesday. Your star catalog has one row per star. What happens when you join it to the log by star ID?

<details>
<summary><b>Reveal the answer and run the SQL</b></summary>

**Three rows.** Each sighting matches one star. Vega appears twice because it has two matching nights.

![Vega matches Monday and Tuesday. Sirius matches Tuesday. The join returns three rows.](./star-join.svg)

Try this in SQLite. Change `SELECT stars.name, sightings.night` to `SELECT DISTINCT stars.name` to list each star once.

```sql
WITH stars(id, name) AS (
  VALUES (1, 'Vega'), (2, 'Sirius')
),
sightings(star_id, night) AS (
  VALUES (1, 'Mon'), (1, 'Tue'), (2, 'Tue')
)
SELECT stars.name, sightings.night
FROM stars
JOIN sightings ON stars.id = sightings.star_id
ORDER BY stars.id, sightings.night;
```

</details>

---

*Auch auf Deutsch* · Ich lerne Deutsch und arbeite gern mit Daten.

[Explore the SVG animations](https://github.com/tridevx4-a11y/tridevx4-a11y/tree/main)
