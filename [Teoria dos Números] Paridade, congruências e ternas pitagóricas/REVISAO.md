# Revisão pré-publicação — Nota de aula, versão 4

Data da revisão: 6 de dezembro de 2026.

## Resultado

O documento mantém 14 páginas, fonte Latin Modern, formato A4 e compilação por `pdflatex` (duas passagens). A revisão não alterou demonstrações, fórmulas, exercícios, diagramas nem a bibliografia histórica, exceto pela atualização da referência institucional [10].

## Alterações aplicadas

1. **Observação 1.2** — Explicitou-se que o problema inicial não aparece entre as 30 questões publicadas no gabarito com soluções do ENA 2026. A origem do problema permanece atribuída ao vídeo de divulgação matemática e não a uma seleção institucional.
2. **Referência [10]** — Substituição de endereço secundário pelo PDF hospedado no portal oficial PROFMAT/SBM: https://profmat-sbm.org.br/wp-content/uploads/sites/4/sites/4/2025/11/ENA-2026-Gabarito-com-Solucoes.pdf . Data de acesso: 06/12/2026.
3. **Hiperlinks** — Links externos (URLs, ORCID, e-mail, DOI) permanecem azuis. Links internos do sumário, referências cruzadas e citações estão pretos.
4. **Navegação** — Acrescentada âncora explícita para o item 'Referências bibliográficas' do sumário.

## Conferência de conteúdo

- Conferida a dedução racional da circunferência no Teorema 7.2, inclusive o caso em que os parâmetros reduzidos são ímpares. Nenhuma dependência lógica do Teorema 1.1 foi encontrada nessa demonstração.
- Enumeração independente: 319 ternas primitivas não ordenadas com hipotenusa até 2000; 638 se as duas ordenações dos catetos forem contadas. Correspondência integral com os parâmetros da fórmula de Euclides.
- Validadas as construções do Exercício 9.8 para todos os inteiros de 3 a 299.
- Páginas 1 e 2 preservam o glossário e o sumário, respectivamente; as referências e o apêndice iniciam na página 13.

## Compilação

No diretório com o arquivo-fonte, executar:

```bash
pdflatex -interaction=nonstopmode -halt-on-error nota_ternas_pitagoricas_v4_revisada.tex
pdflatex -interaction=nonstopmode -halt-on-error nota_ternas_pitagoricas_v4_revisada.tex
```

Revisão do PDF: 14 páginas, sem avisos de referência indefinida ou texto ultrapassando margens.