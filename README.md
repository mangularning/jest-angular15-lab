# Jest Angular 15 Lab

**EN (short):** A focused lab for **Jest** unit tests in **Angular 15.2 (NgModule)**—services, components, and forms with clean, stable patterns.

Laboratório focado em **testes unitários com Jest** no contexto de **Angular 15.2 (NgModule)**, com padrões que evitam testes frágeis e aumentam previsibilidade.

## Objetivo
Criar uma base sólida de testes que geram valor real:
- funções puras (TypeScript)
- services com HTTP (contratos e cenários)
- components (Inputs/Outputs + DOM)
- forms (Reactive Forms + validators)

## Escopo de testes
- Funções puras: asserts diretos e rápidos
- Services: `HttpTestingController` (success/error)
- Components: `TestBed` + validações no DOM
- Forms: validators padrão e custom (regras de negócio)

## Padrões (definição)
- AAA: **Arrange → Act → Assert**
- Nomes descritivos: `should ...`
- Validar comportamento, não implementação
- Evitar dependência de timing (reduzir flakiness)

## Como rodar
```bash
npm install
npm test
# ou, se estiver integrado ao Angular workspace:
ng test
