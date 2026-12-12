# Como contribuir

Padrão de contribuição dos repositórios da Maria Cacau. O GitHub mostra este guia em todo repositório da organização que não tem um `CONTRIBUTING.md` próprio; um repositório que tem o seu aponta para cá no que é comum.

## Pull requests em pilha

Quando os testes novos de uma demanda (testes unitários, stories e referências de snapshot) tomam boa parte do diff, a entrega vira dois PRs em pilha, para a mudança real ser revisada sozinha.

| PR | Branch | Base | Conteúdo |
|---|---|---|---|
| A, a demanda | `feature/<nome>` (ou `fix/`, `refactor/`) | A base normal: `develop`, `epic/<nome>` ou `main` | O código e só os testes existentes que precisaram mudar |
| B, os testes | `feature/<nome>-tests`, criada a partir de `feature/<nome>` | `feature/<nome>` | Testes unitários novos, stories e referências de snapshot |

- Os dois usam o mesmo card (KTK). O corpo do B cita o A.
- **Ordem de merge:** os dois aprovados, o B entra no A (merge commit) e depois o A entra na base, com as regras normais. A base nunca recebe código sem os testes.
- **Snapshots aceitos no A:** quando o A aceita referências alteradas (commit do bot), a branch do A é mergeada no B antes do merge do B; senão o check de snapshot do B fica vermelho.
- **Draft não evita CI:** os workflows rodam em todo `pull_request`, draft ou não.
- Mudança pequena continua num PR só.
