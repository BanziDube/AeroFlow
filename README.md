SELECT claim_id, date_start, amount_paid,
       ocm.dbo.ClaimsStatus3(claim_id, 0, 3, 0,
            memberstatusflags, providerstatusflags, itemstatusflags,
            referalstatusflags, authstatusflags, userstatusflags,
            benefitstatusflags, calcstatusflags, systemstatusflags, status_flags) AS status_text,
       memberstatusflags, providerstatusflags, itemstatusflags, referalstatusflags,
       authstatusflags, userstatusflags, benefitstatusflags, calcstatusflags,
       systemstatusflags, status_flags
FROM ocm.dbo.claims WITH (NOLOCK)
WHERE claim_id IN (159914559, 159914560, 160841439, 158791169);


EXEC ocm.dbo.sp_helptext 'ClaimsStatus3';


EXEC ocm.dbo.sp_helptext 'sp_Active_Member_Benefit_Category_Limit_EXP_6';
