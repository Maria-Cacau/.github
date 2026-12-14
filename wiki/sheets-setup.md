# Conectar a planilha

Aqui você diz ao app qual planilha do Google ele vai usar.

> [!CAUTION]
> Antes, [configure o certificado](credentials-setup.md).

- [Quando fazer](#quando-fazer)
- [Como fazer](#como-fazer)
- [Usar outra planilha](#usar-outra-planilha)
- [O que a planilha precisa ter](#o-que-a-planilha-precisa-ter)

<br/>

## Quando fazer

Quando o rodapé mostrar **Nenhuma planilha selecionada**.

<p align="center">
    <img width=80% alt="Rodapé com o aviso de nenhuma planilha selecionada" src="images/sheet-1-status.png"/>
</p>

<br/>

## Como fazer

### 1. Copie o link da planilha

Abra a planilha no navegador e copie o endereço completo.

<p align="center">
    <img width=80% alt="Endereço da planilha no navegador" src="images/sheet-2-link.png"/>
</p>

### 2. Menu > Configurações

<p align="center">
    <img width=80% alt="Menu com Configurações em destaque" src="images/sheet-3-settings.png"/>
</p>

### 3. Planilhas > Conectar planilha

<p align="center">
    <img width=80% alt="Botão Conectar planilha" src="images/sheet-4-connect.png"/>
</p>

### 4. Link + nome > Salvar

Cole o link e dê um nome que você reconheça.

<p align="center">
    <img width=80% alt="Campos de link e nome preenchidos" src="images/sheet-5-form.png"/>
</p>

### 5. Pronto

A planilha aparece na lista com a marca **Em uso**, e o nome dela fica no rodapé.

<p align="center">
    <img width=80% alt="Planilha conectada e em uso" src="images/sheet-6-done.png"/>
</p>

> [!TIP]
> Na próxima vez que abrir, o app volta com a última planilha que estava em uso.

<br/>

## Usar outra planilha

Dá para conectar mais de uma. Clique em **Usar** na que você quer.

<p align="center">
    <img width=80% alt="Botão Usar" src="images/sheet-7-use.png"/>
</p>

**Renomear** e **Remover** mudam só o app. A planilha no Google continua igual.

<br/>

## O que a planilha precisa ter

### Compartilhamento com a conta do certificado

É o e-mail que aparece em **Configurações**. No Google, compartilhe a planilha com ele.

<p align="center">
    <img width=80% alt="Conta do certificado" src="images/sheet-8-account.png"/>
</p>

| Para | Permissão |
|---|---|
| Consultar Produtos e Entregas | **Leitor** |
| Enviar vendas para a Meta | **Editor** |

### Aba e colunas

- A aba **Cadastro**, com os títulos na primeira linha
- A coluna **Data**, com a data de entrega
- Para a Meta: **Pedido**, **Meta Status** e **Meta Dt Envio**

> [!CAUTION]
> Não renomeie a aba nem os títulos das colunas. Em alguns casos o app não avisa: a informação só aparece vazia.

----
## Não funcionou?
Veja [problemas com a planilha](errors.md#planilha).
