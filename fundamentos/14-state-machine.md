## State Machine

State Machine, ou máquina de estados, é uma forma de controlar os estados possíveis de algo dentro do sistema.

A ideia é definir claramente:

- quais estados existem
- quais mudanças de estado são permitidas
- o que deve acontecer em cada mudança

Isso evita que o sistema entre em situações inválidas ou difíceis de controlar.

## Exemplo prático

Imagine um pedido em um ecommerce.

Ele pode passar por estados como:

- `created`
- `paid`
- `shipped`
- `delivered`
- `canceled`

Nem toda mudança de estado deve ser permitida.

Por exemplo, um pedido pode sair de `created` para `paid`. Mas não faria sentido sair de `delivered` para `paid`, porque o pedido já foi entregue.

## Transições

As mudanças entre estados são chamadas de transições.

Exemplo:

- `created` > `paid`
- `paid` > `shipped`
- `shipped` > `delivered`
- `created` > `canceled`
- `paid` > `canceled`

Essas transições deixam claro qual caminho o objeto pode seguir dentro do sistema.

## Por que isso é importante

Sem uma state machine, é comum o sistema permitir estados confusos ou inválidos.

Exemplos:

- pedido entregue sem ter sido pago
- pagamento aprovado depois do pedido cancelado
- tarefa marcada como concluída antes de ser iniciada

Com uma state machine, essas regras ficam explícitas e mais fáceis de validar.

## Exemplo em código

Podemos imaginar um arquivo `entities/order.ts`:

```typescript
type OrderStatus = "created" | "paid" | "shipped" | "delivered" | "canceled";

type Order = {
  id: string;
  status: OrderStatus;
};

const allowedTransitions: Record<OrderStatus, OrderStatus[]> = {
  created: ["paid", "canceled"],
  paid: ["shipped", "canceled"],
  shipped: ["delivered"],
  delivered: [],
  canceled: [],
};

export function changeOrderStatus(
  order: Order,
  nextStatus: OrderStatus,
): Order {
  const allowedNextStatuses = allowedTransitions[order.status];

  if (!allowedNextStatuses.includes(nextStatus)) {
    throw new Error("Invalid status transition");
  }

  return {
    ...order,
    status: nextStatus,
  };
}
```
