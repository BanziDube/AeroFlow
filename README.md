# AeroFlow


DECLARE @primary_member_id INT = <primary_member_id>,
        @scheme_id         INT = <scheme_id>,
        @as_at_date        DATETIME = '2026-12-03',   -- then try '2026-12-09' and '2027-01-01'
        @MEDICAL_AID_IDS   VARCHAR(100) = '5';

-- OLD join (current behaviour)
SELECT 'OLD' AS version,
       SUM(x.avail) AS otc_available
FROM (
    SELECT (CASE WHEN BL.MEMBER_AMOUNT = -1 THEN BL.FAMILY_AMOUNT ELSE BL.MEMBER_AMOUNT END)
           - SUM(c.AMOUNT_PAID) AS avail
    FROM ocm.dbo.claims C WITH (NOLOCK)
    INNER JOIN ocm.dbo.Benefits B (NOLOCK) ON C.Benefit_ID = B.Benefit_ID
    INNER JOIN ocm.dbo.Benefit_Limits BL (NOLOCK) ON B.Benefit_ID = BL.Benefit_ID
    INNER JOIN ocm.dbo.Schemes S (NOLOCK) ON C.Scheme_ID = S.Scheme_ID
    INNER JOIN ocm.dbo.Members M (NOLOCK) ON C.MEMBER_ID = M.MEMBER_ID
    INNER JOIN ocm.dbo.Primary_Members PM WITH (NOLOCK) ON M.Primary_Member_ID = PM.Primary_Member_ID
    WHERE PM.PRIMARY_MEMBER_ID = @primary_member_id
      AND C.scheme_id = @scheme_id
      AND S.MEDICAL_AID_ID IN (SELECT value_ID FROM ocm.dbo.List_ids(@MEDICAL_AID_IDS))
      AND C.DATE_start >= '01/jan/' + CAST(YEAR(@as_at_date) AS VARCHAR(4))
      AND C.DATE_start <= @as_at_date
      AND C.Claim_Payment_ID IS NOT NULL
      AND (B.Name LIKE '%Over the counter%' OR B.Name LIKE '%OTC%')
      AND B.Name NOT LIKE '%No benefit%'
    GROUP BY BL.MEMBER_AMOUNT, BL.FAMILY_AMOUNT
) x;

-- NEW join (with the fix)
SELECT 'NEW' AS version,
       SUM(x.avail) AS otc_available
FROM (
    SELECT (CASE WHEN BL.MEMBER_AMOUNT = -1 THEN BL.FAMILY_AMOUNT ELSE BL.MEMBER_AMOUNT END)
           - SUM(c.AMOUNT_PAID) AS avail
    FROM ocm.dbo.claims C WITH (NOLOCK)
    INNER JOIN ocm.dbo.Benefits B (NOLOCK) ON C.Benefit_ID = B.Benefit_ID
    INNER JOIN ocm.dbo.Benefit_Limits BL (NOLOCK) ON B.Benefit_ID = BL.Benefit_ID
        AND BL.DATE_START <= @as_at_date
        AND (BL.DATE_END IS NULL OR BL.DATE_END >= DATEADD(DAY, DATEDIFF(DAY, 0, @as_at_date), 0))
    INNER JOIN ocm.dbo.Schemes S (NOLOCK) ON C.Scheme_ID = S.Scheme_ID
    INNER JOIN ocm.dbo.Members M (NOLOCK) ON C.MEMBER_ID = M.MEMBER_ID
    INNER JOIN ocm.dbo.Primary_Members PM WITH (NOLOCK) ON M.Primary_Member_ID = PM.Primary_Member_ID
    WHERE PM.PRIMARY_MEMBER_ID = @primary_member_id
      AND C.scheme_id = @scheme_id
      AND S.MEDICAL_AID_ID IN (SELECT value_ID FROM ocm.dbo.List_ids(@MEDICAL_AID_IDS))
      AND C.DATE_start >= '01/jan/' + CAST(YEAR(@as_at_date) AS VARCHAR(4))
      AND C.DATE_start <= @as_at_date
      AND C.Claim_Payment_ID IS NOT NULL
      AND (B.Name LIKE '%Over the counter%' OR B.Name LIKE '%OTC%')
      AND B.Name NOT LIKE '%No benefit%'
    GROUP BY BL.MEMBER_AMOUNT, BL.FAMILY_AMOUNT
) x;
