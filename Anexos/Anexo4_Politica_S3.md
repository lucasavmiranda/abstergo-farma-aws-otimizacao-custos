
# ANEXO 4: POLÍTICA DE CICLO DE VIDA DO AMAZON S3

## Objetivo
Mover imagens antigas para classes de armazenamento mais baratas (S3 IA).

## Configuração
- Bucket: `abstergo-farma-media-produtos`
- Regra: `MigracaoParaInfrequentAccess`
- Transição: STANDARD → STANDARD_IA
- Dias após criação: 30

## Justificativa
- **Primeiros 30 dias:** S3 Standard (alto acesso).  
- **Após 30 dias:** S3 IA (economia de até 50%).  
