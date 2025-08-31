# Relatório de Implementação de Serviços AWS

**Data:** 31/08/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Marcus Daniel  

---

## Introdução
Este relatório apresenta o processo de implementação de serviços AWS na empresa **Abstergo Industries**, realizado por **Marcus Daniel**.  
O objetivo do projeto foi implementar três serviços estratégicos da AWS com a finalidade de reduzir custos operacionais, aumentar a eficiência e trazer maior escalabilidade para a infraestrutura de TI.  

---

## Descrição do Projeto
O projeto foi dividido em três etapas, cada uma com foco em um serviço específico.  

### Etapa 1 – Amazon EC2 (Elastic Compute Cloud)  
- **Foco:** Computação escalável e flexível.  
- **Caso de uso:** Migração de servidores locais para instâncias EC2 otimizadas com auto scaling, permitindo pagar apenas pelos recursos utilizados. Essa mudança reduziu custos com hardware físico e trouxe maior flexibilidade para suportar picos de acesso.  

### Etapa 2 – Amazon S3 (Simple Storage Service)  
- **Foco:** Armazenamento seguro e econômico.  
- **Caso de uso:** Implementação de buckets S3 para backup e arquivamento de documentos internos. Com a política de ciclo de vida, arquivos antigos são movidos automaticamente para o **S3 Glacier**, reduzindo significativamente o custo de armazenamento.  

### Etapa 3 – Amazon CloudWatch  
- **Foco:** Monitoramento e otimização de custos.  
- **Caso de uso:** Configuração de dashboards e alertas no CloudWatch para monitorar o consumo de instâncias e serviços. A análise contínua possibilitou a identificação de recursos ociosos, que foram ajustados ou desligados, gerando economia mensal na fatura da AWS.  

---

## Conclusão
A implementação dos serviços **Amazon EC2, Amazon S3 e CloudWatch** trouxe resultados imediatos, como:  

- Redução de custos de infraestrutura em aproximadamente **25%**;  
- Maior escalabilidade para suportar variações de demanda;  
- Maior segurança e durabilidade no armazenamento de dados;  
- Monitoramento em tempo real para decisões mais rápidas e assertivas.  

Recomenda-se a continuidade do uso dos serviços implementados e a avaliação de novas soluções da AWS, como **AWS Lambda** (computação serverless) e **RDS** (banco de dados gerenciado), para ganhos adicionais de eficiência e produtividade.  

---

## Anexos
- Planilhas de comparação de custos antes e depois da implementação  
- Manual de acesso e boas práticas no S3  
- Dashboards do CloudWatch com indicadores de uso e economia  

---

**Assinatura do Responsável pelo Projeto**  
Marcus Daniel  
