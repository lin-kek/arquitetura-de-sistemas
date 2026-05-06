## Idempotência

Idempotência é a capacidade de executar a mesma ação várias vezes sem gerar resultados diferentes após a primeira execução.

Na prática, isso evita que ações duplicadas aconteçam sem querer.

## Exemplo prático

Imagine um botão de pagamento em um ecommerce.

Um usuário pode clicar várias vezes nesse botão, seja por ansiedade, lentidão da internet ou até achando que o sistema travou.

Sem idempotência, o sistema poderia:

- criar múltiplos pedidos
- cobrar o cliente várias vezes
- gerar inconsistências no sistema

Para evitar isso, podemos criar uma `idempotency-key`. Essa chave representa uma tentativa única de operação.

Ela pode ser gerada utilizando informações como:

- id do usuário
- valor da compra
- horário da requisição
- identificador único da operação

Quando o sistema recebe uma nova requisição, ele verifica se aquela `idempotency-key` já foi processada anteriormente.

Se já foi, o sistema reutiliza o resultado anterior ao invés de executar toda a operação novamente.

## Por que isso é importante

Sistemas estão sujeitos a:

- falhas de rede
- lentidão
- retries automáticos
- múltiplos cliques do usuário

Sem idempotência, essas situações podem gerar comportamentos inesperados.

## Observação

Idempotência não significa impedir múltiplas requisições.

Significa garantir que múltiplas execuções da mesma operação gerem apenas um efeito final.
