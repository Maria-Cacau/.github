# Produtos

Mostra quanto de cada produto precisa sair em um período.

> [!NOTE]
> Antes de usar, [configure o certificado](credentials-setup.md) e [conecte a planilha](sheets-setup.md).

## Como consultar

1. No menu da esquerda, abra **Produtos**.
2. Escolha a **Data inicial** e a **Data final**. A semana atual já vem preenchida.
3. Clique em **Consultar**.

Cada consulta lê a planilha de novo, então o resultado é sempre o atual.

## O que aparece

No topo ficam os totais: **Pedidos**, **Itens a expedir** e **SKUs únicos**, que são os produtos diferentes. Abaixo, três abas:

### Resumo do Período

A soma de cada produto no período inteiro, com um gráfico.

<p align="center">
    <img width=80% alt="Resumo do período" src="images/products-period.png"/>
</p>

### Por Dia

Os produtos separados pela data de entrega.

<p align="center">
    <img width=80% alt="Produtos por dia" src="images/products-day.png"/>
</p>

### Por Pedido

Os produtos de cada pedido, com o tipo de entrega e o contato.

<p align="center">
    <img width=80% alt="Produtos por pedido" src="images/products-order.png"/>
</p>

## Copiar, salvar e limpar

- **Copiar** leva o resumo em texto, para colar onde quiser.
- **Salvar** guarda o mesmo texto num arquivo `.txt`.
- **Limpar** apaga o resultado da tela.

## Um pedido não apareceu?

- A data de entrega dele está dentro do período?
- A planilha **Em uso** é a certa? Veja no rodapé.
- A coluna **Data** está preenchida nesse pedido?

Apareceu uma mensagem? Veja [mensagens de erro](errors.md).
