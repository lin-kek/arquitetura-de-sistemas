# Estruturas de Pastas

Existe a **estrutura de pastas por camadas**, onde cada camada da aplicação possui sua própria pasta:

```txt
src/
    controllers/
    entities/
    ports/
    use-cases/
    presenters/
    server.ts
```

Nesse modelo, as funcionalidades ficam distribuídas entre as camadas da aplicação.

A vantagem é que fica fácil localizar responsabilidades técnicas específicas. Por exemplo, se quisermos trabalhar com entidades, sabemos exatamente onde procurar.

Por outro lado, em projetos grandes, principalmente com múltiplas equipes ou no contexto de desenvolvimento agêntico, pode ser mais difícil encontrar todo o contexto de uma funcionalidade específica.

Se alguém precisar alterar algo relacionado a usuários, provavelmente terá que verificar várias pastas diferentes, já que cada camada contém uma parte da funcionalidade.

Além disso, diferentes equipes podem acabar modificando constantemente as mesmas pastas, aumentando conflitos e complexidade.

---

Também existe a **estrutura de pastas por features**, onde os arquivos são organizados por funcionalidades do sistema:

```txt
src/
    users/
        user.entity.ts
        user.repository.ts
        register-user.use-case.ts
        register-user.use-case.spec.ts

    tasks/
        task.entity.ts
        task.repository.ts
        task.presenter.ts
        task.controller.ts

    shared/

    server.ts
```

Nesse modelo, todo o contexto de uma funcionalidade fica concentrado na mesma pasta.

Isso facilita manutenção, entendimento e desenvolvimento isolado por equipes ou agentes específicos.

Esse modelo ganha ainda mais destaque em projetos grandes e no contexto de desenvolvimento com agentes de IA.

## Pontos negativos da estrutura por feature

Um ponto negativo é que responsabilidades técnicas podem ficar mais espalhadas.

Por exemplo, pode ser mais difícil garantir padrões consistentes entre todos os presenters, controllers ou repositories do sistema.

Dependendo do tamanho do projeto, também pode ser mais difícil verificar se todas as features possuem determinados arquivos definidos.

## Shared

É comum existir uma pasta `shared/` nesse tipo de estrutura.

Ela normalmente contém lógicas compartilhadas entre diferentes features, como:

- formatação de datas
- helpers
- utilitários
- validações reutilizáveis
