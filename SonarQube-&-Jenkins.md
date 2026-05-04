# Guia: Jenkins + SonarQube con Docker (Proyecto Spring Boot)

## 1. Introduccion

Esta guia explica como configurar un entorno local de Integracion Continua (CI) usando:

- Jenkins (ejecuta el pipeline)
- SonarQube (analiza la calidad del codigo)
- Docker (levanta ambos servicios facilmente)

El flujo que se implementa es:

Codigo → Jenkins → Compilacion + Tests → SonarQube → Resultados

---

## 2. Requisitos

Antes de comenzar, debes tener instalado:

- Docker Desktop (Windows) o Docker Engine (CLI)
- Git


Opcional pero recomendado:
- Recomiendo trabajar por terminal al usar Docker (Docker Engine) para mayor control, pero la opcion con interfaz grafica tambien es valida. La guia se enfocara mas en trabajar por terminal, si sienten que es demasiado complejo pueden preguntarle a la IA para trabajar con Docker Desktop :)

---

## 3. Levantar SonarQube

Abrir PowerShell o CMD y ejecutar:

```
docker run -d --name sonarqube -p 9000:9000 sonarqube
```

Esto descarga e inicia SonarQube en segundo plano. Si miran ese 9000 sera el puerto para SonarQube, si por alguna casualidad lo tienen ocupado lo pueden cambiar y no pasara nada.

### Acceso

Abrir en el navegador:

http://localhost:9000

Credenciales iniciales:

admin / admin

---

## 4. Generar Token en SonarQube

1. Ir a:
   My Account → Security
2. Crear un token:
   - Tipo: Global Analysis Token
3. Guardar el token (Se usara para Jenkins)

---

## 5. Levantar Jenkins

En la terminal ejecutar:

```
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts
```

### Acceso

Abrir en el navegador:

http://localhost:8080

---

## 6. Obtener contraseña inicial de Jenkins

En la terminal ejecutar:

```
docker logs jenkins
```

Buscar una linea similar a:

Please use the following password:

Copiar esa contraseña y pegarla en la interfaz web.

---

## 7. Configuracion inicial de Jenkins

- Seleccionar: Install suggested plugins
- Crear usuario (o continuar con el administrador)

---

## 8. Conectar Jenkins y SonarQube

Es necesario que ambos contenedores esten en la misma red Docker.

Ejecutar:

```
docker network create jenkins-net
docker network connect jenkins-net jenkins
docker network connect jenkins-net sonarqube
```

Esto permite que Jenkins pueda comunicarse con SonarQube usando el nombre del contenedor.

---

## 9. Crear Pipeline en Jenkins

1. Click en:
   New Item
2. Nombre:
   mp-back
3. Tipo:
   Pipeline

---

## 10. Configuracion del Pipeline

En la seccion "Pipeline":

Seleccionar:
Pipeline script

Pegar el siguiente codigo:

```
pipeline {
    agent any

    stages {
        stage('Clonar') {
            steps {
                git branch: 'main', url: 'https://github.com/UDFJDC-ModelosProgramacion/MP_202610_G81_E1_Back'
            }
        }

        stage('Build') {
            steps {
                sh './mvnw clean verify'
            }
        }

        stage('SonarQube') {
            steps {
                sh './mvnw sonar:sonar \
                -Dsonar.projectKey=mp-back \
                -Dsonar.host.url=http://sonarqube:9000 \
                -Dsonar.token=TU_TOKEN_AQUI'
            }
        }
    }
}
```

IMPORTANTE:
Reemplazar TU_TOKEN_AQUI por el token generado en SonarQube.

---

## 11. Ejecutar el Pipeline

En Jenkins:

Click en:
Build Now

---

## 12. Ver resultados en SonarQube

Ir a:

http://localhost:9000

Buscar el proyecto:
mp-back

Se mostraran:

- Bugs
- Vulnerabilities
- Code Smells
- Coverage

---

## 13. Flujo de uso diario

Cada vez que se apague el computador:

### 1. Iniciar contenedores

```
docker start jenkins
docker start sonarqube
```

### 2. Ejecutar analisis

Ir a Jenkins y hacer:

Build Now

### 3. Ver resultados

Abrir SonarQube en el navegador.

---

## 14. Problemas comunes

### 14.1 SonarQube no carga

- Esperar unos segundos (inicio lento)
- Verificar que el contenedor este activo:

```
docker ps
```

---

### 14.2 Error de conexion con SonarQube

Verificar que:

- Ambos contenedores esten en la misma red
- Se use:
  http://sonarqube:9000

No usar:
localhost dentro del pipeline

---

### 14.3 Jenkins falla en el build

- Revisar el log del pipeline

- Verificar que el proyecto compile localmente
<img width="1045" height="532" alt="image" src="https://github.com/user-attachments/assets/12f4b57d-54c2-463c-88ea-7dd2a9ac7300" />
---

### 14.4 No aparecen cambios

Asegurense de haber hecho el ```git push``` y recargar las paginas 

---

## 15. Limpieza de builds (opcional)

En Jenkins se puede configurar:

Discard old builds

O en el pipeline:

***
options {
    buildDiscarder(logRotator(numToKeepStr: '5'))
}
***

## 16. Configuracion de reglas en SonarQube (importante)

En algunos casos, SonarQube puede marcar errores o advertencias que no coinciden con los lineamientos del proyecto.

Un caso comun en este proyecto es el uso de:

@Autowired

SonarQube lo marca como problema de "Reliability", sugiriendo usar inyeccion por constructor en lugar de inyeccion por campo.

Sin embargo, en este proyecto:
- El uso de @Autowired fue indicado por el profe
- No se desea cambiar la implementacion

Por lo tanto, se debe desactivar esa regla.

---

## 16.1 Por que no se puede desactivar directamente

Por defecto, SonarQube usa el perfil:

Sonar way

Este perfil:
- Es de solo lectura
- No permite modificar reglas

---

## 16.2 Crear un perfil personalizado

1. Ir a:
   Quality Profiles

2. Buscar:
   Java

3. Ubicar el perfil:
   Sonar way

4. Hacer click en los tres puntos (menu)

5. Seleccionar:
   Copy

6. Asignar un nombre, por ejemplo:
   java-custom

<img width="1191" height="646" alt="image" src="https://github.com/user-attachments/assets/71a84c7f-6051-4149-a957-0d3e22fc56dc" />


---

## 16.3 Activar el nuevo perfil

1. Entrar al perfil creado (java-custom)

2. Click en:
   Set as Default

Esto hace que todos los proyectos Java usen este perfil.

---

## 17.4 Desactivar la regla de @Autowired

1. Dentro del perfil, buscar:

field injection

o

@Autowired

2. Ubicar la regla relacionada con:

"Field injection should be avoided"

3. Click en la regla

4. Seleccionar:
   Deactivate

---

## 17.5 Aplicar cambios

Despues de modificar el perfil, es necesario ejecutar nuevamente el analisis:

```
Build Now (en Jenkins)
```

---

## 17.6 Resultado esperado

- Desaparecen los errores relacionados con @Autowired
- Mejora el rating de calidad
- El analisis se ajusta a las reglas del proyecto

---

## 16.7 Nota

En entornos profesionales:

- Normalmente se usa inyeccion por constructor
- Pero SonarQube siempre debe adaptarse al contexto del proyecto

No al revez.
Tambien no abusar de esto >:(, no podemos simplemente esconder bajo el tapete el codigo sucio que tengamos en el proyecto, la idea de esta herramienta es cumplir buenas practicas.
---

## 17. Conclusion

Con esta configuracion se obtiene:

- Compilacion automatica
- Ejecucion de pruebas
- Analisis de calidad
- Pipeline funcional

Todo ejecutado localmente con Docker.

Esto simula el flujo de Integracion Continua usado en entornos reales.

---