# ANEXO 3: MANUAL DE CONFIGURAÇÃO DO AWS LAMBDA

## 1. Criar Função Lambda
- Acesse o Console AWS → Lambda → Criar Função.
- Nome: `processaPedidoAbstergoFarma`
- Runtime: Python 3.12
- Permissões: Role com acesso ao CloudWatch e DB.

## 2. Código Exemplo
```python
import json
import logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    try:
        pedido_data = json.loads(event['body'])
        id_pedido = pedido_data.get('id_pedido')
        logger.info(f"Processando Pedido ID: {id_pedido}")
        
        return {
            'statusCode': 200,
            'body': json.dumps({'mensagem': f'Pedido {id_pedido} processado com sucesso.'})
        }
    except Exception as e:
        logger.error(f"Erro: {e}")
        return {'statusCode': 500, 'body': json.dumps({'erro': str(e)})}
