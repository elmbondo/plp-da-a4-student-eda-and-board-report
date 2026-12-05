# plp-da-a4-student-eda-and-board-report
# Student Performance EDA and Duka Board Report

**Author:** Fidelmah Mbondo
**Cohort:** PLP Data Analytics 1 Million Devs Cohort

## The two engagements

1. **County education office:** which learners are most at risk of poor performance, and what is associated with better results (1,200 students).
2. **Duka Electronics board:** a one-page report on the first half of 2026 and a recommendation for the second half (1,000 orders), plus a live dashboard (see `dashboard.md`).

## How to run

1. Install the libraries: `pip install -r requirements.txt` (you also need Jupyter, or use VS Code or Colab).
2. Create the data: `python generate_data.py` (writes `student_performance.csv` and `duka_sales.csv`).
3. Open `student_eda.ipynb` and `board_report.ipynb`, restart the kernel and run all cells. Keep `generate_data.py` in the same folder.

## Five key EDA insights

1. 99 learners (8.2%) are At Risk, 672 (56.0%) are Meeting and 429 (35.8%) are Exceeding.
2. Study hours have the strongest link with average score apart from the subject marks themselves (correlation 0.70, about 2.1 more marks per extra hour, R² = 0.50).
3. Attendance of 70% or lower, or study hours in the lowest quarter, covers 41% of learners and 89% of those At Risk. With both signs, 59% are At Risk, against 1.5% with neither.
4. Public school learners are more often At Risk (10.9% against 1.5%), and the score gap remains across attendance bands and study-hour quartiles.
5. County and gender make very little difference. County At Risk shares run from 6.4% to 9.2% (Nairobi highest).

These are associations in synthetic data and do not show cause.

## Duka board report

![Duka Electronics one-page board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics sold goods worth KES 71.8 million between January and June 2026. Sales held steady: the second three months were almost level with the first three. Nairobi remains our biggest branch, bringing in just over a third of all money, and laptops bring in more than half.

The concern is Mombasa and Nakuru. Each lost about a quarter of its sales from the first three months to the next, together about KES 3.9 million. Almost all of that fall came from laptops. Gains in Eldoret, Kisumu and Nairobi covered it, which is why the total looks calm.

We recommend that the second half starts with winning back laptop sales in Mombasa and Nakuru. First, find out why they fell by checking stock, prices, competitors and staffing. Then agree one recovery plan and review progress every month.

These figures cover only six months and do not show profit or causes.
