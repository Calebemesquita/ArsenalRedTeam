---
tipo: cheatsheet
categoria: web
ferramenta_tecnologia:
tags:
  - cheatsheet
criado:
  "{ date }":
atualizado:
  "{ date }":
status: rascunho
---

# Server Side Template Injection 

##  Contexto de Uso
> SSTI ocorre quando a entrada do usuário é avaliada como parte do template (código), e não apenas inserida como dado. O engine executa a expressão em vez de só exibi-la.

## Fluxo
1. **Detectar** — a entrada é avaliada, não só refletida?
2. **Identificar o engine** — sintaxe e comportamento.
3. **Ler a documentação / explorar o contexto** — o que está acessível e o que o engine permite.
4. **Avaliar o impacto** — RCE, leitura de arquivo, ou vazamento de dados do contexto.


## Exemplos de Payloads de fingerprinting por sintaxe

|              |                                       |
| ------------ | ------------------------------------- |
| Probe        | Família de engines                    |
| `{{7*7}}`    | Jinja2, Twig, Nunjucks                |
| `${7*7}`     | FreeMarker, Velocity, Mako, Spring EL |
| `<%= 7*7 %>` | ERB, EJS                              |
| `#{7*7}`     | Pug, Slim                             |
| `{{=7*7}}`   | variantes de Smarty                   |

Você vai pegar pesquisar como diferencias as familias ou pela stack do site

## O que observar no contexto do template

- Que objetos/variáveis a aplicação passou para o contexto de renderização (config, request, objetos de usuário, settings)?
- O engine permite introspecção de objetos (comum em engines baseados em linguagens orientadas a objeto)?
- Existe sandbox? Qual o histórico de bypass documentado dele?
- Há funções globais ou builtins acessíveis a partir do contexto?

## Engines

[[SSTI - Freemake]]
[[SSRI - Jinja]]
[[SSTI - ]]