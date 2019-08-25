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