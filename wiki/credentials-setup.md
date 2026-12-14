# Configurar o certificado

O certificado é o arquivo que autoriza o app a acessar a planilha. Só precisa ser feito **uma vez por computador**.

> [!IMPORTANT]
> Peça o arquivo a quem administra a planilha. Trate como uma senha: não mande em grupo nem deixe em pasta compartilhada.

- [Quando fazer](#quando-fazer)
- [Como fazer](#como-fazer)
- [Trocar ou remover](#trocar-ou-remover)

<br/>

## Quando fazer

Quando o rodapé mostrar **Credenciais não configuradas**.

<p align="center">
    <img width=80% alt="Rodapé com o aviso de credenciais não configuradas" src="images/certificate-1-status.png"/>
</p>

<br/>

## Como fazer

### 1. Menu > Configurações

<p align="center">
    <img width=80% alt="Menu com Configurações em destaque" src="images/certificate-2-settings.png"/>
</p>

### 2. Segurança > Selecionar certificado

<p align="center">
    <img width=80% alt="Botão Selecionar certificado" src="images/certificate-3-select.png"/>
</p>

### 3. Escolha o arquivo e clique em Abrir

É o arquivo que termina em `.json`.

<p align="center">
    <img width=60% alt="Janela de escolha do arquivo" src="images/certificate-4-file.png"/>
</p>

### 4. Pronto

O **Status** muda para **Configurado**, e o aviso some do rodapé.

<p align="center">
    <img width=80% alt="Certificado configurado" src="images/certificate-5-done.png"/>
</p>

Agora [conecte a planilha](sheets-setup.md).

<br/>

## Trocar ou remover

**Selecionar certificado** troca pelo arquivo novo. **Limpar certificado** remove o atual.

<p align="center">
    <img width=80% alt="Botões para trocar e remover o certificado" src="images/certificate-6-change.png"/>
</p>

> [!WARNING]
> O acesso à Meta vem no mesmo arquivo. Se o certificado novo não tiver os dados da Meta, o envio de vendas para de funcionar.

----
## Não funcionou?
Veja [problemas com o certificado](errors.md#certificado).
