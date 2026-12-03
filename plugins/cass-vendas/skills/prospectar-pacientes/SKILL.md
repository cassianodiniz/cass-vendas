---
name: prospectar-pacientes
description: Use quando uma nutricionista quer achar pacientes novos no Instagram entre quem curtiu ou comentou nos posts dela ou de perfis concorrentes, ou tocar essa rotina de prospecção de pacientes — "prospectar pacientes", "achar pacientes no Instagram", "quais pacientes eu abordo hoje", "monta minha lista de pacientes", "mandei pras pacientes 1, 3 e 5", "a paciente respondeu", "quais pacientes falta retomar", "como foi a prospecção de pacientes". Não use para achar nutricionistas para vender mentoria, para achar negócio local com site fraco, nem para responder uma conversa de venda que já está em andamento.
---

# Prospectar pacientes

Acha pacientes em potencial entre quem curtiu e comentou nos posts recentes da nutricionista e dos concorrentes, filtra quem vale a abordagem, escreve a primeira mensagem com os 4 elementos e entrega uma planilha Excel e um painel HTML. Guarda um registro para nunca sugerir a mesma pessoa duas vezes (quem foi conferido e ainda não recebeu mensagem continua disponível nas próximas rodadas).

Quem usa é a nutricionista (pode ser qualquer aluna, em qualquer computador). Fale com ela pelo nome dela, nunca presuma quem é.

Todos os comandos são de `scripts/prospectar.py` (rode com `python3` a partir da pasta desta skill; `--help` mostra as opções). Os arquivos ficam em `~/prospectar-pacientes/<perfil>/`, separados por @: cada aluna tem os seus concorrentes, público e registro. Datas e horas sempre no horário de Brasília.

## Rotinas

| Ela diz | Faça |
|---|---|
| "prospecta pacientes", "quais pacientes eu abordo hoje" | Rodada (passos 1 a 6) |
| "enviei a 1, 3 e 5", "a fulana respondeu", "essa pediu pra parar" | Registrar |
| "quem falta retomar" | Pendentes |
| "como foi a semana" | Resumo |
| "como está a fila", "confere a fila", "tem mais gente?" | Fila |
| Cola `abordei: @a @b` e `ignorado: @c` (vem do botão "Copiar para a skill" do painel) | Registrar |

## Rodada

### 1. Perfil e concorrentes (a primeira mensagem de toda rodada)

Antes de qualquer outra coisa, rode `perfil` (sem opções: só mostra, não grava nada) e pergunte numa mensagem só:

1. Sem perfil salvo: "Qual é o seu @ no Instagram?" Com perfil salvo: "Sigo com o @fulana?"
2. "Eu leio quem curtiu e comentou nos perfis @a, @b e @c. Quer adicionar algum concorrente ou trocar algum desses?" Liste os concorrentes salvos desse @; sem nada salvo, os três padrão: @nutrilucasstein, @dralainemoser e @nutrijoaomuzzy.
3. Pergunte se ela quer informar alguns @s de pacientes atuais. Se informar, após a coleta procure conexões entre esses perfis e quem interagiu nos posts dela, tire os pacientes atuais da lista de abordagem e combine se ela prefere pedir uma apresentação ou abordar a pessoa diretamente. Se ela definir uma condição de indicação, use-a no texto para o paciente atual.

Grave a resposta: `perfil --eu @dela --concorrentes @novo1 @novo2` (soma à lista atual ou aos três padrão), `--tirar @x` para remover um, `--sem-padrao --concorrentes @a @b` para trocar todos. Trocar de @ carrega as preferências daquele @, nunca as de outra pessoa.

### 2. Chave do Apify

Rode `status`.

- `"chave": "ausente"`: rode `configurar`. Ele cria o arquivo da chave e abre no editor de texto. Diga a ela: "Abri um arquivo de texto. Cole nele a sua chave do Apify (apify.com > Settings > API & Integrations > Personal API tokens), salve e me avise." Não peça a chave no chat. Se ela colar a chave no chat mesmo assim, grave no arquivo que o `configurar` mostrou e não repita a chave em nenhuma resposta.
- Chave recusada ou sem conexão: mostre o erro real do `status` e pare.
- Funcionou: guarde `sobra_usd` da primeira chave que funcionou para o passo 4.

### 3. Público-alvo

Primeira rodada desse perfil (o `perfil` mostra `"falta": ["publico"]`):

1. Rode `ler-perfil` (custa centavos: teto de US$ 0,05). Leia a bio e as legendas dos posts recentes.
2. Proponha em uma linha quem é o paciente dela e as palavras que esse paciente põe na bio. Exemplo: "Pelo seu perfil, o seu paciente é quem treina e quer ganhar massa ou melhorar o desempenho, em Porto Alegre ou online. Vou priorizar quem tem na bio: treino, crossfit, corrida, academia, atleta. Está certo?"
3. Com o sim (ou a correção dela): `perfil --publico "..." --palavras treino,crossfit,corrida --cidade "Porto Alegre"`. Cidade só se ela atende presencial.

Rodadas seguintes: mostre o público salvo e o mínimo de seguidores. Se uma configuração antiga ainda mostrar 1.500, ofereça o novo padrão e use `perfil --min-seguidores 1000` se ela aceitar.

O lead precisa ter mais de 1.000 seguidores (1.000 exatos fica fora). O script atualiza os mínimos antigos ainda identificados como padrão. Só personalize com `--min-seguidores` se ela pedir.

### 4. Custo e coleta

1. Rode `estimar` e diga a ela: "Esta rodada deve custar uns US$ X no Apify (`custo_provavel_usd`), e eu travo o gasto em no máximo US$ T (`teto_usd`). Você tem US$ Y este mês. Posso rodar?"
2. Se a estimativa retornar `modo: fila`, siga a rotina Fila. Se retornar `modo: busca` e o teto superar o saldo, estime de novo com `--posts 1 --curtidas 30 --comentarios 20`. Se ainda superar o saldo, informe e pare.
3. Com o sim para a busca, rode `coletar` com as mesmas opções e `--teto-usd` igual ao teto aprovado. A skill guarda os @s descobertos antes de consultar os perfis, consulta até 300 por rodada e salva o avanço a cada lote concluído. Os demais entram na próxima rodada. Quando a fila acaba, volta a buscar em posts ou interações ainda por ler.

### 5. Escolher e escrever

Abra `references/abordagem.md` e siga. Depois:

1. Leia os `leads` que o `coletar` devolveu. Se a saída vier cortada, abra `rodada.json` na pasta da rodada e leia o começo de `leads`. Eles já vêm na ordem de envio: quem pediu atendimento num comentário, depois quem perguntou ou contou uma dificuldade (no seu post antes do concorrente), depois a origem, e a nota dentro de cada grupo. Quem tem `sinal` traz o comentário que deu a prioridade. Pegue os primeiros, até 10 (ou o número que ela pediu). Leia a bio de cada um:
   - motivo com `CONFIRA`: decida pela bio se é pessoa (fica) ou negócio (sai);
   - quem a referência manda tirar: `marcar @perfil --status descartado --obs "motivo"`;
   - sem fato para o relacionamento nesta rodada: deixe de fora sem marcar nada (continua disponível).
2. Escreva a mensagem de cada um com as 4 partes. Grave tudo em `mensagens.json`, na pasta da rodada (`pasta` no resultado do `coletar`), neste formato:

   ```json
   {"perfil1": {"partes": ["Nome + hora", "Motivo", "Relacionamento", "Dia + tchau"], "porque": "uma frase"}}
   ```

3. Antes de rodar o relatório, confira cada mensagem você mesmo, parte por parte:
   - parte 1 tem o primeiro nome e a saudação do horário de agora;
   - parte 2: veio do seu perfil, diz o que a pessoa fez e em qual post; veio de concorrente, diz quem você é e um fato do perfil dela, sem citar concorrente nem comentário; tem `sinal` de dúvida, cita a pergunta (e, se foi em concorrente, o @ dele) e responde em uma frase; tem `sinal` de pedido de atendimento, responde no seu post e não cita a pergunta em concorrente (detalhes em `references/abordagem.md`);
   - parte 3 tem um fato do perfil e no máximo uma pergunta sobre esse fato;
   - parte 4 tem o dia da semana de hoje e o tchau.
4. Rode `relatorio --mensagens <pasta da rodada>/mensagens.json`. Ele faz a conferência mecânica (palavras, oferta, emoji, tamanho, saudação, dia, @ de concorrente, etapa no registro) e só gera os arquivos se todas passarem. Recusou: corrija as mensagens apontadas e rode de novo. Recusou duas vezes a mesma pessoa: tire-a da lista desta rodada sem marcar nada.

### 6. Entregar

1. Abra o painel no navegador (`open` no Mac, `start` no Windows) e diga onde estão a planilha e o painel (caminho completo).
2. No chat, uma linha por pessoa, numerada, na ordem de envio: nome, link do perfil, de onde veio e, em uma frase, por que ela. Logo abaixo, a mensagem num bloco só dela, pronta para copiar. Quem tem `sinal`: mostre o comentário dela acima da mensagem, para a nutri conferir a resposta.
3. Feche com: "No painel, marque Abordei ou Ignorado em cada lead e use Copiar para a skill, depois cole aqui. Ou me diz quais você enviou (ex.: 1, 3, 5) que eu registro."

Informe quantos perfis foram conferidos, quantos restam na fila (`ficaram_na_fila_para_a_proxima_rodada`) e quantos aguardam nova tentativa por falta de dados do Apify (`perfis_sem_dados`). Se a coleta completa devolveu poucos leads, explique pelos números do `funil` e de `descartes_por_motivo`, e sugira ler mais posts ou outro concorrente. Não baixe o mínimo de seguidores por conta própria.

Ela pede para ver a lista de novo: abra o painel da rodada (está na pasta). Rodar o `relatorio` de novo com as mesmas pessoas só funciona na mesma rodada; numa rodada nova, quem já foi sugerido não volta.

## Registrar

Ela fala em números ("enviei a 1, 3 e 5"): os números são os da última lista que você entregou (a do painel e da planilha). Troque cada número pelo @ antes de marcar. Sem a lista na conversa, abra o painel da última rodada e confirme os @ com ela.

- Ela cola o texto do painel (`abordei: @a @b` e `ignorado: @c`): rode `marcar @a @b --status abordado` para a linha `abordei` e `marcar @c --status descartado --obs "ignorado no painel"` para a linha `ignorado`. Ignorado nunca volta para a lista. O painel guarda os cliques só no navegador dela; o registro só muda quando ela cola o texto aqui.
- Enviou: `marcar @a @b --status abordado`.
- Respondeu: `marcar @a --status respondeu`. Ajude na conversa com a seção "Depois que ela responde" de `references/abordagem.md`.
- Fechou consulta: `marcar @a --status virou-paciente`.
- Não quer, pediu para parar, não era o público: `marcar @a --status descartado --obs "motivo"`. Nunca volta para a lista.

## Pendentes

Rode `pendentes`.

- `interagir_no_conteudo_hoje`: abordadas há 3 dias ou mais, sem resposta. Não é outra mensagem no Direct. Entregue o link do perfil e uma sugestão de resposta a um story ou comentário num post recente dela. Ela faz e você marca `marcar @a --status segundo-toque`. Perfil fechado, sem conteúdo visível: não há toque possível; marque `marcar @a --status segundo-toque --obs "fechado, sem toque"` para contar os 7 dias.
- `encerrar`: segundo toque há 7 dias sem resposta. Marque `marcar @a --status encerrado`.
- `sugeridos_sem_retorno`: pergunte se ela enviou alguma dessas.

## Fila

A fila local guarda quem interagiu e ainda aguarda consulta. A skill aproveita a fila das versões antigas. Com gente pendente, a próxima rodada começa pela fila, sem reler posts nem interações.

1. Conte a fila: `conferir-fila --so-estimar` mostra quantas pessoas há (`na_fila`) e o custo (`custo_provavel_usd`, `teto_usd`). Não gasta nada. Se a fila estiver vazia e houver `rodada_incompleta`, use `conferir-fila` para recuperar a lista já conferida com custo zero.
2. Diga a ela o custo e o saldo (`status`) e pergunte se pode rodar.
3. Com o sim: `conferir-fila` com as mesmas opções da estimativa e `--teto-usd` igual ao teto aprovado. O padrão é até 300 perfis. Se precisar gastar menos, use `--max-perfis N` na estimativa e na execução. Quem ficar sem dados do Apify pode ser tentado novamente a pedido dela com `--tentar-sem-dados`, na estimativa e na execução.
4. Siga pelo passo 5 da Rodada (escolher e escrever).

## Resumo

Rode `resumo --dias 7` (ou o período que ela pedir). Mostre abordagens, respostas e pacientes por origem (seu perfil ou concorrente) e diga em uma frase onde vale pôr o esforço. Com menos de 30 abordagens numa origem, diga que ainda é cedo para comparar.

## Quando algo falha

| Falha | Faça |
|---|---|
| Busca sem posts selecionados | A janela recente pode já ter sido lida ou não ter interações acessíveis. Entregue os perfis já conferidos que seguem disponíveis, se houver. Para buscar mais, ofereça ampliar a quantidade de posts ou ler outro concorrente. |
| Posts sem retorno do Apify (`posts_sem_retorno`) | Informe quantos ficaram sem retorno. Se ela pedir para tentar esses posts novamente, use `--tentar-posts-sem-retorno` na estimativa e na execução da próxima busca. |
| Uma conta em `contas_sem_posts`, as outras ok | Siga com as outras e avise qual ficou sem posts pendentes. |
| Erro ou interrupção no meio da busca | Informe o erro, consulte a estimativa de novo e peça aprovação para continuar. A skill guardou os resultados concluídos. A chamada interrompida pode ter gerado cobrança. |
| `falha_na_consulta_de_perfis` | Mostre o erro real, quantos perfis já foram conferidos e quantos podem ser retomados pela Fila. |
| “o teto da rodada subiu” | Mostre a nova estimativa e espere a aprovação dela. A coleta ainda não começou. |
| `python3` não existe | Diga que a skill precisa do Python 3.9 ou mais novo instalado e pare. |
| Erro "sem acesso à internet neste ambiente" ou "não consegui gravar" (sandbox do Codex) | O script precisa de rede (api.apify.com) e de gravar em `~/prospectar-pacientes` e `~/.config/prospectar-pacientes`. Se o ambiente oferece pedir permissão para sair do sandbox, rode o mesmo comando de novo pedindo. Não oferece, ou ela negou: explique que a coleta não roda neste modo e que ela precisa abrir o Codex com acesso à rede e a essas pastas; pare. |
| `relatorio` diz que a rodada é de outro @ | Confirme com ela qual @ usar e rode `perfil --eu @certo` antes. |

## Limites

- Use dados públicos na busca. Os @s de pacientes que ela fornecer são referência para essa rodada. Não exponha quem é paciente no painel ou numa mensagem de abordagem direta. Não entre no Instagram com a conta dela e não use extensão logada para coletar. A Meta proíbe coleta automática, inclusive pelo Apify. Diga isso na primeira rodada.
- Nunca envie mensagem por ela. Ela copia, cola e envia.
- O registro fica só no computador dela (`~/prospectar-pacientes/`). Não copie para repositório, nuvem ou grupo. O registro guarda perfil, nome, bio, seguidores, origem, posts em que a pessoa interagiu, nota, etapa e datas. O texto do comentário pode ficar na fila e no arquivo da rodada.
- Sem promessa de resultado e sem comentário sobre corpo ou peso, em nenhuma mensagem (regra do Conselho de Nutricionistas e respeito básico).
