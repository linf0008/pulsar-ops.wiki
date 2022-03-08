helm chart install的时候默认的proxy是公网Load balancer
如果安装完之后手动改成内网Load balancer的话
需要手动重新启动一下各个集群的broker - 将pod数量改成0 然后再改回去
否则broker还会去访问之前的proxy ip 导致跨集群通信失败

### 修改CoreDNS配置

    kubectl edit configmap coredns --namespace kube-system