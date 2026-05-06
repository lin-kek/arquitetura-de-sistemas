## Entities

Uma entidade cuida das regras de negócio relacionadas a um elemento do sistema, como discutimos anteriormente.

Na prática, podemos imaginar um arquivo `entities/user.ts`, contendo comportamentos ligados ao usuário. Por exemplo, uma função `createUser()`:

```typescript
import { User } from "@/types/user";
import { v4 as uuidv4 } from "uuid";
import { hashSync } from "bcryptjs";

type CreateUserType = {
  name: string;
  email: string;
  password: string;
};

export function createUser({ name, email, password }: CreateUserType): User {
  // validações da própria entidade (ex: formato de email, tamanho da senha)

  const id = uuidv4();
  const hashedPassword = hashSync(password);
  const createdAt = new Date();

  return Object.freeze({
    id,
    name,
    email,
    hashedPassword,
    createdAt,
  });
}
```

Perceba que o código acima não se importa com banco de dados ou frameworks. Ele se preocupa apenas em aplicar regras e devolver um objeto imutável do usuário. Além disso, é extremamente fácil de testar, sem depender da aplicação completa estar rodando.

Essa entidade será utilizada pela camada de Application, que coordena o fluxo do sistema.
