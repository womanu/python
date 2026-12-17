# Python — Sistema de cadastro e compra de produtos

Exercício integrador de **Python** feito em aula: um programa de terminal com menu para cadastrar e listar produtos e simular compras. Os arquivos são versões do mesmo exercício, de acordo com o ponto em que a aula estava.

## Arquivos

| Arquivo | O que tem |
| --- | --- |
| `exemplo.py` | versão mais completa: classe `Produto` (nome, preço e estoque), cadastro com validação, listagem, compra com controle de estoque, desconto para compras a partir de R$ 100 e relatório final (total de vendas, rendimento, média e maior compra) |
| `exercicio_enildo_28.py` | versão organizada em funções (`cadastrar_produtos`, `listar_produtos`, `comprar_produto`, `aplicar_desconto`), com comentários explicando cada trecho |
| `exercicio_28.py` | primeira versão, só com cadastro de produtos (em andamento) |

## Conceitos praticados

- Classes e objetos (`class Produto`, `__init__`)
- Funções com parâmetros e retorno
- Listas e dicionários
- Laço `while` com menu e `for` para percorrer listas
- `if / elif / else`
- Tratamento de erros com `try / except`
- Formatação de texto com *f-strings* (`:.2f`)

## Como executar

Pré-requisito: [Python 3](https://www.python.org/downloads/).

```powershell
python exemplo.py
```

Siga o menu digitando o número da opção.

---

Feito por [@womanu](https://github.com/womanu).
