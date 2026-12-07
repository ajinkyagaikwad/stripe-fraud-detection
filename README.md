# stripe-fraud-detection
where does the fraud loss sit, which patterns can be trusted going forward, and what rule gives the best trade-off between fraud stopped and genuine spend declined?

Data- https://drive.google.com/drive/folders/1vu_vLg6c2RErSdNBp6gndZu_vODigYWQ?usp=sharing

# What problem does this solve?
Fraud costs about $1.13M in six months of card data, hidden among 556,000 transactions
that the Risk team cannot review one by one. This report finds the few patterns that
explain most of the loss and a rule that stops it at an acceptable cost to genuine
customers.

# What is the business impact?
Applied to the test period (21 Jun to 31 Dec 2020), the recommended rule would have
stopped $968,613 (85.5%) of $1,133,325 in fraud, and declined $458,590 (1.2%) of
$37.4M genuine spend. Extrapolated to a year, that is about $1.83M of fraud avoided
against about $0.87M of genuine sales declined (a simple extrapolation; declined sales
are not lost profit). Even if every declined dollar were lost, avoided fraud is 2.1 times larger.

# What did I do?
I analysed 1.85M card transactions in Python: 1.30M to train (Jan 2019 to Jun 2020) and
0.56M to test (Jun to Dec 2020). I tested 13 hypotheses on train and checked each on test.
A pattern counted as real only if its lift was at least 1.5, its 95% interval excluded the
overall rate, it held in test, and it had 200 or more transactions. I then simulated candidate
rules on test and built a Tableau dashboard.

# What are the key findings?
• Amount: transactions of $700 to $1,200 are 0.5% of volume but 77% of fraud dollars.

• Time: 22:00 to 03:59 is 24% of volume but 84 to 85% of fraud dollars. The night fraud
rate is 18 times the day rate (2.09% vs 0.115% in train).

• Together: night transactions of $700 to $1,200 are 0.28% of volume and 64% of fraud
dollars, with a 77% fraud rate in train (69% in test).

• Channel: online categories hold 61 to 63% of fraud dollars on 16% of transactions.

• Bursts: a compromised card is hit about 9.6 times, and 92% of fraud dollars come after
the first fraud on the card.

• Not drivers: distance, state, city size, gender and a holiday peak do not hold up.
December volume doubles but the fraud rate falls.

# What should the Risk team do?
• Flag transactions of $700 to $1,200 between 22:00 and 03:59 and hold that card for
24 hours. Expected: 85.5% of fraud dollars caught, 1.2% of genuine spend declined,
about 1.5 genuine transactions per fraud caught.

• Lower-friction option: a 6-hour hold catches 75.4% for 1.0% blocked. Use a shorter
hold or a step-up check in December, when genuine blocks tripled.

• Do not use the broad rule of all night transactions of $200 or more: similar catch
(83.6%) for five times the genuine spend declined (6.2%).

• Pilot first in shadow mode on live data, since fraud rates in these segments are higher
than is usual in practice.
