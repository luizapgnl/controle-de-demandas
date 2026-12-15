# 📋 Controle de Demandas

Projeto de estudo para registrar e acompanhar as demandas de uma equipe. Todos os dados são fictícios.

## O problema

Quando os pedidos de uma equipe ficam espalhados em mensagens e planilhas soltas, é difícil saber quem é o responsável, qual é o prazo e o que está atrasado.

## Quem usa

- **Solicitante:** faz o pedido.
- **Responsável:** executa e atualiza o status.
- **Coordenação:** acompanha os indicadores.

## Requisitos

- Cadastrar, consultar, editar e excluir demandas
- Registrar título, solicitante, responsável, prazo, prioridade, status e data de conclusão
- Buscar demandas pelo título
- Ordenar por prazo
- Destacar em vermelho as demandas atrasadas
- Acompanhar indicadores em um painel

## Fluxo

```mermaid
flowchart TD
    A[Solicitante faz o pedido] --> B[Demanda cadastrada como Nova]
    B --> C[Responsável inicia: Em andamento]
    C --> D{Terminou?}
    D -- Não --> E{Passou do prazo?}
    E -- Sim --> F[Aparece em vermelho]
    E -- Não --> C
    F --> C
    D -- Sim --> G[Concluída, com data de conclusão]
    G --> H[Painel atualizado]
```

## Ferramentas

- **Microsoft Lists:** base de dados
- **Power Apps:** aplicativo
- **Excel:** painel de indicadores

## Telas

![Lista e detalhes das demandas](imagens/app-lista.png.png)
![Cadastro de uma demanda](imagens/app-cadastro.png.png)
![Painel de indicadores](imagens/painel.png.png)

## Limitações e próximos passos

- O painel no Excel não se atualiza sozinho com a lista. Próximo passo: ligar o painel à base de dados.
- A data de conclusão é preenchida à mão. Próximo passo: preencher automaticamente.
- Ainda não há data de abertura, então não dá para medir o tempo de entrega.

| [Controle de Demandas](https://github.com/luizapgnl/controle-de-demandas) | App e painel para acompanhar prazos e status de demandas | Power Apps, Microsoft Lists, Excel |
