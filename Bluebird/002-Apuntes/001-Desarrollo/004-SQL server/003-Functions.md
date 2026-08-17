
```text
CAST(... AS ...) => casting
RIGHT(... , n) => get last n characters
```

Example
```SQL
select 
	pty.ProgramId, 
	RIGHT(CAST(MIN(ty.TaxYear) AS VARCHAR(10)), 2) as TyCharacter 
FROM ProgramTaxYears pty
INNER JOIN TaxYearManagement ty
	ON ty.Id = pty.TaxYearId
GROUP BY pty.ProgramId;
```
