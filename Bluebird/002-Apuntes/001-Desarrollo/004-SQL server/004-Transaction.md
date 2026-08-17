```SQL
BEGIN TRANSACTION;

BEGIN TRY

	UPDATE p
	SET Code = CONCAT(gm.Code, pty.TyCharacter, '-', p.Id)
	FROM Program p
	INNER JOIN (
		SELECT pty.ProgramId, RIGHT(CAST(MIN(ty.TaxYear) AS VARCHAR(10)), 2) as TyCharacter from ProgramTaxYears pty
		INNER JOIN TaxYearManagement ty
			ON ty.Id = pty.TaxYearId
		GROUP BY pty.ProgramId
	) pty
		ON pty.ProgramId = p.Id
	INNER JOIN GeneralManagement gm 
		ON p.GeneralManagementId = gm.Id;

	COMMIT TRANSACTION;
END TRY
BEGIN CATCH
	ROLLBACK TRANSACTION;

	THROW;
END CATCH;
```

