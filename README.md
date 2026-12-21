<p align="center">
  <img src="./.github/workfacilit-tech-challenge.svg" width="100%" alt="WorkFacilit Tech Challenge — Central de atendimento via WhatsApp">
</p>

<p align="center">
  <a href="https://github.com/carlos0ff/workfacilit-challenge/stargazers"><img src="https://img.shields.io/github/stars/carlos0ff/workfacilit-challenge?style=for-the-badge&labelColor=1f2328&label=Stars&logo=github&logoColor=white&color=e3b341" alt="Stars"></a>
  <a href="https://github.com/carlos0ff/workfacilit-challenge/network/members"><img src="https://img.shields.io/github/forks/carlos0ff/workfacilit-challenge?style=for-the-badge&labelColor=1f2328&label=Forks&logo=git&logoColor=F05032&color=2f81f7" alt="Forks"></a>
  <a href="https://github.com/carlos0ff/workfacilit-challenge/issues"><img src="https://img.shields.io/github/issues/carlos0ff/workfacilit-challenge?style=for-the-badge&labelColor=1f2328&label=Issues&logo=github&logoColor=white&color=3fb950" alt="Issues"></a>
  <a href="#desafio"><img src="https://img.shields.io/badge/Status-Desafio-f0883e?style=for-the-badge&labelColor=1f2328&label=Status&logo=githubactions&logoColor=f0883e&color=f0883e" alt="Status Desafio"></a>
  <a href="#tecnologias"><img src="https://img.shields.io/badge/Linguagem-PHP-777BB4?style=for-the-badge&labelColor=1f2328&label=Linguagem&logo=php&logoColor=9296CB&color=777BB4" alt="Linguagem PHP"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-13547A?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/PHPUnit-3555A2?style=for-the-badge&logo=php&logoColor=white" alt="PHPUnit">
  <img src="https://img.shields.io/badge/Docker-156BC1?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/WhatsApp-128C60?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
</p>

<p align="center">
  <a href="#desafio">Desafio</a> ·
  <a href="#tecnologias">Tecnologias</a> ·
  <a href="#regras">Regras</a> ·
  <a href="#api">API</a> ·
  <a href="#testes">Testes</a> ·
  <a href="#entrega">Entrega</a> ·
  <a href="#avaliação">Avaliação</a>
</p>

> **Uso de IA** — Desenvolvo o código do projeto sem IA. Usei IA para criar as imagens e editar este README.

## Desafio

Ana pede a segunda via de um boleto pelo WhatsApp. Antes de receber uma resposta, envia outra mensagem. O provedor entrega essa segunda mensagem duas vezes. Ao mesmo tempo, dois atendentes tentam assumir a conversa.

**Construa uma API REST que termine esse cenário com um atendimento, duas mensagens e um único responsável.** O histórico deve mostrar como a conversa chegou à fila financeira e quem a assumiu.

Exercício independente de backend inspirado nas soluções de [atendimento da WorkFacilit](https://www.workfacilit.com/). A empresa não participa da elaboração ou avaliação deste desafio. Os dados são fictícios.

| Nível sugerido | Tempo estimado | Material disponível |
| --- | --- | --- |
| Júnior avançado a pleno | 6 a 8 horas | Enunciado e [seis eventos de teste](./eventos.json) |

## Tecnologias

Implemente a API em **PHP com Laravel**. Escolha PostgreSQL ou SQLite para persistência. Use PHPUnit ou outro framework de testes compatível. Docker é opcional.

Simule o WhatsApp com requisições HTTP locais. O exercício dispensa conta no provedor, chaves de API, serviços pagos e envio de mensagens reais.

## Regras

### Uma conversa ativa por contato

- Abra um atendimento quando o contato não tiver outro em `open` ou `in_progress`.
- Anexe novas mensagens ao atendimento ativo, mantendo fila e responsável.
- Após o encerramento, uma mensagem inédita inicia outro atendimento. Preserve o histórico anterior.
- Grave em UTC o horário de recebimento no servidor. Registre abertura, atribuição e encerramento com horário e autor. A abertura é uma ação do sistema.

### Triagem automática

Use apenas a primeira mensagem do atendimento. Ignore acentos e diferenças entre maiúsculas e minúsculas. A primeira regra aplicável vence.

| Prioridade | A mensagem contém | Fila |
| --- | --- | --- |
| 1 | `boleto`, `cobrança` ou `segunda via` | `financeiro` |
| 2 | `erro`, `sem conexão` ou `falha` | `suporte` |
| 3 | Nenhum dos termos acima | `geral` |

Por exemplo, “Erro ao gerar o boleto” vai para o financeiro. A mensagem seguinte, “Podem enviar por aqui?”, permanece nessa fila.

### Responsabilidade e concorrência

```mermaid
stateDiagram-v2
    [*] --> open : Primeira mensagem
    open --> in_progress : Atendente assume
    in_progress --> closed : Responsável encerra
    closed --> [*]
```

Crie dois atendentes de demonstração com IDs `1` e `2`. Se os dois tentarem assumir a mesma conversa simultaneamente, apenas um recebe `200`. O outro recebe `409`. Registre uma única atribuição.

Para este exercício, envie o ID do atendente no corpo da requisição. Na entrega, explique como obteria essa identidade por autenticação em produção.

## API

Todas as requisições com corpo e todas as respostas usam JSON. Os exemplos descrevem o contrato esperado da implementação.

### Receber uma mensagem

```http
POST /api/webhooks/whatsapp
Content-Type: application/json

{
  "event_id": "evt-01",
  "contact_id": "ana-01",
  "text": "preciso da segunda via do boleto"
}
```

Os três campos são strings obrigatórias. Rejeite valores em branco, identificadores acima de 100 caracteres e textos acima de 2.000 caracteres.

Exemplo de resposta para um evento inédito, com IDs ilustrativos.

```json
{
  "ticket_id": 1,
  "message_id": 1,
  "duplicate": false
}
```

| Situação | HTTP | Resultado |
| --- | --- | --- |
| Evento inédito | `201` | Grave a mensagem e retorne os IDs com `duplicate: false`. |
| Mesmo evento, contato e texto | `200` | Retorne os IDs originais com `duplicate: true`, sem alterar o histórico. |
| Mesmo evento com outro contato ou texto | `409` | Recuse a alteração e preserve o registro original. |
| Campos inválidos | `422` | Indique os campos com erro. |

Verifique a duplicidade antes de abrir uma conversa. Uma reentrega após o encerramento deve retornar os IDs originais mesmo que o contato já tenha iniciado outro atendimento.

### Consultar e atender

| Método | Rota | Comportamento |
| --- | --- | --- |
| `GET` | `/api/tickets` | Liste 20 atendimentos por página, do mais antigo ao mais recente. |
| `GET` | `/api/tickets/{id}` | Retorne contato, fila, estado, responsável, mensagens e histórico em ordem cronológica. Desempate horários pelo ID. |
| `POST` | `/api/tickets/{id}/claim` | Atribua um atendimento aberto ao agente informado. |
| `POST` | `/api/tickets/{id}/close` | Encerre um atendimento em andamento a pedido do responsável. |

A listagem aceita filtros combináveis por `status`, `queue` e `agent_id`. Por exemplo, `GET /api/tickets?status=in_progress&queue=financeiro&agent_id=1&page=1`.

Use `{"agent_id": 1}` no corpo das ações de atribuição e encerramento. Retorne `200` em caso de sucesso, `404` para atendimento inexistente, `422` para agente inválido, `409` para transição inválida e `403` quando outro agente tentar encerrar uma conversa em andamento.

## Testes

### Preparar a demonstração

```bash
git clone https://github.com/carlos0ff/workfacilit-challenge.git
cd workfacilit-challenge
```

O repositório contém o enunciado e a massa de teste. Depois de implementar e iniciar a API, use uma base vazia com os dois atendentes cadastrados. O exemplo abaixo usa Bash, `curl` e `jq`. Ajuste a porta se necessário.

```bash
API=http://localhost:8000/api

enviar_evento() {
  jq -c ".[$1]" eventos.json | curl -sS -w '\nHTTP %{http_code}\n' \
    -H 'Content-Type: application/json' -H 'Accept: application/json' \
    --data-binary @- "$API/webhooks/whatsapp"
}

for i in 0 1 2 3 4; do enviar_evento "$i"; done
```

### Roteiro de aceitação

| Passo | Ação | Resultado esperado |
| --- | --- | --- |
| 1 | Envie os cinco primeiros objetos, conforme o comando acima. | `201, 201, 201, 200, 201`. Três atendimentos abertos, um por fila, e quatro mensagens. Duas são de Ana. |
| 2 | Faça os dois atendentes disputarem a conversa de Ana. | Um `200`, um `409` e uma atribuição no histórico. |
| 3 | Tente encerrar com o perdedor e depois com o responsável. | `403` seguido de `200`. |
| 4 | Reenvie o quarto objeto com `enviar_evento 3`. | `200` com o ID do atendimento encerrado. O total continua em três atendimentos. |
| 5 | Envie o último objeto com `enviar_evento 5`. | Um novo atendimento financeiro para Ana. Agora são três abertos, um encerrado e cinco mensagens. |
| 6 | Altere apenas o texto de `evt-05`. Depois envie um novo ID com texto vazio. | `409` e `422`, sem novas gravações. |

Automatize também o recebimento simultâneo de duas mensagens inéditas do mesmo contato. As duas devem ser preservadas no mesmo atendimento ativo.

## Entrega

- Código da API, migrações e dados dos dois atendentes.
- Instruções para instalar, configurar o banco, iniciar a API e executar os testes.
- Testes automatizados para o fluxo principal, erros e concorrência.
- Uma explicação curta de como o banco evita mensagens duplicadas e dois responsáveis simultâneos.
- Se faltar tempo, registre o que ficou pendente e como concluiria a implementação.

## Avaliação

| Critério | Pontos |
| --- | ---: |
| Recebimento, classificação, histórico e ciclo do atendimento | 30 |
| Integridade dos dados, reentregas e concorrência | 25 |
| Testes automatizados de sucesso e falha | 20 |
| Contratos HTTP, validação, paginação e filtros | 15 |
| Clareza do código e reprodução local | 10 |
| **Total** | **100** |

**Extensão opcional** — Crie um painel em Vue 3 e Inertia com as três filas e o tempo de espera de cada conversa aberta. A pontuação considera apenas a API.

---

<p align="center"><a href="https://github.com/carlos0ff">@carlos0ff</a> · <a href="#desafio">Voltar ao desafio</a></p>
