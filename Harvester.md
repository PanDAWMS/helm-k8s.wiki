# Deployment

## Deploy by kubectl

    git clone https://github.com/PanDAWMS/helm-k8s.git

    cd helm-k8s/harvester/kubernetes

set up `clusterIP` and `MYSQL_PASSWORD`in **mariadb.yaml** #note `clusterIP` should be under subnet.

set up `FIXME` part in **panda-harvester.yaml**

set up Queue configuration in **panda-queue.yaml**

set up `replicas ` and `nameservers` in **deployment-harvester.yaml**

    kubectl apply -f . 

input proxy secret by kubectl

     kubectl create secret generic proxy-file --from-file=<proxy file>  -o yaml --dry-run | kubectl replace -f -


## Deploy by helm

    git clone https://github.com/PanDAWMS/helm-k8s.git

    cd helm-k8s/harvester/helm

set up all parameter in **values.yaml**

    helm install <Name> .

input Queue configuration and proxy by kubectl

    kubectl create configmap panda-queue --from-file <queue config file> -o yaml --dry-run | kubectl replace -f -

    kubectl create secret generic proxy-file --from-file=<proxy file>  -o yaml --dry-run | kubectl replace -f -

The Queue configuration and proxy file will be under directory **/usr/etc/panda/**

### Submitter configuration

use following command to input submitter configuration

    kubectl create configmap submitter-config --from-file <submitter configure> -o yaml --dry-run | kubectl replace -f -

_submitter configuration_ could be file or directory.

The file will be under directory **/usr/etc/panda/**

# Maintenance

### How to access harvester container/pod

use following command to list all pods

    kubectl get pods

The pods named **harvester-deployment-xxxxxx** are harvester pods.

use following command to access the pod/container.

    kubectl exec -it <pod name> -- /bin/sh

### How to edit config

use following command to list all configmaps

    kubectl get configmaps

`panda-common` is panda_common.cfg

`panda-harvester` is panda_harvester.cfg

`panda-queue` is panda_queueconfig.json

You can use

    kubectl edit configmaps <configmaps name>

to edit the config. Or you can use

    kubectl create configmap <configmaps name> --from-file <config file> -o yaml --dry-run | kubectl replace -f -

to replace old config. And reload config by command

    kubectl exec -it <pod name> -- /usr/etc/rc.d/init.d/panda_harvester-uwsgi reload



