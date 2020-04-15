### Deploy by kubectl

    git clone https://github.com/PanDAWMS/helm-k8s.git

    cd harvester/kubernetes

set up `clusterIP` and `MYSQL_PASSWORD`in **mariadb.yaml**

set up `FIXME` part in **panda-harvester.yaml**

set up Queue configuration in **panda-queue.yaml**

set up `replicas ` and `nameservers` in **deployment-harvester.yaml**

    kubectl apply -f *.yaml 

input proxy secret by kubectl

     kubectl create secret generic atlas-proxy --from-file=<proxy file>  -o yaml --dry-run | kubectl replace -f -


### Deploy by helm

    git clone https://github.com/PanDAWMS/helm-k8s.git

    cd harvester/helm

set up all parameter in **values.yaml**

    helm install <Name> .

input Queue configuration and proxy by kubectl

    kubectl create configmap panda-queue --from-file <queue config file> -o yaml --dry-run | kubectl replace -f -

    kubectl create secret generic proxy --from-file=<proxy file>  -o yaml --dry-run | kubectl replace -f -
