# Cilium Installation Tutorial - GKE Cluster

## 🌐 Languages / Idiomas
- [English](#english)
- [Español](#español)
- [Português](#português)

---

## English

### Prerequisites
- Google Cloud SDK installed and configured
- kubectl installed
- Cilium CLI installed

### Credits
**Source:** http://goo.gle/adk-dev-credits

---

## Español

### Tutorial de Instalación de Cilium en GKE

#### 1. Crear Cluster
```bash
gcloud container clusters create kcdgt \
    --zone us-central1 \
    --no-enable-dataplane-v2 \
    --no-enable-network-policy
```

#### 2. Instalar Cilium CLI
Seguir las instrucciones en: https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/

#### 3. Instalar Cilium en tu Cluster
```bash
cilium install --version 1.17.4 --set cluster.name=kcdgt
```

#### 4. Obtener Credenciales del Cluster
```bash
gcloud container clusters get-credentials kcdgt --zone us-central1
```

#### 5. Verificar Pods e Instalación
```bash
kubectl get pods -n kube-system
```

#### 6. Verificar Estado de Cilium
```bash
cilium status --wait
```

#### 7. (Opcional) Test de Conectividad
```bash
cilium connectivity test
```

#### 8. Habilitar Hubble UI
```bash
cilium hubble enable --ui
```

#### 9. Esperar a que Hubble esté Listo
```bash
cilium status --wait
```

#### 10. Exponer Hubble UI
```bash
kubectl patch svc hubble-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'
```

#### 11. Obtener IP de Hubble UI
```bash
kubectl get svc hubble-ui -n kube-system
```

---

## Português

### Tutorial de Instalação do Cilium no GKE

#### 1. Criar Cluster
```bash
gcloud container clusters create kcdgt \
    --zone us-central1 \
    --no-enable-dataplane-v2 \
    --no-enable-network-policy
```

#### 2. Instalar o Cilium CLI
Seguir as instruções em: https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/

#### 3. Instalar o Cilium no seu Cluster
```bash
cilium install --version 1.17.4 --set cluster.name=kcdgt
```

#### 4. Obter as Credenciais do seu Cluster
```bash
gcloud container clusters get-credentials kcdgt --zone us-central1
```

#### 5. Verificar seus Pods e sua Instalação
```bash
kubectl get pods -n kube-system
```

#### 6. Verificar o Status do seu Cilium
```bash
cilium status --wait
```

#### 7. (Opcional) Teste de Conectividade
```bash
cilium connectivity test
```

#### 8. Habilitar o Hubble UI
```bash
cilium hubble enable --ui
```

#### 9. Aguardar o Hubble estar Habilitado
```bash
cilium status --wait
```

#### 10. Expor o IP do Hubble na Internet
```bash
kubectl patch svc hubble-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'
```

#### 11. Obter o IP para Acesso
```bash
kubectl get svc hubble-ui -n kube-system
```

---

## 📋 Summary of Commands

### Cluster Setup
```bash
# Create GKE cluster
gcloud container clusters create kcdgt \
    --zone us-central1 \
    --no-enable-dataplane-v2 \
    --no-enable-network-policy

# Get cluster credentials
gcloud container clusters get-credentials kcdgt --zone us-central1
```

### Cilium Installation
```bash
# Install Cilium
cilium install --version 1.17.4 --set cluster.name=kcdgt

# Check status
cilium status --wait

# Verify installation
kubectl get pods -n kube-system
```

### Hubble UI Setup
```bash
# Enable Hubble UI
cilium hubble enable --ui

# Wait for Hubble to be ready
cilium status --wait

# Expose Hubble UI
kubectl patch svc hubble-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'

# Get external IP
kubectl get svc hubble-ui -n kube-system
```

---

## 🔗 Useful Links
- [Cilium Documentation](https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/)
- [Original Credits](http://goo.gle/adk-dev-credits)

---

## 📝 Notes
- Make sure to replace `kcdgt` with your desired cluster name if needed
- The cluster is created in `us-central1` zone - modify according to your requirements
- Hubble UI will be accessible via the LoadBalancer IP once the service is exposed