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

## Correctifs du chart amont (`values.yaml`)

**Base de données en `CrashLoopBackOff`** (`data directory ".../pgdata/pg18" has invalid permissions`). Le chart amont force `fsGroup: 999`. Sur les volumes Ceph RBD, Kubernetes ajoute alors au montage les droits de groupe et le bit setgid (`drwxrws---`), et PostgreSQL refuse de démarrer. Le conteneur d'init amont (`data-permissions-ensurer`) ne suffit pas : il ignore ses erreurs (`|| true`). Le conteneur `data-permissions-fix` (`database.internal.extrInitContainers`) retire `g+rwxs` sur tout `pgdata` et **échoue explicitement** si un dossier reste trop ouvert. L'erreur apparaît ainsi dans l'init, au lieu d'une boucle de redémarrages silencieuse.

**Secrets internes figés** (`core.secret`, `core.xsrfKey`, `core.tokenKey`/`tokenCert`, `jobservice.secret`, `registry.secret`, `registry.credentials.htpasswdString`). Sans eux, Helm les régénère au hasard à chaque `helm upgrade` : core, jobservice et registry redémarrent, les jetons en cours sont invalidés, et des 502 apparaissent pendant les builds CI. Ce sont les valeurs qui étaient en place, donc l'upgrade ne change rien pour les clients.
