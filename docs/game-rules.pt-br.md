# Regras do jogo

> Versão em português brasileiro. Original em inglês: [game-rules.md](game-rules.md).

Corporate Survivor segue um Trainee durante a primeira semana em uma empresa. O jogador toma decisões em cenários corporativos e tenta terminar a semana sem ser demitido, ter burnout ou virar risco operacional.

## Atributos do jogador

Todos os atributos são persistentes e devem ser salvos no SQLite após cada escolha.

| Atributo      | Significado |
| ------------- | ----------- |
| `energy`      | Resistência física e mental. Zero pode disparar burnout ou colapso. |
| `reputation`  | Como líderes e pares enxergam o Trainee. Reputação muito baixa pode disparar demissão. |
| `networking`  | Construção de relações e apoio interno. |
| `anxiety`     | Nível de estresse. Ansiedade alta aumenta o risco de burnout. |
| `productivity`| Capacidade de entrega e entregáveis visíveis. |
| `learning`    | Compreensão de ferramentas, processos e contexto da empresa. |

Valores iniciais recomendados:

```json
{
  "energy": 6,
  "reputation": 5,
  "networking": 3,
  "anxiety": 3,
  "productivity": 4,
  "learning": 2
}
```

## Progressão

- O jogador começa como Trainee na segunda-feira.
- O jogo tem 5 dias.
- Cada dia tem exatamente 3 slots de eventos principais.
- A história base deve ter pelo menos 15 eventos principais.
- Podem existir eventos secretos ou opcionais, mas eles não podem quebrar o fluxo obrigatório de 5 x 3 eventos principais.
- O jogo termina após o terceiro evento de sexta-feira, salvo se um final antecipado for disparado.

## Formato do evento

Os eventos devem ser carregados dinamicamente pela engine do backend. O frontend recebe apenas o evento atual selecionado pela API.

```json
{
  "id": "day1-evening-manager-message",
  "storyId": "main",
  "day": 1,
  "slot": 3,
  "type": "main",
  "title": "Rapidinho antes de sair",
  "description": "Seu gestor manda mensagem as 18h: \"Rapidinho, consegue subir isso hoje?\"",
  "conditions": {
    "minAttributes": {
      "energy": 1
    },
    "requiredFlags": [],
    "blockedFlags": []
  },
  "options": [
    {
      "id": "accept-now",
      "label": "Claro, pode deixar comigo.",
      "effects": {
        "productivity": 2,
        "energy": -2,
        "anxiety": 1
      },
      "setFlags": ["accepted-after-hours-work"]
    },
    {
      "id": "negotiate-morning",
      "label": "Consigo amanhã cedo com mais segurança.",
      "effects": {
        "reputation": 1,
        "productivity": -1,
        "anxiety": -1
      }
    }
  ]
}
```

## Condições

As condições decidem se um evento ou uma opção está disponível. Os tipos de condição suportados devem permanecer genéricos:

- `minAttributes`: valores mínimos de atributos.
- `maxAttributes`: valores máximos de atributos.
- `requiredFlags`: flags que devem existir.
- `blockedFlags`: flags que não devem existir.
- `previousChoices`: requisitos opcionais baseados em histórico.

Se vários eventos coincidirem com o mesmo dia e slot, a engine deve escolher o evento desbloqueado de maior prioridade. A história principal deve sempre ter um evento de fallback para cada slot obrigatório.

## Efeitos

Os efeitos são alterações aditivas nos atributos. A engine limita (clamp) os atributos a intervalos válidos após cada escolha.

Intervalo recomendado:

- Mínimo: `0`
- Máximo: `10`

A engine deve persistir:

- id do evento.
- id da escolha.
- efeitos aplicados.
- flags definidas ou removidas.
- atributos antes e depois da escolha.

## Condições de fim

O jogo pode terminar quando:

- A semana termina após o terceiro evento de sexta-feira.
- Qualquer atributo crítico chega a zero.
- O Trainee é demitido.
- O Trainee entra em burnout.
- O Trainee se destaca como performer.
- O Trainee sobrevive ao onboarding normalmente.

Verificações sugeridas de final antecipado:

- `energy <= 0` ou `anxiety >= 10`: `Burnout em Tempo Recorde`.
- `reputation <= 0`: `Demitido no Período de Experiência`.
- `productivity <= 0` e `learning <= 1`: `Risco Operacional`.
- `reputation >= 9`, `productivity >= 9` e `learning >= 7`: `Trainee Lenda`.

## Pontuação

A pontuação é calculada ao fim da partida e salva com o resultado final.

Fórmula recomendada:

```text
score =
  energy * 8 +
  reputation * 14 +
  networking * 10 +
  productivity * 12 +
  learning * 12 -
  anxiety * 8 +
  completedEvents * 5
```

A fórmula recompensa intencionalmente sobrevivência equilibrada, aprendizado e entrega, penalizando ansiedade.

## Finais

O sistema deve suportar pelo menos 3 finais. O conjunto planejado é:

- `Trainee Lenda`: resultado excepcional com desempenho e reputação muito altos.
- `Promessa Corporativa`: pontuação forte e crescimento positivo.
- `Funcionário Invisível`: sobreviveu, mas com baixa visibilidade e baixo networking.
- `Sobrevivente do Onboarding`: sobrevivência normal ao longo da semana.
- `Risco Operacional`: baixa produtividade ou aprendizado gerou preocupação.
- `Burnout em Tempo Recorde`: ansiedade ou energia encerraram a jornada cedo.
- `Demitido no Período de Experiência`: a reputação entrou em colapso.

## Adicionar novos eventos

Para adicionar um novo evento, edite apenas a configuração de eventos da história ativa. Não altere componentes React, rotas da API, schema do banco ou fluxo de controle da engine, a menos que o modelo de evento precise de uma nova capacidade genérica.

Quando uma nova capacidade genérica for necessária, documente aqui e atualize a engine uma vez para que eventos futuros possam reutilizá-la.
