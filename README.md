# Calculadora CLI com JavaScript

Projeto simples de calculadora no terminal para praticar JavaScript, módulos ES e entrada de dados com Node.js.

## Objetivo

Praticar conceitos fundamentais de programação com JavaScript:
- funções
- modularização
- condicionais
- entrada e saída no terminal

## Funcionalidades atuais

- Soma com operador `+`
- Subtração com operador `-`
- Leitura de dois números via terminal
- Exibição do resultado no console
- Mensagem para operação inválida

## Tecnologias

- JavaScript (Node.js)
- Módulos ES (`import`/`export`)
- `readline` nativo do Node.js

## Como executar

1. Abra a pasta do projeto no terminal.
2. Execute:

```bash
node index.js
```

3. Informe:
- primeiro número
- operação (`+` ou `-`)
- segundo número

## Estrutura do projeto

- `index.js`: fluxo principal da calculadora e interação com usuário
- `operacoesMatematicas.js`: funções matemáticas (`soma` e `subtracao`)
- `package.json`: configuração do projeto

## Aprendizados

- Separação de responsabilidades em arquivos diferentes
- Uso de funções reutilizáveis
- Conversão de entrada de texto para número com `Number()`
- Primeiros passos com Node.js no terminal

## Próximas melhorias

- Adicionar multiplicação e divisão
- Validar entradas numéricas
- Tratar divisão por zero
- Permitir vários cálculos sem reiniciar o programa
- Adicionar testes automatizados

## Autor

André
