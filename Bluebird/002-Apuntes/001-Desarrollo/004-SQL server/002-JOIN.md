
```SQL
select * from Program p
INNER JOIN GeneralManagement gm 
	ON p.GeneralManagementId = gm.Id
RIGHT JOIN ProgramTaxYears pty 
	ON p.Id = pty.ProgramId
ORDER BY p.Id;
```

```SQL

```