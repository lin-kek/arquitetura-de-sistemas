## Adapters

Adapters fazem parte da camada responsável por conectar o sistema com o mundo externo.

Eles adaptam entradas e saídas para que as camadas internas consigam trabalhar sem depender diretamente de frameworks, bancos de dados, APIs externas ou formatos específicos.

## Por que existem

As camadas internas do sistema, como use cases e entities, não devem conhecer detalhes externos.

Elas não precisam saber:

- se a requisição veio de uma API HTTP
- se os dados estão vindo do PostgreSQL ou MongoDB
- se um pagamento usa Stripe, Mercado Pago ou outro serviço
- se a resposta será enviada para um frontend, app mobile ou outro sistema

O adapter fica no meio dessa comunicação.

Ele traduz o que vem de fora para o formato que o sistema entende, e traduz o resultado do sistema para o formato que o mundo externo espera.

## Exemplos de adapters

Alguns exemplos comuns de adapters são:

- controllers
- presenters
- repositories
- gateways

Cada um adapta uma parte diferente da comunicação.

## Controllers

Controllers adaptam a entrada do sistema. Eles recebem uma requisição externa, extraem os dados necessários e chamam o use case correspondente.

Exemplo:

```typescript
import { createUserUseCase } from "@/application/createUserUseCase";
import { userRepository } from "@/adapters/repositories/userRepository";
import { userPresenter } from "@/adapters/presenters/userPresenter";

export async function createUserController(req: any, res: any) {
  const { name, email, password } = req.body;

  const user = await createUserUseCase(
    { name, email, password },
    userRepository,
  );

  return res.status(201).json(userPresenter(user));
}
```

O controller não deve conter regra de negócio. Ele apenas recebe a entrada, chama o use case e devolve uma resposta.

## Presenters

Presenters adaptam a saída do sistema. Eles transformam o resultado interno em um formato adequado para quem vai consumir a resposta.

Exemplo em `adapters/presenters/userPresenter.ts`:

```typescript
import { User } from "@/types/user";

export function userPresenter(user: User) {
  return {
    id: user.id,
    name: user.name,
    email: user.email,
    createdAt: user.createdAt,
  };
}
```

Nesse exemplo, o presenter evita expor dados internos, como `hashedPassword`.

## Repositories

Repositories adaptam a comunicação com o banco de dados. Eles implementam o contrato que o use case precisa, sem deixar que a lógica da aplicação dependa diretamente do banco.

Exemplo em `adapters/repositories/userRepository.ts`:

```typescript
import { User } from "@/types/user";

export const userRepository = {
  async findByEmail(email: string): Promise<User | null> {
    // buscar usuário no banco de dados
    return null;
  },

  async save(user: User): Promise<void> {
    // salvar usuário no banco de dados
  },
};
```

O use case não precisa saber se o banco é PostgreSQL, MongoDB ou qualquer outro. Ele só precisa saber que existe um repository capaz de buscar e salvar usuários.

## Gateways

Gateways adaptam a comunicação com serviços externos.

Exemplos:

- gateway de pagamento
- gateway de envio de email
- gateway de notificações
- gateway de integração com APIs externas

Exemplo em `adapters/gateways/paymentGateway.ts`:

```typescript
type PaymentInput = {
  userId: string;
  amount: number;
};

export const paymentGateway = {
  async charge({ userId, amount }: PaymentInput): Promise<void> {
    // chamar Stripe, Mercado Pago ou outro provedor
  },
};
```

Assim, o use case não precisa depender diretamente da API externa.

## Benefícios

Usar adapters ajuda a:

- reduzir acoplamento
- facilitar testes
- trocar tecnologias externas com menos impacto
- manter regras de negócio longe de detalhes técnicos
- deixar responsabilidades mais claras

## Relação com as camadas

O fluxo normalmente funciona assim:

- mundo externo chama o controller
- controller chama o use case
- use case usa entities e contratos
- adapters implementam a comunicação com banco, APIs e saída de dados
