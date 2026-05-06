## Validação em camadas

Validação em camadas significa validar cada coisa no lugar certo.

A ideia não é repetir a mesma validação várias vezes, mas separar responsabilidades. Cada camada valida aquilo que faz sentido para ela.

## Controller

O controller valida a entrada da requisição.

Aqui entram validações relacionadas ao formato dos dados recebidos.

Exemplos:

- campo obrigatório não enviado
- tipo incorreto
- formato inválido no body
- parâmetros ausentes na URL

O controller não deve validar regras de negócio profundas.

Ele apenas garante que os dados chegaram em um formato aceitável para o use case.

## Use Case

O use case valida regras da aplicação.

Aqui entram regras que dependem do fluxo do sistema.

Exemplos:

- email já cadastrado
- usuário sem permissão para executar a ação
- pedido não pode ser cancelado depois de enviado
- saldo insuficiente para concluir uma operação

Essas validações normalmente dependem de contexto, banco de dados, repositories ou outras partes do sistema.

## Entidade

A entidade valida suas próprias invariantes.

Invariantes são regras que sempre precisam ser verdadeiras para aquele objeto existir em um estado válido.

Exemplos:

- usuário precisa ter um email válido
- senha precisa ter tamanho mínimo
- pedido precisa ter pelo menos um item
- preço de um produto não pode ser negativo

Essas regras pertencem ao próprio objeto e não deveriam depender de banco de dados, API externa ou framework.

## Exemplo prático

Imagine a criação de um usuário.

No controller, validamos se a requisição veio no formato correto:

```typescript
if (!req.body.email || !req.body.password || !req.body.name) {
  return res.status(400).json({
    message: "Missing required fields",
  });
}
```

No use case, validamos regras do fluxo:

```typescript
const existingUser = await userRepository.findByEmail(email);

if (existingUser) {
  throw new UserAlreadyExistsError();
}
```

Na entidade, validamos regras do próprio usuário:

```typescript
if (!email.includes("@")) {
  throw new Error("Invalid email");
}

if (password.length < 6) {
  throw new Error("Password too short");
}
```

## Por que isso é importante

Colocar validações no lugar errado deixa o sistema mais difícil de manter.

Exemplos comuns de problemas:

- regra de negócio escondida no controller
- entidade dependendo de banco de dados
- mesma validação repetida em vários lugares
- use case recebendo dados em formato inválido

Separar bem as validações deixa o sistema mais previsível e fácil de evoluir.

## Regra prática

Antes de escrever uma validação, pergunte:

- isso é sobre o formato da requisição?
- isso é uma regra do fluxo da aplicação?
- isso é algo que sempre precisa ser verdade dentro da entidade?

A resposta normalmente indica em qual camada a validação deve ficar.
