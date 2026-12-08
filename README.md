# 📊 AWS Monitoring & Security — Monitorar uma Instância do EC2

Documentação técnica e guia prático do laboratório **Monitorar uma instância do EC2** (*AWS Training and Certification*), demonstrando a integração entre **Amazon EC2**, **Amazon CloudWatch** e **Amazon SNS** para detecção proativa de anomalias de desempenho e resposta a possíveis comprometimentos de segurança (como mineração maliciosa ou malware).

---

## 🎯 Objetivos e Arquitetura do Laboratório

* **Comunicação e Alertas (Amazon SNS):** Criação de tópico padrão (`MyCwAlarm`) e confirmação de assinatura via e-mail para entrega imediata de notificações operacionais.
* **Monitoramento e Alarmes (Amazon CloudWatch):** Coleta da métrica `CPUUtilization` por instância EC2 e configuração de alarme estático (`LabCPUUtilizationAlarm`) para disparo acima de **60%** de uso médio em períodos de **1 minuto**.
* **Simulação de Anomalia (EC2 Stress Test):** Execução de carga sintética de 100% de CPU via AWS Systems Manager Session Manager (`stress`) para validar o disparo do alarme e o envio de alerta.
* **Observabilidade Centralizada (CloudWatch Dashboards):** Construção de painel personalizado (`LabEC2Dashboard`) com visualização em linha para acompanhamento contínuo da instância.

---

## 🛠️ Roteiro Técnico Executado

### Tarefa 1: Configuração do Amazon SNS

1. Acesso ao console do **Amazon Simple Notification Service (SNS)** e criação de um tópico do tipo **Standard** com o nome **`MyCwAlarm`**.
2. Criação de uma assinatura (*Subscription*) vinculada ao tópico `MyCwAlarm`:
   * **Protocolo:** `Email`
   * **Endpoint:** Endereço de e-mail do administrador
3. Validação do link de confirmação recebido por e-mail, alterando o status da assinatura de `Pending confirmation` para **`Confirmed`**.

---

### Tarefa 2: Criação do Alarme no Amazon CloudWatch

1. Inspeção das métricas nativas em **CloudWatch > Metrics > EC2 > Per-Instance Metrics**, selecionando `CPUUtilization` da instância **`Stress Test`**.
2. Criação do alarme **`LabCPUUtilizationAlarm`** com os seguintes parâmetros:

| Parâmetro | Configuração Aplicada |
| :--- | :--- |
| **Namespace / Métrica** | `AWS/EC2` — `CPUUtilization` |
| **Instância Monitorada** | `Stress Test` |
| **Estatística e Período** | `Average` (Média) — `1 minute` |
| **Tipo de Limite** | `Static` (Estático) |
| **Condição de Disparo** | `Greater > 60` (Maior que 60%) |
| **Ação (`In alarm`)** | Notificar tópico SNS existente: `MyCwAlarm` |

---

### Tarefa 3: Teste de Estresse na Instância EC2 e Validação

1. Conexão à instância **`Stress Test`** via **AWS Systems Manager Session Manager** (`EC2InstanceURL`).
2. Execução do utilitário `stress` para forçar 10 workers de CPU durante 400 segundos (simulando pico anômalo de processamento):

```bash
sudo stress --cpu 10 -v --timeout 400s

````
Monitoramento dos processos em tempo real em uma segunda sessão de terminal:

```bash
top

````
1. Resultados Observados:

O gráfico da métrica CPUUtilization ultrapassou a linha de limite de 60%, atingindo ~100%.

O estado do alarme LabCPUUtilizationAlarm transitou para In alarm.

O Amazon SNS disparou automaticamente o e-mail de alerta (AWS Notification) confirmando a violação do limite.

Tarefa 4: Criação do Painel (Dashboard) do CloudWatch

1.Criação de um painel personalizado em CloudWatch > Dashboards nomeado LabEC2Dashboard.

2. Adição de widget do tipo Linha (Line) vinculado à métrica EC2 > Per-Instance Metrics > CPUUtilization da instância Stress Test.

3. Salvamento do painel para visualização rápida e centralizada do comportamento histórico da CPU.

   .

🛡️ Relevância em Segurança da Informação

Picos repentinos e sustentados de utilização de CPU sem aumento legítimo de tráfego frequentemente indicam atividades maliciosas em instâncias comprometidas, tais como cryptojacking (mineração não autorizada de criptomoedas), execução de malware ou ataques de negação de serviço internos. A combinação de CloudWatch Alarms + SNS reduz o tempo médio de detecção (MTTD) e permite acionar equipes de resposta ou automações de contenção imediatamente.

.

🔗 Portfólio de Estudos em Segurança AWS

Ciclo de Vida de Segurança — Detecção: [suspicious link removed]

Auditoria e Governança com AWS CloudTrail: [suspicious link removed]

Governança e Conformidade com AWS Config: [suspicious link removed]

Ciclo de Vida de Segurança — Resposta: [suspicious link removed]

Laboratório Prático — Monitorar uma Instância do EC2: aws-ec2-cloudwatch-sns-monitoring-lab (este repositório)
