# Meta

Avisa a Meta (Facebook e Instagram) de que uma venda aconteceu. Com isso, ela consegue ligar a venda aos anúncios.

O envio é de um pedido por vez, e você confere tudo antes.

## Antes do primeiro envio

- [ ] O certificado tem os dados da Meta. Se não souber, pergunte a quem entregou o arquivo
- [ ] A planilha está compartilhada como **Editor** com a conta do certificado
- [ ] A planilha tem as colunas **Pedido**, **Meta Status** e **Meta Dt Envio**

Veja [o que a planilha precisa ter](sheets-setup.md#o-que-a-planilha-precisa-ter).

## Como enviar

### 1. Menu > Meta

<p align="center">
    <img width=80% alt="Menu com Meta em destaque" src="images/meta-1-menu.png"/>
</p>

### 2. Número do pedido > Buscar

<p align="center">
    <img width=80% alt="Número do pedido e botão Buscar" src="images/meta-2-search.png"/>
</p>

### 3. Confira a situação e os dados

A faixa colorida diz se dá para enviar. Veja [o que cada situação quer dizer](#o-que-a-situação-quer-dizer).

<p align="center">
    <img width=80% alt="Situação do pedido" src="images/meta-3-check.png"/>
</p>

### 4. Enviar para a Meta

<p align="center">
    <img width=80% alt="Botão Enviar para a Meta" src="images/meta-4-send.png"/>
</p>

### 5. Pronto

A faixa mostra a data do envio, e o resultado fica anotado na planilha.

<p align="center">
    <img width=80% alt="Pedido enviado" src="images/meta-5-sent.png"/>
</p>

<br/>

## O que a situação quer dizer

| Na tela | O que significa |
|---|---|
| **Pronto para enviar** | Está tudo certo |
| **Pode ser enviado, com dados incompletos** | Pode enviar, mas a Meta terá menos chance de reconhecer o cliente |
| **Já enviado para a Meta** | Não precisa fazer nada |
| **Fora do prazo da Meta** | Passaram mais de 7 dias do 1º pagamento. Não dá mais para enviar |
| **Sem telefone e sem e-mail** | Preencha pelo menos um dos dois na planilha |
| **Sem data do 1º pagamento** | Preencha a data na planilha |
| **A Meta recusou este pedido** | Veja [como tentar de novo](#a-meta-recusou-e-agora) |
| **Marcado para não enviar** | Alguém escreveu "Ignorado" na planilha |

Pedido com valor total zerado também não é enviado.

## O que aparece na coluna Meta Status

| Valor | Quem escreve | O que significa |
|---|---|---|
| **Enviado** | O app | A Meta recebeu a venda |
| **Negado** | O app | A Meta recusou a venda |
| **Teste** | O app | Foi um envio de teste e não conta como venda |
| **Ignorado** | Você | Impede que esse pedido seja enviado |

## A Meta recusou, e agora?

1. Corrija os dados do pedido na planilha.
2. Apague o que está em **Meta Status** nesse pedido.
3. Busque o pedido de novo no app e envie.

> [!WARNING]
> Confira a data do 1º pagamento antes de enviar: o app não barra uma data no futuro.

Apareceu outra mensagem? Veja [problemas com a Meta](errors.md#meta).
