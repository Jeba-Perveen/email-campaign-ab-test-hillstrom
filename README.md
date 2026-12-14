# Email Campaign A/B/C Test: Hillstrom Dataset
Did marketing emails increase website visits, purchases and spend, and which email version worked better?

email-campaign-ab-test-hillstrom/
├── README.md
├── Email_Campaign_AB_Test_Hillstrom.ipynb
├── Jeba_Perveen_Email_Campaign_AB_Test_Report.pdf
├── requirements.txt
├── .gitignore
└── images/                

## Overview
A retailer randomly split 64,000 customers into three groups: a Men's email, a Women's email and no email (control). Visits, purchases and spend were tracked for two weeks. This project checks that the groups were comparable, tests whether each email changed customer behaviour, estimates how large the gains were, and translates the result into extra revenue.

## Dataset
- Hillstrom Email Marketing challenge (Kevin Hillstrom, MineThatData, 2008)
- 64,000 customers, 12 columns: Mens E-Mail (21,307), Womens E-Mail (21,387), No E-Mail (21,306)
- Outcomes: `visit`, `conversion` (purchase) and `spend`
- Source: https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html

## Approach
1. **Data quality:** no missing values. 6,562 fully identical rows were investigated: 99.5% have the minimum purchase history (\$29.99) and no purchases, and they are spread evenly across the three groups, so they were kept.
2. **Randomization check:** the three groups were balanced on recency, past spend, past purchase category, new/existing status, channel and zip code.
3. **Hypotheses** (H0: no difference, H1: difference) with alpha = 0.05.
4. **Tests:** two-proportion z-tests for visit and purchase rates; two-sample t-tests for average spend per customer.
5. **Effect size:** 95% confidence intervals for the visit and purchase rate differences.
6. **Business impact:** extra revenue versus no email, and a recommendation.

## Key findings

| Measure | No email | Women's email | Men's email |
|---|---|---|---|
| Visit rate | 10.62% | 15.14% | 18.28% |
| Purchase rate | 0.57% | 0.88% | 1.25% |
| Average spend per customer | \$0.65 | \$1.08 | \$1.42 |

| Comparison | Visit rate | Purchase rate | Average spend |
|---|---|---|---|
| Men's vs no email | +7.66 pp (95% CI 7.00 to 8.32), p < 0.001 | +0.68 pp (95% CI 0.50 to 0.86), p < 0.001 | +\$0.77, p < 0.001 |
| Women's vs no email | +4.52 pp (95% CI 3.89 to 5.16), p < 0.001 | +0.31 pp (95% CI 0.15 to 0.47), p = 0.0002 | +\$0.42, p = 0.001 |
| Men's vs Women's | +3.14 pp, p < 0.001 | +0.37 pp, p = 0.0002 | +\$0.35, p = 0.030 |

- Both emails increased visits, purchases and spend compared with no email.
- The Men's email performed best on all three measures. Its lead over the Women's email in spend is the weakest result (p = 0.030), so that evidence is modest.
- Estimated extra revenue over two weeks versus no email: about \$16,403 (Men's email) and \$9,077 (Women's email).

## Recommendation
Both emails are worth sending, and the Men's email performed best. Whether a campaign is profitable depends on the cost per email, which is not in the data: it pays off as long as the cost stays below the extra revenue per customer (\$0.77 for the Men's email, \$0.42 for the Women's email).

## Limitations
- Only two weeks of outcomes
- One retailer, data from 2008, so results may not carry over to other businesses or today's customers
- Revenue, not profit; email cost is not in the data
- Spend is skewed (99% of customers spent nothing); confidence intervals were computed for visit and purchase rates only
- Nine comparisons were tested at the 5% level without adjusting for multiple testing
- Customer segments (new vs existing, channel, area) were not analysed separately



## How to run
1. Download the dataset from the source above and keep the file name:
   `Kevin_Hillstrom_MineThatData_E-MailAnalytics_DataMiningChallenge_2008.03.20.csv`
2. Place it in the same folder as the notebook.
3. Open the notebook: `jupyter notebook Email_Campaign_AB_Test_Hillstrom.ipynb`

## Tools
Python, pandas, statsmodels, matplotlib, Jupyter Notebook

## Author
Jeba Perveen | [LinkedIn]([[add-your-link](https://www.linkedin.com/in/jeba-perveen)])
