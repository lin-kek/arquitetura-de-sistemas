## Atributos a serem otimizados

Toda decisão no sistema, incluindo cada adição de código, deve respeitar ou melhorar esses atributos:

- Manutenção
- Flexibilidade
- Testabilidade
- Segurança Operacional

## Manutenção

Melhorar a manutenção significa facilitar futuras mudanças no sistema.

Isso inclui implementar novas regras de negócio, ajustar lógicas existentes e tratar casos específicos sem precisar alterar grandes partes do código ou múltiplos pontos ao mesmo tempo.

## Flexibilidade

Flexibilidade é a capacidade do sistema de se adaptar a diferentes cenários sem grandes mudanças estruturais.

Uma forma comum de atingir isso é utilizando camadas intermediárias que desacoplam partes do sistema, como adapters.

## Testabilidade

Antes de implementar uma funcionalidade, devemos garantir que ela pode ser testada de forma simples.

Um sistema bem estruturado permite testar suas partes de forma isolada, sem depender de toda a aplicação estar em execução.

## Segurança Operacional

Segurança operacional envolve preparar o sistema para lidar com falhas.

Isso inclui erros internos, falhas externas e comportamentos inesperados de usuários ou outros sistemas.
