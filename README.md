claim_id	date_start	amount_paid	status_text	memberstatusflags	providerstatusflags	itemstatusflags	referalstatusflags	authstatusflags	userstatusflags	benefitstatusflags	calcstatusflags	systemstatusflags	status_flags
158791169	2026-08-29 00:00:00.000	0.00	6.6 - Member benefit limit now reached,	1	1	1	1	0	NULL	1	NULL	16384	1
159914559	2026-10-22 00:00:00.000	0.00	6.6 - Member benefit limit now reached,	1	1	1	1	0	NULL	1	NULL	16384	1
159914560	2026-10-22 00:00:00.000	0.00		1	1	258	1	1	NULL	1	NULL	1	1
160841439	2026-12-08 00:00:00.000	46.36	7.1 - Benefit (treatment) not authorised in terms of scheme rules.,	1	1	1	1	5	NULL	1	NULL	1	1



Text
  
/*  
IT Req      Developer  DATE   Change  
247943  NP    2026/08/18  Replace comma's in description with a dash to prevent splitting incorrectly  
230876  SK    2024/05/31  Change bit 208 and 209 to code 6.7 and 6.8 to cater for messages  
           Maximum of one (1) OTC script per beneficiary per 3 days and  
           Maximum of three (3) OTC scripts per beneficiary per month   
214208  DH    2022/06/15  Change to status message, @cStatusFlag_6_Benefit_Fam_Amt_Exceed,@cStatusFlag_6_Scheme_Member_Amt_Exceed - 6.6  
214208  DH    2022/06/15  Added new status for Member Benefit Limit now Reached for Status Codes 244 ; 238  
214083  DH    2022/06/01  Added new status for Maximum OTC Claim Items Per Script Reached  
214076  DH    2022/06/01  Added new status for Quantity limit now reached   
213706  DH    2022/05/26  Added new status for Benefit Script limit reached with new wording of Script limit now reached  
208946  DH    2021/12/01  remittance status not used 8.4, replaced with Authorised Price Paid  
140117  SK    2020/06/18  Fixing function name used   
139925  SK    2020/06/15  Add Inappropriate drug for gender – Declined billing rule   
133229  LM    2019/11/07  Add Status for entire claim duplication  
130926  SK    2019/09/10  Add status called Unable to process claim as Service date is in the future  
130653  SK    2019/09/04  Add new billing rule for THEBEMED    
127921  SK    2019/07/23  Rumed PSYCHOLOGISTS Z Diagnosis Code should not pay  
-----------------------------------------------------------------  
select claim_id,dbo.ClaimsStatus3 (-1  ,0,3,0,  
memberstatusflags ,  
providerstatusflags ,  
itemstatusflags ,  
referalstatusflags ,  
authstatusflags  ,  
userstatusflags  ,  
benefitstatusflags ,  
calcstatusflags  ,  
systemstatusflags  ,  
status_flags )  
from   
claims_offline (nolock)  
where claim_id  = 57727896  
and primary_member_id = 64748  
------------------------------------------------------------------  
Description:      Gets the description of the flags on claims table/remittances  
Owner:            IT  
Date Created:     Since 2004/09/16 or before  
Developer:        Amir Venter  
Usage:         Phoenix, Paragon, Reports, Remittances data generation  
*/  
CREATE FUNCTION [dbo].[ClaimsStatus3] (  
--DECLARE  
  @theClaim_ID INT,  
  @from INT,  
  @return INT,  
  @dooveridden INT,  
  
  @MemberStatusFl INT,  
  @ProviderStatusFl BIGINT,  
  @ItemStatusFl INT,  
  @ReferalStatusFl INT,  
  @AuthStatusFl INT,  
  @UserStatusFl INT,  
  @BenefitStatusFl INT,  
  @CalcStatusFl INT,  
  @SystemStatusFl INT,  
  @STATUS_FL INT  
)  
  
  
--debug  
/*SET @theClaim_ID  = 16721931--64009238  
SET @from = 0  
SET @return = 3  
SET @dooveridden = 0  
  
@MemberStatusFl int = 1,  
@ProviderStatusFl bigint = 1,  
@ItemStatusFl int = 1,  
@ReferalStatusFl int = 1,  
@AuthStatusFl int = 262145,  
@UserStatusFl int = 0,  
@BenefitStatusFl int = 1,  
@CalcStatusFl int = 0,  
@SystemStatusFl int = 268435456,  
@STATUS_FL int = 268437505  
*/  
  
--from 0 = claims  
--from 1 = claims_offline  
--return 1 = codes  
--return 2 = descriptions  
--return 3 = code - description  
  
RETURNS VARCHAR(8000)  
AS  
BEGIN  
  
  
  
DECLARE @tblStatusCode TABLE (Code VARCHAR(50))  
  
BEGIN  
 DECLARE @memStatus      INT  
 DECLARE @provStatus     INT  
 DECLARE @itemStatus     INT  
 DECLARE @refStatus      INT  
  
 DECLARE @authStatus     INT  
 DECLARE @userStatus     INT  
 DECLARE @benStatus      INT  
 DECLARE @calcStatus     INT  
 DECLARE @sysStatus      INT  
 DECLARE @status         INT  
 DECLARE @claim_id       INT  
  
 DECLARE @res             VARCHAR(8000)  
 SET @res             = ''  
  
 DECLARE @cStatusFlag_ReadyToPost                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_ClaimIsStale                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_BenefitRequiresAuthorisation   NUMERIC(9,1)  
 DECLARE @cStatusFlag_BenefitRequiresReferral        NUMERIC(9,1)  
 DECLARE @cStatusFlag_SchemeExclusion                NUMERIC(9,1)  
 DECLARE @cStatusFlag_MemberExclusion                NUMERIC(9,1)  
 DECLARE @cStatusFlag_AmountLimitExceeded            NUMERIC(9,1)  
 DECLARE @cStatusFlag_QuantityLimitExceeded          NUMERIC(9,1)  
 DECLARE @cStatusFlag_NotOnFormulary                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_SupervisorRequired             NUMERIC(9,1)  
 DECLARE @cStatusFlag_Duplicate                      NUMERIC(9,1)  
 DECLARE @cStatusFlag_ExceedsScaleOfBenefits         NUMERIC(9,1)  
 DECLARE @cStatusFlag_ProviderNotOnScheme            NUMERIC(9,1)  
 DECLARE @cStatusFlag_ProvidersNotInSameIPA          NUMERIC(9,1)  
 DECLARE @cStatusFlag_ProvidersNotInSamePG           NUMERIC(9,1)  
 DECLARE @cStatusFlag_Overriden                      NUMERIC(9,1)  
 DECLARE @cStatusFlag_ValidDuplicate                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_MemberNotOnScheme              NUMERIC(9,1)  
 DECLARE @cStatusFlag_MemberTerminated               NUMERIC(9,1)  
 DECLARE @cStatusFlag_MemberSuspended                NUMERIC(9,1)  
 DECLARE @cStatusFlag_AuthorisedItem                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_AuthorisedSundry               NUMERIC(9,1)  
 DECLARE @cStatusFlag_AuthorisationFailed            NUMERIC(9,1)  
 DECLARE @cStatusFlag_BenefitNotFound                NUMERIC(9,1)  
 DECLARE @cStatusFlag_ItemNotFound                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_MemberNotFound                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_ProviderNotFound               NUMERIC(9,1)  
 DECLARE @cStatusFlag_SchemeNotFound                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_IsDiagnosis                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_IsCopayment                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_Tariff_Correction              NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_0_Member_Postable                        NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_UnPostable                      NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Not_Found                       NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Not_Found_Overide               NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Not_On_Plan                     NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Not_On_Plan_Overriden           NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Suspended                       NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Suspended_Overriden             NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_In_Waiting_Period               NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_In_Waiting_Period_Overriden     NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_has_dual_coverage               NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Primary_Dual_Coverage                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Secondary_Dual_Coverage                NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_13_Unused                              NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_14_Unused                              NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Too_Many_Members_Found          NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Member_Savings_Amount_Exceeded         NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_Paid_from_Member_Savings               NUMERIC(9,1)  
 DECLARE @cStatusFlag_0_InsufficientDocumentation     NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_1_Provider_Postable      NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_UnPostable      NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Not_Found      NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_not_active      NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_not_active_Override    NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Not_Nominated     NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Not_Nominated_Override   NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Not_PPG       NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Not_PPG_Overriden    NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_No_Contract      NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_No_Contract_Override   NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Service_Provider_Not_Found    NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Service_Provider_not_active    NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Service_Provider_not_active_Override  NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Group_Savings     NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Too_Many_Providers_Found     NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Too_Many_Billing_Providers_Found   NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Too_Many_Servcie_Providers_Found   NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_ProviderClaimedFullPaid     NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_PPORepricingApplied          NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Dispensing_License                     NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_NotPPN                               NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_PatNotResp                            NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_KB                                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_1_Provider_Under_Investigation    NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_3_Referal_Postable                          NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_UnPostable                        NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Provider_Not_Found                NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_No_Referral_No                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Invalid_Referral                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Invalid_Overriden                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_No_Matching_Consult               NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_No_Consult_Overriden              NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Not_Nominated_Provider            NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Nominated_Provider_Overriden      NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Not_Nominated_Provider_PPG        NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Referal_Nominated_Provider_PPG_Overriden  NUMERIC(9,1)  
 DECLARE @cStatusFlag_3_Too_many_Providers                        NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_4_Authorisation_Postable                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorisation_UnPostable                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorisation_Not_Found                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorisation_Not_Found_Overriden        NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Within_Dates                         NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Within_Dates_Overriden               NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorisation_Not_Accepted               NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorisation_Not_Accepted_Overriden     NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Authorised_Item                      NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Authorised_Item_Overriden            NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Authorised_Provider                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Not_Authorised_Provider_Overriden        NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Amount_Exceeded               NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Amount_Exceeded_overriden     NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Qty_Exceeded                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Qty_Exceeded_overriden        NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Admitting_Provider            NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Referring_Provider            NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Provider                      NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Toomany_Authorisations_Found             NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Repeats_Exceeded              NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Repeats_Exceeded_Overriden    NUMERIC(9,1)  
 DECLARE @cStatusFlag_4_Authorised_Item_price_paid       NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_5_Benefit_Postable                         NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_UnPostable                       NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Not_Found                        NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Requires_Referral                NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Requires_Referral_Overriden      NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Requires_Authorisation           NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Requires_Authorisation_Overriden NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Stale                            NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Stale_Overriden                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_SCRIPT_Limit_reached             NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Too_Many_Found                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Subrogation_Found                        NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Subrogation_Found_Overriden              NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_NO_Benefit                               NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_RT_Invalid_Chronic                       NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_RT_Invalid_Acute                         NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_OTC_Script_Per_N_Days_Reached           NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_OTC_N_Scripts_Per_Month_Reached          NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_OTC_N_Lines_Per_Script_Reached           NUMERIC(9,1)  
 DECLARE @cStatusFlag_5_Benefit_Repeat_Reached                   NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_6_Claim_postable                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Error                            NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Drug_Price_Not_Found             NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Too_Many_Drug_Prices_Found       NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Tariff_Price_Not_Found           NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Too_Many_Tariff_Prices_Found     NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Duplicate_Claim                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Duplicate_Claim_Overriden        NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Doctor_Hopping                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Doctor_Hopping_Overriden         NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Scheme_Member_Amt_Exceed         NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Scheme_Member_qty_Exceed   NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Scheme_Fam_Amt_Exceed            NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Scheme_Fam_qty_Exceed            NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Category_Member_Amt_Exceed       NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Category_Member_qty_Exceed       NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Category_Fam_Amt_Exceed          NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Category_Fam_qty_Exceed          NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_Member_Amt_Exceed        NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_Member_qty_Exceed        NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_Fam_Amt_Exceed           NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_Fam_qty_Exceed           NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_Amount_Limit_Override    NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Benefit_QTy_Limit_Override       NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Threshold_Applied                NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Savings_withdraw                 NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Savings_overdrawn                NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_Savings_overdrawn_overriden      NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_ExceedScaleofBenefit             NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_LimitOverriden                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_ClaimedPriceCharged              NUMERIC(9,1)  
 DECLARE @cStatusFlag_6_PriceModified                    NUMERIC(9,1)  
  
 DECLARE @cStatusFlag_7_TSPrevClaimNoMatch    NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PSInvalid      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_TSInvalid      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_TSNoReport      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PSNoReport      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_IncorrectDiagnosis    NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_IncorrectCPT      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_NotMatchingDiagnosisCPT   NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PossibleMVA      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PossibleMVA_overriden   NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PossibleIOD      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PossibleIOD_overriden   NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_NoBenefit_Non_Network_Provider NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PPO_Discount      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_Lifetime_Maximum_reached   NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_Benefit_Lifetime_Maximum_reached NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_CoordinationOFBenefits   NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_IneligablePCarrierPaidAmount  NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_Primary_EOB_needed    NUMERIC(9,1)  
 DECLARE @cNone1           INT  
 DECLARE @cStatusFlag_7_Waiting_feedback     NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_NoBenefit      NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_NonCoveredService    NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_PaidPerPlanAllowance    NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_CompleteClaim     NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_RoutineServices     NUMERIC(9,1)  
 DECLARE @cStatusFlag_7_NonERuseofER      NUMERIC(9,1)  
  
 --{0-31}  
 DECLARE @StatusFlag_ReadyToPost                    NUMERIC(9,1)  
 DECLARE @StatusFlag_ClaimIsStale                   NUMERIC(9,1)  
 DECLARE @StatusFlag_BenefitRequiresAuthorisation   NUMERIC(9,1)  
 DECLARE @StatusFlag_BenefitRequiresReferral        NUMERIC(9,1)  
 DECLARE @StatusFlag_SchemeExclusion                NUMERIC(9,1)  
 DECLARE @StatusFlag_MemberExclusion                NUMERIC(9,1)  
 DECLARE @StatusFlag_AmountLimitExceeded            NUMERIC(9,1)  
 DECLARE @StatusFlag_QuantityLimitExceeded          NUMERIC(9,1)  
 DECLARE @StatusFlag_NotOnFormulary                 NUMERIC(9,1)  
 DECLARE @StatusFlag_SupervisorRequired             NUMERIC(9,1)  
 DECLARE @StatusFlag_Duplicate                      NUMERIC(9,1)  
 DECLARE @StatusFlag_ExceedsScaleOfBenefits         NUMERIC(9,1)  
 DECLARE @StatusFlag_ProviderNotOnScheme            NUMERIC(9,1)  
 DECLARE @StatusFlag_ProvidersNotInSameIPA          NUMERIC(9,1)  
 DECLARE @StatusFlag_ProvidersNotInSamePG           NUMERIC(9,1)  
 DECLARE @StatusFlag_Overriden                      NUMERIC(9,1)  
 DECLARE @StatusFlag_ValidDuplicate                 NUMERIC(9,1)  
 DECLARE @StatusFlag_MemberNotOnScheme              NUMERIC(9,1)  
 DECLARE @StatusFlag_MemberTerminated               NUMERIC(9,1)  
 DECLARE @StatusFlag_MemberSuspended                NUMERIC(9,1)  
 DECLARE @StatusFlag_AuthorisedItem                 NUMERIC(9,1)  
 DECLARE @StatusFlag_AuthorisedSundry               NUMERIC(9,1)  
 DECLARE @StatusFlag_AuthorisationFailed            NUMERIC(9,1)  
 DECLARE @StatusFlag_BenefitNotFound                NUMERIC(9,1)  
 DECLARE @StatusFlag_ItemNotFound                   NUMERIC(9,1)  
 DECLARE @StatusFlag_MemberNotFound                 NUMERIC(9,1)  
 DECLARE @StatusFlag_ProviderNotFound               NUMERIC(9,1)  
 DECLARE @StatusFlag_SchemeNotFound                 NUMERIC(9,1)  
 DECLARE @StatusFlag_IsDiagnosis                    NUMERIC(9,1)  
 DECLARE @StatusFlag_IsCopayment                    NUMERIC(9,1)  
 DECLARE @StatusFlag_Tariff_Correction              NUMERIC(9,1)  
  
 SET @StatusFlag_ReadyToPost                    = 0  
 SET @StatusFlag_ClaimIsStale                   = 1  
 SET @StatusFlag_BenefitRequiresAuthorisation   = 2  
 SET @StatusFlag_BenefitRequiresReferral        = 3  
 SET @StatusFlag_SchemeExclusion                = 4  
 SET @StatusFlag_MemberExclusion                = 5  
 SET @StatusFlag_AmountLimitExceeded            = 6  
 SET @StatusFlag_QuantityLimitExceeded          = 7  
 SET @StatusFlag_NotOnFormulary                 = 8  
 SET @StatusFlag_SupervisorRequired             = 9  
 SET @StatusFlag_Duplicate                      = 10  
 SET @StatusFlag_ExceedsScaleOfBenefits         = 11  
 SET @StatusFlag_ProviderNotOnScheme            = 12  
 SET @StatusFlag_ProvidersNotInSameIPA          = 13  
 SET @StatusFlag_ProvidersNotInSamePG           = 14  
 SET @StatusFlag_Overriden                      = 15  
 SET @StatusFlag_ValidDuplicate                 = 16  
 SET @StatusFlag_MemberNotOnScheme              = 17  
 SET @StatusFlag_MemberTerminated               = 18  
 SET @StatusFlag_MemberSuspended                = 19  
 SET @StatusFlag_AuthorisedItem                 = 20  
 SET @StatusFlag_AuthorisedSundry               = 21  
 SET @StatusFlag_AuthorisationFailed            = 22  
 SET @StatusFlag_BenefitNotFound                = 23  
 SET @StatusFlag_ItemNotFound                   = 24  
 SET @StatusFlag_MemberNotFound                 = 25  
 SET @StatusFlag_ProviderNotFound               = 26  
 SET @StatusFlag_SchemeNotFound                 = 27  
 SET @StatusFlag_IsDiagnosis                    = 28  
 SET @StatusFlag_IsCopayment                    = 29  
 SET @StatusFlag_Tariff_Correction              = 30  
 --set @StatusFlag_InsufficientDocumentation      = 31  
  
  
 SET @cStatusFlag_ReadyToPost                    = 0  
 SET @cStatusFlag_ClaimIsStale                   = 4.1  
 SET @cStatusFlag_BenefitRequiresAuthorisation   = 7.1  
 SET @cStatusFlag_BenefitRequiresReferral        = 7.2  
 SET @cStatusFlag_SchemeExclusion                = 2.1  
 SET @cStatusFlag_MemberExclusion                = 2.1  
 SET @cStatusFlag_AmountLimitExceeded            = 5.1  
 SET @cStatusFlag_QuantityLimitExceeded          = 5.3  
 SET @cStatusFlag_NotOnFormulary                 = 2.1  
 SET @cStatusFlag_SupervisorRequired             = 9  
 SET @cStatusFlag_Duplicate                      = 3.1  
 SET @cStatusFlag_ExceedsScaleOfBenefits         = 8.1  
 SET @cStatusFlag_ProviderNotOnScheme            = 9.1  
 SET @cStatusFlag_ProvidersNotInSameIPA          = 9.1  
 SET @cStatusFlag_ProvidersNotInSamePG           = 9.1  
 SET @cStatusFlag_Overriden                      = 15  
 SET @cStatusFlag_ValidDuplicate                 = 16  
 SET @cStatusFlag_MemberNotOnScheme              = 1.4  
 SET @cStatusFlag_MemberTerminated               = 1.1  
 SET @cStatusFlag_MemberSuspended        = 1.2  
 SET @cStatusFlag_AuthorisedItem                 = 20  
 SET @cStatusFlag_AuthorisedSundry               = 21  
 SET @cStatusFlag_AuthorisationFailed            = 7.3  
 SET @cStatusFlag_BenefitNotFound                = 23  
 SET @cStatusFlag_ItemNotFound                   = 24  
 SET @cStatusFlag_MemberNotFound                 = 1.4  
 SET @cStatusFlag_ProviderNotFound               = 9.3  
 SET @cStatusFlag_SchemeNotFound                 = 27  
 SET @cStatusFlag_IsDiagnosis                    = 28  
 SET @cStatusFlag_IsCopayment                    = 6.1  
 SET @cStatusFlag_Tariff_Correction              = 30  
 --set @cStatusFlag_InsufficientDocumentation      = 15.1--31  
  
 --{32-63}  
 DECLARE @StatusFlag_0_Member_Postable                        INT  
 DECLARE @StatusFlag_0_Member_UnPostable                      INT  
 DECLARE @StatusFlag_0_Member_Not_Found                       INT  
 DECLARE @StatusFlag_0_Member_Not_Found_Overide               INT  
 DECLARE @StatusFlag_0_Member_Not_On_Plan                     INT  
 DECLARE @StatusFlag_0_Member_Not_On_Plan_Overriden           INT  
 DECLARE @StatusFlag_0_Member_Suspended                       INT  
 DECLARE @StatusFlag_0_Member_Suspended_Overriden             INT  
 DECLARE @StatusFlag_0_Member_In_Waiting_Period               INT  
 DECLARE @StatusFlag_0_Member_In_Waiting_Period_Overriden     INT  
 DECLARE @StatusFlag_0_Member_has_dual_coverage               INT  
 DECLARE @StatusFlag_0_Primary_Dual_Coverage                  INT  
 DECLARE @StatusFlag_0_Secondary_Dual_Coverage                INT  
 DECLARE @StatusFlag_0_13_Unused                              INT  
 DECLARE @StatusFlag_0_14_Unused                              INT  
 DECLARE @StatusFlag_0_Member_Too_Many_Members_Found          INT  
 DECLARE @StatusFlag_0_Member_Savings_Amount_Exceeded         INT  
 DECLARE @StatusFlag_0_Paid_from_Member_Savings               INT  
 DECLARE @Statusflag_0_InsufficientDocumentation     INT  
  
 SET @StatusFlag_0_Member_Postable              = 0  
 SET @StatusFlag_0_Member_UnPostable                     = 1  
 SET @StatusFlag_0_Member_Not_Found                      = 2  
 SET @StatusFlag_0_Member_Not_Found_Overide              = 3  
 SET @StatusFlag_0_Member_Not_On_Plan                    = 4  
 SET @StatusFlag_0_Member_Not_On_Plan_Overriden          = 5  
 SET @StatusFlag_0_Member_Suspended                      = 6  
 SET @StatusFlag_0_Member_Suspended_Overriden            = 7  
 SET @StatusFlag_0_Member_In_Waiting_Period              = 8  
 SET @StatusFlag_0_Member_In_Waiting_Period_Overriden    = 9  
 SET @StatusFlag_0_Member_has_dual_coverage              = 10  
 SET @StatusFlag_0_Primary_Dual_Coverage                 = 11  
 SET @StatusFlag_0_Secondary_Dual_Coverage               = 12  
 SET @StatusFlag_0_13_Unused        = 13  
 SET @StatusFlag_0_14_Unused                             = 14  
 SET @StatusFlag_0_Member_Too_Many_Members_Found         = 15  
 SET @StatusFlag_0_Member_Savings_Amount_Exceeded        = 16  
 SET @StatusFlag_0_Paid_from_Member_Savings              = 17  
 SET @Statusflag_0_InsufficientDocumentation    = 18  
  
 SET @cStatusFlag_0_Member_Postable      = 0 + 32  
 SET @cStatusFlag_0_Member_UnPostable                    = 1 + 32  
 SET @cStatusFlag_0_Member_Not_Found                     = 1.4--2 + 32  
 SET @cStatusFlag_0_Member_Not_Found_Overide             = 3 + 32  
 SET @cStatusFlag_0_Member_Not_On_Plan                   = 1.1--4 + 32  
 SET @cStatusFlag_0_Member_Not_On_Plan_Overriden         = 5 + 32  
 SET @cStatusFlag_0_Member_Suspended                     = 1.2--6 + 32  
 SET @cStatusFlag_0_Member_Suspended_Overriden           = 7 + 32  
 SET @cStatusFlag_0_Member_In_Waiting_Period             = 1.3--8 + 32  
 SET @cStatusFlag_0_Member_In_Waiting_Period_Overriden   = 9 + 32  
 SET @cStatusFlag_0_Member_has_dual_coverage             = 10 + 32  
 SET @cStatusFlag_0_Primary_Dual_Coverage                = 11 + 32  
 SET @cStatusFlag_0_Secondary_Dual_Coverage              = 12 + 32  
 SET @cStatusFlag_0_13_Unused                            = 13 + 32  
 SET @cStatusFlag_0_14_Unused                            = 14 + 32  
 SET @cStatusFlag_0_Member_Too_Many_Members_Found        = 15 + 32  
 SET @cStatusFlag_0_Member_Savings_Amount_Exceeded       = 5.2--16 + 32  
 SET @cStatusFlag_0_Paid_from_Member_Savings             = 17 + 32  
 SET @cStatusFlag_0_InsufficientDocumentation   = 15.1 --18 + 32  
  
 --{64-95}  
 DECLARE @StatusFlag_1_Provider_Postable                      INT  
 DECLARE @StatusFlag_1_Provider_UnPostable                    INT  
 DECLARE @StatusFlag_1_Provider_Not_Found                     INT  
 DECLARE @StatusFlag_1_Provider_not_active                    INT  
 DECLARE @StatusFlag_1_Provider_not_active_Override           INT  
 DECLARE @StatusFlag_1_Provider_Not_Nominated                 INT  
 DECLARE @StatusFlag_1_Provider_Not_Nominated_Override        INT  
 DECLARE @StatusFlag_1_Provider_Not_PPG                       INT  
 DECLARE @StatusFlag_1_Provider_Not_PPG_Overriden             INT  
 DECLARE @StatusFlag_1_Provider_No_Contract                   INT  
 DECLARE @StatusFlag_1_Provider_No_Contract_Override          INT  
 DECLARE @StatusFlag_1_Service_Provider_Not_Found             INT  
 DECLARE @StatusFlag_1_Service_Provider_not_active            INT  
 DECLARE @StatusFlag_1_Service_Provider_not_active_Override   INT  
 DECLARE @StatusFlag_1_Provider_Group_Savings                 INT  
 DECLARE @StatusFlag_1_Too_Many_Providers_Found               INT  
 DECLARE @StatusFlag_1_Too_Many_Billing_Providers_Found       INT  
 DECLARE @StatusFlag_1_Too_Many_Servcie_Providers_Found       INT  
 DECLARE @StatusFlag_1_ProviderClaimedFullPaid                INT  
 DECLARE @StatusFlag_1_PPORepricingApplied                    INT  
 DECLARE @StatusFlag_1_Dispensing_License                     INT  
 DECLARE @StatusFlag_1_NotPPN                                INT  
 DECLARE @StatusFlag_1_PatNotResp                             INT  
 DECLARE @StatusFlag_1_KB                     INT  
 DECLARE @StatusFlag_1_Provider_Under_investigation           INT  
  
 SET @StatusFlag_1_Provider_Postable      = 0  
 SET @StatusFlag_1_Provider_UnPostable                   = 1  
 SET @StatusFlag_1_Provider_Not_Found                    = 2  
 SET @StatusFlag_1_Provider_not_active                   = 3  
 SET @StatusFlag_1_Provider_not_active_Override          = 4  
 SET @StatusFlag_1_Provider_Not_Nominated                = 5  
 SET @StatusFlag_1_Provider_Not_Nominated_Override       = 6  
 SET @StatusFlag_1_Provider_Not_PPG                      = 7  
 SET @StatusFlag_1_Provider_Not_PPG_Overriden            = 8  
 SET @StatusFlag_1_Provider_No_Contract                  = 9  
 SET @StatusFlag_1_Provider_No_Contract_Override         = 10  
 SET @StatusFlag_1_Service_Provider_Not_Found            = 11  
 SET @StatusFlag_1_Service_Provider_not_active           = 12  
 SET @StatusFlag_1_Service_Provider_not_active_Override  = 13  
 SET @StatusFlag_1_Provider_Group_Savings                = 14  
 SET @StatusFlag_1_Too_Many_Providers_Found              = 15  
 SET @StatusFlag_1_Too_Many_Billing_Providers_Found      = 16  
 SET @StatusFlag_1_Too_Many_Servcie_Providers_Found      = 17  
 SET @StatusFlag_1_ProviderClaimedFullPaid               = 18  
 SET @StatusFlag_1_PPORepricingApplied                   = 19  
 SET @StatusFlag_1_Dispensing_License                 = 20  
 SET @StatusFlag_1_NotPPN                        = 21  
 SET @StatusFlag_1_PatNotResp                        = 22  
 SET @StatusFlag_1_KB                                = 23  
 SET @StatusFlag_1_Provider_Under_Investigation          = 24  
  
 SET @cStatusFlag_1_Provider_Postable     = 0 + 64  
 SET @cStatusFlag_1_Provider_UnPostable     = 1 + 64  
 SET @cStatusFlag_1_Provider_Not_Found     = 9.3--2 + 64  
 SET @cStatusFlag_1_Provider_not_active     = 11.3--3 + 64  
 SET @cStatusFlag_1_Provider_not_active_Override   = 4 + 64  
 SET @cStatusFlag_1_Provider_Not_Nominated    = 9.1--5 + 64  
 SET @cStatusFlag_1_Provider_Not_Nominated_Override  = 6 + 64  
 SET @cStatusFlag_1_Provider_Not_PPG      = 9.1--7 + 64  
 SET @cStatusFlag_1_Provider_Not_PPG_Overriden   = 8 + 64  
 SET @cStatusFlag_1_Provider_No_Contract     = 9.2--9 + 64  
 SET @cStatusFlag_1_Provider_No_Contract_Override  = 10 + 64  
 SET @cStatusFlag_1_Service_Provider_Not_Found           = 11 + 64  
 SET @cStatusFlag_1_Service_Provider_not_active          = 12 + 64  
 SET @cStatusFlag_1_Service_Provider_not_active_Override = 13 + 64  
 SET @cStatusFlag_1_Provider_Group_Savings               = 13.1  
 SET @cStatusFlag_1_Too_Many_Providers_Found             = 15 + 64  
 SET @cStatusFlag_1_Too_Many_Billing_Providers_Found     = 16 + 64  
 SET @cStatusFlag_1_Too_Many_Servcie_Providers_Found     = 17 + 64  
 SET @cStatusFlag_1_ProviderClaimedFullPaid              = 18 + 64  
 SET @cStatusFlag_1_PPORepricingApplied               = 13.2  
 SET @cStatusFlag_1_Dispensing_License             = 11.1--20 + 64  
 SET @cStatusFlag_1_NotPPN                  = 12.1  
 SET @cStatusFlag_1_PatNotResp                  = 12.2  
 SET @cStatusFlag_1_KB                    = 14.1 --23 + 64  
 SET @cStatusFlag_1_Provider_Under_Investigation      = 11.2 --24 + 64  
  
 /*--------------------->> ITEM FLAG STATUS >>---------------------*/  
 DECLARE @StatusFlag_2_Item_Postable                     INT  
 DECLARE @StatusFlag_2_Item_UnPostable                   INT  
 DECLARE @StatusFlag_2_Item_Not_Found                    INT  
 DECLARE @StatusFlag_2_Modifier_Not_Found                INT  
 DECLARE @StatusFlag_2_Item_Member_Exclusion             INT  
 DECLARE @StatusFlag_2_Item_Member_Exclusion_Overriden   INT  
 DECLARE @StatusFlag_2_Item_Plan_Exclusion               INT  
 DECLARE @StatusFlag_2_Item_Plan_Exclusion_Overriden     INT  
 DECLARE @StatusFlag_2_Item_Too_Many_Found               INT  
 DECLARE @StatusFlag_2_Item_within_Interval              INT  
 DECLARE @StatusFlag_2_Item_within_Interval_Overriden    INT  
 DECLARE @StatusFlag_2_Item_Incorrect_Gender             INT  
 DECLARE @StatusFlag_2_Item_Incorrect_Gender_Overriden   INT  
 DECLARE @StatusFlag_2_Item_not_auto_processable         INT  
 DECLARE @StatusFlag_2_Item_MMAP_Applied                 INT  
 DECLARE @StatusFlag_2_Item_Discontinued                 INT  
 DECLARE @StatusFlag_2_Item_Active_Drug_Duplicate        INT  
 DECLARE @StatusFlag_2_Item_Therapeutic_Drug_Duplicate   INT  
 DECLARE @StatusFlag_2_Item_Gender_Constrained           INT  
 DECLARE @StatusFlag_2_Item_Age_Constrained              INT  
 DECLARE @StatusFlag_2_Item_Inappropriate_Quantity  INT  
 DECLARE @StatusFlag_2_Item_Within_Day_Supply   INT  
 DECLARE @StatusFlag_2_Item_Consults_Exceeded   INT  
 DECLARE @StatusFlag_2_Item_Code_Incorrect    INT  
 DECLARE @StatusFlag_2_Item_GP_Limit_Exceeded   INT  
 DECLARE @StatusFlag_2_Item_Service_Date_In_Future  INT  
 DECLARE @StatusFlag_2_Claim_Inside_Claim_Duplicate  INT  
 DECLARE @StatusFlag_2_Item_Gender_Incorrect    INT  
   
  
 SET @StatusFlag_2_Item_Postable                     = 0;  
 SET @StatusFlag_2_Item_UnPostable                   = 1;  
 SET @StatusFlag_2_Item_Not_Found                    = 2;  
 SET @StatusFlag_2_Modifier_Not_Found                = 3;  
 SET @StatusFlag_2_Item_Member_Exclusion             = 4;  
 SET @StatusFlag_2_Item_Member_Exclusion_Overriden   = 5;  
 SET @StatusFlag_2_Item_Plan_Exclusion               = 6;  
 SET @StatusFlag_2_Item_Plan_Exclusion_Overriden     = 7;  
 SET @StatusFlag_2_Item_Too_Many_Found               = 8;  
 SET @StatusFlag_2_Item_within_Interval              = 9;  
 SET @StatusFlag_2_Item_within_Interval_Overriden    = 10;  
 SET @StatusFlag_2_Item_Incorrect_Gender             = 11;  
 SET @StatusFlag_2_Item_Incorrect_Gender_Overriden   = 12;  
 SET @StatusFlag_2_Item_not_auto_processable         = 13;  
 SET @StatusFlag_2_Item_MMAP_Applied                 = 14;  
 SET @StatusFlag_2_Item_Discontinued                 = 15;  
 SET @StatusFlag_2_Item_Active_Drug_Duplicate        = 16;  
 SET @StatusFlag_2_Item_Therapeutic_Drug_Duplicate   = 17;  
 SET @StatusFlag_2_Item_Gender_Constrained           = 18;  
 SET @StatusFlag_2_Item_Age_Constrained              = 19;  
 SET @StatusFlag_2_Item_Inappropriate_Quantity  = 20  
 SET @StatusFlag_2_Item_Within_Day_Supply   = 21  
 SET @StatusFlag_2_Item_Consults_Exceeded   = 22  
 SET @StatusFlag_2_Item_Code_Incorrect    = 23  
 SET @StatusFlag_2_Item_GP_Limit_Exceeded   = 24  
 SET @StatusFlag_2_Item_Service_Date_In_Future  = 25  
 SET @StatusFlag_2_Claim_Inside_Claim_Duplicate  = 27  
 SET @StatusFlag_2_Item_Gender_Incorrect    = 28  
   
  
 DECLARE @cStatusFlag_2_Item_Postable                    NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_UnPostable                  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Not_Found                   NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Modifier_Not_Found               NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Member_Exclusion            NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Member_Exclusion_Overriden  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Plan_Exclusion              NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Plan_Exclusion_Overriden    NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Too_Many_Found              NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_within_Interval             NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_within_Interval_Overriden   NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Incorrect_Gender            NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Incorrect_Gender_Overriden  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_not_auto_processable        NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_MMAP_Applied                NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Discontinued                NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Active_Drug_Duplicate       NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Therapeutic_Drug_Duplicate  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Gender_Constrained          NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Age_Constrained             NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Inappropriate_Quantity  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Within_Day_Supply   NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Consults_Exceeded   NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Code_Incorrect    NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_GP_Limit_Exceeded   NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Service_Date_In_Future  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Claim_Inside_Claim_Duplicate  NUMERIC(9,1)  
 DECLARE @cStatusFlag_2_Item_Gender_Incorrect   NUMERIC(9,1)  
  
 SET @cStatusFlag_2_Item_Postable                        = 0 + 96  
 SET @cStatusFlag_2_Item_UnPostable                      = 1 + 96  
 SET @cStatusFlag_2_Item_Not_Found      = 2 + 96  
 SET @cStatusFlag_2_Modifier_Not_Found                   = 3 + 96  
 SET @cStatusFlag_2_Item_Member_Exclusion                = 2.1--4 + 96  
 SET @cStatusFlag_2_Item_Member_Exclusion_Overriden      = 5 + 96  
 SET @cStatusFlag_2_Item_Plan_Exclusion                  = 2.1--6 + 96  
 SET @cStatusFlag_2_Item_Plan_Exclusion_Overriden        = 7 + 96  
 SET @cStatusFlag_2_Item_Too_Many_Found                  = 8 + 96  
 SET @cStatusFlag_2_Item_within_Interval                 = 9 + 96  
 SET @cStatusFlag_2_Item_within_Interval_Overriden       = 10 + 96  
 SET @cStatusFlag_2_Item_Incorrect_Gender                = 5.4--11 + 96  
 SET @cStatusFlag_2_Item_Incorrect_Gender_Overriden      = 12 + 96  
 SET @cStatusFlag_2_Item_not_auto_processable            = 13 + 96  
 SET @cStatusFlag_2_Item_MMAP_Applied                    = 8.2--14 + 96  
 SET @cStatusFlag_2_Item_Discontinued                    = 15 + 96  
 SET @cStatusFlag_2_Item_Active_Drug_Duplicate           = 16 + 96  
 SET @cStatusFlag_2_Item_Therapeutic_Drug_Duplicate      = 17 + 96  
 SET @cStatusFlag_2_Item_Gender_Constrained              = 18 + 96  
 SET @cStatusFlag_2_Item_Age_Constrained                 = 19 + 96  
 SET @cStatusFlag_2_Item_Inappropriate_Quantity   = 8.6  
 SET @cStatusFlag_2_Item_Within_Day_Supply    = 3.2  
 SET @cStatusFlag_2_Item_Consults_Exceeded    = 3.3  
 SET @cStatusFlag_2_Item_Code_Incorrect     = 3.4  
 SET @cStatusFlag_2_Item_GP_Limit_Exceeded    = 3.5  
 SET @cStatusFlag_2_Item_Service_Date_In_Future   = 3.6  
 SET @cStatusFlag_2_Claim_Inside_Claim_Duplicate   = 4.2  
 SET @cStatusFlag_2_Item_Gender_Incorrect    = 4.3  
  
 --{128-159}  
 DECLARE @StatusFlag_3_Referal_Postable                          INT  
 DECLARE @StatusFlag_3_Referal_UnPostable                        INT  
 DECLARE @StatusFlag_3_Referal_Provider_Not_Found                INT  
 DECLARE @StatusFlag_3_Referal_No_Referral_No                    INT  
 DECLARE @StatusFlag_3_Referal_Invalid_Referral                  INT  
 DECLARE @StatusFlag_3_Referal_Invalid_Overriden                 INT  
 DECLARE @StatusFlag_3_Referal_No_Matching_Consult               INT  
 DECLARE @StatusFlag_3_Referal_No_Consult_Overriden              INT  
 DECLARE @StatusFlag_3_Referal_Not_Nominated_Provider            INT  
 DECLARE @StatusFlag_3_Referal_Nominated_Provider_Overriden      INT  
 DECLARE @StatusFlag_3_Referal_Not_Nominated_Provider_PPG        INT  
 DECLARE @StatusFlag_3_Referal_Nominated_Provider_PPG_Overriden  INT  
 DECLARE @StatusFlag_3_Too_many_Providers                        INT  
  
 SET @StatusFlag_3_Referal_Postable                          = 0  
 SET @StatusFlag_3_Referal_UnPostable                        = 1  
 SET @StatusFlag_3_Referal_Provider_Not_Found                = 2  
 SET @StatusFlag_3_Referal_No_Referral_No                    = 3  
 SET @StatusFlag_3_Referal_Invalid_Referral                  = 4  
 SET @StatusFlag_3_Referal_Invalid_Overriden                 = 5  
 SET @StatusFlag_3_Referal_No_Matching_Consult               = 6  
 SET @StatusFlag_3_Referal_No_Consult_Overriden              = 7  
 SET @StatusFlag_3_Referal_Not_Nominated_Provider            = 8  
 SET @StatusFlag_3_Referal_Nominated_Provider_Overriden      = 9  
 SET @StatusFlag_3_Referal_Not_Nominated_Provider_PPG        = 10  
 SET @StatusFlag_3_Referal_Nominated_Provider_PPG_Overriden  = 11  
 SET @StatusFlag_3_Too_many_Providers                        = 12  
  
 SET @cStatusFlag_3_Referal_Postable                          = 0 + 128  
 SET @cStatusFlag_3_Referal_UnPostable                        = 1 + 128  
 SET @cStatusFlag_3_Referal_Provider_Not_Found                = 9.4--2 + 128  
 SET @cStatusFlag_3_Referal_No_Referral_No                    = 7.2--3 + 128  
 SET @cStatusFlag_3_Referal_Invalid_Referral                  = 4 + 128  
 SET @cStatusFlag_3_Referal_Invalid_Overriden                 = 5 + 128  
 SET @cStatusFlag_3_Referal_No_Matching_Consult               = 6 + 128  
 SET @cStatusFlag_3_Referal_No_Consult_Overriden              = 7 + 128  
 SET @cStatusFlag_3_Referal_Not_Nominated_Provider            = 9.1--8 + 128  
 SET @cStatusFlag_3_Referal_Nominated_Provider_Overriden      = 9 + 128  
 SET @cStatusFlag_3_Referal_Not_Nominated_Provider_PPG        = 9.1--10 + 128  
 SET @cStatusFlag_3_Referal_Nominated_Provider_PPG_Overriden  = 11 + 128  
 SET @cStatusFlag_3_Too_many_Providers  = 12 + 128  
  
 DECLARE @StatusFlag_4_Authorisation_Postable                    INT  
 DECLARE @StatusFlag_4_Authorisation_UnPostable                  INT  
 DECLARE @StatusFlag_4_Authorisation_Not_Found                   INT  
 DECLARE @StatusFlag_4_Authorisation_Not_Found_Overriden         INT  
 DECLARE @StatusFlag_4_Not_Within_Dates                          INT  
 DECLARE @StatusFlag_4_Not_Within_Dates_Overriden                INT  
 DECLARE @StatusFlag_4_Authorisation_Not_Accepted                INT  
 DECLARE @StatusFlag_4_Authorisation_Not_Accepted_Overriden      INT  
 DECLARE @StatusFlag_4_Not_Authorised_Item                       INT  
 DECLARE @StatusFlag_4_Not_Authorised_Item_Overriden             INT  
 DECLARE @StatusFlag_4_Not_Authorised_Provider                   INT  
 DECLARE @StatusFlag_4_Not_Authorised_Provider_Overriden         INT  
 DECLARE @StatusFlag_4_Authorised_Amount_Exceeded                INT  
 DECLARE @StatusFlag_4_Authorised_Amount_Exceeded_overriden      INT  
 DECLARE @StatusFlag_4_Authorised_Qty_Exceeded                   INT  
 DECLARE @StatusFlag_4_Authorised_Qty_Exceeded_overriden         INT  
 DECLARE @StatusFlag_4_Authorised_Admitting_Provider             INT  
 DECLARE @StatusFlag_4_Authorised_Referring_Provider             INT  
 DECLARE @StatusFlag_4_Authorised_Provider     INT  
 DECLARE @StatusFlag_4_Toomany_Authorisations_Found              INT  
 DECLARE @StatusFlag_4_Authorised_Repeats_Exceeded               INT  
 DECLARE @StatusFlag_4_Authorised_Repeats_Exceeded_Overriden     INT  
 DECLARE @StatusFlag_4_Authorised_Item_price_paid    INT  
  
 SET @StatusFlag_4_Authorisation_Postable    = 0  
 SET @StatusFlag_4_Authorisation_UnPostable              = 1  
 SET @StatusFlag_4_Authorisation_Not_Found               = 2  
 SET @StatusFlag_4_Authorisation_Not_Found_Overriden     = 3  
 SET @StatusFlag_4_Not_Within_Dates                      = 4  
 SET @StatusFlag_4_Not_Within_Dates_Overriden            = 5  
 SET @StatusFlag_4_Authorisation_Not_Accepted            = 6  
 SET @StatusFlag_4_Authorisation_Not_Accepted_Overriden  = 7  
 SET @StatusFlag_4_Not_Authorised_Item                   = 8  
 SET @StatusFlag_4_Not_Authorised_Item_Overriden         = 9  
 SET @StatusFlag_4_Not_Authorised_Provider               = 10  
 SET @StatusFlag_4_Not_Authorised_Provider_Overriden     = 11  
 SET @StatusFlag_4_Authorised_Amount_Exceeded            = 12  
 SET @StatusFlag_4_Authorised_Amount_Exceeded_overriden  = 13  
 SET @StatusFlag_4_Authorised_Qty_Exceeded               = 14  
 SET @StatusFlag_4_Authorised_Qty_Exceeded_overriden     = 15  
 SET @StatusFlag_4_Authorised_Admitting_Provider         = 16  
 SET @StatusFlag_4_Authorised_Referring_Provider         = 17  
 SET @StatusFlag_4_Authorised_Provider                   = 18  
 SET @StatusFlag_4_Toomany_Authorisations_Found          = 19  
 SET @StatusFlag_4_Authorised_Repeats_Exceeded           = 20  
 SET @StatusFlag_4_Authorised_Repeats_Exceeded_Overriden = 21  
 SET @StatusFlag_4_Authorised_Item_price_paid   = 22  
  
  
 SET @cStatusFlag_4_Authorisation_Postable                   = 0 + 160  
 SET @cStatusFlag_4_Authorisation_UnPostable                 = 1 + 160  
 SET @cStatusFlag_4_Authorisation_Not_Found                  = 7.1--2 + 160  
 SET @cStatusFlag_4_Authorisation_Not_Found_Overriden        = 3 + 160  
 SET @cStatusFlag_4_Not_Within_Dates                         = 7.3--4 + 160  
 SET @cStatusFlag_4_Not_Within_Dates_Overriden               = 5 + 160  
 SET @cStatusFlag_4_Authorisation_Not_Accepted               = 7.1--6 + 160  
 SET @cStatusFlag_4_Authorisation_Not_Accepted_Overriden     = 7 + 160  
 SET @cStatusFlag_4_Not_Authorised_Item                      = 7.6--8 + 160  
 SET @cStatusFlag_4_Not_Authorised_Item_Overriden            = 9 + 160  
 SET @cStatusFlag_4_Not_Authorised_Provider                  = 7.4--10 + 160  
 SET @cStatusFlag_4_Not_Authorised_Provider_Overriden        = 11 + 160  
 SET @cStatusFlag_4_Authorised_Amount_Exceeded    = 7.5--12 + 160  
 SET @cStatusFlag_4_Authorised_Amount_Exceeded_overriden     = 13 + 160  
 SET @cStatusFlag_4_Authorised_Qty_Exceeded                  = 7.5--14 + 160  
 SET @cStatusFlag_4_Authorised_Qty_Exceeded_overriden        = 15 + 160  
 SET @cStatusFlag_4_Authorised_Admitting_Provider   = 16 + 160  
 SET @cStatusFlag_4_Authorised_Referring_Provider            = 17 + 160  
 SET @cStatusFlag_4_Authorised_Provider                      = 18 + 160  
 SET @cStatusFlag_4_Toomany_Authorisations_Found             = 19 + 160  
 SET  @cStatusFlag_4_Authorised_Repeats_Exceeded             = 7.5--20 + 160  
 SET @cStatusFlag_4_Authorised_Repeats_Exceeded_Overriden    = 21 + 160  
 SET @cStatusFlag_4_Authorised_Item_price_paid        = 8.4--22 + 160  
  
 DECLARE @dStatusFlag_4_Authorisation_Postable                   VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorisation_UnPostable  VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorisation_Not_Found                  VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorisation_Not_Found_Overriden        VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Within_Dates                         VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Within_Dates_Overriden               VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorisation_Not_Accepted               VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorisation_Not_Accepted_Overriden     VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Authorised_Item                      VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Authorised_Item_Overriden            VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Authorised_Provider                  VARCHAR(128)  
 DECLARE @dStatusFlag_4_Not_Authorised_Provider_Overriden        VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Amount_Exceeded               VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Amount_Exceeded_overriden     VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Qty_Exceeded                  VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Qty_Exceeded_overriden        VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Admitting_Provider            VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Referring_Provider            VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Provider                      VARCHAR(128)  
 DECLARE @dStatusFlag_4_Toomany_Authorisations_Found             VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Repeats_Exceeded              VARCHAR(128)  
 DECLARE @dStatusFlag_4_Authorised_Repeats_Exceeded_Overriden    VARCHAR(128)  
  
 DECLARE @StatusFlag_5_Benefit_Postable                          INT  
 DECLARE @StatusFlag_5_Benefit_UnPostable                        INT  
 DECLARE @StatusFlag_5_Benefit_Not_Found                         INT  
 DECLARE @StatusFlag_5_Benefit_Requires_Referral                 INT  
 DECLARE @StatusFlag_5_Benefit_Requires_Referral_Overriden       INT  
 DECLARE @StatusFlag_5_Benefit_Requires_Authorisation            INT  
 DECLARE @StatusFlag_5_Benefit_Requires_Authorisation_Overriden  INT  
 DECLARE @StatusFlag_5_Benefit_Stale                             INT  
 DECLARE @StatusFlag_5_Benefit_Stale_Overriden                   INT  
 DECLARE @StatusFlag_5_Benefit_SCRIPT_Limit_reached              INT  
 DECLARE @StatusFlag_5_Benefit_Too_Many_Found                    INT  
 DECLARE @StatusFlag_5_Subrogation_Found                         INT  
 DECLARE @StatusFlag_5_Subrogation_Found_Overriden               INT  
 DECLARE @StatusFlag_5_NO_Benefit                                INT  
 DECLARE @StatusFlag_5_RT_Invalid_Chronic                        INT  
 DECLARE @StatusFlag_5_RT_Invalid_Acute                          INT  
 DECLARE @StatusFlag_5_OTC_Script_Per_N_Days_Reached             INT  
 DECLARE @StatusFlag_5_OTC_N_Scripts_Per_Month_Reached           INT  
 DECLARE @StatusFlag_5_OTC_N_Lines_Per_Script_Reached            INT  
 DECLARE @StatusFlag_5_Benefit_Repeat_Reached                    INT  
  
 SET @StatusFlag_5_Benefit_Postable                          = 0  
 SET @StatusFlag_5_Benefit_UnPostable                        = 1  
 SET @StatusFlag_5_Benefit_Not_Found                         = 2  
 SET @StatusFlag_5_Benefit_Requires_Referral                 = 3  
 SET @StatusFlag_5_Benefit_Requires_Referral_Overriden       = 4  
 SET @StatusFlag_5_Benefit_Requires_Authorisation            = 5  
 SET @StatusFlag_5_Benefit_Requires_Authorisation_Overriden  = 6  
 SET @StatusFlag_5_Benefit_Stale                             = 7  
 SET @StatusFlag_5_Benefit_Stale_Overriden                   = 8  
 SET @StatusFlag_5_Benefit_SCRIPT_Limit_reached              = 9  
 SET @StatusFlag_5_Benefit_Too_Many_Found                    = 10  
 SET @StatusFlag_5_Subrogation_Found                         = 11  
 SET @StatusFlag_5_Subrogation_Found_Overriden               = 12  
 SET @StatusFlag_5_NO_Benefit                                = 13  
 SET @StatusFlag_5_RT_Invalid_Chronic                        = 14 -- Medical Aid Reason Code: 206  
 SET @StatusFlag_5_RT_Invalid_Acute                          = 15 -- Medical Aid Reason Code: 207  
 SET @StatusFlag_5_OTC_Script_Per_N_Days_Reached             = 16  
 SET @StatusFlag_5_OTC_N_Scripts_Per_Month_Reached           = 17  
 SET @StatusFlag_5_OTC_N_Lines_Per_Script_Reached            = 18  
 SET @StatusFlag_5_Benefit_Repeat_Reached                    = 19  
  
 SET @cStatusFlag_5_Benefit_Postable                         = 0 + 192  
 SET @cStatusFlag_5_Benefit_UnPostable                       = 1 + 192  
 SET @cStatusFlag_5_Benefit_Not_Found                        = 2 + 192  
 SET @cStatusFlag_5_Benefit_Requires_Referral    = 7.2--3 + 192  
 SET @cStatusFlag_5_Benefit_Requires_Referral_Overriden      = 4 + 192  
 SET @cStatusFlag_5_Benefit_Requires_Authorisation           = 7.1--5 + 192  
 SET @cStatusFlag_5_Benefit_Requires_Authorisation_Overriden = 6 + 192  
 SET @cStatusFlag_5_Benefit_Stale                            = 4.1--7 + 192  
 SET @cStatusFlag_5_Benefit_Stale_Overriden                  = 8 + 192  
 SET @cStatusFlag_5_Benefit_SCRIPT_Limit_reached             = 6.3--5.1--9 + 192  
 SET @cStatusFlag_5_Benefit_Too_Many_Found                   = 10 + 192  
 SET @cStatusFlag_5_Subrogation_Found                        = 11 + 192  
 SET @cStatusFlag_5_Subrogation_Found_Overriden              = 12 + 192  
 SET @cStatusFlag_5_NO_Benefit                               = 13 + 192  
 SET @cStatusFlag_5_RT_Invalid_Chronic                       = 7.1--14 + 192  
 SET @cStatusFlag_5_RT_Invalid_Acute                         = 15 + 192  
 SET @cStatusFlag_5_OTC_Script_Per_N_Days_Reached         = 6.7--16 + 192  
 SET @cStatusFlag_5_OTC_N_Scripts_Per_Month_Reached          = 6.8--17 + 192  
 SET @cStatusFlag_5_OTC_N_Lines_Per_Script_Reached           = 6.5--18 + 192  
 SET @cStatusFlag_5_Benefit_Repeat_Reached                   = 6.4--19 + 192  
  
 DECLARE @dStatusFlag_5_Benefit_Postable                         VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_UnPostable                       VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Not_Found                        VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Requires_Referral                VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Requires_Referral_Overriden      VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Requires_Authorisation           VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Requires_Authorisation_Overriden VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Stale                            VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Stale_Overriden                  VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_SCRIPT_Limit_reached             VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Too_Many_Found                   VARCHAR(128)  
 DECLARE @dStatusFlag_5_Subrogation_Found                        VARCHAR(128)  
 DECLARE @dStatusFlag_5_Subrogation_Found_Overriden              VARCHAR(128)  
 DECLARE @dStatusFlag_5_NO_Benefit                               VARCHAR(128)  
 DECLARE @dStatusFlag_5_RT_Invalid_Chronic                       VARCHAR(128)  
 DECLARE @dStatusFlag_5_RT_Invalid_Acute                         VARCHAR(128)  
 DECLARE @dStatusFlag_5_OTC_Script_Per_N_Days_Reached           VARCHAR(128)  
 DECLARE @dStatusFlag_5_OTC_N_Scripts_Per_Month_Reached          VARCHAR(128)  
 DECLARE @dStatusFlag_5_OTC_N_Lines_Per_Script_Reached           VARCHAR(128)  
 DECLARE @dStatusFlag_5_Benefit_Repeat_Reached                   VARCHAR(128)  
  
 DECLARE @StatusFlag_6_Claim_postable                    INT  
 DECLARE @StatusFlag_6_Error                             INT  
 DECLARE @StatusFlag_6_Drug_Price_Not_Found              INT  
 DECLARE @StatusFlag_6_Too_Many_Drug_Prices_Found        INT  
 DECLARE @StatusFlag_6_Tariff_Price_Not_Found            INT  
 DECLARE @StatusFlag_6_Too_Many_Tariff_Prices_Found      INT  
 DECLARE @StatusFlag_6_Duplicate_Claim                   INT  
 DECLARE @StatusFlag_6_Duplicate_Claim_Overriden         INT  
 DECLARE @StatusFlag_6_Doctor_Hopping                    INT  
 DECLARE @StatusFlag_6_Doctor_Hopping_Overriden          INT  
 DECLARE @StatusFlag_6_Scheme_Member_Amt_Exceed          INT  
 DECLARE @StatusFlag_6_Scheme_Member_qty_Exceed          INT  
 DECLARE @StatusFlag_6_Scheme_Fam_Amt_Exceed             INT  
 DECLARE @StatusFlag_6_Scheme_Fam_qty_Exceed             INT  
 DECLARE @StatusFlag_6_Category_Member_Amt_Exceed        INT  
 DECLARE @StatusFlag_6_Category_Member_qty_Exceed        INT  
 DECLARE @StatusFlag_6_Category_Fam_Amt_Exceed           INT  
 DECLARE @StatusFlag_6_Category_Fam_qty_Exceed           INT  
 DECLARE @StatusFlag_6_Benefit_Member_Amt_Exceed         INT  
 DECLARE @StatusFlag_6_Benefit_Member_qty_Exceed         INT  
 DECLARE @StatusFlag_6_Benefit_Fam_Amt_Exceed            INT  
 DECLARE @StatusFlag_6_Benefit_Fam_qty_Exceed            INT  
 DECLARE @StatusFlag_6_Benefit_Amount_Limit_Override     INT  
 DECLARE @StatusFlag_6_Benefit_QTy_Limit_Override        INT  
 DECLARE @StatusFlag_6_Threshold_Applied                 INT  
 DECLARE @StatusFlag_6_Savings_withdraw                  INT  
 DECLARE @StatusFlag_6_Savings_overdrawn                 INT  
 DECLARE @StatusFlag_6_Savings_overdrawn_overriden       INT  
 DECLARE @StatusFlag_6_ExceedScaleofBenefit              INT  
 DECLARE @StatusFlag_6_LimitOverriden                    INT  
 DECLARE @StatusFlag_6_ClaimedPriceCharged               INT  
 DECLARE @StatusFlag_6_PriceModified                     INT  
  
 SET @StatusFlag_6_Claim_postable                    = 0;  
 SET @StatusFlag_6_Error                             = 1;  
 SET @StatusFlag_6_Drug_Price_Not_Found              = 2;  
 SET @StatusFlag_6_Too_Many_Drug_Prices_Found  = 3;  
 SET @StatusFlag_6_Tariff_Price_Not_Found            = 4;  
 SET @StatusFlag_6_Too_Many_Tariff_Prices_Found      = 5;  
 SET @StatusFlag_6_Duplicate_Claim                   = 6;  
 SET @StatusFlag_6_Duplicate_Claim_Overriden         = 7;  
 SET @StatusFlag_6_Doctor_Hopping                    = 8;  
 SET @StatusFlag_6_Doctor_Hopping_Overriden          = 9;  
 SET @StatusFlag_6_Scheme_Member_Amt_Exceed          = 10;  
 SET @StatusFlag_6_Scheme_Member_qty_Exceed          = 11;  
 SET @StatusFlag_6_Scheme_Fam_Amt_Exceed             = 12;  
 SET @StatusFlag_6_Scheme_Fam_qty_Exceed             = 13;  
 SET @StatusFlag_6_Category_Member_Amt_Exceed        = 14;  
 SET @StatusFlag_6_Category_Member_qty_Exceed        = 15;  
 SET @StatusFlag_6_Category_Fam_Amt_Exceed           = 16;  
 SET @StatusFlag_6_Category_Fam_qty_Exceed           = 17;  
 SET @StatusFlag_6_Benefit_Member_Amt_Exceed         = 18;  
 SET @StatusFlag_6_Benefit_Member_qty_Exceed         = 19;  
 SET @StatusFlag_6_Benefit_Fam_Amt_Exceed            = 20;  
 SET @StatusFlag_6_Benefit_Fam_qty_Exceed            = 21;  
 SET @StatusFlag_6_Benefit_Amount_Limit_Override     = 22;  
 SET @StatusFlag_6_Benefit_QTy_Limit_Override        = 23;  
 SET @StatusFlag_6_Threshold_Applied                 = 24;  
 SET @StatusFlag_6_Savings_withdraw                  = 25;  
 SET @StatusFlag_6_Savings_overdrawn                 = 26;  
 SET @StatusFlag_6_Savings_overdrawn_overriden       = 27;  
 SET @StatusFlag_6_ExceedScaleofBenefit              = 28;  
 SET @StatusFlag_6_LimitOverriden                    = 29;  
 SET @StatusFlag_6_ClaimedPriceCharged               = 30;  
 SET @StatusFlag_6_PriceModified                     = 31;  
  
 SET @cStatusFlag_6_Claim_postable                   = 0 + 224  
 SET @cStatusFlag_6_Error                            = 1 + 224  
 SET @cStatusFlag_6_Drug_Price_Not_Found             = 8.3-- 2 + 224  
 SET @cStatusFlag_6_Too_Many_Drug_Prices_Found       = 3 + 224  
 SET @cStatusFlag_6_Tariff_Price_Not_Found           = 4 + 224  
 SET @cStatusFlag_6_Too_Many_Tariff_Prices_Found     = 5 + 224  
 SET @cStatusFlag_6_Duplicate_Claim                  = 3.1--6 + 224  
 SET @cStatusFlag_6_Duplicate_Claim_Overriden        = 7 + 224  
 SET @cStatusFlag_6_Doctor_Hopping                   = 8 + 224  
 SET @cStatusFlag_6_Doctor_Hopping_Overriden         = 9 + 224  
 SET @cStatusFlag_6_Scheme_Member_Amt_Exceed         = 5.1--5.1--10 + 224  
 SET @cStatusFlag_6_Scheme_Member_qty_Exceed         = 6.2--11 + 224  
 SET @cStatusFlag_6_Scheme_Fam_Amt_Exceed            = 5.1--12 + 224  
 SET @cStatusFlag_6_Scheme_Fam_qty_Exceed            = 5.3--13 + 224  
 SET @cStatusFlag_6_Category_Member_Amt_Exceed       = 6.6--5.1--14 + 224  
 SET @cStatusFlag_6_Category_Member_qty_Exceed       = 5.3--15 + 224  
 SET @cStatusFlag_6_Category_Fam_Amt_Exceed          = 5.1--16 + 224  
 SET @cStatusFlag_6_Category_Fam_qty_Exceed          = 5.3--17 + 224  
 SET @cStatusFlag_6_Benefit_Member_Amt_Exceed  = 5.1 -- =  18 + 224  
 SET @cStatusFlag_6_Benefit_Member_qty_Exceed        = 5.3 --19 + 224  
 SET @cStatusFlag_6_Benefit_Fam_Amt_Exceed           = 6.6-- 20 + 224  
 SET @cStatusFlag_6_Benefit_Fam_qty_Exceed           = 5.3--21 + 224  
 SET @cStatusFlag_6_Benefit_Amount_Limit_Override    = 22 + 224  
 SET @cStatusFlag_6_Benefit_QTy_Limit_Override       = 23 + 224  
 SET @cStatusFlag_6_Threshold_Applied                = 24 + 224  
 SET @cStatusFlag_6_Savings_withdraw                 = 25 + 224  
 SET @cStatusFlag_6_Savings_overdrawn                = 5.4--26 + 224  
 SET @cStatusFlag_6_Savings_overdrawn_overriden      = 27 + 224  
 SET @cStatusFlag_6_ExceedScaleofBenefit             = 8.1--28 + 224  
 SET @cStatusFlag_6_LimitOverriden                   = 29 + 224  
 SET @cStatusFlag_6_ClaimedPriceCharged              = 30 + 224  
 SET @cStatusFlag_6_PriceModified                    = 31 + 224  
  
 DECLARE @StatusFlag_7_TSPrevClaimNoMatch    INT  
 DECLARE @StatusFlag_7_PSInvalid       INT  
 DECLARE @StatusFlag_7_TSInvalid       INT  
 DECLARE @StatusFlag_7_TSNoReport      INT  
 DECLARE @StatusFlag_7_PSNoReport      INT  
 DECLARE @StatusFlag_7_IncorrectDiagnosis    INT  
 DECLARE @StatusFlag_7_IncorrectCPT      INT  
 DECLARE @StatusFlag_7_NotMatchingDiagnosisCPT   INT  
 DECLARE @StatusFlag_7_PossibleMVA      INT  
 DECLARE @StatusFlag_7_PossibleMVA_overriden    INT  
 DECLARE @StatusFlag_7_PossibleIOD      INT  
 DECLARE @StatusFlag_7_PossibleIOD_overriden    INT  
 DECLARE @StatusFlag_7_NoBenefit_Non_Network_Provider INT  
 DECLARE @StatusFlag_7_PPO_Discount      INT  
 DECLARE @StatusFlag_7_Lifetime_Maximum_reached   INT  
 DECLARE @StatusFlag_7_Benefit_Lifetime_Maximum_reached INT  
 DECLARE @StatusFlag_7_CoordinationOFBenefits   INT  
 DECLARE @StatusFlag_7_IneligablePCarrierPaidAmount  INT  
 DECLARE @None1           INT  
 DECLARE @StatusFlag_7_Primary_EOB_needed    INT  
 DECLARE @StatusFlag_7_Waiting_feedback     INT  
 DECLARE @StatusFlag_7_NoBenefit       INT  
 DECLARE @StatusFlag_7_NonCoveredService     INT  
 DECLARE @StatusFlag_7_PaidPerPlanAllowance    INT  
 DECLARE @StatusFlag_7_CompleteClaim      INT  
 DECLARE @StatusFlag_7_RoutineServices     INT  
 DECLARE @StatusFlag_7_NonERuseofER      INT  
  
 SET @StatusFlag_7_TSPrevClaimNoMatch    = 0   
 SET @StatusFlag_7_PSInvalid                         = 1  
 SET @StatusFlag_7_TSInvalid       = 2  
 SET @StatusFlag_7_TSNoReport      = 3   
 SET @StatusFlag_7_PSNoReport      = 4   
 SET @StatusFlag_7_IncorrectDiagnosis    = 5  
 SET @StatusFlag_7_IncorrectCPT      = 6  
 SET @StatusFlag_7_NotMatchingDiagnosisCPT   = 7  
 SET @StatusFlag_7_PossibleMVA      = 8  
 SET @StatusFlag_7_PossibleMVA_overriden    = 9  
 SET @StatusFlag_7_PossibleIOD      = 10  
 SET @StatusFlag_7_PossibleIOD_overriden    = 11  
 SET @StatusFlag_7_NoBenefit_Non_Network_Provider    = 12  
 SET @StatusFlag_7_PPO_Discount      = 13  
 SET @StatusFlag_7_Lifetime_Maximum_reached   = 14  
 SET @StatusFlag_7_Benefit_Lifetime_Maximum_reached  = 15  
 SET @StatusFlag_7_CoordinationOFBenefits   = 16  
 SET @StatusFlag_7_IneligablePCarrierPaidAmount  = 17  
 SET @StatusFlag_7_Primary_EOB_needed    = 18  
 SET @None1           = 19  
 SET @StatusFlag_7_Waiting_feedback     = 20  
 SET @StatusFlag_7_NoBenefit       = 21  
 SET @StatusFlag_7_NonCoveredService     = 22  
 SET @StatusFlag_7_PaidPerPlanAllowance    = 23  
 SET @StatusFlag_7_CompleteClaim      = 24  
 SET @StatusFlag_7_RoutineServices     = 25  
 SET @StatusFlag_7_NonERuseofER      = 26  
  
 SET @cStatusFlag_7_TSPrevClaimNoMatch    = 0 + 256  
 SET @cStatusFlag_7_PSInvalid      = 1 + 256  
 SET @cStatusFlag_7_TSInvalid      = 2 + 256  
 SET @cStatusFlag_7_TSNoReport      = 3 + 256  
 SET @cStatusFlag_7_PSNoReport      = 4 + 256  
 SET @cStatusFlag_7_IncorrectDiagnosis    = 5 + 256  
 SET @cStatusFlag_7_IncorrectCPT      = 6 + 256  
 SET @cStatusFlag_7_NotMatchingDiagnosisCPT   = 7 + 256  
 SET @cStatusFlag_7_PossibleMVA      = 8 + 256  
 SET @cStatusFlag_7_PossibleMVA_overriden   = 9 + 256  
 SET @cStatusFlag_7_PossibleIOD      = 10+ 256  
 SET @cStatusFlag_7_PossibleIOD_overriden   = 11+ 256  
 SET @cStatusFlag_7_NoBenefit_Non_Network_Provider   = 5.1--12+ 256  
 SET @cStatusFlag_7_PPO_Discount      = 13+ 256  
 SET @cStatusFlag_7_Lifetime_Maximum_reached   = 14+ 256  
 SET @cStatusFlag_7_Benefit_Lifetime_Maximum_reached = 15+ 256  
 SET @cStatusFlag_7_CoordinationOFBenefits   = 16+ 256  
 SET @cStatusFlag_7_IneligablePCarrierPaidAmount     = 17+ 256  
 SET @cStatusFlag_7_Primary_EOB_needed    = 18+ 256  
 SET @cNone1           = 19 +256  
 SET @cStatusFlag_7_Waiting_feedback     = 20+ 256  
 SET @cStatusFlag_7_NoBenefit      = 5.4--21+ 256  
 SET @cStatusFlag_7_NonCoveredService    = 5.4--22 + 256  
 SET @cStatusFlag_7_PaidPerPlanAllowance    = 23 + 256  
 SET @cStatusFlag_7_CompleteClaim     = 24 + 256  
 SET @cStatusFlag_7_RoutineServices     = 25 + 256  
 SET @cStatusFlag_7_NonERuseofER      = 26 + 256  
  
 DECLARE @flag INT  
 DECLARE @r0 INT, @r1 INT, @r2 INT, @r3 INT, @r4 INT, @r5 INT, @r6 INT, @r7 INT,  
   @r8 INT, @r9 INT, @r10 INT, @r11 INT, @r12 INT, @r13 INT, @r14 INT,  
   @r15 INT, @r16 INT, @r17 INT, @r18 INT, @r19 INT, @r20 INT, @r21 INT,  
   @r22 INT, @r23 INT, @r24 INT, @r25 INT, @r26 INT, @r27 INT, @r28 INT,  
   @r29 INT, @r30 INT, @r31 INT  
END  
  
DECLARE @SCO_Flag INT  
  
IF ISNULL(@theClaim_ID, -1) > 0   
BEGIN  
 IF (@from = 0)--Claims  
 BEGIN  
   
        SELECT     
   @claim_id = claim_id,  
   @memStatus = MemberStatusFlags,  
   @provStatus = ProviderStatusFlags,  
   @itemStatus = ItemStatusFlags,  
   @refStatus = ReferalStatusFlags,  
   @authStatus = AuthStatusFlags,  
   @userStatus = UserStatusFlags,  
   @benStatus = BenefitStatusFlags,  
   @calcStatus = CalcStatusFlags,  
   @sysStatus = SystemStatusFlags,  
   @status = STATUS_FLAGS  
  FROM    claims NOLOCK  
  WHERE   (claim_id = @theclaim_id)  
    
  SELECT  TOP 1  
   @SCO_Flag = SCO.Flag_ID  
  FROM    Claims C WITH (NOLOCK)  
   INNER JOIN Status_Codes_Override SCO WITH (NOLOCK) ON C.BENEFIT_ID = ISNULL(SCO.Benefit_ID, C.BENEFIT_ID)  
    AND C.ITEM_ID = ISNULL(SCO.Item_ID, C.ITEM_ID)  
   INNER JOIN PACS_TBL_Flags F WITH (NOLOCK) ON F.Flag_ID = SCO.Flag_ID  
  WHERE 1=1  
   AND ISNULL(SCO.Scheme_ID,C.SCHEME_ID) = C.SCHEME_ID  
   AND C.DATE_START >= SCO.Date_Start  
   AND C.DATE_START <= ISNULL(SCO.Date_End, C.DATE_START)  
   AND C.CLAIM_ID = @theclaim_id  
   AND F.rejection_summary_id IS NOT NULL  
     
  --IF @@ROWCOUNT > 1  
  --BEGIN  
  -- SET @SCO_Flag = NULL  
  --END  
    
 END  
 ELSE IF (@from = 3)--Claims_Offline  
 BEGIN  
        SELECT     
   @claim_id = claim_id,  
   @memStatus = MemberStatusFlags,  
   @provStatus = ProviderStatusFlags,  
   @itemStatus = ItemStatusFlags,  
   @refStatus = ReferalStatusFlags,  
   @authStatus = AuthStatusFlags,  
   @userStatus = UserStatusFlags,  
   @benStatus = BenefitStatusFlags,  
   @calcStatus = CalcStatusFlags,  
   @sysStatus = SystemStatusFlags,  
   @status = STATUS_FLAGS  
        FROM    Claims_offline NOLOCK  
  WHERE   (claim_id = @theclaim_id)  
    
  SELECT  TOP 1  
   @SCO_Flag = SCO.Flag_ID  
  FROM    Claims_Offline CO WITH (NOLOCK)  
   INNER JOIN Status_Codes_Override SCO WITH (NOLOCK) ON CO.BENEFIT_ID = ISNULL(SCO.Benefit_ID, CO.BENEFIT_ID)  
    AND CO.ITEM_ID = ISNULL(SCO.Item_ID, CO.ITEM_ID)  
   INNER JOIN PACS_TBL_Flags F WITH (NOLOCK) ON F.Flag_ID = SCO.Flag_ID  
  WHERE 1=1  
   AND ISNULL(SCO.Scheme_ID,CO.SCHEME_ID) = CO.SCHEME_ID  
   AND CO.DATE_START >= SCO.Date_Start  
   AND CO.DATE_START <= ISNULL(SCO.Date_End, CO.DATE_START)  
   AND CO.CLAIM_ID = @theclaim_id  
   AND F.rejection_summary_id IS NOT NULL  
     
  --IF @@ROWCOUNT > 1  
  --BEGIN  
  -- SET @SCO_Flag = NULL  
  --END  
 END  
 ELSE IF (@from = 1)--Claims_OfflineRT  
 BEGIN  
        SELECT     
   @claim_id = claim_id,  
   @memStatus = MemberStatusFlags,  
   @provStatus = ProviderStatusFlags,  
   @itemStatus = ItemStatusFlags,  
   @refStatus = ReferalStatusFlags,  
   @authStatus = AuthStatusFlags,  
   @userStatus = UserStatusFlags,  
   @benStatus = BenefitStatusFlags,  
   @calcStatus = CalcStatusFlags,  
   @sysStatus = SystemStatusFlags,  
   @status = STATUS_FLAGS  
        FROM    Claims_offline NOLOCK  
  WHERE   (claim_id = @theclaim_id)  
    
  SELECT  TOP 1  
   @SCO_Flag = SCO.Flag_ID  
  FROM    Claims_OfflineRT CORT WITH (NOLOCK)  
   INNER JOIN Status_Codes_Override SCO WITH (NOLOCK) ON CORT.BENEFIT_ID = ISNULL(SCO.Benefit_ID, CORT.BENEFIT_ID)  
    AND CORT.ITEM_ID = ISNULL(SCO.Item_ID, CORT.ITEM_ID)  
   INNER JOIN PACS_TBL_Flags F WITH (NOLOCK) ON F.Flag_ID = SCO.Flag_ID  
  WHERE 1=1  
   AND ISNULL(SCO.Scheme_ID,CORT.SCHEME_ID) = CORT.SCHEME_ID  
   AND CORT.DATE_START >= SCO.Date_Start  
   AND CORT.DATE_START <= ISNULL(SCO.Date_End, CORT.DATE_START)  
   AND CORT.CLAIM_ID = @theclaim_id  
   AND F.rejection_summary_id IS NOT NULL  
     
  --IF @@ROWCOUNT > 1  
  --BEGIN  
  -- SET @SCO_Flag = NULL  
  --END  
 END  
 ELSE IF (@from = 2)--Claims_OfflineRTArch  
 BEGIN  
        SELECT     
   @claim_id = claim_id,  
   @memStatus = MemberStatusFlags,  
   @provStatus = ProviderStatusFlags,  
   @itemStatus = ItemStatusFlags,  
   @refStatus = ReferalStatusFlags,  
   @authStatus = AuthStatusFlags,  
   @userStatus = UserStatusFlags,  
   @benStatus = BenefitStatusFlags,  
   @calcStatus = CalcStatusFlags,  
   @sysStatus = SystemStatusFlags,  
   @status = STATUS_FLAGS  
        FROM    Claims_offline NOLOCK  
  WHERE   (claim_id = @theclaim_id)  
    
  SELECT  TOP 1  
   @SCO_Flag = SCO.Flag_ID  
  FROM    Claims_Offline CO WITH (NOLOCK)  
   INNER JOIN Status_Codes_Override SCO WITH (NOLOCK) ON CO.ITEM_ID = SCO.Item_ID  
   INNER JOIN PACS_TBL_Flags F WITH (NOLOCK) ON F.Flag_ID = SCO.Flag_ID  
  WHERE 1=1  
   AND ISNULL(SCO.Scheme_ID,CO.SCHEME_ID) = CO.SCHEME_ID  
   AND CO.DATE_START >= SCO.Date_Start  
   AND CO.DATE_START <= ISNULL(SCO.Date_End, CO.DATE_START)  
   AND CO.CLAIM_ID = @theclaim_id  
   AND F.rejection_summary_id IS NOT NULL  
     
  --IF @@ROWCOUNT > 1  
  --BEGIN  
  -- SET @SCO_Flag = NULL  
  --END  
 END  
END  
ELSE IF ISNULL(@theClaim_ID, -1) <= 0   
BEGIN  
 SET @memStatus = @MemberStatusFl  
 SET @provStatus = @ProviderStatusFl  
 SET @itemStatus = @ItemStatusFl  
 SET @refStatus = @ReferalStatusFl  
 SET @authStatus = @AuthStatusFl  
 SET @userStatus = @UserStatusFl  
 SET @benStatus = @BenefitStatusFl  
 SET @calcStatus = @CalcStatusFl  
 SET @sysStatus = @SystemStatusFl  
 SET @status = @STATUS_FL  
END  
  
--Status_Flag Section  
SET @flag = @status  
  
IF @flag IS NOT NULL  
BEGIN     
 SET @r0 = dbo.BitTestBigInt(@StatusFlag_ReadyToPost, @flag)  
 SET @r1 = dbo.BitTestBigInt(@StatusFlag_ClaimIsStale, @flag)  
 SET @r2 = dbo.BitTestBigInt(@StatusFlag_BenefitRequiresAuthorisation, @flag)  
 SET @r3 = dbo.BitTestBigInt(@StatusFlag_BenefitRequiresReferral, @flag)  
 SET @r4 = dbo.BitTestBigInt(@StatusFlag_SchemeExclusion, @flag)  
 SET @r5 = dbo.BitTestBigInt(@StatusFlag_MemberExclusion, @flag)  
 SET @r6 = dbo.BitTestBigInt(@StatusFlag_AmountLimitExceeded, @flag)  
 SET @r7 = dbo.BitTestBigInt(@StatusFlag_QuantityLimitExceeded, @flag)  
 SET @r8 = dbo.BitTestBigInt(@StatusFlag_NotOnFormulary, @flag)  
 SET @r9 = dbo.BitTestBigInt(@StatusFlag_SupervisorRequired, @flag)  
 SET @r10 = dbo.BitTestBigInt(@StatusFlag_Duplicate, @flag)  
 SET @r11 = dbo.BitTestBigInt(@StatusFlag_ExceedsScaleOfBenefits, @flag)  
 SET @r12 = dbo.BitTestBigInt(@StatusFlag_ProviderNotOnScheme, @flag)  
 SET @r13 = dbo.BitTestBigInt(@StatusFlag_ProvidersNotInSameIPA, @flag)  
 SET @r14 = dbo.BitTestBigInt(@StatusFlag_ProvidersNotInSamePG, @flag)  
 SET @r15 = dbo.BitTestBigInt(@StatusFlag_Overriden, @flag)  
 SET @r16 = dbo.BitTestBigInt(@StatusFlag_ValidDuplicate, @flag)  
 SET @r17 = dbo.BitTestBigInt(@StatusFlag_MemberNotOnScheme, @flag)  
 SET @r18 = dbo.BitTestBigInt(@StatusFlag_MemberTerminated, @flag)  
 SET @r19 = dbo.BitTestBigInt(@StatusFlag_MemberSuspended, @flag)  
 SET @r20 = dbo.BitTestBigInt(@StatusFlag_AuthorisedItem, @flag)  
 SET @r21 = dbo.BitTestBigInt(@StatusFlag_AuthorisedSundry, @flag)  
 SET @r22 = dbo.BitTestBigInt(@StatusFlag_AuthorisationFailed, @flag)  
 SET @r23 = dbo.BitTestBigInt(@StatusFlag_BenefitNotFound, @flag)  
 SET @r24 = dbo.BitTestBigInt(@StatusFlag_ItemNotFound, @flag)  
 SET @r25 = dbo.BitTestBigInt(@StatusFlag_MemberNotFound, @flag)  
 SET @r26 = dbo.BitTestBigInt(@StatusFlag_ProviderNotFound, @flag)  
 SET @r27 = dbo.BitTestBigInt(@StatusFlag_SchemeNotFound, @flag)  
 SET @r28 = dbo.BitTestBigInt(@StatusFlag_IsDiagnosis, @flag)  
 SET @r29 = dbo.BitTestBigInt(@StatusFlag_IsCopayment, @flag)  
 SET @r30 = dbo.BitTestBigInt(@StatusFlag_Tariff_Correction, @flag)  
 --set @r31 = ISNULL(dbo.BitTestBigInt(@StatusFlag_InsufficientDocumentation, @flag), 0)  
END  
   
 IF @r0 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ReadyToPost)  
    END   
      
    IF @r1 = 1  
    BEGIN   
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ClaimIsStale)  
    END  
      
    IF @r2 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_BenefitRequiresAuthorisation)  
    END  
      
    IF @r3 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_BenefitRequiresReferral)  
    END  
      
    IF @r4 = 1  
    BEGIN         
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_SchemeExclusion)  
    END  
      
    IF @r5 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_MemberExclusion)  
    END  
      
    IF @r6 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_AmountLimitExceeded)  
    END  
      
    IF @r7 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_QuantityLimitExceeded)  
  END  
      
    IF @r8 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_NotOnFormulary)  
    END  
      
    IF @r9 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_SupervisorRequired)  
    END  
      
    IF @r10 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_Duplicate)  
    END  
      
    IF @r11 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ExceedsScaleOfBenefits)  
    END  
      
    IF @r12 = 1  
    BEGIN      
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ProviderNotOnScheme)  
    END  
      
    IF @r13 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ProvidersNotInSameIPA)  
    END  
      
    IF @r14 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ProvidersNotInSamePG)  
    END  
  
    IF @r15 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_Overriden)  
    END  
      
    IF @r16 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ValidDuplicate)  
    END  
  
    IF @r17 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_MemberNotOnScheme)  
    END  
  
    IF @r18 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_MemberTerminated)  
    END  
  
    IF @r19 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_MemberSuspended)  
    END  
  
    IF @r20 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_AuthorisedItem)  
    END  
  
    IF @r21 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_AuthorisedSundry)  
    END  
  
    IF @r22 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_AuthorisationFailed)  
    END  
  
    IF @r23 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_BenefitNotFound)  
    END  
  
    IF @r24 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ItemNotFound)  
    END  
  
    IF @r25 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_MemberNotFound)  
    END  
  
    IF @r26 = 1  
    BEGIN       
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_ProviderNotFound)  
    END  
      
    IF @r27 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_SchemeNotFound)  
    END  
      
    IF @r28 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_IsDiagnosis)  
    END  
      
    IF @r29 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_IsCopayment)  
    END  
  
    IF @r30 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_Tariff_Correction)  
    END  
  
-- Do member flag  
SET @flag = @memStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
 SET @r0 = dbo.BitTestBigInt(@statusflag_0_Member_Postable, @flag)  
 SET @r1 = dbo.BitTestBigInt(@statusflag_0_Member_UnPostable, @flag)  
 SET @r2 = dbo.BitTestBigInt(@statusflag_0_Member_Not_Found, @flag)  
 SET @r3 = dbo.BitTestBigInt(@statusflag_0_Member_Not_Found_Overide, @flag)  
 SET @r4 = dbo.BitTestBigInt(@statusflag_0_Member_Not_On_Plan, @flag)  
 SET @r5 = dbo.BitTestBigInt(@statusflag_0_Member_Not_On_Plan_Overriden, @flag)  
 SET @r6 = dbo.BitTestBigInt(@statusflag_0_Member_Suspended, @flag)  
 SET @r7 = dbo.BitTestBigInt(@statusflag_0_Member_Suspended_Overriden, @flag)  
 SET @r8 = dbo.BitTestBigInt(@statusflag_0_Member_In_Waiting_Period, @flag)  
 SET @r9 = dbo.BitTestBigInt(@statusflag_0_Member_In_Waiting_Period_Overriden, @flag)  
 SET @r10 = dbo.BitTestBigInt(@statusflag_0_Member_has_dual_coverage, @flag)  
 SET @r11 = dbo.BitTestBigInt(@statusflag_0_Primary_Dual_Coverage, @flag)  
 SET @r12 = dbo.BitTestBigInt(@statusflag_0_Secondary_Dual_Coverage, @flag)  
 SET @r13 = dbo.BitTestBigInt(@statusflag_0_13_Unused, @flag)  
 SET @r14 = dbo.BitTestBigInt(@statusflag_0_14_Unused, @flag)  
 SET @r15 = dbo.BitTestBigInt(@statusflag_0_Member_Too_Many_Members_Found, @flag)  
 SET @r16 = dbo.BitTestBigInt(@statusflag_0_Member_Savings_Amount_Exceeded, @flag)  
 SET @r17 = dbo.BitTestBigInt(@statusflag_0_Paid_from_Member_Savings, @flag)  
 SET @r18 = dbo.BitTestBigInt(@statusflag_0_InsufficientDocumentation, @flag)  
  
    IF @r0 = 0 -- Not ok  
    BEGIN  
        IF @r1 = 1  
        BEGIN  
      INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_UnPostable)  
        END  
    END  
  
    IF @r2 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r3 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN   
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Not_Found)  
  END  
    END              
  
    IF @r3 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN  
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Not_Found_Overide)  
  END  
    END  
  
    IF @r4 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r5 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN  
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Not_On_Plan)  
  END  
    END  
  
    IF @r5 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN  
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Not_On_Plan_Overriden)  
  END  
 END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r7 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Suspended)  
  END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN  
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Suspended_Overriden)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
    IF @dooveridden = 1 OR (@r9 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_In_Waiting_Period)  
  END  
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN         
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_In_Waiting_Period_Overriden)  
  END  
    END  
  
    IF @r10 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_In_Waiting_Period_Overriden)  
    END  
      
    IF @r11 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Primary_Dual_Coverage)  
    END  
      
    IF @r12 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Secondary_Dual_Coverage)  
    END  
      
    IF @r13 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_13_Unused)  
    END  
      
    IF @r14 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_14_Unused)  
    END  
      
    IF @r15 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Too_Many_Members_Found)  
    END  
      
    IF @r16 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Member_Too_Many_Members_Found)  
    END  
      
    IF @r17 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_Paid_from_Member_Savings)  
    END  
   
    IF @r18 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_0_InsufficientDocumentation)  
    END  
      
END  
  
  
  
-- Do provider flag  
SET @flag = @provStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
 SET @r0 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Postable, @flag)  
 SET @r1 = dbo.BitTestBigInt( @StatusFlag_1_Provider_UnPostable, @flag)  
 SET @r2 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Not_Found, @flag)  
 SET @r3 = dbo.BitTestBigInt( @StatusFlag_1_Provider_not_active, @flag)  
 SET @r4 = dbo.BitTestBigInt( @StatusFlag_1_Provider_not_active_Override, @flag)  
 SET @r5 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Not_Nominated, @flag)  
 SET @r6 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Not_Nominated_Override, @flag)  
 SET @r7 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Not_PPG, @flag)  
 SET @r8 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Not_PPG_Overriden, @flag)  
 SET @r9 = dbo.BitTestBigInt( @StatusFlag_1_Provider_No_Contract, @flag)  
 SET @r10 = dbo.BitTestBigInt( @StatusFlag_1_Provider_No_Contract_Override, @flag)  
 SET @r11 = dbo.BitTestBigInt( @StatusFlag_1_Service_Provider_Not_Found, @flag)  
 SET @r12 = dbo.BitTestBigInt( @StatusFlag_1_Service_Provider_not_active, @flag)  
 SET @r13 = dbo.BitTestBigInt( @StatusFlag_1_Service_Provider_not_active_Override, @flag)  
 SET @r14 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Group_Savings, @flag)  
 SET @r15 = dbo.BitTestBigInt( @StatusFlag_1_Too_Many_Providers_Found, @flag)  
 SET @r16 = dbo.BitTestBigInt( @StatusFlag_1_Too_Many_Billing_Providers_Found, @flag)  
 SET @r17 = dbo.BitTestBigInt( @StatusFlag_1_Too_Many_Servcie_Providers_Found, @flag)  
 SET @r18 = dbo.BitTestBigInt( @StatusFlag_1_ProviderClaimedFullPaid, @flag)  
 SET @r19 = dbo.BitTestBigInt( @StatusFlag_1_PPORepricingApplied, @flag)  
 SET @r20 = dbo.BitTestBigInt( @StatusFlag_1_Dispensing_License, @flag)  
 SET @r21 = dbo.BitTestBigInt( @StatusFlag_1_NotPPN, @flag)  
 SET @r22 = dbo.BitTestBigInt( @StatusFlag_1_PatNotResp, @flag)  
 SET @r23 = dbo.BitTestBigInt( @StatusFlag_1_KB, @flag)  
 SET @r24 = dbo.BitTestBigInt( @StatusFlag_1_Provider_Under_Investigation, @flag)  
  
  
  
    IF @r0 = 0 -- Not ok  
    BEGIN  
  IF @r1 = 1  
        BEGIN  
           INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_UnPostable)  
        END  
    END  
      
    IF @r2 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Not_Found)  
    END   
                 
    IF @r3 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r4 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN      
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_not_active)   
  END  
    END  
      
    IF @r4 = 1  
    BEGIN  
    IF @dooveridden = 1  
        BEGIN             
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_not_active_Override)  
  END  
    END  
      
    IF @r5 = 1  
    BEGIN  
    IF @dooveridden = 1 OR (@r6 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN      
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Not_Nominated)  
  END  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Not_Nominated_Override)  
  END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r8 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Not_PPG)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Not_PPG_Overriden)  
  END  
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r10 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                     
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_No_Contract)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN                  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_No_Contract_Override)  
  END  
    END  
      
    IF @r11 = 1  
    BEGIN      
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Service_Provider_Not_Found)  
    END  
      
    IF @r12 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r13 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                 
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Service_Provider_not_active)  
  END  
    END  
      
    IF @r13 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Service_Provider_not_active_Override)  
  END  
    END  
  
    IF @r15 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Too_Many_Providers_Found)  
    END  
      
    IF @r16 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Too_Many_Billing_Providers_Found)  
    END  
      
    IF @r17 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Too_Many_Servcie_Providers_Found)  
    END  
  
  
    IF @r20 = 1  
    BEGIN          
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Dispensing_License)  
    END  
  
    IF @r21 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_NotPPN)  
    END  
  
  
    IF @r22 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_PatNotResp)  
    END  
  
    IF @r23 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_KB)  
    END  
  
    IF @r24 = 1  
    BEGIN   
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_1_Provider_Under_Investigation)  
    END  
  
END  
  
  
-- Do Item flag  
SET @flag = @itemStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
 SET @r0 = dbo.BitTestBigInt( @StatusFlag_2_Item_Postable, @flag)  
 SET @r1 = dbo.BitTestBigInt( @StatusFlag_2_Item_UnPostable, @flag)  
 SET @r2 = dbo.BitTestBigInt( @StatusFlag_2_Item_Not_Found, @flag)  
 SET @r3 = dbo.BitTestBigInt( @StatusFlag_2_Modifier_Not_Found, @flag)  
 SET @r4 = dbo.BitTestBigInt( @StatusFlag_2_Item_Member_Exclusion, @flag)  
 SET @r5 = dbo.BitTestBigInt( @StatusFlag_2_Item_Member_Exclusion_Overriden, @flag)  
 SET @r6 = dbo.BitTestBigInt( @StatusFlag_2_Item_Plan_Exclusion, @flag)  
 SET @r7 = dbo.BitTestBigInt( @StatusFlag_2_Item_Plan_Exclusion_Overriden, @flag)  
 SET @r8 = dbo.BitTestBigInt( @StatusFlag_2_Item_Too_Many_Found, @flag)  
 SET @r9 = dbo.BitTestBigInt( @StatusFlag_2_Item_within_Interval, @flag)  
 SET @r10 = dbo.BitTestBigInt( @StatusFlag_2_Item_within_Interval_Overriden, @flag)  
 SET @r11 = dbo.BitTestBigInt( @StatusFlag_2_Item_Incorrect_Gender, @flag)  
 SET @r23 = dbo.bittestbigint (@StatusFlag_2_Item_Code_Incorrect,@flag)  
 SET @R24 = dbo.bittestbigint (@StatusFlag_2_Item_GP_Limit_Exceeded,@flag)   
 SET @R25 = dbo.bittestbigint (@StatusFlag_2_Item_Service_Date_In_Future,@flag)  
 SET @r12 = dbo.BitTestBigInt( @StatusFlag_2_Item_Incorrect_Gender_Overriden, @flag)  
 SET @r13 = dbo.BitTestBigInt( @StatusFlag_2_Item_not_auto_processable, @flag)  
 SET @r14 = dbo.BitTestBigInt( @StatusFlag_2_Item_MMAP_Applied, @flag)  
 SET @r15 = dbo.BitTestBigInt( @StatusFlag_2_Item_Discontinued, @flag)  
 SET @r16 = dbo.BitTestBigInt( @StatusFlag_2_Item_Active_Drug_Duplicate, @flag)  
 SET @r17 = dbo.BitTestBigInt( @StatusFlag_2_Item_Therapeutic_Drug_Duplicate, @flag)  
 SET @r18 = dbo.BitTestBigInt( @StatusFlag_2_Item_Gender_Constrained, @flag)  
    SET @r19 = dbo.BitTestBigInt( @StatusFlag_2_Item_Age_Constrained, @flag)  
    SET @r20 = dbo.BitTestBigInt( @StatusFlag_2_Item_Inappropriate_Quantity, @flag)  
 SET @r21 = dbo.BitTestBigInt( @StatusFlag_2_Item_Within_Day_Supply, @flag)  
 SET @r22 = dbo.BitTestBigInt( @StatusFlag_2_Item_Consults_Exceeded, @flag)  
 SET @R27 = dbo.bittestbigint (@StatusFlag_2_Claim_Inside_Claim_Duplicate,@flag)  
 SET @r28 = dbo.BitTestBigInt( @StatusFlag_2_Item_Gender_Incorrect, @flag)  
      
    IF @r0 = 0 -- Not ok  
    BEGIN  
        IF @r1 = 1  
        BEGIN  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_UnPostable)  
        END  
    END  
      
    IF @r2 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Not_Found)  
    END    
                
    IF @r3 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Modifier_Not_Found)  
    END  
      
    IF @r4 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r5 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Member_Exclusion)  
  END   
    END  
      
    IF @r5 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN                  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Member_Exclusion_Overriden)  
  END  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r7 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Plan_Exclusion)  
  END    
    END  
      
    IF @r7 = 1  
    BEGIN  
 IF @dooveridden = 1   
        BEGIN                        
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Plan_Exclusion_Overriden)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Too_Many_Found)  
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r10 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
      INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_within_Interval)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN                  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_within_Interval_Overriden)  
  END  
    END  
      
    IF @r11 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r12 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Incorrect_Gender)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN                  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Incorrect_Gender_Overriden)  
  END  
    END  
      
    IF @r13 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_not_auto_processable)  
    END  
      
    IF @r14 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_MMAP_Applied)  
    END  
      
    IF @r15 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Discontinued)  
    END  
      
    IF @r16 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Active_Drug_Duplicate)  
 END  
      
    IF @r17 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Therapeutic_Drug_Duplicate)  
    END  
      
    IF @r18 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Gender_Constrained)  
    END  
      
    IF @r19 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Age_Constrained)  
    END  
      
    IF @r20 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Inappropriate_Quantity)  
    END  
  
 IF @r21 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Within_Day_Supply)  
    END  
  
 IF @r22 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Consults_Exceeded)  
    END  
  
    IF @r23 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Code_Incorrect)  
    END  
  
 IF @r24 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_GP_Limit_Exceeded)  
    END  
  
 IF @r25 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Service_Date_In_Future)  
    END  
  
 IF @r27 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Claim_Inside_Claim_Duplicate)  
    END  
  
 IF @r28 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_2_Item_Gender_Incorrect)  
    END  
END  
  
-- Do Referal flag  
SET @flag = @refStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
    SET @r0 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Postable, @flag)  
    SET @r1 = dbo.BitTestBigInt( @StatusFlag_3_Referal_UnPostable, @flag)  
    SET @r2 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Provider_Not_Found, @flag)  
    SET @r3 = dbo.BitTestBigInt( @StatusFlag_3_Referal_No_Referral_No, @flag)  
    SET @r4 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Invalid_Referral, @flag)  
    SET @r5 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Invalid_Overriden, @flag)  
    SET @r6 = dbo.BitTestBigInt( @StatusFlag_3_Referal_No_Matching_Consult, @flag)  
    SET @r7 = dbo.BitTestBigInt( @StatusFlag_3_Referal_No_Consult_Overriden, @flag)  
    SET @r8 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Not_Nominated_Provider, @flag)  
    SET @r9 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Nominated_Provider_Overriden, @flag)  
    SET @r10 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Not_Nominated_Provider_PPG, @flag)  
    SET @r11 = dbo.BitTestBigInt( @StatusFlag_3_Referal_Nominated_Provider_PPG_Overriden, @flag)  
    SET @r12 = dbo.BitTestBigInt( @StatusFlag_3_Too_many_Providers, @flag)  
  
  
    IF @r0 = 0 -- Not ok  
    BEGIN  
  IF @r1 = 1  
        BEGIN           
           INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_UnPostable)  
        END  
    END  
     
    IF @r2 = 1  
    BEGIN  
          INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_UnPostable)  
    END    
                
    IF @r3 = 1  
    BEGIN  
       INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_No_Referral_No)  
    END  
      
    IF @r4 = 1  
    BEGIN  
 IF @dooveridden = 1 OR (@r5 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN        
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Invalid_Referral)  
  END  
    END  
      
    IF @r5 = 1  
    BEGIN  
        IF @dooveridden = 1   
        BEGIN                    
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Invalid_Overriden)  
  END  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r7 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_No_Matching_Consult)  
  END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_No_Matching_Consult)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r9 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Not_Nominated_Provider)  
  END  
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN                           
           INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Nominated_Provider_Overriden)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r11 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                    
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Not_Nominated_Provider_PPG)  
  END  
    END  
      
    IF @r11 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN                     
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Referal_Nominated_Provider_PPG_Overriden)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN     
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_3_Too_many_Providers)  
    END  
END  
  
    -- Do Authorisation flag  
SET @flag = @authStatus  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
    SET @r0 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_Postable, @flag)  
    SET @r1 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_UnPostable, @flag)  
    SET @r2 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_Not_Found, @flag)  
    SET @r3 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_Not_Found_Overriden, @flag)  
    SET @r4 = dbo.BitTestBigInt( @StatusFlag_4_Not_Within_Dates, @flag)  
    SET @r5 = dbo.BitTestBigInt( @StatusFlag_4_Not_Within_Dates_Overriden, @flag)  
    SET @r6 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_Not_Accepted, @flag)  
    SET @r7 = dbo.BitTestBigInt( @StatusFlag_4_Authorisation_Not_Accepted_Overriden, @flag)  
    SET @r8 = dbo.BitTestBigInt( @StatusFlag_4_Not_Authorised_Item, @flag)  
    SET @r9 = dbo.BitTestBigInt( @StatusFlag_4_Not_Authorised_Item_Overriden, @flag)  
    SET @r10 = dbo.BitTestBigInt( @StatusFlag_4_Not_Authorised_Provider, @flag)  
    SET @r11 = dbo.BitTestBigInt( @StatusFlag_4_Not_Authorised_Provider_Overriden, @flag)  
    SET @r12 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Amount_Exceeded, @flag)  
    SET @r13 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Amount_Exceeded_overriden, @flag)  
    SET @r14 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Qty_Exceeded, @flag)  
    SET @r15 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Qty_Exceeded_overriden, @flag)  
    SET @r16 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Admitting_Provider, @flag)  
    SET @r17 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Referring_Provider, @flag)  
    SET @r18 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Provider, @flag)  
    SET @r19 = dbo.BitTestBigInt( @StatusFlag_4_Toomany_Authorisations_Found, @flag)  
    SET @r20 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Repeats_Exceeded, @flag)  
    SET @r21 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Repeats_Exceeded_overriden , @flag)  
 SET @r22 = dbo.BitTestBigInt( @StatusFlag_4_Authorised_Item_price_paid , @flag)  
  
    IF @r1 = 1  
    BEGIN    
       INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorisation_UnPostable)  
    END  
    IF @r2 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r3 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorisation_Not_Found)  
  END  
    END  
      
    IF @r3 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN                    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorisation_Not_Found_Overriden)  
  END  
    END  
      
    IF @r4 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r5 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                            
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Within_Dates)  
  END  
    END  
      
    IF @r5 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN                  
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Within_Dates_Overriden)  
  END  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r7 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                 
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorisation_Not_Accepted)  
  END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN                     
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorisation_Not_Accepted_Overriden)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r9 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Authorised_Item)  
  END  
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN                      
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Authorised_Item_Overriden)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r11 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Authorised_Provider)  
  END  
    END  
      
    IF @r11 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Not_Authorised_Provider_Overriden)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN  
 IF @dooveridden = 1 OR (@r13 =0 AND  @dooveridden = 0)--only if @dooverride flag is on or @dooverride is off and the overidden flag is not set  
        BEGIN                
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Amount_Exceeded)  
     END  
    END  
      
    IF @r13 = 1  
    BEGIN  
 IF @dooveridden = 1   
        BEGIN              
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Amount_Exceeded_overriden)  
  END          
    END  
      
    IF @r14 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r15 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Qty_Exceeded)  
  END  
    END  
      
    IF @r15 = 1  
    BEGIN  
  IF @dooveridden = 1  
  BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Qty_Exceeded_overriden)  
  END  
    END  
      
    IF @r16 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Admitting_Provider)  
    END  
      
    IF @r17 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Referring_Provider)  
    END  
      
    IF @r18 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Provider)  
    END  
      
    IF @r19 = 1  
    BEGIN    
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Toomany_Authorisations_Found)  
    END  
      
    IF @r20 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r21 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
  BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Repeats_Exceeded)  
  END  
    END  
      
    IF @r21 = 1  
    BEGIN  
  IF @dooveridden = 1   
  BEGIN                
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Repeats_Exceeded_overriden)  
  END  
    END  
  
 IF @r22 = 1  
    BEGIN  
   
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_4_Authorised_Item_price_paid)  
  
    END  
END  
  
-- Do benefit flag  
SET @flag = @benStatus   
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
    SET @r0 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Postable, @flag)  
    SET @r1 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_UnPostable, @flag)  
    SET @r2 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Not_Found, @flag)  
    SET @r3 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Requires_Referral, @flag)  
    SET @r4 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Requires_Referral_Overriden, @flag)  
    SET @r5 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Requires_Authorisation, @flag)  
    SET @r6 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Requires_Authorisation_Overriden, @flag)  
    SET @r7 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Stale, @flag)  
    SET @r8 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Stale_Overriden, @flag)  
    SET @r9 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_SCRIPT_Limit_reached, @flag)  
    SET @r10 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Too_Many_Found, @flag)  
    SET @r11 = dbo.BitTestBigInt( @StatusFlag_5_Subrogation_Found, @flag)  
    SET @r12 = dbo.BitTestBigInt( @StatusFlag_5_Subrogation_Found_Overriden, @flag)  
    SET @r13 = dbo.BitTestBigInt( @StatusFlag_5_NO_Benefit, @flag)  
    SET @r14 = dbo.BitTestBigInt( @StatusFlag_5_RT_Invalid_Chronic, @flag)  
    SET @r15 = dbo.BitTestBigInt( @StatusFlag_5_RT_Invalid_Acute, @flag)  
    SET @r16 = dbo.BitTestBigInt( @StatusFlag_5_OTC_Script_Per_N_Days_Reached, @flag)  
    SET @r17 = dbo.BitTestBigInt( @StatusFlag_5_OTC_N_Scripts_Per_Month_Reached, @flag)  
    SET @r18 = dbo.BitTestBigInt( @StatusFlag_5_OTC_N_Lines_Per_Script_Reached, @flag)  
    SET @r19 = dbo.BitTestBigInt( @StatusFlag_5_Benefit_Repeat_Reached, @flag)  
  
  
    IF @r1 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_UnPostable)  
    END  
      
    IF @r2 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Not_Found)  
    END  
      
    IF @r3 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r4 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                    
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Requires_Referral)  
     END  
    END  
      
    IF @r4 = 1  
    BEGIN  
 IF @dooveridden = 1   
        BEGIN              
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Requires_Referral_Overriden)  
  END  
    END  
      
    IF @r5 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r6 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                    
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Requires_Authorisation)  
  END  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Requires_Authorisation_Overriden)  
        END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r8 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN                    
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Stale)  
     END  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Stale_Overriden)  
  END  
 END  
   
    IF @r9 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_SCRIPT_Limit_reached)  
    END  
      
    IF @r10 = 1  
    BEGIN        
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Too_Many_Found)  
    END  
      
    IF @r11 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r12 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Subrogation_Found)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Subrogation_Found_Overriden)  
  END  
    END  
      
    IF @r13 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_NO_Benefit)  
    END  
      
    IF @r14 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_RT_Invalid_Chronic)  
    END  
      
    IF @r15 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_RT_Invalid_Acute)  
    END  
  
    IF @r16 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_OTC_Script_Per_N_Days_Reached)  
    END  
  
    IF @r17 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_OTC_N_Scripts_Per_Month_Reached)  
    END  
  
    IF @r18 = 1  
    BEGIN   
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_OTC_N_Lines_Per_Script_Reached)  
    END  
  
    IF @r19 = 1  
    BEGIN   
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_5_Benefit_Repeat_Reached)  
    END  
  
END  
  
-- Do System Status flag  
SET @flag = @sysStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
    SET @r0 = dbo.BitTestBigInt(   @StatusFlag_6_Claim_postable                , @flag)  
    SET @r1 = dbo.BitTestBigInt(   @StatusFlag_6_Error                         , @flag)  
    SET @r2 = dbo.BitTestBigInt(   @StatusFlag_6_Drug_Price_Not_Found          , @flag)  
    SET @r3 = dbo.BitTestBigInt(   @StatusFlag_6_Too_Many_Drug_Prices_Found    , @flag)  
    SET @r4 = dbo.BitTestBigInt(   @StatusFlag_6_Tariff_Price_Not_Found        , @flag)  
    SET @r5 = dbo.BitTestBigInt(   @StatusFlag_6_Too_Many_Tariff_Prices_Found  , @flag)  
    SET @r6 = dbo.BitTestBigInt(   @StatusFlag_6_Duplicate_Claim               , @flag)  
    SET @r7 = dbo.BitTestBigInt(   @StatusFlag_6_Duplicate_Claim_Overriden     , @flag)  
    SET @r8 = dbo.BitTestBigInt(   @StatusFlag_6_Doctor_Hopping                , @flag)  
    SET @r9 = dbo.BitTestBigInt(   @StatusFlag_6_Doctor_Hopping_Overriden      , @flag)  
    SET @r10 = dbo.BitTestBigInt(  @StatusFlag_6_Scheme_Member_Amt_Exceed      , @flag)  
    SET @r11 = dbo.BitTestBigInt(  @StatusFlag_6_Scheme_Member_qty_Exceed      , @flag)  
    SET @r12 = dbo.BitTestBigInt(  @StatusFlag_6_Scheme_Fam_Amt_Exceed         , @flag)  
    SET @r13 = dbo.BitTestBigInt(  @StatusFlag_6_Scheme_Fam_qty_Exceed         , @flag)  
    SET @r14 = dbo.BitTestBigInt(  @StatusFlag_6_Category_Member_Amt_Exceed    , @flag)  
    SET @r15 = dbo.BitTestBigInt(  @StatusFlag_6_Category_Member_qty_Exceed    , @flag)  
    SET @r16 = dbo.BitTestBigInt(  @StatusFlag_6_Category_Fam_Amt_Exceed       , @flag)  
    SET @r17 = dbo.BitTestBigInt(  @StatusFlag_6_Category_Fam_qty_Exceed       , @flag)  
    SET @r18 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_Member_Amt_Exceed   , @flag)  
    SET @r19 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_Member_qty_Exceed     , @flag)  
    SET @r20 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_Fam_Amt_Exceed        , @flag)  
    SET @r21 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_Fam_qty_Exceed        , @flag)  
    SET @r22 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_Amount_Limit_Override , @flag)  
    SET @r23 = dbo.BitTestBigInt(  @StatusFlag_6_Benefit_QTy_Limit_Override    , @flag)  
    SET @r24 = dbo.BitTestBigInt(  @StatusFlag_6_Threshold_Applied             , @flag)  
    SET @r25 = dbo.BitTestBigInt(  @StatusFlag_6_Savings_withdraw              , @flag)  
    SET @r26 = dbo.BitTestBigInt(  @StatusFlag_6_Savings_overdrawn             , @flag)  
    SET @r27 = dbo.BitTestBigInt(  @StatusFlag_6_Savings_overdrawn_overriden   , @flag)  
    SET @r28 = dbo.BitTestBigInt(  @StatusFlag_6_ExceedScaleofBenefit          , @flag)  
    SET @r29 = dbo.BitTestBigInt(  @StatusFlag_6_LimitOverriden                , @flag)  
    SET @r30 = dbo.BitTestBigInt(  @StatusFlag_6_ClaimedPriceCharged           , @flag)  
    SET @r31 = dbo.BitTestBigInt(  @StatusFlag_6_PriceModified                 , @flag)  
  
--        if @r0 = 0 -- Not ok  
--        begin  
  
 IF @r0 = 1 AND  @dooveridden = 1   
 BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Claim_postable)  
    END  
  
    IF @r1 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Error)  
    END  
      
    IF @r2 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Drug_Price_Not_Found)  
    END  
      
    IF @r3 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Too_Many_Drug_Prices_Found)  
    END  
      
    IF @r4 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Tariff_Price_Not_Found)  
    END  
      
    IF @r5 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Too_Many_Tariff_Prices_Found)  
    END  
      
    IF @r6 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r7 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN            
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Duplicate_Claim)  
  END  
    END  
      
    IF @r7 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Duplicate_Claim_Overriden)  
  END  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r9 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Doctor_Hopping)  
  END   
    END  
      
    IF @r9 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Doctor_Hopping_Overriden)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Scheme_Member_Amt_Exceed)  
  END  
    END  
      
    IF @r11 = 1  
    BEGIN  
 IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Scheme_Member_qty_Exceed)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN         
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Scheme_Fam_Amt_Exceed)  
  END  
    END  
      
    IF @r13 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Scheme_Fam_qty_Exceed)  
  END  
    END  
      
    IF @r14 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Category_Member_Amt_Exceed)  
  END   
    END  
      
    IF @r15 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Category_Member_qty_Exceed)  
  END  
    END  
      
    IF @r16 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Category_Fam_Amt_Exceed)  
  END  
    END  
      
    IF @r17 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Category_Fam_qty_Exceed)  
  END  
    END  
      
    IF @r18 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN  
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_Member_Amt_Exceed)  
  END  
    END  
      
    IF @r19 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_Member_qty_Exceed)  
  
     
  END  
    END  
      
    IF @r20 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r22 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_Fam_Amt_Exceed)  
  END  
    END  
      
    IF @r21 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r23 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_Fam_qty_Exceed)  
  END  
    END  
      
    IF @r22 = 1  
    BEGIN  
  IF @dooveridden = 1   
        BEGIN                      
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_Amount_Limit_Override)  
  END  
    END  
      
    IF @r23 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Benefit_QTy_Limit_Override)  
  END  
    END  
      
    IF @r24 = 1  
    BEGIN  
     INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Threshold_Applied)  
    END  
      
    IF @r25 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Savings_withdraw)  
  
    END  
      
    IF @r26 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r27 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Savings_overdrawn)  
  END  
    END  
      
    IF @r27 = 1  
    BEGIN  
 IF @dooveridden = 1  
        BEGIN              
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_Savings_overdrawn_overriden)  
  END  
    END  
      
    IF @r28 = 1  
    BEGIN  
 IF @dooveridden = 1 OR (@r29 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN              
         INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_ExceedScaleofBenefit)  
  END  
    END  
      
    IF @r29 = 1  
    BEGIN  
 IF @dooveridden = 1   
        BEGIN                      
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_LimitOverriden)  
  END  
    END  
      
    IF @r30 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_ClaimedPriceCharged)  
    END  
      
    IF @r31 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_6_PriceModified)  
    END  
END  
  
  
-- Do User Status flag  
SET @flag = @userStatus  
  
IF @flag IS NOT NULL  
BEGIN  
    -- Set a message for every flag   
    SET @r0 = dbo.BitTestBigInt(   @StatusFlag_7_TSPrevClaimNoMatch                , @flag)  
    SET @r1 = dbo.BitTestBigInt(   @StatusFlag_7_PSInvalid                         , @flag)  
    SET @r2 = dbo.BitTestBigInt(   @StatusFlag_7_TSInvalid          , @flag)  
    SET @r3 = dbo.BitTestBigInt(   @StatusFlag_7_TSNoReport    , @flag)  
    SET @r4 = dbo.BitTestBigInt(   @StatusFlag_7_PSNoReport        , @flag)  
    SET @r5 = dbo.BitTestBigInt(   @StatusFlag_7_IncorrectDiagnosis  , @flag)  
    SET @r6 = dbo.BitTestBigInt(   @StatusFlag_7_IncorrectCPT               , @flag)  
    SET @r7 = dbo.BitTestBigInt(   @StatusFlag_7_NotMatchingDiagnosisCPT     , @flag)  
    SET @r8 = dbo.BitTestBigInt(   @StatusFlag_7_PossibleMVA                , @flag)  
    SET @r9 = dbo.BitTestBigInt(   @StatusFlag_7_PossibleMVA_overriden      , @flag)  
    SET @r10 = dbo.BitTestBigInt(  @StatusFlag_7_PossibleIOD      , @flag)  
    SET @r11 = dbo.BitTestBigInt(  @StatusFlag_7_PossibleIOD_overriden      , @flag)  
    SET @r12 = dbo.BitTestBigInt(  @StatusFlag_7_NoBenefit_Non_Network_Provider         , @flag)  
    SET @r13 = dbo.BitTestBigInt(  @StatusFlag_7_PPO_Discount         , @flag)  
    SET @r14 = dbo.BitTestBigInt(  @StatusFlag_7_Lifetime_Maximum_reached    , @flag)  
    SET @r15 = dbo.BitTestBigInt(  @StatusFlag_7_Benefit_Lifetime_Maximum_reached    , @flag)  
    SET @r16 = dbo.BitTestBigInt(  @StatusFlag_7_CoordinationOFBenefits       , @flag)  
    SET @r17 = dbo.BitTestBigInt(  @StatusFlag_7_IneligablePCarrierPaidAmount       , @flag)  
    SET @r18 = dbo.BitTestBigInt(  @StatusFlag_7_Primary_EOB_needed     , @flag)  
    SET @r19 = dbo.BitTestBigInt(  @None1     , @flag)  
    SET @r20 = dbo.BitTestBigInt(  @StatusFlag_7_Waiting_feedback        , @flag)  
    SET @r21 = dbo.BitTestBigInt(  @StatusFlag_7_NoBenefit        , @flag)  
    SET @r22 = dbo.BitTestBigInt(  @StatusFlag_7_NonCoveredService , @flag)  
    SET @r23 = dbo.BitTestBigInt(  @StatusFlag_7_PaidPerPlanAllowance    , @flag)  
    SET @r24 = dbo.BitTestBigInt(  @StatusFlag_7_CompleteClaim             , @flag)  
    SET @r25 = dbo.BitTestBigInt(  @StatusFlag_7_RoutineServices              , @flag)  
    SET @r26 = dbo.BitTestBigInt(  @StatusFlag_7_NonERuseofER             , @flag)  
  
    IF @r0 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_TSPrevClaimNoMatch)  
    END  
      
    IF @r1 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PSInvalid)  
    END  
      
    IF @r2 = 1  
    BEGIN     
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_TSInvalid)  
    END  
      
    IF @r3 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_TSNoReport)  
    END  
      
    IF @r4 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PSNoReport)  
    END  
      
    IF @r5 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_IncorrectDiagnosis)  
    END  
      
    IF @r6 = 1  
    BEGIN  
  INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_IncorrectCPT)  
    END  
      
    IF @r7 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_NotMatchingDiagnosisCPT)  
    END  
      
    IF @r8 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r9 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PossibleMVA)  
  END  
    END  
      
    IF @r9 = 1  
    BEGIN  
        IF @dooveridden = 1   
        BEGIN    
   INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PossibleMVA_overriden)  
  END  
    END  
      
    IF @r10 = 1  
    BEGIN  
  IF @dooveridden = 1 OR (@r11 =0 AND  @dooveridden = 0)--only of @dooverride flag is on or @dooverride is off and the  overidden flag is not set  
        BEGIN    
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PossibleIOD)  
  END  
    END  
   
 IF @r11 = 1  
    BEGIN  
  IF @dooveridden = 1  
        BEGIN    
            INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PossibleIOD_overriden)  
  END  
    END  
      
    IF @r12 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_NoBenefit_Non_Network_Provider)  
    END  
      
    IF @r13 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PPO_Discount)  
    END  
      
    IF @r14 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_Lifetime_Maximum_reached)  
    END  
      
    IF @r15 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_Benefit_Lifetime_Maximum_reached)  
    END  
      
 IF @r16 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_CoordinationOFBenefits)  
    END  
      
    IF @r17 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_IneligablePCarrierPaidAmount)  
    END  
      
 IF @r18 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_Primary_EOB_needed)  
    END  
  
    IF @r20 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_Waiting_feedback)  
    END  
  
    IF @r21 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_NoBenefit)  
    END  
      
    IF @r22 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_NonCoveredService)  
    END  
      
    IF @r23 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_PaidPerPlanAllowance)  
    END  
      
    IF @r24 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_CompleteClaim)  
    END  
      
    IF @r25 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_RoutineServices)  
    END  
      
    IF @r26 = 1  
    BEGIN  
        INSERT INTO @tblStatusCode VALUES(@cStatusFlag_7_NonERuseofER)  
    END  
  
END  
  
INSERT INTO @tblStatusCode  
SELECT  
 RCS.Code  
FROM PACS_TBL_Claim_Flags CF WITH (NOLOCK)  
 INNER JOIN PACS_TBL_Flags F WITH (NOLOCK) ON F.Flag_ID = CF.Flag_ID  
 INNER JOIN remittances.dbo.remittance_rejction_code_summaries RCS WITH (NOLOCK) ON RCS.rejection_summary_id = F.rejection_summary_id  
  AND F.Status_Code IS NOT NULL  
WHERE CF.Claim_ID = @theClaim_ID  
  
  
IF @SCO_Flag IS NOT NULL  
BEGIN  
 DELETE FROM @tblStatusCode  
   
 INSERT INTO @tblStatusCode  
 SELECT RCS.Code  
 FROM PACS_TBL_Flags F WITH (NOLOCK)  
  INNER JOIN remittances.dbo.remittance_rejction_code_summaries RCS WITH (NOLOCK) ON RCS.rejection_summary_id = F.rejection_summary_id  
 WHERE F.Flag_ID = @SCO_Flag  
END  
    
IF @return = 1   
BEGIN  
  SELECT @res = ISNULL((  
  SELECT DISTINCT s.Code + ', '   
  FROM @tblStatusCode AS t  
  INNER JOIN remittances.dbo.remittance_rejction_code_summaries AS s WITH (NOLOCK) ON (s.Code = t.code)  
  FOR XML PATH('')), '')  
END  
  
IF @return = 2   
BEGIN  
  SELECT @res = ISNULL((  
  SELECT DISTINCT REPLACE(s.Description, ',', ' -') + ', '   
  FROM @tblStatusCode AS t  
  INNER JOIN remittances.dbo.remittance_rejction_code_summaries AS s WITH (NOLOCK) ON (s.Code = t.code)  
  FOR XML PATH('')), '')  
END  
  
IF @return = 3  
BEGIN  
  
  SELECT @res = ISNULL((  
  SELECT DISTINCT s.Code + ' - ' + REPLACE(s.Description, ',', ' -') + ','   
  FROM @tblStatusCode AS t  
  INNER JOIN remittances.dbo.remittance_rejction_code_summaries AS s WITH (NOLOCK) ON (s.Code = t.code)  
  FOR XML PATH('')), '')  
END  
  
RETURN(@res)  
--SELECT @res  
  
END  


Text
/*-----------------------------------------------------------------------------------------------------------------------------------------------  
IT REQ   DEVELOPER       DATE   DESCRIPTION OF CHANGE  
125588   AM    2019-04-26  Remove unqualified joins  
-------------------------------------------------------------------------------------------------------------------------------------------------  
##NAME:           sp_Active_Member_Benefit_Category_Limit_EXP_6  
##DESCRIPTION:    Unknown  
##AUTHOR:         Unknown  
##OWNER:          Unknown  
##CREATED:        Unknown  
##IT REQUEST:     Unknown  
-----------------------------------------------------------------------------------------------------------------------------------------------*/  
CREATE  PROCEDURE [dbo].[sp_Active_Member_Benefit_Category_Limit_EXP_6]  
  @@MemberID int,  
  @@BenefitCategoryID int,  
  @@ClaimID int,  
  @@ClaimDate datetime,  
  @@ActiveDate datetime,  
  @@DateEnd datetime,   
  @@DoLimit int = 1  
AS  
  --SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED  
  
declare  
  @MemberID int,  
  @BenefitCategoryID int,  
  @ClaimID int,  
  @ClaimDate datetime,  
  @ActiveDate datetime,  
  @DateEnd datetime,   
  @DoLimit int  
  
 set @MemberID   = @@MemberID  
 set @BenefitCategoryID = @@BenefitCategoryID  
 set @ClaimID   = @@ClaimID  
 set @ClaimDate   = @@ClaimDate  
 set @ActiveDate   = @@ActiveDate  
 set @DateEnd   = @@DateEnd  
 set @DoLimit   = @@DoLimit  
  
  SET IMPLICIT_TRANSACTIONS OFF  
  
 Declare  
  @MCategoryAmtLimit [numeric] (9,2),  
  @MCategoryQtyLimit [numeric] (9,2),  
  @FCategoryAmtLimit [numeric] (9,2),  
  @FCategoryQtyLimit [numeric] (9,2),  
  @HCategoryAmtLimit [numeric] (9,2),  
  @HCategoryQtyLimit [numeric] (9,2),  
  
  @MCategoryAmtLimitUsed [numeric] (9,2),  
  @MCategoryQtyLimitUsed [numeric] (9,2),  
  @FCategoryAmtLimitUsed [numeric] (9,2),  
  @FCategoryQtyLimitUsed [numeric] (9,2),  
  @HCategoryAmtLimitUsed [numeric] (9,2),  
  @HCategoryQtyLimitUsed [numeric] (9,2),  
  
  @Primary_Member_ID [int],  
  @NIF [int],  
  @Factor float,  
  @YearStr int,  
  @YearActive int,  
  @MonthActive int,  
  @SchemeProrated varchar,  
  @BenefitCategroryProrated varchar,  
  @MemberProrated varchar,  
  @SchemeID int  
  
if @doLimit =1   
begin  
  Select  @YearStr = DATEPART(Year, GETDATE())  
    
  Select   top 1  
   @ActiveDate = CASE WHEN Date_Start > @ActiveDate THEN Date_Start ELSE @ActiveDate END,   
   @YearActive =   DATEPART(Year,  Date_start) ,   
   @MonthActive =   DATEPART(Month, Date_start) ,   
   @SchemeID = Scheme_ID ,  
   @MemberProrated = Prorated  
   from   
   --Member_Schemes (nolock) where Member_Id = @MemberID order By Member_Scheme_ID Desc  
  Member_Schemes WITH (NOLOCK)  
  where 1=1  
  and Member_Id = @MemberID   
  order By Member_Scheme_ID Desc  
  
  --Select @SchemeProrated = Prorated From Schemes (nolock) where Scheme_ID = @SchemeID  
  --Select @BenefitCategroryProrated = Prorate From Benefit_Categories (nolock) where Benefit_Category_ID = @BenefitCategoryID  
  
  Select @SchemeProrated = Prorated From Schemes WITH (NOLOCK) where Scheme_ID = @SchemeID  
  Select @BenefitCategroryProrated = Prorate From Benefit_Categories WITH (NOLOCK) where Benefit_Category_ID = @BenefitCategoryID  
    
  if @YearStr - @YearActive = 0  and  
  (@MemberProrated ='Y') -- and @SchemeProrated = 'Y' and @BenefitCategroryProrated = 'Y')  
  begin  
   Set @Factor = (13- cast(@MonthActive as float))/12  
  end  
  else  
   set @Factor = 1  
end  
  
 --find primary member  
 Select   
  @Primary_Member_ID = Primary_Member_ID   
 from   
  --members (nolock)  
  members WITH (NOLOCK)  
 where 1=1  
 and Member_Id = @MemberID  
  
 if @doLimit =1   
 begin  
  
 --Select   
 -- @NIF =count(*)   
 --from   
 -- view_Active_members (nolock)  
 --where   
 -- Primary_member_Id  = @Primary_Member_ID  
 --and   
 -- Scheme_Start <= @ClaimDate  
 --and   
 --(  
 -- Scheme_End >= @ClaimDate  
 --or  
 -- Scheme_End is Null  
 --)  
  
 Select   
  @NIF =count(*)   
 from view_Active_members WITH (NOLOCK)  
 where 1=1  
 and Primary_member_Id  = @Primary_Member_ID  
 and Scheme_Start <= @ClaimDate  
 and (Scheme_End >= @ClaimDate or Scheme_End is Null)  
  
 --select top 1  
 -- @MCategoryQtyLimit = BCL.MEMBER_QUANTITY,  
 -- @MCategoryAmtLimit = BCL.MEMBER_AMOUNT,  
 -- @FCategoryQtyLimit = BCL.FAMILY_QUANTITY,  
 -- @FCategoryAmtLimit = BCL.FAMILY_AMOUNT  
 --from  
 -- Benefit_Category_Limits BCL (nolock),  
 -- Benefit_Categories BC (nolock),  
 -- Number_In_Family NIF (nolock)  
 --where  
 -- BCL.BENEFIT_CATEGORY_ID = BC.BENEFIT_CATEGORY_ID  
 --and  
 -- BCL.NUMBER_IN_FAMILY_ID = NIF.NUMBER_IN_FAMILY_ID  
 --and  
 -- (  
 --  @ActiveDate is null  
 -- or  
 --  convert([datetime], '') = @ActiveDate  
 -- or  
 --  (  
 --   BCL.DATE_START <= @ActiveDate  
 --  and  
 --   (  
 --    BCL.DATE_END >= @DateEnd  
 --   or  
 --    BCL.DATE_END is null  
 --   )  
 --  )  
 -- )  
 --and  
 -- BC.Benefit_Category_ID = @BenefitCategoryID  
 --and  
 -- NIF.PREFERENCE <= @NIF  
 --order by  
 -- NIF.PREFERENCE desc  
  
 select top 1  
  @MCategoryQtyLimit = BCL.MEMBER_QUANTITY,  
  @MCategoryAmtLimit = BCL.MEMBER_AMOUNT,  
  @FCategoryQtyLimit = BCL.FAMILY_QUANTITY,  
  @FCategoryAmtLimit = BCL.FAMILY_AMOUNT  
 from Benefit_Category_Limits BCL WITH (NOLOCK)  
 inner join Benefit_Categories BC WITH (NOLOCK) ON BC.BENEFIT_CATEGORY_ID = BCL.BENEFIT_CATEGORY_ID  
 inner join Number_In_Family NIF WITH (NOLOCK) ON NIF.NUMBER_IN_FAMILY_ID = BCL.NUMBER_IN_FAMILY_ID  
 where 1=1  
 and (@ActiveDate is null or convert([datetime], '') = @ActiveDate  
 or (BCL.DATE_START <= @ActiveDate and (BCL.DATE_END >= @DateEnd or BCL.DATE_END is null)))  
 and BC.Benefit_Category_ID = @BenefitCategoryID  
 and NIF.PREFERENCE <= @NIF  
 order by NIF.PREFERENCE desc  
 end  
  
 select @MCategoryQtyLimitUsed = sum(X.Quantity),   
     @MCategoryAmtLimitUsed = sum(X.Amount_Paid)   
 from (Select C.Quantity , C.Amount_Paid  
    from Claims C WITH (NOLOCK)   
    INNER JOIN Benefits B (nolock) ON C.BENEFIT_ID = B.BENEFIT_ID  
    where 1=1  
    and (B.BENEFIT_CATEGORY_ID = @BenefitCategoryID)  
   --and Claims.Amount_Paid > 0    
   and C.Member_Id = @MemberID  
   and C.Date_Start >= @ActiveDate   
   and  C.Date_Start <= @DateEnd   
   AND (C.Item_ID <> 467013)  
 union  all  
 Select  CLO.Quantity,   
   CLO.Amount_Paid  
 from Claims_offline CLO WITH (NOLOCK)   
 INNER JOIN Benefits B WITH (NOLOCK) ON CLO.BENEFIT_ID = B.BENEFIT_ID  
 where 1=1  
 and B.BENEFIT_CATEGORY_ID = @BenefitCategoryID  
  --and  claims_Offline.Amount_Paid > 0    
 and CLO.Member_Id = @MemberID  
 and CLO.claim_ID <> @ClaimID  
 and CLO.Date_Start >= @ActiveDate   
 and CLO.Date_Start <= @DateEnd  
 AND (CLO.Item_ID <> 467013)  
 ) X  
  
 select   
  @FCategoryQtyLimitUsed = sum(X.Quantity),   
  @FCategoryAmtLimitUsed = sum(X.Amount_Paid)   
 from (SELECT C.Quantity,   
     C.Amount_Paid  
    FROM  Claims C WITH (NOLOCK)  
    INNER JOIN Members M WITH (NOLOCK) ON C.MEMBER_ID = M.MEMBER_ID   
    INNER JOIN claims c2 WITH (NOLOCK) on c2.claim_id = C.claim_id   
    inner join Benefits B WITH (NOLOCK) ON C.BENEFIT_ID = B.BENEFIT_ID  
  WHERE 1=1  
  and B.BENEFIT_CATEGORY_ID = @BenefitCategoryID  
  --and  claims.Amount_Paid > 0   
  and M.Primary_Member_ID = @Primary_Member_ID  
  and C.Date_Start >= @ActiveDate   
  and  C.Date_Start <= @DateEnd   
  AND (C.Item_ID <> 467013)  
 Union all  
  SELECT   
   CLO.Quantity,   
   CLO.Amount_Paid  
  FROM Claims_offline CLO WITH (NOLOCK)   
  INNER JOIN Members M WITH (NOLOCK) ON CLO.MEMBER_ID = M.MEMBER_ID   
  INNER JOIN Benefits B WITH (NOLOCK) ON  CLO.BENEFIT_ID = B.BENEFIT_ID  
  WHERE 1=1  
  and B.BENEFIT_CATEGORY_ID = @BenefitCategoryID  
  --and  claims_Offline.Amount_Paid > 0   
  and M.Primary_Member_ID = @Primary_Member_ID  
  and CLO.claim_ID <> @ClaimID  
  and CLO.Date_Start >= @ActiveDate   
  and CLO.Date_Start <= @DateEnd  
  AND (CLO.Item_ID <> 467013)  
 ) X  
 if @doLimit =1   
 begin  
 -- MEMBER PRORATED  
  if @MCategoryAmtLimit = -1   
   set @MCategoryAmtLimit = @MCategoryAmtLimit  
  else  
   set @MCategoryAmtLimit = @MCategoryAmtLimit*@Factor  
  
  if @MCategoryQtyLimit = -1   
   set @MCategoryQtyLimit = @MCategoryQtyLimit  
  else  
   set @MCategoryQtyLimit = @MCategoryQtyLimit*@Factor  
  
  -- FAMILY PRORATED  
  if @FCategoryAmtLimit = -1   
   set @FCategoryAmtLimit = @FCategoryAmtLimit  
  else  
   set @FCategoryAmtLimit = @FCategoryAmtLimit*@Factor  
  
  if @FCategoryQtyLimit = -1   
   set @MCategoryQtyLimit = @MCategoryQtyLimit  
  else  
   set @MCategoryQtyLimit = @MCategoryQtyLimit*@Factor  
   
  -- HIT PRORATED  
  if @HCategoryAmtLimit = -1   
   set @HCategoryAmtLimit = @HCategoryAmtLimit  
  else  
   set @HCategoryAmtLimit = @HCategoryAmtLimit*@Factor  
  
  if @HCategoryQtyLimit = -1   
   set @HCategoryQtyLimit = @HCategoryQtyLimit  
  else  
   set @HCategoryQtyLimit = @HCategoryQtyLimit*@Factor  
 end  
  
  select  @MCategoryAmtLimit   as MCategoryAmtLimit,  
   @MCategoryQtyLimit   as MCategoryQtyLimit ,  
   @FCategoryAmtLimit   as FCategoryAmtLimit,  
   @FCategoryQtyLimit    as FCategoryQtyLimit,  
   @HCategoryAmtLimit   as HCategoryAmtLimit,  
   @HCategoryQtyLimit    as HCategorytyLimit ,   
   @MCategoryAmtLimitUsed  as MCategoryAmtLimitUsed,  
   @MCategoryQtyLimitUsed as MCategoryQtyLimitUsed,  
   @FCategoryAmtLimitUsed  as FCategoryAmtLimitUsed,  
   @FCategoryQtyLimitUsed  as FCategoryQtyLimitUsed,  
   @HCategoryAmtLimitUsed as HCategoryAmtLimitUsed,  
   @HCategoryQtyLimitUsed as HCategoryQtyLimitUsed
