# Deploy by kubectl

    git clone https://github.com/PanDAWMS/helm-k8s.git

    cd harvester/kubernetes

set up `clusterIP` and `MYSQL_PASSWORD`in **mariadb.yaml**

set up `FIXME` part in **panda-harvester.yaml**

set up queue config in **panda-queue.yaml**

set up `replicas ` and `nameservers` in **deployment-harvester.yaml**

    kubectl apply -f *.yaml 

input proxy secret by kubectl

     kubectl create secret generic atlas-proxy --from-file=**your proxy**  -o yaml --dry-run | kubectl replace -f -