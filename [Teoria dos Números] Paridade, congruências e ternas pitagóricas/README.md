# Paridade, congruências e ternas pitagóricas

**Nota de aula — Osvaldo L. Santos-Pereira, PhD**  
Versão 4 revisada, 6 de dezembro de 2026. 14 páginas.  
Área: Teoria dos Números e Aritmética.

A nota parte do problema de demonstrar que a soma dos quadrados de dois inteiros ímpares não pode ser um quadrado perfeito. Desenvolve congruências, restos de quadrados, propriedades de ternas pitagóricas, parametrização de Euclides e a construção racional da circunferência unitária pelo método das cordas. Inclui figuras, glossário, bibliografia e dez exercícios com dicas e soluções em apêndice.

## Arquivos

- [Nota de aula em PDF](nota_ternas_pitagoricas_v4_revisada.pdf) — compilação automática a partir do LaTeX, após publicação.
- [Código-fonte LaTeX](nota_ternas_pitagoricas_v4_revisada.tex) — arquivo autocontido, compilável com pdfLaTeX.
- [Relatório da revisão matemática e editorial](REVISAO.md).

## Apresentação e narração

A apresentação didática para o ensino médio contém 14 slides em PowerPoint editável, com revelação progressiva das demonstrações nos slides 6, 11, 12 e 13. O roteiro em português brasileiro foi preparado para gravação de voz no ElevenLabs, com expressões matemáticas redigidas por extenso.

- [PowerPoint completo — 14 slides editáveis](Apresentacao_Ternas_Pitagoricas_14_Slides_Editavel_v6.pptx)
- [Roteiro de narração completo](roteiro_elevenlabs/roteiro_completo.txt)
- [Roteiros individuais (14 arquivos)](roteiro_elevenlabs/)
- [Pacote ZIP de roteiros para ElevenLabs](Roteiro_ElevenLabs_Ternas_Pitagoricas_14_Slides.zip)

Os 14 arquivos `slide_01.txt` a `slide_14.txt` contêm apenas a locução correspondente à lâmina, para importação individual. O roteiro não contém áudios sintetizados.

## Compilação local

```bash
pdflatex -interaction=nonstopmode -halt-on-error nota_ternas_pitagoricas_v4_revisada.tex
pdflatex -interaction=nonstopmode -halt-on-error nota_ternas_pitagoricas_v4_revisada.tex
```

A compilação usa a fonte Latin Modern e não exige bibliografia ou ilustrações externas. Um fluxo do GitHub Actions mantém o PDF compilado correspondente ao fonte publicado.

## Procedência

O problema foi motivado por um [vídeo do perfil Igor Math no TikTok](https://www.tiktok.com/@igormathbr/video/7696662886713773333). Sua atribuição a uma questão oficial do ENA 2026 não foi confirmada; essa distinção está registrada na nota.

## Autor

Osvaldo L. Santos-Pereira — [ORCID](https://orcid.org/0000-0003-2231-517X) · [E-mail](mailto:olsp@if.ufrj.br).
