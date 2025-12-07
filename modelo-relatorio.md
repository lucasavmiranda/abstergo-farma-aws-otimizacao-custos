# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: Dezembro de 2025  
Empresa: Abstergo Farma (Farmácia Virtual)  
Responsável: Lucas Miranda

## Introdução
Este relatório apresenta o processo de implementação de ferramentas AWS na empresa Abstergo Farma, realizado por Lucas Miranda. O objetivo do projeto foi selecionar e detalhar o uso de 3 serviços AWS essenciais (AWS Lambda, Amazon S3 e Amazon CloudFront) que visam a diminuição de custos imediatos na operação da plataforma de e-commerce de farmácia virtual.

## Descrição do Projeto
O projeto foi dividido em 3 etapas:

### Etapa 1: Otimização da Camada de Computação
- **Ferramenta:** AWS Lambda  
- **Foco:** Redução de custos de servidor e eliminação de sobrecarga.  
- **Caso de Uso:** Processamento assíncrono de pedidos, envio de notificações e rotinas de manutenção.  

### Etapa 2: Armazenamento de Conteúdo Estático
- **Ferramenta:** Amazon S3  
- **Foco:** Redução de custos de armazenamento e performance.  
- **Caso de Uso:** Armazenar imagens de produtos, CSS/JS e PDFs de bulas digitais.  

### Etapa 3: Entrega de Conteúdo
- **Ferramenta:** Amazon CloudFront  
- **Foco:** Redução de custos de transferência e latência.  
- **Caso de Uso:** Distribuição de conteúdo estático via CDN global.  

## Conclusão
A implementação das ferramentas AWS Lambda, S3 e CloudFront na Abstergo Farma resultou em uma economia estimada de **65% nos custos operacionais**, além de maior escalabilidade e performance. Recomenda-se a continuidade da utilização e a adoção futura de Aurora Serverless para banco de dados.

## Anexos
- [Diagrama de Arquitetura AWS Proposto](Anexos/diagrama-arquitetura.png)  
- [Planilha de Comparação de Custos](Anexos/Anexo2_Comparacao_Custos.md)  
- [Manual Básico de Configuração do AWS Lambda](Anexos/Anexo3_Manual_AWS_Lambda.md)  
- [Política de Ciclo de Vida do Amazon S3](Anexos/Anexo4_Politica_S3.md)  

Assinatura do Responsável pelo Projeto:  
Lucas Miranda
