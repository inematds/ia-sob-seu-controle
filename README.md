# IA sob seu controle

[![Sua IA sob controle](guia/assets/banner.jpg)](https://inematds.github.io/ia-sob-seu-controle/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Este é um kit gratuito de decisão e verificação para quem usa IA no trabalho. Ele separa duas escolhas: quem pode acessar os dados e quais pedidos o modelo aceita responder. O kit traz um exercício com resposta conhecida, uma ficha preenchível e um conferidor local para registrar suas decisões. Para entender o assunto, basta ler; para executar o conferidor, você precisa de Python. Ele não instala nem configura modelos de IA.

Este repo entrega um kit de decisão e verificação. Ele ajuda você a avaliar privacidade, liberdade de resposta e qualidade separadamente. Não instala uma IA privada nem um modelo sem censura.

## Guia de uso

**https://inematds.github.io/ia-sob-seu-controle/guia/**

## Começar

Python 3.10+ e Git, sem dependências externas.

```bash
git clone https://github.com/inematds/ia-sob-seu-controle.git
cd ia-sob-seu-controle
python3 -m unittest discover -s tests -v
python3 scripts/conferir.py kit/exemplos/ficha.json
```

O exemplo começa incompleto e retorna `invalida` (código 2). Abra `kit/exemplos/ficha.json` no editor: preencha o modelo e os campos e marque as evidências somente após conferir. `revisar` (código 1) indica pendência; `ficha-conferida` (código 0) indica consistência declarada, não certificação. Os avisos continuam exigindo leitura. No Windows, `py` pode substituir `python3`.

## Quanto custa

O guia e o kit são gratuitos, e o conferidor não cobra por uso. Para o exercício, você usa a IA que escolher: no seu aparelho, sem cobrança por pergunta, ou num serviço, que pode exigir assinatura ou cobrar por uso. Servidor alugado é gasto à parte. Confira o preço no site oficial.

- **🧠 IA:** Responde ao exercício e revisa o resultado no aplicativo que você escolher. Em serviço por assinatura, gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O conferidor em Python lê sua ficha no computador e aponta erros e pendências. Não usa internet nem IA.

## O que vem no kit

Este kit serve para você decidir onde a IA roda, o que ela pode acessar e como conferir a resposta antes de usar dados reais do seu trabalho. Para isso, você recebe:

**As peças principais**

- **[Ficha de decisões](kit/exemplos/ficha.json)**: registra a tarefa, o tipo de dado, onde a IA roda, o modelo, os acessos, quem revisa e o que você já conferiu.
- **[Conferidor da ficha](scripts/conferir.py)**: lê a ficha no seu computador e mostra erros, pendências e avisos. Não testa a IA nem comprova privacidade.
- **[Exercício com resposta conhecida](kit/exemplos/relatorio-ficticio.md)**: traz receitas e despesas de uma empresa inventada, com as contas certas para comparar com a resposta da sua IA.
- **[Prompt de revisão](kit/prompts/revisor.md)**: pede que a IA refaça as contas, separe fato de opinião e termine com aprovado, corrigir ou inconclusivo.

**O que vem junto**

- **[Análise para ler antes de decidir](docs/ANALISE.md)**: explica por que menos recusas não é o mesmo que privacidade e o que muda entre IA local, servidor alugado e nuvem.
- **[Testes do conferidor](tests/test_conferir.py)**: confere, em nove casos, se o programa reage certo a fichas completas, incompletas ou com respostas inválidas.

## O processo, do início ao fim

1. Leia a [análise](docs/ANALISE.md) e escolha sua necessidade.
2. Preencha a [ficha](kit/exemplos/ficha.json) com a configuração que pretende usar.
3. Execute a tarefa com o [relatório fictício](kit/exemplos/relatorio-ficticio.md) no aplicativo de IA escolhido.
4. Entregue os dados e o resultado ao [revisor](kit/prompts/revisor.md), e confira com a referência.
5. Se precisa de offline, teste com a rede desligada depois de baixar o modelo.
6. Registre as evidências e execute o conferidor.

## Limites

O conferidor apenas lê JSON local e valida as decisões declaradas. Não inspeciona rede, modelo, hardware ou arquivos do usuário. Não mede qualidade da IA, não garante ausência de vazamento e não instala software. O código é independente do idioma do guia; os exemplos e mensagens do kit estão em português.


MIT para o código e textos autorais deste projeto. Marcas e materiais externos pertencem aos respectivos autores.
