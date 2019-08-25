# 参考ドキュメント

* https://cloud.google.com/solutions/spark-on-kubernetes-engine
* https://github.com/GoogleCloudPlatform/spark-on-k8s-gcp-examples

# Staging The Example Jar using the Resource Staging Server

https://github.com/GoogleCloudPlatform/spark-on-k8s-gcp-examples/tree/master/github-insights#staging-the-example-jar-using-the-resource-staging-server

```
Spark on Kubernetes ships with a Resource Staging Server that can be used to stage
resources such as jars and files local to the submission machine. The Spark submission
client uploads the resources to the Resource Staging Server, from where they are
downloaded by the init-container into the Spark driver and executor Pods so they can
be used by the driver and executors. To use it, the Resource Staging Server needs to
be deployed to the Kubernetes cluster and the Spark configuration property
spark.kubernetes.resourceStagingServer.uri needs to be set accordingly. Please refer
to the documentation for more details on how to deploy and use the Resource Staging Server. 
```

https://apache-spark-on-k8s.github.io/userdocs/running-on-kubernetes.html#dependency-management

```
Application dependencies that are being submitted from your machine need to be sent to
a resource staging server that the driver and executor can then communicate with to
retrieve those dependencies. A YAML file denoting a minimal set of Kubernetes resources
that runs this service is located in the file conf/kubernetes-resource-staging-server.yaml.
This YAML file configures a Deployment with one pod running the resource staging server
configured with a ConfigMap, and exposes the server through a Service with a fixed NodePort.
Deploying a resource staging server with the included YAML file requires you to have
permissions to create Deployments, Services, and ConfigMaps.

To run the resource staging server with default configurations, the Kubernetes resources can be created:

kubectl create -f conf/kubernetes-resource-staging-server.yaml
and then you can compute the value of Pi as follows:

bin/spark-submit \
  --deploy-mode cluster \
  --class org.apache.spark.examples.SparkPi \
  --master k8s://<k8s-apiserver-host>:<k8s-apiserver-port> \
  --kubernetes-namespace default \
  --conf spark.executor.instances=5 \
  --conf spark.app.name=spark-pi \
  --conf spark.kubernetes.driver.docker.image=kubespark/spark-driver:v2.2.0-kubernetes-0.5.0 \
  --conf spark.kubernetes.executor.docker.image=kubespark/spark-executor:v2.2.0-kubernetes-0.5.0 \
  --conf spark.kubernetes.initcontainer.docker.image=kubespark/spark-init:v2.2.0-kubernetes-0.5.0 \
  --conf spark.kubernetes.resourceStagingServer.uri=http://<address-of-any-cluster-node>:31000 \
  ./examples/jars/spark-examples_2.11-2.2.0-k8s-0.5.0.jar

The Docker image for the resource staging server may also be built from source,
in a similar manner to the driver and executor images. The Dockerfile is provided
in dockerfiles/resource-staging-server/Dockerfile.

The provided YAML file specifically sets the NodePort to 31000 on the service’s specification.
If port 31000 is not available on any of the nodes of your cluster, you should remove the
NodePort field from the service’s specification and allow the Kubernetes cluster to determine
the NodePort itself. Be sure to provide the correct port in the resource staging server URI
when submitting your application, in accordance to the NodePort chosen by the Kubernetes cluster.
```