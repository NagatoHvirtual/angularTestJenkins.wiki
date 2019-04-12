# Bienvenido a la wiki de angularTestJenkins!

Con fines de realizar una evaluacion tecnica de conocimientos en Jenkins de se esta pidiendo que realice la siguiente prueba.

> Preparar un Script Pipeline en Jenkins que realice los siguiente pasos tal cual están mencionados
> 1.	Recibir un “Git Parameter” con la rama “master” por default y descargar el siguiente código fuente de GitHub (no > > hacer un Fork) -> https://github.com/NagatoHvirtual/angularTestJenkins
> 2.	Instalar los modulos NodeJS requeridos para la compilación y funcionamiento del proyecto
> 3.	Realizar un análisis de código con SonarQube
> 4.	Esperar el resultado del análisis de SonarQube y solo continuar si el “Quality Gate” es success
> 5.	Utilizar NodeJS Versión 8 y compilar el código usando los script definidos en “npm”
> 6.	Hacer un deploy del código por FTP con los siguientes datos:
> 	*	Username: `jenkins@codilabs.com`
> 	*	Password: `Jenkins01`
> 	*	Host: `codilabs.com`
> 	*	Port: `21`