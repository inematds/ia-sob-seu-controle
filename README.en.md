# AI under your control

[![Your AI under your control](guia/assets/banner-en.jpg)](https://inematds.github.io/ia-sob-seu-controle/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This is a free decision and verification kit for people who use AI at work. It separates two choices: who can access the data and which requests the model agrees to answer. The kit includes an exercise with a known answer, a fillable form, and a local checker for recording your decisions. You only need to read to understand the subject; to run the checker, you need Python. It does not install or configure AI models.

This repo provides a decision and verification kit. It helps you assess privacy, freedom of response, and quality separately. It does not install a private AI or an uncensored model.

## User guide

**https://inematds.github.io/ia-sob-seu-controle/guia/en/**

## Getting started

Python 3.10+ and Git, with no external dependencies.

```bash
git clone https://github.com/inematds/ia-sob-seu-controle.git
cd ia-sob-seu-controle
python3 -m unittest discover -s tests -v
python3 scripts/conferir.py kit/exemplos/ficha.json
```

The example starts incomplete and returns `invalida` (code 2). Open `kit/exemplos/ficha.json` in an editor: fill in the model and fields, and mark evidence only after checking it. `revisar` (code 1) indicates something is pending; `ficha-conferida` (code 0) indicates declared consistency, not certification. The warnings still need to be read. On Windows, `py` can replace `python3`.

## How much it costs

The guide and the kit are free, and the checker does not charge for use. For the exercise, you use the AI you choose: on your device, with no charge per question, or on a service, which may require a subscription or charge for use. A rented server is a separate expense. Check the price on the official website.

- **🧠 AI:** Answers the exercise and reviews the result in the app you choose. On a subscription service, it uses up your plan's limit.
- **⚙️ Software, no AI:** The Python checker reads your form on your computer and flags errors and pending items. It does not use the internet or AI.

## What’s in the kit

This kit helps you decide where the AI runs, what it can access, and how to check its answer before you use real data from your work. Here’s what you get:

**The main pieces**

- **[Decision form](kit/exemplos/ficha.json)**: records the task, the type of data, where the AI runs, the model, the access it has, who reviews it, and what you have already checked.
- **[Form checker](scripts/conferir.py)**: reads the form on your computer and shows errors, open items, and warnings. It does not test the AI or prove privacy.
- **[Exercise with a known answer](kit/exemplos/relatorio-ficticio.md)**: provides the income and expenses of a made-up company, with the correct calculations to compare against your AI's answer.
- **[Review prompt](kit/prompts/revisor.md)**: asks the AI to redo the calculations, separate fact from opinion, and end with approved, needs correction, or inconclusive.

**What else is included**

- **[Analysis to read before you decide (in Portuguese)](docs/ANALISE.md)**: explains why fewer refusals is not the same as privacy and what changes between local AI, a rented server, and the cloud.
- **[Checker tests](tests/test_conferir.py)**: checks, across nine cases, whether the program responds correctly to forms that are complete, incomplete, or filled in with invalid answers.

## The process from start to finish

1. Read the [analysis](../../docs/ANALISE.md) and choose what you need.
2. Fill in the [form](../../kit/exemplos/ficha.json) with the configuration you plan to use.
3. Run the task with the [fictional report](../../kit/exemplos/relatorio-ficticio.md) in your chosen AI app.
4. Give the data and result to the [reviewer](../../kit/prompts/revisor.md), then check against the reference.
5. If you need offline use, test with the network disconnected after downloading the model.
6. Record the evidence and run the checker.

## Limitations

The checker reads local JSON only and validates the decisions you declare. It does not inspect the network, model, hardware, or user files. It does not measure AI quality, guarantee there are no leaks, or install software. The code is independent of the guide language; the kit examples and messages are in Portuguese.


MIT license for the code and original texts in this project. Trademarks and external materials belong to their respective authors.
