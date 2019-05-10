Welcome to the Wpf-Datagrid wiki!

;WITH [ProjectHoursTotal] AS (
    SELECT
    
       TotalQty = SUM(PurchaseMasterDT_Qty),
	   PurchaseMasterDT_PurchaseMasterId
    FROM
        [dbo].tbl_PurchaseMasterDetail
    GROUP BY
        PurchaseMasterDT_BrokerageAmount ,PurchaseMasterDT_PurchaseMasterId
)
UPDATE
    [dbo].tbl_PurchaseMaster
SET
    tbl_PurchaseMaster.PurchaseMaster_BrokerAmount =  (tbl_PurchaseMaster.PurchaseMaster_BrokerAmount/[ProjectHoursTotal].TotalQty),
	PurchaseMaster_ModifiedBy =100
 
FROM
    [dbo].tbl_PurchaseMaster
    INNER JOIN [ProjectHoursTotal] ON tbl_PurchaseMaster.PurchaseMaster_Id = [ProjectHoursTotal].PurchaseMasterDT_PurchaseMasterId
	and PurchaseMaster_Id between 1 and 266