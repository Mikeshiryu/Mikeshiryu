<p>
  <a href="https://mikeshiryu.github.io/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/capa-noite.png">
    <img src="./assets/capa.png" width="100%" alt="Mike Shiryu, do improviso ao sistema. Michael Wanderson, IA e automação">
  </picture></a>
</p>

Oi, eu sou o Michael. Construo sistemas que tiram trabalho repetido das pessoas como painéis, automações e agentes de IA, do banco de dados à tela.

No chatPro, onde trabalho, construí sistemas para treinamento, vendas e suporte. Por fora, toco o Vitrine, meu produto de landing pages.

**[Ver o site](https://mikeshiryu.github.io/)** | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/tirinha-celular.svg">
    <img src="./assets/tirinha.svg" width="100%" alt="Tirinha em quatro quadros. Segunda, 8h: três planilhas para uma pergunta. Um olhar pensa: e se a tela já soubesse? Primeiro eu escrevo o que precisa ser verdade, o código vem depois. Outra segunda, 8h: a resposta já está na tela.">
  </picture>
</p>

## Você resolveria como?

Quatro problemas que apareceram nos meus projetos. Pense na sua resposta antes de abrir a minha.

<details>
<summary><b>1. Dois contatos chegam no WhatsApp no mesmo segundo. Como garantir que cada um vá para um vendedor?</b></summary>
<br>

Com uma trava dentro do próprio banco. Um contato escolhe por vez, e a trava se solta sozinha no fim da transação.

```sql
begin;
select pg_advisory_xact_lock(hashtext('fila-de-vendas'));
-- daqui até o commit, só este contato escolhe
update vendedores set ultimo_contato = clock_timestamp()
where id = (
  select id from vendedores
  where disponivel
  order by ultimo_contato nulls first
  limit 1
)
returning id;
commit;
```

A chamada para a plataforma de mensagens fica fora da transação, porque o banco não deve esperar a rede. Usei no [LeadFlow](https://github.com/Mikeshiryu/leadflow-showcase).

</details>

<details>
<summary><b>2. A pesquisa precisa saber quem já respondeu, sem revelar o que cada pessoa disse. O que você guarda?</b></summary>
<br>

Duas tabelas que não se conhecem.

```sql
create table participacoes (
  pesquisa_id uuid,
  pessoa_id   uuid,
  primary key (pesquisa_id, pessoa_id)
);

create table respostas (
  pesquisa_id uuid,
  nota        int,
  comentario  text
);
```

Nenhuma coluna liga uma resposta a uma pessoa, e o resultado só abre a partir da terceira. Usei no [T&D Hub](https://github.com/Mikeshiryu/tdhub-showcase).

</details>

<details>
<summary><b>3. O outro sistema reenviou o mesmo chamado três vezes. Quantos cartões aparecem no quadro?</b></summary>
<br>

Um. Quem garante é o banco.

```sql
insert into chamados (setor_id, id_externo, titulo, coluna)
values ($1, $2, $3, 'entrada')
on conflict (setor_id, id_externo)
do update set titulo = excluded.titulo;
```

A coluna fica de fora da atualização de propósito: se o time já moveu o cartão, ele continua onde está. Usei no [Kanban de Suporte](https://github.com/Mikeshiryu/suporte-kanban-showcase).

</details>

<details>
<summary><b>4. Três atendimentos ficaram abertos o fim de semana inteiro. Qual é o tempo médio do time?</b></summary>
<br>

Depende de quem você deixa entrar na conta.

```python
from statistics import mean, quantiles

def separa(minutos):
    q1, _, q3 = quantiles(minutos, n=4)
    corte = q3 + 1.5 * (q3 - q1)
    return [m for m in minutos if m <= corte], [m for m in minutos if m > corte]

minutos = [18, 20, 21, 22, 23, 24, 25, 25, 26, 27, 28, 29, 30, 31, 32, 34, 36, 2880, 2910, 2965]
normais, criticos = separa(minutos)

round(mean(minutos))   # 460
round(mean(normais))   # 27
criticos               # [2880, 2910, 2965]
```

O time leva 27 minutos, e três casos pedem uma conversa. Usei no [Dashboard de Suporte](https://github.com/Mikeshiryu/dashboard-suporte-showcase).

</details>

## Principais trabalhos

O código é fechado. Em cada um deixei uma demonstração para mexer, o caminho do dado e as decisões técnicas.

<a href="https://github.com/Mikeshiryu/tdhub-showcase"><img src="./assets/cartao-td-hub.png" width="49%" alt="T&amp;D Hub. Todo treinamento com dono, prazo e resultado"></a> <a href="https://github.com/Mikeshiryu/leadflow-showcase"><img src="./assets/cartao-leadflow.png" width="49%" alt="LeadFlow. Cada contato novo já chega com vendedor"></a>

<a href="https://github.com/Mikeshiryu/suporte-kanban-showcase"><img src="./assets/cartao-kanban-de-suporte.png" width="49%" alt="Kanban de Suporte. Chamado parado aparece para todo mundo"></a> <a href="https://github.com/Mikeshiryu/dashboard-suporte-showcase"><img src="./assets/cartao-dashboard-de-suporte.png" width="49%" alt="Dashboard de Suporte. A média do suporte parou de enganar"></a>

<a href="https://github.com/Mikeshiryu/vitrine-lp-builder-showcase"><img src="./assets/cartao-vitrine.png" width="49%" alt="Vitrine. Sua empresa publica a própria página, sem programador"></a> <a href="https://github.com/Mikeshiryu/maestro-agentes-ia"><img src="./assets/cartao-fluxo-maestro.png" width="49%" alt="Fluxo Maestro. IA testada antes de falar com cliente"></a>

<img src="./assets/faixa.svg" width="100%" alt="Sistemas, automação, agentes de IA e produto">

## No dia a dia

<img src="./assets/adesivos.svg" width="100%" alt="Tampa de um notebook coberta de adesivos: TypeScript, JavaScript, Python, SQL, HTML, CSS, React, Next.js, Vite, Tailwind, Recharts, Node, Express, FastAPI, PostgreSQL, Supabase, Prisma, WebSocket, Edge Functions, Cloudflare Workers, pandas, Zod, Docker, Vercel, Git, GitHub Actions, Playwright, Vitest, Claude Code, Codex, MCP e Obsidian. No meio, um adesivo diz: funciona na máquina dos outros também.">

<details>
<summary><b>Onde cada linguagem entra</b></summary>
<br>

| Linguagem | O que eu faço com ela |
|---|---|
| TypeScript | Telas e regras do T&D Hub, do LeadFlow, do Kanban, do Dashboard e do Vitrine |
| SQL | Permissão por linha, travas e regras que valem para qualquer acesso |
| Python | Planilhas com pandas, indicadores e API com FastAPI |
| JavaScript | As demonstrações e o meu site, sem biblioteca |
| HTML e CSS | Páginas publicadas, animação e até a prova que sai da impressora |

</details>

<details>
<summary><b>E as ferramentas</b></summary>
<br>

| Para | Uso |
|---|---|
| Tela | React, Next.js, Vite, Tailwind e Recharts |
| Servidor | Node, Express, FastAPI, Edge Functions, Cloudflare Workers e WebSocket |
| Dados | PostgreSQL, Supabase, Prisma, pandas e Zod |
| Qualidade e entrega | Vitest, Playwright, GitHub Actions, Docker, Vercel e Git |
| Agentes de IA | Claude Code, Codex, MCP e Obsidian como memória |

</details>

## Leve o meu modelo

Trabalho com Spec-Driven Development: a especificação vem antes do código. Esta é a folha que eu preencho antes de pedir qualquer linha a um agente. Pode copiar.

```markdown
# Nome da entrega

## Problema
Quem sofre com isso hoje, em que momento e quanto custa.

## Precisa ser verdade
- [ ] Uma frase por comportamento, que dê para conferir com sim ou não.

## Fica de fora
O que parece parte do pedido e não entra agora.

## Como eu provo
Roteiro de uso, teste automático e quem confere (nunca quem construiu).

## Dúvidas abertas
Pergunta, quem responde e até quando.
```

[Ver o método com um projeto real em cada fase](https://mikeshiryu.github.io/como-eu-trabalho/#spec-driven-development)
