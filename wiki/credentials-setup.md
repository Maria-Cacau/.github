# Configurar o certificado

O certificado é o arquivo que autoriza o app a acessar a planilha. Ele termina em `.json` e quem administra a planilha entrega para você.

> [!IMPORTANT]
> Trate esse arquivo como uma senha: não mande em grupo nem deixe em pasta compartilhada.

Só é preciso fazer isso uma vez por computador.

## Como saber se falta

O rodapé mostra **Credenciais não configuradas**, e a tela **Configurações** mostra **Nenhum certificado configurado**.

<p align="center">
    <img width=80% alt="Configurações sem certificado" src="images/certificate-empty.png"/>
</p>

## Como fazer

1. No menu da esquerda, abra **Configurações**.
2. Em **Segurança**, clique em **Selecionar certificado**.
3. Escolha o arquivo `.json`.

Deu certo quando o **Status** muda para **Configurado** e aparece uma **Conta**.

> [!TIP]
> Essa **Conta** é um e-mail. A planilha precisa estar compartilhada com ele. Veja [o que a planilha precisa ter](sheets-setup.md#o-que-a-planilha-precisa-ter).

## Trocar ou remover

- **Trocar:** clique em **Selecionar certificado** e escolha o arquivo novo.
- **Remover:** clique em **Limpar certificado** e confirme. O acesso à Meta também é removido.

> [!WARNING]
> O acesso à Meta vem dentro do mesmo arquivo. Se você escolher um certificado sem os dados da Meta, o envio de vendas para de funcionar.

## Não funcionou?

Veja [problemas com o certificado](errors.md#certificado).
