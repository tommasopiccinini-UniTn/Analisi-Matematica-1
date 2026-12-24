# Serie · Formulario

[Appunti ed esercizi](README.md)

## Schema mentale per l’esame

| Consegna | Cosa riconoscere | Criterio | Formula | Quando puoi concludere |
| --- | --- | --- | --- | --- |
| **Calcolare la somma** | Forma $Cq^n$ | [Geometrica](README.md#2-serie-geometriche) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ | $\lvert q\rvert<1$ → converge.<br> $\lvert q\rvert\ge 1$ e $a_m\ne 0$ → non converge. |
| **Calcolare la somma** | Fratti semplici, differenze | [Telescopica](README.md#3-serie-telescopiche) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\lim_{n\to+\infty}(a_m-a_{n+1})$ | Limite finito → converge a quel valore.<br> Limite infinito o inesistente → non converge. |
| **Studiare il carattere** | $1/n^p$ con $p$ costante | [Armonica generalizzata](README.md#9-serie-armonica-generalizzata) | $\displaystyle\sum_{n=1}^{+\infty}\frac{1}{n^p}$ | $p>1$ → converge.<br> $p\le 1$ → diverge a $+\infty$. |
| **Studiare il carattere** | Polinomi, radici, termini dominanti | [Confronto asintotico](README.md#8-confronto-asintotico) | $\displaystyle L=\lim_{n\to+\infty}\frac{a_n}{b_n}$ <br> $a_n,b_n>0$ da un certo indice in poi | $0<L<+\infty$ → stesso carattere.<br> $L=0$ e $\sum b_n$ converge → converge.<br> $L=+\infty$ e $\sum b_n$ diverge → diverge. |
| **Studiare il carattere** | Fattoriali, esponenziali, potenze $n^n$ | [Rapporto](#criterio-del-rapporto) | $\displaystyle L=\lim_{n\to+\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ | $L<1$ → converge assolutamente.<br> $L=1$ → nessuna conclusione.<br> $L>1$ → non converge. |
| **Studiare il carattere** | Tutto il termine alla $n$, oppure $n$ all'esponente ($b_n^{\thinspace n}$, $e^n$, $n^{\sqrt n}$).<br> ⚠️ Con **fattoriali** usa il **rapporto**: $\frac{(n+1)!}{n!}=n+1$, mentre $\sqrt[n]{n!}$ non si calcola. | [Radice n-esima](../Lezioni/Lezione_20261210.pdf) (lezione 10/12, slide 28) | $\displaystyle L=\lim_{n\to+\infty}\sqrt[n]{a_n}$, $a_n>0$ <br> $\sqrt[n]{b_n^{\thinspace n}}=b_n$ <br> $f^{\thinspace g}=e^{\thinspace g\log f}$ | $L<1$ → converge.<br> $L=1$ → nessuna conclusione.<br> $L>1$ → diverge. |
| **Studiare il carattere** | Logaritmi al denominatore, primitive riconoscibili | [Integrale](README.md#7-criterio-integrale) | $\displaystyle I=\int_m^{+\infty}f(x)\,dx$ <br> $a_n=f(n)$, $f$ non negativa, decrescente e tendente a $0$ | $I<+\infty$ → converge.<br> $I=+\infty$ → diverge a $+\infty$. |
| **Studiare la convergenza assoluta** | Segni alterni, fattore $(-1)^n$ | Valore assoluto e criteri precedenti | $\displaystyle\sum_{n=m}^{+\infty}\lvert a_n\rvert$ | Converge → convergenza assoluta.<br> Diverge → studia $\sum a_n$. Se questa converge, è solo semplice. |

## Criterio del rapporto

Si applica quando $a_n\ne 0$ da un certo indice in poi ed esiste il limite

$$
\boxed{L=\lim_{n\to+\infty}\left|\frac{a_{n+1}}{a_n}\right|}
$$

<a href="./Criterio_del_rapporto_39_casi.pdf"><img src="./Criterio_del_rapporto_39_casi.png" width="420" alt="39 casi del criterio del rapporto. Ogni coppia di colonne mostra il termine e il limite L. Apri la tabella in PDF."></a>

Nella tabella $b,c>0$, $k$ è un intero positivo e $\alpha,\beta$ sono reali.

Conta il limite. I rapporti possono essere tutti minori di $1$ in valore assoluto e tendere a $1$.
