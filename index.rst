Newbizok Tools — Free Finance Calculator Docs
=============================================

This is the documentation for `Newbizok Tools <https://tools.newbizok.com/en/>`__,
a set of free personal-finance calculators that run entirely in the browser.
There is no sign-up, no account and no server: every calculation happens in
JavaScript on the visitor's own device, and nothing typed into a page is sent
anywhere.

The library behind the calculators is open source (MIT) at
`github.com/eunopapa/newbizok-calculators
<https://github.com/eunopapa/newbizok-calculators>`__.

Why a documentation site
------------------------

A calculator is easy to use and easy to misuse. Most of the mistakes people
make with these numbers are not arithmetic mistakes — they are modelling
mistakes: comparing an APR with an APY, treating a variable savings rate as a
promise, forgetting a CD early-withdrawal penalty, or reading a retirement
projection as a forecast. These pages document the formulas the calculators
use, so the output can be checked by hand, and collect the published figures
(IRS limits, FDIC insurance rules) that the inputs depend on.

.. toctree::
   :maxdepth: 2
   :caption: Guides

   calculators
   hysa-vs-cd
   retirement-401k-roth

What is here
------------

:doc:`calculators`
   The full list of calculators, what question each one answers, and the
   inputs each one takes.

:doc:`hysa-vs-cd`
   How a high-yield savings account and a CD compare over the same term,
   including the break-even savings rate and the cost of an early CD
   withdrawal. Worked example: $10,000 at 4.25% APY vs 4.50% APY for 12
   months.

:doc:`retirement-401k-roth`
   The 2027 IRS contribution limits, how an employer match is calculated,
   how the Roth IRA income phase-out works, and what a projection at a
   constant return does and does not tell you.

Rates and figures
-----------------

Every rate shown in these pages is an example as of 8 December 2026, not an
offer from any bank. Deposit rates change daily and limits change once a
year; enter the figures your own bank or plan quotes. The calculators state
their last-updated date on each page.

Nothing here is financial, tax or investment advice. It is arithmetic with
the assumptions made visible, so that you can supply your own.
