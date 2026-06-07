#GithubActions #CI/CD
En según que situaciones vas a querer ejecutar lo manualmente ya sea porque quieres ver el resultado o recoger lo.

Ejemplo:
```yaml
name: Manual

on:
	workflow_dispatch:

jobs:
	manual: # Nomrbe de tarea
		runs-on: ubuntu-24.04 # el sistema
		steps: # Lista de pasos
			- name: Saludar
			  run: echo "Hola desde Github Actions"
			  
			- name: Ver fecha del runner
			  run: date
			
			- name: Ver archivos disponibles
			  run: ls -la
```

Lo mismo pero manualmente:
![[Pasted image 20260521212725.png]]

Tendrás que ejecutar este workflow de forma manual desde Github Actions del repositorio.

Se le puede pasar imputs al workflow manual.

```yaml
name: Manual

on:
	workflow_dispatch:
	 inputs:
		 log_level:
			 description: "Nivel de log"
			 required: true
			 default: "info"
			 type: choice
			 options: [info, debug, warn, error]
			 
		environment: # entorno a utilizar
			description: entorno
			type: enviroment # usar las de github
			
		dry_run:
			description: "Ejecutar sin aplicar los cambios"
			required: false
			default: false
			type: boolean
			
		reason:
			description: "Motivo de la ejecución"
			required: false
			default: "Manual execution"
			type: string

jobs:
	manual: # Nomrbe de tarea
		runs-on: ubuntu-24.04 # el sistema
		steps: # Lista de pasos
			- name: Mostgrar todos los inputs
			  env: # Esto es para que no se pueda inyectar comandos los ${{}}
				  LOG_LEVEL: ${{ inputs.log_level }}
				  ENVIRONMENT: ${{ inputs.environment }}
				  DRY_RUN: ${{ input.dry_run }}
				  REASON: ${{ input.reason }}
			
			- name: Deploy (solo si no es dry-run)
			  if: ${{ !inputs.dry_run }}
			  env:
				  ENVIRONMENT: ${{ inputs.environment }}
			  run: |
				echo "Dry run: no changes"
```

