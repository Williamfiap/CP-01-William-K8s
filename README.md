## Check Point 01 – Aplicação Web no Kubernetes (SafeBank Digital)

# Nome: William Coelho
# RM:  556336


Entrega do CP-01: publicação de uma página estática (Nginx) em Kubernetes, com Pods, Service e Deployment, exposta via port-forward e pronta para escalar.

## O que foi entregue
- Pod com Nginx (porta 80)
- Service do tipo ClusterIP (acesso via port-forward)
- Deployment com réplicas configuráveis (2+)
- README com instruções, justificativa da estratégia e evidências (prints)

## Estratégia de exposição escolhida
- Principal: kubectl port-forward (sobre Service ClusterIP)
	- Justificativa: simples, segura e ideal para ambiente local; não exige LoadBalancer/Ingress nem portas abertas no host.

## Arquivos do repositório
- `pod.yaml` – Pod Nginx (exemplo unitário; usa o mesmo rótulo do Deployment)
- `service.yaml` – Service ClusterIP para ser acessado via port-forward
- `deployment.yaml` – Deployment gerenciando réplicas da aplicação
- `README.md` – este guia

## Como reproduzir (PowerShell)
Pré-requisitos: kubectl configurado e um cluster local ativo (Minikube ou kind).

Opcional (como foi feito nos testes com kind):
```powershell
kind create cluster --name cluster-safebank-will
kubectl cluster-info --context kind-cluster-safebank-will
kind get clusters
```

1) Criar namespace
```powershell
kubectl create namespace safebank-will
```

2) Aplicar os manifestos
```powershell
kubectl apply -f deployment.yaml -n safebank-will
kubectl apply -f service.yaml -n safebank-will
# opcional: kubectl apply -f pod.yaml -n safebank-will
```

3) Verificar recursos
```powershell
kubectl get pods -n safebank-will
kubectl get svc -n safebank-will
```

4) Acessar a aplicação (port-forward)
```powershell
kubectl port-forward -n safebank-will svc/safebank-app 80:80
# então acesse http://localhost
```

5) Escalar as réplicas (ex.: 15)
```powershell
kubectl scale deployment safebank-app --replicas=15 -n safebank-will
kubectl get pods -n safebank-will
```

## Evidências (prints)
As imagens a seguir demonstram: criação do namespace, Pods em execução, Service exposto, escala de réplicas e acesso à página.

![print 1](./1.png)
![print 2](./2.png)
![print 3](./3.png)
![print 4](./4.png)
![print 5](./5.png)
![print 6](./6.png)
![print 7](./7.png)

## Decisão e justificativa
- Escolha: port-forward como estratégia de exposição
	- Não exige LoadBalancer/Ingress nem mapeamento de portas do Docker/WSL2
	- Acesso restrito e simples via localhost
	- Compatível com ambientes locais (Minikube/kind) e ótimo para evidências

## Observações
- Para produção, recomenda-se Ingress Controller ou Service LoadBalancer com DNS/HTTPS.

## Comandos executados (histórico) e por quê

Observação: comandos abaixo foram executados em PowerShell no diretório do projeto.

- Navegar para a pasta do projeto e limpar a tela
```powershell
cd Desktop
cd CP-1-Will
cls
```
Por quê: entrar no diretório que contém os manifestos e manter o terminal limpo.

- Criar e validar o cluster local com kind
```powershell
kind create cluster --name cluster-safebank-will
kubectl cluster-info --context kind-cluster-safebank-will
kind get clusters
```
Por quê: criar um cluster Kubernetes local para testes e confirmar que o contexto kubectl aponta para o cluster recém-criado.

- Criar e checar o namespace de trabalho
```powershell
kubectl create ns safebank-will
kubectl get ns
```
Por quê: isolar os recursos do projeto em um namespace dedicado e verificar sua criação.

- Aplicar os manifestos (Pod, Service, Deployment)
```powershell
kubectl apply -f pod.yaml -n safebank-will
kubectl apply -f service.yaml -n safebank-will
kubectl apply -f deployment.yaml -n safebank-will
```
Por quê: criar a aplicação (Nginx), expor internamente via Service ClusterIP e gerenciar réplicas via Deployment.

- Inspecionar recursos criados
```powershell
kubectl get pods -n safebank-will
kubectl get service -n safebank-will
kubectl get deployment -n safebank-will
```
Por quê: confirmar que os Pods estão em Running, o Service está exposto e o Deployment está ativo.

- Acessar a aplicação via port-forward (alternativa local)
```powershell
kubectl port-forward svc/safebank-app 80:80 -n safebank-will
```
Por quê: expor temporariamente a porta do Service para localhost (útil para teste rápido).

- Escalar a aplicação e verificar o resultado
```powershell
kubectl scale deployment safebank-app --replicas=15 -n safebank-will
kubectl get pods -n safebank-will
```
Por quê: demonstrar escalabilidade criando múltiplas réplicas e checar se os Pods sobem corretamente.

- Registrar o histórico de comandos do terminal
```powershell
doskey /history
```
Por quê: capturar a sequência de comandos executados para evidências (print 7).