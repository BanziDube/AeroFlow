SELECT * FROM (
  SELECT c.Claim_ID, c.DATE_start, c.AMOUNT_PAID, c.AMOUNT_SAVINGS,
         SUM(ISNULL(c.AMOUNT_SAVINGS,0)) OVER (ORDER BY c.DATE_start, c.Claim_ID
              ROWS UNBOUNDED PRECEDING) AS running_savings
  FROM ocm.dbo.claims c WITH (NOLOCK)
  JOIN ocm.dbo.Benefits b WITH (NOLOCK) ON b.Benefit_ID = c.Benefit_ID
  WHERE c.MEMBER_ID = <beneficiary_member_id>
    AND c.Scheme_ID = <scheme_id>
    AND b.Benefit_Category_ID = 1558
    AND c.DATE_start >= '2026-01-01'
    AND c.Claim_Payment_ID IS NOT NULL
) x
WHERE running_savings >= 17500
ORDER BY DATE_start, Claim_ID;


SELECT * FROM ocm.dbo.claims WITH (NOLOCK)
WHERE Claim_ID IN (159914559, 159914560);


EXEC ocm.dbo.sp_helptext 'sp_Active_Member_Benefit_Category_Limit_By_ProcDate_EXP_6';
