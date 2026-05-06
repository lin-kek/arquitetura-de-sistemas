## Use Cases (Application)

A camada de Application é composta pelos use cases do sistema.

Ou seja, quando falamos em Application, estamos falando das funcionalidades que o sistema executa, organizadas em casos de uso.

## Papel do Use Case

O use case recebe uma ação, executa as regras necessárias e retorna um resultado. Ele não se preocupa com detalhes de infraestrutura, como banco de dados ou frameworks.

Podemos imaginar um arquivo `application/use-cases/createUserUseCase.ts`:

```typescript
import { User } from "@/types/user";
import { createUser } from "@/entities/user";

type CreateUserInput = {
  name: string;
  email: string;
  password: string;
};

type UserRepository = {
  findUserByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
};

export async function createUserUseCase(
  { name, email, password }: CreateUserInput,
  userRepository: UserRepository,
) {
  const existingUser = await userRepository.findUserByEmail(email);

  if (existingUser) {
    throw new Error("User already exists");
  }

  const user = createUser({ name, email, password });

  await userRepository.save(user);

  return user;
}
```

## O que está acontecendo aqui

- O use case valida regras do fluxo
- Usa a entity para criar o usuário
- Usa um repository para persistir os dados
- Não depende de tecnologia específica

## Benefícios

- Centraliza a lógica da aplicação
- Evita lógica em controllers
- Facilita testes
- Mantém baixo acoplamento
