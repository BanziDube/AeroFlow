CREATE TABLE #t (
  MCategoryAmtLimit NUMERIC(9,2), MCategoryQtyLimit NUMERIC(9,2),
  FCategoryAmtLimit NUMERIC(9,2), FCategoryQtyLimit NUMERIC(9,2),
  HCategoryAmtLimit NUMERIC(9,2), HCategorytyLimit NUMERIC(9,2),
  MCategoryAmtLimitUsed NUMERIC(9,2), MCategoryQtyLimitUsed NUMERIC(9,2),
  FCategoryAmtLimitUsed NUMERIC(9,2), FCategoryQtyLimitUsed NUMERIC(9,2),
  HCategoryAmtLimitUsed NUMERIC(9,2), HCategoryQtyLimitUsed NUMERIC(9,2)
);

INSERT INTO #t
EXEC ocm.dbo.sp_Active_Member_Benefit_Category_Limit_By_ProcDate_EXP_6
     <beneficiary_member_id>, 1558, 1, '2026-10-22', '2026-01-01', '2026-10-22', 1, 0;

SELECT * FROM #t;
DROP TABLE #t;
