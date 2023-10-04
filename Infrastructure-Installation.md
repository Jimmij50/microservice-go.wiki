# Infrastructure Installation

## Local K8s Deployment
* Install minikube

    [minikube start](https://minikube.sigs.k8s.io/docs/start/)
    
    K8s status monitoring
    ```shell
    minikube dashboard
    ```



* Install helm 
## Install postgres 
* Installation using helm
   ```shell
   helm install my-release \
    --set auth.postgresPassword=secretpassword
    oci://registry-1.docker.io/bitnamicharts/postgresql
   ```
   **Attention:** To reinstall postgres using a new password, need to delete corresponding SVC

* Run Postgres client (psql) inside k8s
   ```shell
   kubectl run my-release-postgresql-client --rm --tty -i --restart='Never' --namespace default --image docker.io/bitnami/postgresql:16.0.0- 
   debian-11-r3 --env="PGPASSWORD=$POSTGRES_PASSWORD" \
      --command -- psql --host my-release-postgresql -U postgres -d postgres -p 5432
   ```
* Forward Postgres outside k8s deployment and run postgres client outside 
   ```shell
    kubectl port-forward --namespace default svc/my-db-postgresql 5432:5432 &
    PGPASSWORD="$POSTGRES_PASSWORD" psql --host 127.0.0.1 -U postgres -d postgres -p 5432
   ```

    **Attention** may need to change the password for user in psql like this:
    ```shell
       sudo -u postgres psql
       \password postgres
     ```
