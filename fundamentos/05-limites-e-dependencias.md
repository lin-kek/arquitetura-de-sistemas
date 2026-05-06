## Limites da arquitetura e regra de dependência

Em um sistema bem estruturado, as camadas possuem limites claros de responsabilidade.

Cada camada deve conhecer apenas o que está mais interno que ela, nunca o contrário. Isso é conhecido como **regra de dependência**.

## Regra de dependência

A regra de dependência define que dependências sempre apontam para dentro do sistema. Ou seja:

- Camadas externas dependem das internas
- Camadas internas não conhecem as externas

Então, para exemplificar:

Quando um cliente quer fazer um pedido num restaurante:

- Cliente faz o pedido ao garçom
- Garçom leva o pedido até a cozinha
- Cozinha prepara o prato

A cozinha não vai até o cliente perguntar o que fazer.
Toda a comunicação segue uma cadeia bem definida.

## Aplicando no sistema

No software, funciona da mesma forma:

- Controller recebe a requisição (garçom)
- Application processa o pedido (cozinha)
- Entities definem as regras (receita do prato)

Cada camada depende apenas da camada mais interna. Então, Entities não conhecem o banco de dados, Application não depende de frameworks e as regras de negócio não dependem de Controllers.

## Benefícios

Seguir essa regra facilita testes, reduz o acoplamento, permite trocar tecnologias externas com mais facilidade e deixa o sistema mais organizado, que por consequência, deixa ele mais fácil de manter.
