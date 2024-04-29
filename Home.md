**# ## Criação do cluster Kubernetes via RKE**

https://github.com/felipeagger/rke-cluster-rancher/blob/main/basics.sh

**Pontos de observação:**
No caso do Centos/RKE não pode usar ip , tem que usar o hostname no arquivo de configuração do cluster
Tem que ser criado um usuário rke para todos
tem que ser criado a chave e copiado


```
useradd rke
passwd rke: Senha forte
```
##Cópia da chave ssh para todos os hosts##
Na máquina onde está o RKE tem que fazer a copia da chave para os outros servidores, após a configuração do sshd_conf
ssh-copy-id [rke@34.125.127.87](mailto:rke@34.125.127.87)
No arquivo sudoers precisa colocar o rke para dar o restart no serviço do docker
```
rke ALL=(ALL) NOPASSWD: /bin/systemctl restart docker.service
rke ALL=(ALL) NOPASSWD: /bin/systemctl restart service.service
```

swapoff  a
Parar o firewall
```
systemctl stop firewalld
# firewall-cmd --state
not running
# systemctl is-active firewalld
inactive
# systemctl disable firewalld
Removed /etc/systemd/system/multi-user.target.wants/firewalld.service.
Removed /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
```

Instalar o docker
```
  
systemctl enable docker
systemctl start docker
usermod -aG root rke
usermod -aG docker rke
setfacl -m rke:rwx /var/run/docker.sock
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

root@control-plane03 rke]#  chmod +x kubectl
[root@control-plane03 rke]# mv ./kubectl ~/.local/bin/kubectl
mv: cannot move './kubectl' to '/root/.local/bin/kubectl': No such file or directory
[root@control-plane03 rke]# ls
kubectl
[root@control-plane03 rke]# mv kubectl /usr/local/bin/
[root@control-plane03 rke]# echo $PATH
/sbin:/bin:/usr/sbin:/usr/bin
[root@control-plane03 rke]# mv /usr/local/bin/kubectl /usr/sbin/


Configurações do SSH

PermitRootLogin yes AllowTcpForwarding yes

sudo usermod -aG docker $USER



Instalaçãod o RKE

wget https://github.com/rancher/rke/releases/download/v1.5.6/rke_linux-amd64
chmod +x rke_linux-amd64
echo $PATH
mv rke_linux-amd64 /usr/local/bin/rke
rke


Configuração do cluster.yml
```
[rke@tprancher01prd ~]$ rke config
[+] Cluster Level SSH Private Key Path [~/.ssh/id_rsa]:
[+] Number of Hosts [1]: 7
[+] SSH Address of host (1) [none]: tprancher01prd.terracap.df.gov.br
[+] SSH Port of host (1) [22]:
[+] SSH Private Key Path of host (tprancher01prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher01prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher01prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher01prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: y
[+] Is host (tprancher01prd.terracap.df.gov.br) a Worker host (y/n)? [n]: n
[+] Is host (tprancher01prd.terracap.df.gov.br) an etcd host (y/n)? [n]: y
[+] Override Hostname of host (tprancher01prd.terracap.df.gov.br) [none]: control-plane01
[+] Internal IP of host (tprancher01prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher01prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (2) [none]: tprancher02prd.terracap.df.gov.br
[+] SSH Port of host (2) [22]:
[+] SSH Private Key Path of host (tprancher02prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher02prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher02prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher02prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: y
[+] Is host (tprancher02prd.terracap.df.gov.br) a Worker host (y/n)? [n]: n
[+] Is host (tprancher02prd.terracap.df.gov.br) an etcd host (y/n)? [n]: y
[+] Override Hostname of host (tprancher02prd.terracap.df.gov.br) [none]: control-plane02
[+] Internal IP of host (tprancher02prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher02prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (3) [none]: tprancher03prd.terracap.df.gov.br
[+] SSH Port of host (3) [22]:
[+] SSH Private Key Path of host (tprancher03prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher03prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher03prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher03prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: y
[+] Is host (tprancher03prd.terracap.df.gov.br) a Worker host (y/n)? [n]: n
[+] Is host (tprancher03prd.terracap.df.gov.br) an etcd host (y/n)? [n]: y
[+] Override Hostname of host (tprancher03prd.terracap.df.gov.br) [none]: control-plane03
[+] Internal IP of host (tprancher03prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher03prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (4) [none]: tprancher04prd.terracap.df.gov.br
[+] SSH Port of host (4) [22]:
[+] SSH Private Key Path of host (tprancher04prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher04prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher04prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher04prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: n
[+] Is host (tprancher04prd.terracap.df.gov.br) a Worker host (y/n)? [n]: y
[+] Is host (tprancher04prd.terracap.df.gov.br) an etcd host (y/n)? [n]: n
[+] Override Hostname of host (tprancher04prd.terracap.df.gov.br) [none]: worker-01
[+] Internal IP of host (tprancher04prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher04prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (5) [none]: tprancher05prd.terracap.df.gov.br
[+] SSH Port of host (5) [22]:
[+] SSH Private Key Path of host (tprancher05prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher05prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher05prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher05prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: n
[+] Is host (tprancher05prd.terracap.df.gov.br) a Worker host (y/n)? [n]: y
[+] Is host (tprancher05prd.terracap.df.gov.br) an etcd host (y/n)? [n]: n
[+] Override Hostname of host (tprancher05prd.terracap.df.gov.br) [none]: worker-02
[+] Internal IP of host (tprancher05prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher05prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (6) [none]: tprancher06prd.terracap.df.gov.br
[+] SSH Port of host (6) [22]:
[+] SSH Private Key Path of host (tprancher06prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher06prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher06prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher06prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: n
[+] Is host (tprancher06prd.terracap.df.gov.br) a Worker host (y/n)? [n]: y
[+] Is host (tprancher06prd.terracap.df.gov.br) an etcd host (y/n)? [n]: n
[+] Override Hostname of host (tprancher06prd.terracap.df.gov.br) [none]: worker-03
[+] Internal IP of host (tprancher06prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher06prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] SSH Address of host (7) [none]: tprancher07prd.terracap.df.gov.br
[+] SSH Port of host (7) [22]:
[+] SSH Private Key Path of host (tprancher07prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key path, trying fetch from SSH key parameter
[+] SSH Private Key of host (tprancher07prd.terracap.df.gov.br) [none]:
[-] You have entered empty SSH key, defaulting to cluster level SSH key: ~/.ssh/id_rsa
[+] SSH User of host (tprancher07prd.terracap.df.gov.br) [ubuntu]: rke
[+] Is host (tprancher07prd.terracap.df.gov.br) a Control Plane host (y/n)? [y]: n
[+] Is host (tprancher07prd.terracap.df.gov.br) a Worker host (y/n)? [n]: y
[+] Is host (tprancher07prd.terracap.df.gov.br) an etcd host (y/n)? [n]: n
[+] Override Hostname of host (tprancher07prd.terracap.df.gov.br) [none]: worker-04
[+] Internal IP of host (tprancher07prd.terracap.df.gov.br) [none]:
[+] Docker socket path on host (tprancher07prd.terracap.df.gov.br) [/var/run/docker.sock]:
[+] Network Plugin Type (flannel, calico, weave, canal, aci) [canal]: calico
[+] Authentication Strategy [x509]:
[+] Authorization Mode (rbac, none) [rbac]:
[+] Kubernetes Docker image [rancher/hyperkube:v1.27.11-rancher1]:
[+] Cluster domain [cluster.local]: cluster-prd.terracap
[+] Service Cluster IP Range [10.43.0.0/16]:
[+] Enable PodSecurityPolicy [n]:
[+] Cluster Network CIDR [10.42.0.0/16]:
[+] Cluster DNS Service IP [10.43.0.10]:
[+] Add addon manifest URLs or YAML files [no]:
[rke@tprancher01prd ~]$ ls
```

tprancher01prd.terracap.df.gov.br 
tprancher02prd.terracap.df.gov.br 
tprancher03prd.terracap.df.gov.br 
tprancher04prd.terracap.df.gov.br 
tprancher05prd.terracap.df.gov.br 
tprancher06prd.terracap.df.gov.br 
[tprancher07prd.terracap.df.gov.brls](http://tprancher07prd.terracap.df.gov.brls/)



Procedimento de Instalação do Helm

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

Procedimento de Instalação do Rancher

```
kubectl create namespace cattle-system
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update
```


Instalação do Rancher LATEST passando o parâmetro de hostname

https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/install-upgrade-on-a-kubernetes-cluster
https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/resources/add-tls-secrets

```
helm install rancher rancher-latest/rancher   --namespace cattle-system   --set hostname=rancher.terracap.df.gov.br   --set ingress.tls.source=tls-rancher-ingress

kubectl -n cattle-system create secret tls tls-rancher-ingress   --cert=/home/rke/Certificados/tls.crt   --key=/home/rke/Certificados/tls.key
```


Checar o status do procedimento


;
```
kubectl -n cattle-system rollout status deploy/rancher
kubectl -n cattle-system get deploy rancher
```



```
[rke@tprancher01prd Certificados]$
echo https://rancher.terracap.df.gov.br/dashboard/?setup=$(kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}')

https://rancher.terracap.df.gov.br/dashboard/?setup=rjgxlbjlqgvg9bjbnlhkxlqlwfpx7vcj548zxchtktss76v8nsdnxg

[rke@tprancher01prd Certificados]$
kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}{{ "\n" }}' 
rjgxlbjlqgvg9bjbnlhkxlqlwfpx7vcj548zxchtktss76v8nsdnxg
```
O rancher roda nos nós worker

