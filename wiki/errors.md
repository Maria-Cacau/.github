# Mensagens de erro

Procure pela mensagem ou pelo código que apareceu. Não achou, ou não resolveu? [Reporte o problema](troubleshooting.md).

## Certificado

| Mensagem | Código | O que fazer |
|---|---|---|
| Dados inválidos. Confirme se o arquivo está correto e tente novamente. | AUTH002, AUTH003 | Escolha o arquivo `.json` certo. Se for o certo, peça outro a quem entregou |
| Sessão expirada. Reconecte as credenciais. | DS08 | [Selecione o certificado](credentials-setup.md) de novo. Se voltar a aparecer, peça um novo |
| Planilha e certificado não configurados. | DS18 | Faça a [primeira configuração](Home.md#primeira-vez-no-computador) |

## Planilha

| Mensagem | Código | O que fazer |
|---|---|---|
| Link inválido. | — | Copie o endereço completo da planilha, direto do navegador |
| Planilha não encontrada. | DS10 | Confira se a planilha ainda existe e conecte de novo |
| Sem permissão para acessar a planilha. | DS11 | [Compartilhe a planilha](sheets-setup.md#o-que-a-planilha-precisa-ter) com a conta do certificado |
| Estrutura da planilha incompatível. | DS16 | Alguém mudou a planilha. Desfaça a mudança ou avise quem administra |
| A planilha não tem a coluna esperada. | DS19 | Confira os títulos das colunas na aba **Cadastro** |
| Qualquer mensagem com este código | SERVER_ERROR | Confira se a aba **Cadastro** existe com esse nome. Se existir, reporte o problema |

## Consulta e internet

| Mensagem | Código | O que fazer |
|---|---|---|
| Sem conexão com a internet. | DS06 | Confira a internet e tente de novo |
| A conexão demorou demais. | DS07 | Tente de novo |
| Período inválido: a data final é anterior à inicial. | DS13 | Corrija as datas |
| Limite de requisições atingido. | DS14 | Espere alguns minutos e tente de novo |
| Resposta inesperada da API. | DS15 | Tente de novo em alguns minutos |

## Meta

Nesta tela o código nem sempre aparece, então procure pela mensagem.

| Mensagem | Código | O que fazer |
|---|---|---|
| Pedido não encontrado na planilha. | DS22 | Confira o número do pedido e a planilha em uso |
| Pedido marcado para não enviar. | CV01 | Alguém escreveu "Ignorado" em **Meta Status**. Para enviar, apague |
| Pedido sem telefone e sem e-mail. | CV02 | Preencha pelo menos um dos dois na planilha |
| Pedido sem data de 1º pagamento válida. | CV03 | Corrija a data na planilha |
| Fora do prazo da Meta. | CV04 | Passaram mais de 7 dias do pagamento. Não dá mais para enviar |
| Valor total zerado. | CV05 | Confira o valor do pedido na planilha |
| Credenciais da Meta não configuradas. | MT01 | Peça um certificado com os dados da Meta |
| Não foi possível falar com a Meta. | MT02 | Espere um pouco e tente de novo |
| Credenciais da Meta inválidas ou expiradas. | MT03 | Peça um certificado novo |
| A Meta recusou o envio deste pedido. | MT04 | Veja [como tentar de novo](feature-meta.md#a-meta-recusou-e-agora) |
| Erro ao gravar o status na planilha. | DS20 | A Meta **já recebeu** a venda, só a anotação falhou. Não envie de novo: [avise](troubleshooting.md) |

## Atualização

| Mensagem | O que fazer |
|---|---|
| Não foi possível baixar a atualização | Confira a internet e clique em **Tentar de novo** |
| O arquivo baixado não passou na verificação | Clique em **Tentar de novo**. O app não instala um arquivo com problema |
| Não foi possível instalar a atualização | Clique em **Tentar de novo**. Se continuar, [instale à mão](updates.md#instalar) |

## Outros

| Mensagem | Código | O que fazer |
|---|---|---|
| Um erro inesperado aconteceu. | E001 | Feche e abra o app. Se continuar, [reporte o problema](troubleshooting.md) |
| Erro ao buscar os dados. | Começa com HTTP | Tente de novo. Se continuar, [reporte o problema](troubleshooting.md) |
