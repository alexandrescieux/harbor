# harbor

## Template

````bash
helm template harbor --namespace harbor .
````

## Installation

````bash
helm install harbor --create-namespace --namespace harbor .
````

## Mise à jour

````bash
helm upgrade harbor --install --create-namespace --namespace harbor .
````

## Suppression

````bash
helm delete harbor --namespace harbor
````

## Redémarrage

````bash
kubectl rollout restart deployment harbor-core -n harbor
````
