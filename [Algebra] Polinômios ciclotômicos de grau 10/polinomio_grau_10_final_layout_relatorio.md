# Revisão final — ajuste de posicionamento

## Alterações (Etapa 1)

- Subseção 7.2, Tabela 2: `\begin{table}[H]` → `\begin{table}[!t]`.
- Subseção 7.2, última frase: “A figura da seção seguinte evidencia essa simetria.” → `A Figura~\ref{fig:argand} evidencia essa simetria.`
- Antes da Seção 8: `\FloatBarrier` removido.
- Seção 8, Figura 2: `\begin{figure}[htbp]` → `\begin{figure}[!t]`. O original já empregava `[htbp]`, não `[H]`.
- Antes da Subseção 8.1: `\FloatBarrier` removido.

As demais barreiras, inclusive a anterior à bibliografia, permanecem intactas. A Etapa 2 não foi utilizada. Nenhum corte, acréscimo de conteúdo ou ajuste de espaçamento foi necessário.

## Espaço inferior residual

Estimativa obtida a partir da coordenada inferior do último bloco de texto do corpo da página e do limite inferior da área de texto (margem de 2,10 cm), dividindo a diferença por aproximadamente 13,55 pontos por linha. Valores negativos decorrentes das caixas de glifos são arredondados para zero. A última página está isenta.

| Página | Linhas aproximadas |
|---:|---:|
| 1 | 2,0 |
| 2 | 1,9 |
| 3 | 2,3 |
| 4 | 0,0 |
| 5 | 2,1 |
| 6 | 0,0 |
| 7 | 0,1 |
| 8 | 1,2 |
| 9 | 0,6 |
| 10 | 0,0 |
| 11 | Isenta |

## Verificação

- Total: 11 páginas, sem aumento.
- Tabela 2 e Figura 2: topo da página 8; ambas citadas na página 7. Tabela 1: página 5; Figura 1: página 2; Figura 3: página 11, citada na página 10.
- 49 equações numeradas, uma expressão matemática não numerada, duas tabelas, três figuras, sete referências bibliográficas e títulos das seções/subseções: conteúdo integralmente idêntico ao original por comparação textual dos ambientes LaTeX.
- Todas as 35 chaves distintas usadas em \ref e \eqref estão definidas no arquivo auxiliar. Nenhuma ocorrência de “??” no PDF.
- Duas passagens de pdfLaTeX; log final sem erros, avisos de referências e caixas overfull ou underfull.
- Todas as páginas renderizadas e inspecionadas; não há sobreposição de tabela, figura ou texto.

## Diferenças literais do código-fonte

```diff
--- original.tex
+++ polinomio_grau_10_final_layout.tex
@@ -471,7 +471,7 @@
 \end{equation}
 Essa fórmula permite calcular todas as ordens registradas na tabela.
 
-\begin{table}[H]
+\begin{table}[!t]
 \centering
 \caption{Oito raízes distintas de $P$, em ordem crescente de argumento. A ordem é dada por \eqref{eq:ordem-formula}; $k$ e o sinal referem-se a \eqref{eq:raizes-quartas}. As raízes comuns aos dois fatores são duplas.}
 \label{tab:raizes}
@@ -494,9 +494,8 @@
 \end{tabularx}
 \end{table}
 
-Por exemplo, para $j=4$, $2$ e $1$, os máximos divisores comuns com $12$ são $4$, $2$ e $1$, fornecendo ordens $3$, $6$ e $12$. Ordem e multiplicidade são distintas: a raiz de argumento $120^\circ$ tem ordem $3$, mas multiplicidade $2$. As linhas de $30^\circ$ e $330^\circ$ representam um par conjugado, assim como os outros três pares simétricos em relação ao eixo real. A figura da seção seguinte evidencia essa simetria.
-
-\FloatBarrier
+Por exemplo, para $j=4$, $2$ e $1$, os máximos divisores comuns com $12$ são $4$, $2$ e $1$, fornecendo ordens $3$, $6$ e $12$. Ordem e multiplicidade são distintas: a raiz de argumento $120^\circ$ tem ordem $3$, mas multiplicidade $2$. As linhas de $30^\circ$ e $330^\circ$ representam um par conjugado, assim como os outros três pares simétricos em relação ao eixo real. A Figura~\ref{fig:argand} evidencia essa simetria.
+
 \Needspace{5\baselineskip}
 \section{Interpretação geométrica e estrutura ciclotômica}\label{sec:geometria}
 
@@ -511,7 +510,7 @@
 
 O painel (a) da Figura~\ref{fig:argand} mostra os três polígonos; o painel (b) classifica os oito vértices que sobrevivem. Em ambos os painéis, os eixos representam as partes real e imaginária de $x$.
 
-\begin{figure}[htbp]
+\begin{figure}[!t]
 \centering
 \begin{subfigure}[t]{0.48\textwidth}
 \centering
@@ -557,7 +556,6 @@
 
 Os dois vértices com duplo contorno são comuns ao triângulo e ao dodecágono; os outros seis aparecem apenas uma vez. A próxima subseção associa cada classe de vértices a um fator polinomial.
 
-\FloatBarrier
 \Needspace{5\baselineskip}
 \subsection{Estrutura ciclotômica e ordem multiplicativa}\label{sec:ciclotomia}
 
```
