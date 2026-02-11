# health-postgres

Repositório de configuração Helm para o Postgres usado no HealthDataPlatform.

## Estrutura


## Chart utilizado

Este repositório usa o chart oficial da Bitnami:


## Como usar com Argo CD

Exemplo de Application:

```yaml
source:
  repoURL: git@github.com:lilianasacorreia/health-postgres.git
  path: helm/postgres
  targetRevision: main
  helm:
    chart: postgresql
    repo: https://charts.bitnami.com/bitnami
    valueFiles:
      - values.yaml



---

# 🎯 Próximo passo

Agora que tens:

- health-hapi-fhir  
- hl7-v2-connector  
- fhir-processor  
- health-redpanda  
- health-postgres  

O passo seguinte é criar o **repositório health-infra**, onde vamos colocar:

- Argo CD  
- Applications  
- Namespace `datacluster`  
- Umbrella chart (opcional)  
- Policies globais  

Se quiseres, preparo-te **toda a estrutura do health-infra** já pronta para commit.