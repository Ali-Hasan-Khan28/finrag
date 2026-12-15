# ReportLens: Requirements (v1)

## Users
- Retail investors who want quick answers from company annual reports
- Financial analysts who read many reports and need to verify numbers fast
- Finance students learning how to read annual reports

Their problem: annual reports are 100–300 pages long, full of tables and
charts, and finding one number with confidence takes too long.

## What the user can do
- Sign up and log in
- Upload their own annual report (PDF, including scanned pages)
- Choose from a library of pre-loaded annual reports of PSX-listed companies
- Ask questions in English about one report at a time
- Get an answer with citations: page number and the exact region highlighted in the PDF
- See a "needs review" label when the system is not confident
- See past conversations

## Not in v1
- Mobile app
- Urdu reports or Urdu questions
- Payments or billing
- Live stock prices
- Comparing two or more reports in one question

## Success metrics
- Answer accuracy of at least 80% on a FinQA / TAT-QA evaluation subset
- Answer returned in under 10 seconds (p95)
- Every number in an answer is backed by a verified citation
- System stays stable with 500 simulated concurrent users
