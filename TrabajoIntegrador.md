# Trabajo Integrador
## 1. DOCKER

### Archivo Dockerfile
~~~yaml
FROM nginx:alpine

COPY cv.json /usr/share/nginx/html/cv.json
COPY whoami.json /usr/share/nginx/html/whoami.json
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
~~~
#### Explicación Dockerfile
Utilizo la imagen oficial de nginx:alpine como base. Posteriormente copio los archivos JSON que serán servidos a través de la API y el archivo de configuración de NGINX. Por último se documenta que la aplicación escucha en el puerto 80 del contenedor.

### Dockercompose
~~~yaml
services:
  mi-api:
    image: mi-api:latest
    build: .
    ports:
      - "8080:80"
    volumes:
      - ./logs:/var/log/nginx
~~~
#### Explicación Docker Compose
* _Build: ._ construye la imagen utilizando el Dockerfile ubicado en el directorio actual.
* _ports_ publica el puerto 80 del contenedor en el puerto 8080 del host.
* _volumes_ monta un volumen para almacenar los logs generados por NGINX fuera del contenedor. De esta forma los registros permanecerán disponibles incluso si el contenedor es eliminado o recreado.

## 2. KUBERNETES
### Manifiesto Deployment

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-api-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-api
  template:
    metadata:
      labels:
        app: mi-api
    spec:
      containers:
      - name: mi-api
        image: mi-api:latest
        imagePullPolicy: Never
        ports:
        - containerPort: 80
~~~

### Manifiesto Service
~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: mi-api-service
spec:
  selector:
    app: mi-api
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
~~~
### Acceso a la aplicación dentro de k8s
La aplicación se ejecuta mediante un Deployment configurado con 3 réplicas, por lo que k8s creará 3 pods que ejecutan la misma imagen. Debido a que las direcciones IP de los pods pueden cambiar durante su ciclo de vida, no es recomendable acceder a ellos directamente. Para proporcionar un punto de acceso estable dentro del clúster, se necesita usar un servicio de tipo ClusterIP. De esta forma otros pods del cluster podrán consumir la aplicación utilizando el nombre DNS del servicio. En este caso:
~~~
http://mi-api-service
~~~


http://mi-api-service
## 3. Prueba práctica
La aplicación utiliza NGINX como servidor web para servir información en formato JSON a través de endpoints HTTP. Si bien no existe lógica de negocio ni procesamiento dinámico, el servicio puede consumirse como una API REST simple para obtener información de mi perfil profesional y una breve presentación. Los endpoint disponibles son los siguientes:
## EndPoint 1:
### Entrada
```http
GET /cv
```
### Salida esperada:
```json
{
  "nombre": "Esteban Noblega",
  "perfil": "Administrador de redes e infraestructura",
  ...
}
```
## EndPoint 2:
### Entrada
```http
GET /whoami
```
### Salida esperada:
```json
{
  "Whoami": "Me llamo Esteban...",
}
```


# ANEXO
## nginx.conf
~~~conf
events {}

http {
    
    server_tokens off;

    access_log /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log;

    server {
        listen 80;

        root /usr/share/nginx/html;
        
        location ~ \.json$ {
            return 403;
        }

        location / {
            return 404;
        }

        location = /whoami {
            default_type application/json;
            try_files /who.json =404;
        }

        location = /cv {
            default_type application/json;
            try_files /cv.json =404;
        }
    }
}
~~~
## cv.json
~~~json
{
  "nombre": "Esteban Noblega",
  "perfil": "Administrador de redes e infraestructura",
  "tecnologias": [
    "Linux",
    "MikroTik",
    "Docker",
    "Nginx Reverse Proxy",
    "Proxmox",
    "Ceph"
  ],
  "sitio": "https://lab.enoblega.com"
}
~~~
## whoami.json
~~~json
{
    "whoami":"Me llamo Esteban, tengo 29 años, soy Ingeniero en Computación y vivo en San Miguel de Tucumán. Me apasionan las redes de telecomunicaciones, lo que me llevó a trabajar administrando un ISP local en donde me encargo de la administración y operación de la infraestructura de red que permite brindar conectividad (FTTH) a los clientes de distintos sectores de la Provincia. A medida que fui ganando experiencia comencé a interesarme en el mundo de los servidores y virtualización. Hoy continuo capacitandome en tecnologías como Docker y Kubernetes buscando aplicar mis conocimientos y, por qué no, evolucionar hacia roles orientados a la administración de infraestructura en la nube"
}
~~~
