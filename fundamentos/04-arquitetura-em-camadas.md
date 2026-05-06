## Definindo o sistema em camadas

Dividir o sistema em camadas ajuda a organizar melhor o projeto antes mesmo do desenvolvimento. Isso permite entender responsabilidades, conexões entre partes e possíveis desafios desde o início.

Uma forma comum de estruturar é:

- Entities
- Application
- Adapters
- Frameworks e Drivers

## Entities

As entities representam as regras de negócio mais centrais do sistema. São independentes de tecnologia e frameworks, e definem como o sistema realmente funciona.

Exemplos:

- Usuário
- Produto
- Pedido

## Application

A camada de application define os **casos de uso** do sistema. Ela orquestra as regras de negócio para executar ações específicas.

Exemplos:

- Cadastrar usuário
- Criar pedido
- Validar cupom

## Adapters

Adapters são responsáveis por fazer a comunicação entre o sistema e o mundo externo, ou entre diferentes partes do sistema. Eles adaptam dados e chamadas para que tudo funcione corretamente.

Exemplos:

- Controllers
- Gateways
- Presenters

## Frameworks e Drivers

Essa camada contém as tecnologias externas utilizadas pelo sistema. São detalhes de implementação que podem ser trocados sem afetar as regras de negócio.

Exemplos:

- Next.js
- Express
- Stripe
- MongoDB
