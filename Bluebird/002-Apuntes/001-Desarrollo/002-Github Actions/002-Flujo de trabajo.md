#GithubActions #CI/CD
Se tiene que crear una carpeta .github y dentro workflows. la carpeta principal de los workflows debe estar en la raiz del proyecto en Github porque si no no se va a detectar.

Dentro de este ultimo carpeta podemos crear ya el código. Estos se tienen que nombrar como ejemplo.yml ya que estos flujos se definen con código Yaml. 

Ejemplo básico del contenido del archivo

```yaml
name: "01 - Hello"

on:
	push: # al hacer push
		branches: [main] # rama donde se ejecuta
		
jobs:
	hello: # Nomrbe de tarea
		runs-on: ubuntu-24.04 # el sistema
		steps: # Lista de pasos
			- name: Saludar
			  run: echo "Hola desde Github Actions"
			  
			- name: Ver fecha del runner
			  run: date
			
			- name: Ver archivos disponibles
			  run: ls -la
```

Siempre se tiene que asegurar que la tabulación es correcta, para el correcto funcionamiento del archivo yaml ya que tienen significado.

Para recoger los archivos: 

```yaml
...

	repo-files:
		runs-on: ubuntu-24.04
		steps:
			- name: Descargar código del repositorio
			  uses: actions/checkout@v6
```

Hay actions oficiales que se pueden utilizar como el que hemos usado en el ejemplo anterior. Hay que asegurar que sean oficiales o tuyas. Todos los actions son configurables.

Esta action que se ha agregado agrega todos los archivos al servidor donde estamos ejecutando las actions, y ahora tendremos la base para trabajar sobre el código.



