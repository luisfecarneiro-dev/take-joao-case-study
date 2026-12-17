![Take Burguer & João Gastrobar · 07Dev](cover.png)

**Português** · [English](README.en.md) &nbsp; / &nbsp; [Luís Felipe Carneiro](https://github.com/luisfecarneiro-dev/luisfecarneiro-dev) · [07Dev](https://07devpagerp.com.br)

# A comanda saiu na impressora?

Se a estação perde a confirmação depois de iniciar o envio, repetir a operação pode gerar uma via extra. Modelei essa incerteza como um estado explícito para que a equipe confira a impressora.

![A via entra na fila, o envio começa e o prazo vence. O operador confere o papel.](flow-pt.gif)

[Ver sequência estática](flow-pt.png) · Ilustração com dados fictícios.

Desenvolvi pela **07Dev** um sistema de cardápio e pedidos para duas marcas. Este caso detalha o motor de impressão de comprovantes. O desafio aparece quando a estação envia uma via ao transporte e perde a confirmação: o papel pode ter saído, e reenviar automaticamente pode gerar uma segunda via.

| Projeto | Detalhes |
| --- | --- |
| **Meu papel** | Desenvolvimento full stack, desenho do fluxo de impressão e validação de software |
| **Tecnologias do projeto** | Next.js, TypeScript, PostgreSQL e ESC/POS |
| **Tema para entrevista** | Fila persistente, reserva com prazo e recuperação de uma ação com efeito físico |

> O relatório de novembro de 2026 registra publicação do código com a ativação do motor desligada, validação da API de estação e homologação física pendente naquele recorte. A aceitação pelo transporte e a impressão em papel exigem evidências próprias.

## Como funciona

### Quando uma via volta à fila

O prazo da reserva venceu. Se o envio ainda não começou, a via pode voltar à fila. Se a estação já começou a enviar, o operador precisa conferir o papel.

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> claimed: reservar
  claimed --> queued: expirar antes do envio
  claimed --> dispatching: enviar
  dispatching --> uncertain: expirar ou perder confirmação
  dispatching --> accepted: transporte confirma
  accepted --> [*]
```

<details>
<summary><strong>Uma resposta atrasada</strong></summary>

O exemplo identifica cada tentativa. Uma resposta da tentativa anterior não pode concluir o trabalho atual.

```mermaid
sequenceDiagram
  participant E as Estação
  participant F as Fila
  E->>F: Reservar tentativa 1
  F->>F: Expirar antes do envio
  E->>F: Reservar tentativa 2
  E->>F: Enviar na tentativa 2
  E->>F: Confirmar tentativa 1
  F-->>E: Rejeitar confirmação antiga
```

</details>

<details>
<summary><strong>O que comprova a impressão</strong></summary>

O aceite do transporte encerra uma etapa de software. Para homologar a saída física, é preciso conferir a via impressa no equipamento.

```mermaid
flowchart TD
  A["Pedido e vias na mesma transação"] --> B["Estação reserva uma via"]
  B --> C["Envio ao transporte"]
  C --> D{"Aceite conhecido?"}
  D -->|Sim| E["Registrar aceite"]
  D -->|Não| F["Pausar a fila"]
  F --> G["Operador confere a via"]
```

</details>

## Documentação e demonstração

- [Arquitetura](docs/pt-br/architecture.md)
- [Decisões técnicas](docs/pt-br/decisions.md)
- [Validação e roteiro de entrevista](docs/pt-br/validation.md)

**Demonstração local.** `node --test example/receipt-job.test.mjs`, com Node.js 24 e zero dependências externas. A máquina de estados usa eventos fictícios e pode ser executada sem impressora.

---

**Luís Felipe Guimarães Isaías Carneiro** · [07Dev](https://07devpagerp.com.br) · [Autoria e uso](NOTICE.md)

Outros estudos · [NexoLumi CRM](https://github.com/luisfecarneiro-dev/nexolumi-engineering-study-case) · [Capivara Lanches](https://github.com/luisfecarneiro-dev/capivara-commerce-engineering-case-study) · [Glamour Acessórios](https://github.com/luisfecarneiro-dev/glamour-acessorios-case-study) · [Olhar Sem Barreiras](https://github.com/luisfecarneiro-dev/olhar-sem-barreiras-case-study)
