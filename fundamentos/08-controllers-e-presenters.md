## Controllers e Presenters

Controllers e Presenters fazem parte da camada de Adapters.

Eles são responsáveis por fazer a comunicação entre o sistema e o mundo externo.

## Controller

O controller recebe a requisição externa e chama o use case correspondente. Ele não deve conter regra de negócio, apenas coordenar a entrada de dados e o fluxo.

Exemplo de responsabilidades:

- Receber dados de uma requisição (HTTP, por exemplo)
- Validar formato básico dos dados
- Chamar o use case
- Retornar a resposta

Podemos imaginar um arquivo `adapters/controllers/createUserController.ts`:

```typescript
import { createUserUseCase } from "@/application/use-cases/createUserUseCase";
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

Nesse caso, o controller:

- Recebe os dados
- Chama o use case
- Retorna a resposta

## Presenter

O presenter é responsável por formatar a saída do sistema. Ele transforma o resultado do use case em algo adequado para quem está consumindo.

Podemos imaginar um arquivo `adapters/presenters/userPresenter.ts`:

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

## Benefícios

- Evita lógica de negócio no controller
- Separa entrada e saída do sistema
- Facilita manutenção
