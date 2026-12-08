High-yield savings vs CD
========================

A high-yield savings account (HYSA) pays a variable rate and lets you move
money at any time. A certificate of deposit (CD) pays a fixed rate for a
fixed term and charges a penalty if you take the money out early. The choice
comes down to two questions: which pays more over the period you care about,
and how likely is it that you will need the cash before the term ends?

The calculator for this guide is the `HYSA vs CD calculator
<https://tools.newbizok.com/en/hysa-vs-cd-calculator/>`__.

The formula
-----------

Banks advertise APY (annual percentage yield), which already includes
compounding, so the arithmetic is short:

.. math::

   \text{balance} = \text{deposit} \times (1 + \text{APY})^{\text{years}}

For $10,000 at 4.50% APY for 12 months: $10,000 × 1.045 = $10,450, so $450 of
interest. For 6 months: $10,000 × 1.045\ :sup:`0.5` = $10,222.52.

If a bank quotes a nominal interest rate instead, convert it first:
APY = (1 + rate ÷ n)\ :sup:`n` − 1, where n is the number of compounding
periods in a year. A 4.40% rate compounded daily is close to a 4.50% APY.
When both quotes are APY the compounding schedule is already inside the
number, so the two can be compared directly.

Worked example
--------------

Inputs: $10,000 opening deposit, no monthly additions, savings at 4.25% APY,
12-month CD at 4.50% APY, 3-month early-withdrawal penalty, no tax.

.. list-table::
   :header-rows: 1

   * - Term
     - Savings at 4.25% APY
     - CD at 4.50% APY
     - CD advantage
   * - 6 months
     - $210.29
     - $222.52
     - $12.24
   * - 12 months
     - $425.00
     - $450.00
     - $25.00
   * - 24 months
     - $868.06
     - $920.25
     - $52.19
   * - 36 months
     - $1,329.96
     - $1,411.66
     - $81.71
   * - 60 months
     - $2,313.47
     - $2,461.82
     - $148.35

A quarter of a percentage point on $10,000 is about $25 a year. That is what
the bank pays for locking the money up, and it is small next to the two
effects the table leaves out: a rate cut on the savings side, and the penalty
on the CD side.

What if the savings rate falls?
-------------------------------

A savings rate is not a promise. If the account pays 4.25% for six months and
then 3.50%, a 12-month deposit of $10,000 earns about $387.43 instead of
$425.00, and the CD finishes $62.57 ahead rather than $25.00.

The calculator's break-even section turns the question around: given the
savings rate today, how far can it fall before the CD wins? Nobody knows
where rates will go, so this is a way to see how much room you have, not a
forecast.

What an early withdrawal costs
------------------------------

Penalties are usually stated as a number of months or days of interest. With
a 3-month penalty on a $10,000 CD at 4.50% APY, one month of interest is
about $36.75 and the penalty is about $110.24.

.. list-table::
   :header-rows: 1

   * - Withdraw after
     - CD interest earned
     - Interest kept after penalty
   * - 1 month
     - $36.75
     - −$73.50 (the penalty reaches into the deposit)
   * - 3 months
     - $110.65
     - $0.41
   * - 6 months
     - $222.52
     - $112.28
   * - 12 months (maturity)
     - $450.00
     - $450.00

This is why money that might be needed soon — an emergency fund, for example —
usually belongs in savings, and why a CD suits money with a known date
attached to it.

Taxes
-----

Interest from both accounts is generally taxable as ordinary income in the
year it is credited, at the federal rate and, in most states, the state rate.
For a multi-year CD that means tax may be due on each year's interest even
though the money cannot be touched without a penalty. At a 22% rate, $450 of
interest leaves $351.00.

Insurance
---------

At FDIC-insured banks both accounts are covered up to $250,000 per depositor,
per insured bank, per ownership category. Credit unions are insured
separately by the NCUA, also up to $250,000 for individual accounts.
Insurance protects against a bank failure; it does not protect against a rate
change or a penalty.

Common mistakes
---------------

* Comparing an APR with an APY. Make both numbers APY, or convert them.
* Assuming the savings rate is fixed. It is variable, and a promotional rate
  may require a new account, a linked account or a minimum balance.
* Ignoring the penalty. A slightly higher CD rate is not worth it if there is
  a real chance of withdrawing early.
* Letting a CD renew automatically at maturity at whatever rate applies that
  day.

A middle route is to split the money: keep what might be needed in savings and
put the rest in a CD, or ladder several CDs so that part of the money comes
due at regular intervals.
