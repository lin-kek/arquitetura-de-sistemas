## Gerenciamento de erros com intenção

Gerenciamento de erros com intenção significa tratar erros de forma planejada, e não apenas deixar o sistema quebrar ou retornar mensagens genéricas.

A ideia é entender quais erros podem acontecer, por que eles acontecem e como o sistema deve reagir em cada caso.

## Por que isso é importante

Nem todo erro tem o mesmo significado.

Um erro pode acontecer porque:

- o usuário enviou dados inválidos
- uma regra de negócio foi violada
- um recurso não foi encontrado
- um serviço externo falhou
- aconteceu uma falha inesperada no sistema

Cada caso deve ser tratado de forma diferente.

## Exemplo prático

Imagine uma criação de usuário.

Durante esse processo, alguns erros possíveis são:

- email já cadastrado
- senha muito curta
- banco de dados indisponível
- dados obrigatórios não enviados

Esses erros não deveriam ser tratados todos da mesma forma.

Um email já cadastrado é um erro esperado de regra de negócio.

Já um banco de dados indisponível é uma falha operacional.

## Erros esperados

Erros esperados são aqueles que fazem parte do fluxo normal do sistema.

Exemplos:

- usuário não encontrado
- email já cadastrado
- pedido cancelado
- pagamento recusado

Esses erros devem ser tratados de forma clara e controlada.

## Erros inesperados

Erros inesperados são falhas que não deveriam acontecer durante o fluxo normal.

Exemplos:

- banco de dados fora do ar
- erro de conexão com serviço externo
- bug no código
- resposta inválida de uma API

Nesses casos, o sistema deve evitar expor detalhes internos e registrar informações suficientes para investigação.

## Exemplo em código

Podemos imaginar um arquivo `app/createUserUseCase.ts`:

```typescript
import { createUser } from "@/entities/user";
import { User } from "@/types/user";

type CreateUserInput = {
  name: string;
  email: string;
  password: string;
};

type UserRepository = {
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
};

export class UserAlreadyExistsError extends Error {
  constructor() {
    super("User already exists");
    this.name = "UserAlreadyExistsError";
  }
}

export async function createUserUseCase(
  { name, email, password }: CreateUserInput,
  userRepository: UserRepository,
) {
  const existingUser = await userRepository.findByEmail(email);

  if (existingUser) {
    throw new UserAlreadyExistsError();
  }

  const user = createUser({ name, email, password });

  await userRepository.save(user);

  return user;
}
```

## Tratando no controller

Podemos imaginar um arquivo `adapters/controllers/createUserController.ts`:

```typescript
import {
  createUserUseCase,
  UserAlreadyExistsError,
} from "@/application/createUserUseCase";
import { userRepository } from "@/adapters/repositories/userRepository";
import { userPresenter } from "@/adapters/presenters/userPresenter";

export async function createUserController(req: any, res: any) {
  try {
    const { name, email, password } = req.body;

    const user = await createUserUseCase(
      { name, email, password },
      userRepository,
    );

    return res.status(201).json(userPresenter(user));
  } catch (error) {
    if (error instanceof UserAlreadyExistsError) {
      return res.status(409).json({
        message: "User already exists",
      });
    }

    return res.status(500).json({
      message: "Internal server error",
    });
  }
}
```

## O que está acontecendo aqui

O use case deixa claro qual erro de negócio aconteceu.

O controller decide como transformar esse erro em uma resposta HTTP.

Nesse exemplo:

- UserAlreadyExistsError vira status 409
- erros inesperados viram status 500

Isso evita que todos os erros sejam tratados da mesma forma.

## Benefícios

- deixa o fluxo mais previsível
- facilita testes
- melhora a experiência de quem usa o sistema
- evita expor detalhes internos
- facilita investigação de problemas

## Observação

Gerenciar erros com intenção não significa capturar todos os erros em qualquer lugar.

Significa saber quais erros são esperados, onde eles devem ser tratados e como o sistema deve responder.
