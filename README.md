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

## Robot de publication Helm OCI

Le chart crée le Secret `helm-publisher-registry` dans le namespace Harbor avec les identifiants du robot `robot$helm-publisher` définis dans `values.yaml`. Celui-ci sert aux publications OCI vers le registre Harbor. Le mot de passe étant stocké dans les valeurs du chart, ne pas publier ce dépôt ou son historique dans un espace non privé.
