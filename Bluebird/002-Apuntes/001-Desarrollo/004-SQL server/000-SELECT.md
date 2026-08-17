
Ejemplo complejo:

```SQL
select gm.Code, pty.TyCharacter, p.Id  
from Program p
INNER JOIN (
	select pty.ProgramId, RIGHT(CAST(MIN(ty.TaxYear) AS VARCHAR(10)), 2) as TyCharacter from ProgramTaxYears pty
	INNER JOIN TaxYearManagement ty
		ON ty.Id = pty.TaxYearId
	GROUP BY pty.ProgramId
) pty
	ON pty.ProgramId = p.Id
INNER JOIN GeneralManagement gm 
	ON p.GeneralManagementId = gm.Id
ORDER BY p.Id;
```
