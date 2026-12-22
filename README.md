SELECT SUM(c.AMOUNT_PAID)      AS paid,
       SUM(c.Savings_Amount)   AS sum_Savings_Amount,
       SUM(c.AMOUNT_SAVINGS)   AS sum_AMOUNT_SAVINGS,
       SUM(c.AMOUNT_PAID) - SUM(ISNULL(c.Savings_Amount,0))  AS paid_less_Savings_Amount,
       SUM(c.AMOUNT_PAID) - SUM(ISNULL(c.AMOUNT_SAVINGS,0))  AS paid_less_AMOUNT_SAVINGS,
       COUNT(*) AS claim_cnt
FROM ocm.dbo.claims c WITH (NOLOCK)
JOIN ocm.dbo.Benefits b WITH (NOLOCK) ON b.Benefit_ID = c.Benefit_ID
WHERE c.MEMBER_ID = <beneficiary_member_id>
  AND c.Scheme_ID = <scheme_id>
  AND b.Benefit_Category_ID = 1558
  AND c.DATE_start >= '2026-01-01'
  AND c.DATE_start <= '2026-10-22'
  AND c.Claim_Payment_ID IS NOT NULL;
