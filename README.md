<p>
  <a href="https://mikeshiryu.github.io/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/capa-noite.png">
    <img src="./assets/capa.png" width="100%" alt="Mike Shiryu, do improviso ao sistema. Michael Wanderson, IA e automação">
  </picture></a>
</p>

Oi, eu sou o Michael. Trabalho com treinamento no chatPro e, quando uma tarefa se repete demais, eu acabo fazendo um sistema para cuidar dela. Já fiz para o meu time, para vendas e para o suporte.

Por fora, toco o Vitrine com um sócio, um construtor de landing pages. Deixei aqui embaixo um pouco de como eu penso na hora de resolver as coisas, e pode discordar à vontade.

**[Ver o site](https://mikeshiryu.github.io/)** | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/tirinha-celular.svg">
    <img src="./assets/tirinha.svg" width="100%" alt="Tirinha em quatro quadros. Segunda, 8h: três planilhas para uma pergunta. Um olhar pensa: e se a tela já soubesse? Primeiro eu escrevo o que precisa ser verdade, o código vem depois. Outra segunda, 8h: a resposta já está na tela.">
  </picture>
</p>

## Você resolveria como?

Estes quatro problemas apareceram nos meus projetos. Tente responder antes de abrir, e depois compare com o que eu fiz.

<details>
<summary><b>1. Dois clientes chamam no WhatsApp no mesmo segundo. Como fazer cada um cair com um vendedor diferente?</b></summary>
<br>

Eu coloquei uma trava dentro do próprio banco. Enquanto um contato escolhe o vendedor, o outro espera a vez, e a trava se solta sozinha quando a transação termina.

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

Também deixei a chamada para a plataforma de mensagens fora da transação. Se a rede demorar, o banco não fica preso esperando. Está assim no [LeadFlow](https://github.com/Mikeshiryu/leadflow-showcase).

</details>

<details>
<summary><b>2. A pesquisa precisa saber quem já respondeu, mas sem revelar o que a pessoa disse. O que você guarda no banco?</b></summary>
<br>

Eu guardo em duas tabelas e não deixo nada ligando uma na outra.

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

Olhando o banco, você descobre que a pessoa respondeu, e só isso. Mesmo assim, com uma ou duas respostas dá para desconfiar de quem foi, então o resultado só abre a partir da terceira. Está assim no [T&D Hub](https://github.com/Mikeshiryu/tdhub-showcase).

</details>

<details>
<summary><b>3. O outro sistema mandou o mesmo chamado três vezes. Quantos cartões aparecem no quadro?</b></summary>
<br>

Aparece um só, porque o próprio banco não aceita o segundo e aproveita para atualizar o que já existe.

```sql
insert into chamados (setor_id, id_externo, titulo, coluna)
values ($1, $2, $3, 'entrada')
on conflict (setor_id, id_externo)
do update set titulo = excluded.titulo;
```

Repare que a coluna ficou de fora da atualização, e foi de propósito. Se o time já moveu o cartão, eu não quero que um reenvio jogue ele de volta para o começo. Está assim no [Kanban de Suporte](https://github.com/Mikeshiryu/suporte-kanban-showcase).

</details>

<details>
<summary><b>4. Três atendimentos ficaram abertos o fim de semana inteiro. Qual é o tempo médio do time?</b></summary>
<br>

Se você fizer a média direto, vai assustar todo mundo à toa. Eu separo primeiro os casos que fogem da curva.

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

O time leva 27 minutos para atender. Os três que passaram do corte eu prefiro olhar um por um. Está assim no [Dashboard de Suporte](https://github.com/Mikeshiryu/dashboard-suporte-showcase).

</details>

## Principais trabalhos

O código desses sistemas é fechado, então eu não consigo mostrar. Em troca, cada repositório tem uma demonstração para você clicar em tudo, o caminho que o dado faz e o porquê das minhas escolhas.

<a href="https://github.com/Mikeshiryu/tdhub-showcase"><img src="./assets/cartao-td-hub.png" width="49%" alt="T&amp;D Hub. O painel que eu queria ter no treinamento"></a> <a href="https://github.com/Mikeshiryu/leadflow-showcase"><img src="./assets/cartao-leadflow.png" width="49%" alt="LeadFlow. O cliente chama e já tem vendedor para atender"></a>

<a href="https://github.com/Mikeshiryu/suporte-kanban-showcase"><img src="./assets/cartao-kanban-de-suporte.png" width="49%" alt="Kanban de Suporte. O quadro avisa quando um chamado fica para trás"></a> <a href="https://github.com/Mikeshiryu/dashboard-suporte-showcase"><img src="./assets/cartao-dashboard-de-suporte.png" width="49%" alt="Dashboard de Suporte. Um chat esquecido não estraga mais a média"></a>

<a href="https://github.com/Mikeshiryu/vitrine-lp-builder-showcase"><img src="./assets/cartao-vitrine.png" width="49%" alt="Vitrine. Monte a página da sua empresa sem chamar programador"></a> <a href="https://github.com/Mikeshiryu/maestro-agentes-ia"><img src="./assets/cartao-fluxo-maestro.png" width="49%" alt="Fluxo Maestro. A IA só fala com cliente depois de passar na prova"></a>

<img src="./assets/faixa.svg" width="100%" alt="Sistemas, automação, agentes de IA e produto">

## No dia a dia

<img src="./assets/adesivos.svg" width="100%" alt="Tampa de um notebook coberta de adesivos: TypeScript, JavaScript, Python, SQL, HTML, CSS, React, Next.js, Vite, Tailwind, Recharts, Node, Express, FastAPI, PostgreSQL, Supabase, Prisma, WebSocket, Edge Functions, Cloudflare Workers, pandas, Zod, Docker, Vercel, Git, GitHub Actions, Playwright, Vitest, Claude Code, Codex, MCP e Obsidian. No meio, um adesivo diz: funciona na máquina dos outros também.">

<details>
<summary><b>O que eu faço com cada linguagem</b></summary>
<br>

| Linguagem | Onde eu uso |
|---|---|
| TypeScript | Quase tudo que tem tela: T&D Hub, LeadFlow, Kanban, Dashboard e Vitrine |
| SQL | O que não pode falhar eu deixo no banco, como permissão e trava |
| Python | Para ler planilha com pandas, calcular indicador e fazer API com FastAPI |
| JavaScript | As demonstrações e o meu site, sem nenhuma biblioteca |
| HTML e CSS | Página, animação e até a prova que sai na impressora |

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
| Agentes de IA | Claude Code, Codex, MCP e o Obsidian para guardar as decisões |

</details>

## Leve o meu modelo

Antes de pedir código para um agente de IA, eu preencho esta folha. Parece burocracia, mas acho que poupa muito retrabalho. Se servir para você, pode copiar.

```markdown
# Nome da entrega

## Problema
Quem sofre com isso hoje, em que momento e quanto custa.

## Precisa ser verdade
- [ ] Uma frase para cada coisa que precisa funcionar, fácil de conferir com sim ou não.

## Fica de fora
O que alguém pode achar que está incluso, mas fica para depois.

## Como eu provo
Roteiro de uso, teste automático e quem confere (nunca quem construiu).

## Dúvidas abertas
A pergunta, quem responde e até quando.
```

O nome disso é Spec-Driven Development, e no site eu [mostro cada fase com um projeto meu](https://mikeshiryu.github.io/como-eu-trabalho/#spec-driven-development).
