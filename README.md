# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

_Qual tarefa da sua semana você escolheu e por que ela vale a pena?_

### Meus Atalhos

Adaptei dois modelos do kit para tarefas que se repetem na minha semana:

1. Pesquisar um Assunto (`01-prompts/03`): usado na minha busca de recolocação profissional. Troquei as instruções genéricas por critérios de vaga (modalidade, região e cargos-alvo), pedi a separação entre o que está no anúncio e o que é dedução da IA e defini uma tabela padrão para comparar as vagas.
- Fica fixo: os critérios de vaga, as instruções de busca e conferência e o formato da tabela.
- Muda a cada uso: o período de publicação e, eventualmente, o cargo pesquisado.

2. Escrever e Melhorar Textos (`01-prompts/01`): usado nas legendas do Instagram do meu projeto de conteúdo sobre futebol. Fixei o contexto do perfil, a linha editorial neutra e a estrutura da legenda. No primeiro teste, percebi que o formato curto não comportava a análise da tabela e que, sem dados reais, a IA poderia inventar pontuações. Por isso, troquei o corpo por tópicos, transformei o conteúdo base em uma etapa de pesquisa em fontes confiáveis, com conferência em duas fontes, e passei a pedir, no final, a separação entre os fatos encontrados (com fonte) e as sugestões da IA.
- Fica fixo: o contexto do perfil, as regras de pesquisa e de não inventar dados, a estrutura da legenda e a separação entre fato e sugestão.
- Muda a cada uso: o tema do post (rodada, campeonato, notícia), que ajusto na instrução.

```
Quero pesquisar as vagas de Gestor de TI, publicadas entre 01/11/2026 e 30/11/2026 para decidir em quais me candidatar.

Critérios: vagas 100% remotas no Brasil ou híbridas no Grande Rio (RJ). Considere também Coordenador de TI e Analista de TI Sênior/Pleno.\

1. Busque em fontes de vagas (LinkedIn, Gupy, Indeed, sites das empresas) e informe o link de cada vaga.
2. Separe o que está escrito no anúncio (fato) do que você está deduzindo (ex.: senioridade não informada).
3. Mostre a data de publicação de cada vaga e sinalize as que parecem encerradas ou duplicadas.
4. Sinalize divergências quando a mesma vaga aparecer com informações diferentes em fontes distintas.
5. Ao final, resuma quais vagas atendem melhor aos critérios e o que ainda preciso verificar antes de me candidatar.

Formato desejado: tabela com Cargo | Empresa | Senioridade | Modalidade | Local | Salário (se informado) | Data | Link.

```
```
CONTEXTO
Estou escrevendo legendas para o Instagram da Tribuna FC (@tribunafcbr), perfil de futebol que cobre as principais ligas europeias e o futebol sul-americano, com o slogan "Muito além dos 90 minutos". A linha editorial é neutra: não torcemos por nenhum clube. O público são torcedores de vários times que querem informação rápida e confiável.

INSTRUÇÃO
Ajude a escrever a legenda de um post sobre a rodada mais recente do Campeonato Brasileiro Série A, mostrando a situação dos times na briga por vagas na Libertadores (fase de grupos e pré-Libertadores), na Sul-Americana e na luta contra o rebaixamento.

OBJETIVO
Quero que o seguidor entenda, em poucos segundos, como ficou a disputa no topo e na parte de baixo da tabela, e seja estimulado a comentar.

PESQUISA
- Busque a classificação atualizada, os resultados da rodada e o número de vagas de cada competição neste ano.
- Use apenas fontes confiáveis: site oficial da CBF, ge.globo, ESPN ou UOL Esporte.
- Confira a tabela em pelo menos duas fontes. Se houver divergência, me avise e não use o dado divergente.
- Informe o número da rodada, quantas rodadas faltam, as fontes usadas e a data e hora da consulta.

FORMATO
- Primeira linha forte (gancho), com no máximo 10 palavras.
- Corpo em tópicos curtos, em três blocos: "Briga pela Libertadores", "Sul-Americana" e "Luta contra o rebaixamento", com o nome do time e os pontos.
- Uma pergunta no final para gerar comentários.
- No máximo 3 emojis, sem exagero.
- 5 a 8 hashtags relevantes no final, misturando gerais (#futebol) e específicas (#Brasileirão e clubes citados).
- Tom informal e jornalístico, sem torcer por nenhum lado.
- Entregue 2 opções de legenda para eu escolher.

REGRAS
- Use apenas dados encontrados nas fontes. Não invente placar, pontuação, posição, autor de gol, porcentagem de chance ou declaração.
- Ao falar de chances, use apenas cálculo matemático: quantos pontos cada time ainda pode alcançar com as rodadas que faltam.
- Se não encontrar algum dado com segurança, diga isso em vez de completar.
- Ao final, separe em duas listas:
  1. Fatos encontrados: cada dado usado na legenda, com a fonte.
  2. Sugestões da IA: o texto, o gancho, a pergunta e as hashtags.

```

### Minha Delegação

```
OBJETIVO
Preparar minha lista semanal de vagas: encontrar as vagas publicadas nos últimos 7 dias, selecionar as 5 mais aderentes ao meu perfil e deixar pronto um rascunho de mensagem de candidatura para cada uma.

CONTEXTO
Sou profissional de TI com mais de 25 anos de experiência, com passagem recente pela coordenação de TI na área hospitalar e MBAs em Gestão Hospitalar e Engenharia de Software. Busco cargos de Gestor ou Coordenador de TI, ou Analista de TI Sênior/Pleno, em vagas 100% remotas no Brasil ou híbridas no Grande Rio (RJ). Vagas na área de saúde são um diferencial.

RECURSOS
- Meu perfil do LinkedIn, anexado em PDF.
- Meu currículo em PDF, no meu Google Drive: https://drive.google.com/file/d/1tOVTwQ2a8d40Xyo9OY8gJqU4oPsGqR0p/view?usp=drive_link.
- Busca na web em sites de vagas (LinkedIn, Gupy, Indeed, Vagas.com e sites das empresas).
- O meu atalho de pesquisa de vagas, como referência para o formato da tabela.
Use o perfil e o currículo apenas como base para comparar requisitos e experiência. Se houver divergência entre os dois, me avise.

LIMITES
- Não se candidatar a nenhuma vaga.
- Não enviar mensagens, e-mails nem conexões em nome de ninguém.
- No Google Drive, apenas ler o currículo: não editar, mover, renomear, excluir nem compartilhar arquivos.
- Não criar contas nem preencher formulários.
- Não inventar requisitos, salários ou dados de vagas. Se a informação não estiver no anúncio, escreva "não informado".
- Entregar tudo como rascunho para minha revisão.

SUCESSO
- Tabela com as vagas encontradas: Cargo | Empresa | Senioridade | Modalidade | Local | Data | Link.
- Top 5 com o motivo da escolha (requisitos que atendo e o que me falta).
- Rascunho de mensagem curta de candidatura para cada vaga do top 5.
- Separação entre fatos do anúncio e sugestões da IA.
- Todos os links abrindo vagas ativas.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

<img width="661" height="276" alt="image" src="https://github.com/user-attachments/assets/e842946c-af6c-4689-887d-096cc09d06a6" />


### O Resultado

<img width="642" height="745" alt="image" src="https://github.com/user-attachments/assets/bda15285-1979-4e62-9493-7f089f31cd9e" />

A IA entregou 18 vagas encontradas, o top 5 com a justificativa de cada escolha e os rascunhos de mensagem. Antes de usar, conferi o resultado com o checklist Pare, Confira, Use: abri 5 links e confirmei que as vagas estavam ativas e batiam com os critérios de modalidade e região, e verifiquei se os requisitos citados estavam de fato nos anúncios. Encontrei divergências: uma vaga já estava encerrada e foi descartada. Os rascunhos de mensagem foram revisados por mim, e a decisão de candidatura e o envio continuam sendo meus.

### Como Foi para Você

A busca de vagas, que antes me tomava 4 horas por semana, agora começa com uma lista filtrada e comparada com o meu perfil. O maior aprendizado foi pedir o plano antes da execução e definir limites claros: a IA prepara e eu decido o que sai. Com os atalhos, também padronizei as legendas do meu projeto de conteúdo, separando sempre o que é fato do que é sugestão da IA. O próximo passo é agendar a busca de vagas para rodar sozinha toda segunda-feira.
