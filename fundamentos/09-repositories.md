## Repositories

Repositories fazem parte da camada de Adapters. Eles são responsáveis por fazer a comunicação entre o sistema e o banco de dados.

Um repository é uma abstração para acessar e persistir dados. Ele define o que pode ser feito com os dados, sem expor como isso é feito.

Exemplos:

- Buscar usuário por email
- Salvar usuário
- Atualizar dados

## Interface do Repository

No exemplo de use case, utilizamos apenas a interface do repository.

Exemplo em `application/use-case/createUserUseCase.ts`:

```typescript
type UserRepository = {
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
};
```

O use case depende apenas desse contrato, não da implementação.

## Implementação do Repository

A implementação fica na camada de adapters.

Podemos imaginar o arquivo em `adapters/repositories/userRepository.ts`:

```typescript
import { User } from "@/types/user";

export const userRepository = {
  async findByEmail(email: string): Promise<User | null> {
    // acesso ao banco de dados (MongoDB, Postgres, etc)
    return null;
  },

  async save(user: User): Promise<void> {
    // salvar no banco de dados
  },
};
```

## Inversão de dependência

O use case não depende da implementação do repository. Ele depende apenas da interface.

A implementação concreta é passada de fora, geralmente pelo controller:

```typescript
await createUserUseCase(input, userRepository);
```

Isso é chamado de **inversão de dependência**. Isso permite, por exemplo, trocarmos o banco de dados sem alterar o use case, reduzir acoplamento e manter a regra de dependência.
