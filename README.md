# Lab Kubernetes basico

Practica corta para ver los objetos base de Kubernetes sin quemarse la cabeza.

Duracion objetivo: 60 minutos.

Vas a usar:

- `ConfigMap`
- `Pod` con dos contenedores
- `ReplicaSet`
- `Deployment`
- `Service`
- `requests` y `limits`
- labels y selectors
- rollout basico

Imagen usada por el lab:

- `docker.io/formatecc4/k8s-lab-web:v1`
- `docker.io/formatecc4/k8s-lab-web:v2`

## 0. Idea general

Kubernetes no ejecuta "cosas sueltas". Vos declaras estado deseado y el cluster intenta mantenerlo.

En este lab vamos a usar una app web simple con Nginx.

## 1. Tener un cluster local

Elegir una opcion.

### Opcion A: Docker Desktop

1. Abrir Docker Desktop.
2. Habilitar Kubernetes desde la configuracion.
3. Esperar a que diga que Kubernetes esta corriendo.
4. Usar el contexto:

```bash
kubectl config use-context docker-desktop
kubectl get nodes
```

### Opcion B: Minikube en macOS o Linux

Requiere Docker corriendo. Instalacion oficial: https://minikube.sigs.k8s.io/docs/start/

En macOS, con Homebrew:

```bash
brew install minikube kubectl
minikube start --driver=docker
kubectl get nodes
```

En Linux, instalar `minikube` y `kubectl` con la guia oficial y despues ejecutar:

```bash
minikube start --driver=docker
kubectl get nodes
```

## 2. Preparar namespace

```bash
cd k8s-lab-basico

kubectl config current-context
kubectl get nodes

kubectl apply -f manifests/00-namespace.yaml
kubectl config set-context --current --namespace=k8s-lab
```

## 3. ConfigMap

Un `ConfigMap` guarda configuracion no sensible.

```bash
kubectl apply -f manifests/01-configmap.yaml
kubectl get configmap
```

Verlo:

```bash
kubectl describe configmap app-config
```

Idea clave: la configuracion puede vivir fuera de la imagen del contenedor.

## 4. Pod con dos contenedores

Aplicar:

```bash
kubectl apply -f manifests/02-pod-multicontainer.yaml
kubectl get pods
```

Este Pod tiene:

- `web`: Nginx sirve HTTP.
- `content-writer`: escribe un HTML en un volumen compartido.

Ver detalle:

```bash
kubectl describe pod multi-container-demo
```

Buscar en el YAML:

- `containers`
- `volumeMounts`
- `emptyDir`
- `resources.requests`
- `resources.limits`

Probar:

```bash
kubectl port-forward pod/multi-container-demo 8081:80
```

En otra terminal, abrir `http://localhost:8081` en el navegador o ejecutar:

```bash
curl http://localhost:8081
```

Salir del `port-forward` con `Ctrl+C`.

Idea clave: un Pod puede tener mas de un contenedor cuando colaboran muy de cerca.

## 5. ReplicaSet

Un `ReplicaSet` mantiene una cantidad de Pods.

```bash
kubectl apply -f manifests/03-replicaset.yaml
kubectl get rs
kubectl get pods -l app=rs-demo
```

Borrar un solo Pod:

```bash
kubectl get pods -l app=rs-demo
kubectl delete pod <nombre-de-un-pod-rs-demo>
kubectl get pods -l app=rs-demo
```

Idea clave: si faltan replicas, Kubernetes crea reemplazos.

No vamos a trabajar mucho con ReplicaSet directo. En el dia a dia normalmente usamos `Deployment`.

## 6. Deployment

Un `Deployment` es la forma comun de correr una app.

```bash
kubectl apply -f manifests/04-deployment.yaml
kubectl get deployment
kubectl get pods -l app=web-demo
```

Escalar:

```bash
kubectl scale deployment web-demo --replicas=3
kubectl get pods -l app=web-demo
```

Volver a 2:

```bash
kubectl scale deployment web-demo --replicas=2
```

Idea clave: el Deployment declara cuantas replicas queres y Kubernetes intenta mantenerlas.

## 7. Service

Los Pods cambian de nombre e IP. El `Service` da un nombre estable.

```bash
kubectl apply -f manifests/05-service.yaml
kubectl get service
kubectl get endpoints web-demo
kubectl get endpointslices -l kubernetes.io/service-name=web-demo
```

Si `kubectl get endpoints` muestra un warning en Kubernetes nuevo, no es un error.
`EndpointSlice` es el objeto moderno que registra esos destinos.

Mirar la relacion entre labels y selector:

```bash
kubectl get pods -l app=web-demo --show-labels
kubectl describe service web-demo
```

En el YAML:

- El Deployment crea Pods con label `app=web-demo`.
- El Service tiene selector `app=web-demo`.
- Por eso el Service sabe a que Pods enviar trafico.

Probar:

```bash
kubectl port-forward svc/web-demo 8080:80
```

En otra terminal, abrir `http://localhost:8080` en el navegador o ejecutar:

```bash
curl http://localhost:8080
```

Salir con `Ctrl+C`.

Idea clave: el Service selecciona Pods por labels y les da una entrada estable.

## 8. Llamar al Service desde otro Pod

Creamos un cliente simple con BusyBox.

```bash
kubectl apply -f manifests/06-client.yaml
kubectl get pods -l app=client
```

Llamar al Service por nombre DNS interno:

```bash
kubectl exec deployment/client -- wget -qO- http://web-demo
```

Ver endpoints otra vez:

```bash
kubectl get endpoints web-demo
kubectl get endpointslices -l kubernetes.io/service-name=web-demo
```

Idea clave: dentro del cluster, otros Pods pueden llamar al Service por nombre.

## 9. Rollout basico

Demo breve para ver que un `Deployment` puede cambiar version y volver atras.

Cambiar la imagen:

```bash
kubectl set image deployment/web-demo web=docker.io/formatecc4/k8s-lab-web:v2
kubectl rollout status deployment/web-demo
kubectl rollout history deployment/web-demo
```

Probar la app otra vez:

```bash
kubectl port-forward svc/web-demo 8080:80
```

En otra terminal, abrir `http://localhost:8080` en el navegador o ejecutar:

```bash
curl http://localhost:8080
```

Salir del `port-forward` con `Ctrl+C`.

Volver a la version anterior:

```bash
kubectl rollout undo deployment/web-demo
kubectl rollout status deployment/web-demo
```

Idea clave: el Deployment permite cambiar version de forma controlada.

## 10. Limpieza

```bash
kubectl delete namespace k8s-lab
kubectl config set-context --current --namespace=default
```

Si usaste Minikube y queres apagarlo:

```bash
minikube stop
```

## Mapa mental final

- `Pod`: unidad minima donde corren contenedores.
- `ConfigMap`: configuracion no sensible.
- `ReplicaSet`: mantiene N replicas.
- `Deployment`: maneja replicas y cambios de una app.
- `Service`: acceso estable a Pods.
- `requests`: lo minimo que el contenedor pide.
- `limits`: lo maximo que puede usar.
- `labels`: etiquetas para identificar objetos.
- `selector`: regla para encontrar objetos por labels.
- `rollout`: cambio controlado de version en un Deployment.

## Si algo falla

Comandos utiles:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events --sort-by=.lastTimestamp
```

No hace falta memorizar todo. La idea es entender que objeto mirar primero.

## Fuentes oficiales

- Minikube: https://minikube.sigs.k8s.io/docs/start/
- Docker Desktop Kubernetes: https://docs.docker.com/desktop/use-desktop/kubernetes/
- Kubernetes hello minikube: https://kubernetes.io/docs/tutorials/hello-minikube/
