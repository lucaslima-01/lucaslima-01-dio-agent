[README.md](https://github.com/user-attachments/files/36407477/README.md)
# Skills do DIO Agent

## O que é uma skill

Uma **skill** é um guia passo a passo que ensina o agente a executar uma tarefa específica bem feita. Em vez de deixar o agente improvisar, a skill dá um processo claro a seguir.

Cada skill fica em uma pasta com um arquivo `SKILL.md`, no formato do padrão aberto de skills para agentes. O que faz o DIO Agent usar a skill é o registro dela no `AGENTS.md`.

## Como o agente usa as skills

O estudante não precisa "chamar" a skill. Basta conversar de forma natural. O agente identifica a necessidade e aplica a skill certa por trás dos panos.

Por exemplo, se o estudante diz "não sei por onde começar", o agente usa a skill de plano de estudos.

A lista oficial de skills, com quando usar cada uma, fica na seção **Skills** do [`AGENTS.md`](../AGENTS.md).

## Como criar uma nova skill

1. Crie uma pasta dentro de `skills/` com um nome curto em inglês (ex.: `study-plan`).
2. Adicione um arquivo `SKILL.md` com o cabeçalho (`name`, igual ao nome da pasta, e `description`, que diz quando usar a skill) e o processo passo a passo. Use as skills existentes como modelo.
3. Registre a skill em dois lugares: na tabela da seção **Skills** do `AGENTS.md`, para o agente saber quando usá-la, e na tabela de skills do `README.md`, para o estudante saber que ela existe.

Mantenha a skill curta e direta. Ela é lida pelo agente a cada uso, então cada linha a mais custa tokens.
# DIO Agent — Skill de Análise de Vulnerabilidades (vulnerability-analysis)

Esse repositório documenta a evolução que fiz no [DIO Agent](https://github.com/digitalinnovationone/dio-agent), transformando-o num mentor de cibersegurança especializado em análise de vulnerabilidades, como parte do Bootcamp **Cibersegurança do Zero à Prática** (DIO/Santander).

> Sobre a execução: não instalei o Hermes nesse momento, então **não tenho os prints da conversa real com o agente** rodando, que o desafio pede como evidência. O que esse repositório documenta é toda a parte de especialização em si — a skill, o conhecimento, os ajustes de persona — e o exemplo de vulnerabilidade/correção já testado isoladamente em Python, fora do agente. Deixei isso explícito porque entendo que evidência de execução real é o que mais pesa nesse tipo de entrega, e prefiro ser transparente sobre o que falta do que fingir que rodei algo que não rodei.

---

## Sumário

- [A especialização que eu dei ao agente, e por quê](#a-especialização-que-eu-dei-ao-agente-e-por-quê)
- [Arquivos criados ou alterados](#arquivos-criados-ou-alterados)
- [A vulnerabilidade de exemplo](#a-vulnerabilidade-de-exemplo)
- [Como rodar o agente (passo a passo)](#como-rodar-o-agente-passo-a-passo)
- [Melhoria escolhida](#melhoria-escolhida)
- [O que eu achei interessante nisso tudo](#o-que-eu-achei-interessante-nisso-tudo)
- [Referências](#referências)

---

## A especialização que eu dei ao agente, e por quê

Especializei o DIO Agent em **análise de vulnerabilidades de segurança** (skill `vulnerability-analysis`), com foco inicial em SQL Injection. Escolhi essa vulnerabilidade porque é simples de demonstrar de ponta a ponta — dá pra mostrar o código vulnerável, o ataque funcionando de verdade, a correção, e o ataque sendo bloqueado — mas desenhei a skill de forma mais ampla que só "achar SQL Injection": o roteiro que escrevi é genérico (entender contexto → identificar → explicar exploração → citar MITRE ATT&CK → classificar risco → corrigir → validar), pra poder servir de base pra outros tipos de vulnerabilidade no futuro.

O ponto que mais me importou ao escrever a skill foi o comportamento de **perguntar antes de agir**. Um agente que já sai sugerindo comando de correção sem saber se está falando de um servidor de laboratório ou de produção é um risco em si — então a skill deixa isso como regra, não como sugestão.

## Arquivos criados ou alterados

| Arquivo | O que é |
|---|---|
| [`skills/vulnerability-analysis/SKILL.md`](./skills/vulnerability-analysis/SKILL.md) | O roteiro que o agente segue: quando usar a skill, o que não fazer, o passo a passo da análise e o formato de saída |
| [`skills/vulnerability-analysis/README.md`](./skills/vulnerability-analysis/README.md) | Explicação da skill para humanos — o que ela faz e por quê |
| [`agent/knowledge/security-basics.md`](./agent/knowledge/security-basics.md) | Conhecimento de apoio: vulnerabilidade, ameaça, risco, tríade CID e boas práticas |
| [`trecho-persona.md`](./trecho-persona.md) | Trecho a colar em `agent/persona.md`, reforçando a postura de perguntar contexto antes de agir |
| [`trecho-agents-md.md`](./trecho-agents-md.md) | Linha a colar na tabela de skills do `AGENTS.md`, para o agente saber quando usar essa skill |
| [`exemplo-app/app.py`](./exemplo-app/app.py) | Login vulnerável a SQL Injection, usado para testar a skill |
| [`exemplo-app/app_corrigido.py`](./exemplo-app/app_corrigido.py) | Mesmo login, corrigido com consulta parametrizada |

> Nota: `trecho-persona.md` e `trecho-agents-md.md` estão como arquivos separados porque não tenho o `agent/persona.md` e o `AGENTS.md` originais do repositório base neste momento — no fluxo completo, esse conteúdo deveria ser colado dentro desses dois arquivos existentes, e não ficar em arquivos à parte.

## A vulnerabilidade de exemplo

O `app.py` tem um login que concatena a entrada do usuário direto na query SQL:

```python
query = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
cursor.execute(query)
```

Isso permite que o campo de usuário seja usado pra manipular a consulta. Testei localmente com o payload `admin' --` (o `--` comenta o resto da query em SQL), e o login passou sem saber a senha de verdade:

```
$ python3 app.py
Login normal: True
Login com injection: True        <- login indevido funcionou
```

**Técnica MITRE ATT&CK correspondente:** [T1190 — Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/), já que a falha está numa aplicação exposta sendo explorada via entrada manipulada.

A correção troca a concatenação por consulta parametrizada:

```python
query = "SELECT * FROM usuarios WHERE usuario = ? AND senha = ?"
cursor.execute(query, (usuario, senha))
```

E o mesmo payload passa a falhar corretamente:

```
$ python3 app_corrigido.py
Login normal: True
Login com injection (bloqueado): False
```

## Como rodar o agente (passo a passo)

1. Clonar o [repositório base do DIO Agent](https://github.com/digitalinnovationone/dio-agent).
2. Instalar o Hermes, seguindo a documentação indicada no README do repositório base.
3. Copiar os arquivos deste repositório (`skills/vulnerability-analysis/`, `agent/knowledge/security-basics.md`, e colar os trechos de `trecho-persona.md` e `trecho-agents-md.md` nos arquivos correspondentes) para dentro do projeto clonado.
4. Abrir um terminal **na pasta do projeto** (passo fácil de esquecer — fora dessa pasta o Hermes não encontra os arquivos) e rodar o Hermes.
5. Pedir ao agente, como especialista em AppSec, pra analisar o `exemplo-app/app.py`.
6. Aplicar a correção (`app_corrigido.py`) e pedir uma nova varredura, pra confirmar que a falha foi mitigada.
7. Descrever um cenário de infraestrutura (ex.: "tenho um servidor Ubuntu de laboratório exposto na internet") e confirmar que o agente pergunta o contexto antes de sugerir qualquer comando.

## Melhoria escolhida

Entre as sugestões do desafio, a que mais fez sentido pra mim foi deixar a análise sempre no mesmo formato de saída (impacto, probabilidade, severidade), porque isso é o que permitiria comparar vulnerabilidades diferentes entre si de forma objetiva — é basicamente o que qualquer ferramenta de gestão de vulnerabilidade real faz. Por isso o `SKILL.md` já inclui um formato de saída padronizado como parte do roteiro.

## O que eu achei interessante nisso tudo

A parte que mais me chamou atenção foi a ideia de "especializar" uma IA pra fazer análise de segurança só com arquivos Markdown, sem precisar treinar modelo nenhum. Eu imaginava que ensinar uma IA a identificar vulnerabilidade exigiria algo bem mais técnico, tipo treinar em cima de milhares de exemplos de código. Ver que dá pra fazer isso descrevendo o conhecimento em texto estruturado — quase como documentar o raciocínio de um analista humano — muda a forma como eu penso em usar IA pra tarefa técnica: não é só sobre ter um modelo gigante, é sobre dar o contexto certo pra ele agir como um especialista naquele assunto específico.

## Referências

- [Repositório base — DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- Bootcamp *Cibersegurança do Zero à Prática* — DIO/Santander, módulo "GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades"
- [MITRE ATT&CK — T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)
- [OWASP – SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

---

Projeto feito por **Lucas Lima**, durante o Bootcamp DIO/Santander — Cibersegurança do Zero à Prática.
