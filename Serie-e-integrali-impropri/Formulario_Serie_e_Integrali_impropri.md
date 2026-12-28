# Serie e integrali impropri · Formulario

[Appunti ed esercizi](README.md)

🔵 **lim** = qui devi scrivere il limite, e accanto (o nella formula) c'è di cosa. Dove non c'è il segno, non lo scrivi.

**A · Cosa chiede il testo**

| Consegna | Serie | Integrali |
| --- | --- | --- |
| **"Calcolare"** | **Geometrica** $Cq^n$: $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ se $\lvert q\rvert<1$<br>**Telescopica** · 🔵 **lim**: $\displaystyle\lim_{n\to+\infty}(a_m-a_{n+1})$ | Convergenza punti problematici → primitiva → calcolo integrale spezzato su 🔵 **lim** punti problematici.<br>Finito → converge a quel valore. $\pm\infty$ → diverge |
| **"Studiare il carattere"**, "la convergenza" | Riquadro B | Riquadro B, niente primitiva |

**B · Quale criterio** (in ordine)

| Cosa vedo | Criterio | Serie $\sum a_n$ | Integrali $\int f$ |
| --- | --- | --- | --- |
| **Dove è il problema?** | | Sempre $n\to+\infty$ | Un estremo, un punto qualsiasi $f\to\pm\infty$ (🔵 **lim** di $f$): denominatore $\to0$, $\log$ di qualcosa $\to0^+$.<br>Più di uno → spezzo. Converge solo se convergono **tutti** i pezzi |
| $a_n=\int f\thinspace dx$, con $n$ negli estremi | **Tolgo l'integrale**, poi criteri tabella | **Estremi coincidono** per $n\to+\infty$: $f\sim g$ → primitiva di $g$ → estremi<br>**Non coincidono**: 🔵 **lim** di $a_n$<br>• $\ne0$ → **non converge**<br>• $=0$ → primitiva di $f$ → estremi | Non c'è |
| Non tende a $0$ | **Condizione necessaria**<br>🔵 **lim** di $a_n$ | **Non converge** | ⚠️ Non vale: nessuna conclusione |
| Cambia segno | **Assoluta**: studio $\lvert a_n\rvert$ o $\lvert f\rvert$ con le righe sotto | Converge → **converge assolutamente**.<br>Diverge → se i segni sono alterni, Leibniz (ultima riga) | Converge → converge $\int f$.<br>Diverge → nessuna conclusione |
| Esponenziali $b^n$, $n^n$, tutto alla $n$ | **Radice**, $a_n\ge0$<br>🔵 **lim** di $\sqrt[n]{a_n}$, dà $L$ | $L<1$ converge, $L>1$ diverge, $L=1$ nessuna conclusione | Non c'è. Con $e^{-x}$ a $+\infty$: confronto con $\frac{1}{x^2}$ |
| Fattoriali $n!$, $(3n)!$ | **Rapporto**, $a_n>0$<br>🔵 **lim** di $\frac{a_{n+1}}{a_n}$, dà $L$ | $L<1$ converge, $L>1$ diverge, $L=1$ nessuna conclusione | Non c'è |
| Potenze, radici, polinomi, Taylor | **Confronto asintotico**, termini $>0$: stesso carattere<br>Con $\sim$ già noto: niente limite.<br>Altrimenti 🔵 **lim** di $\frac{a_n}{b_n}$ o $\frac{f}{g}$ | $a_n\sim\frac{c}{n^p}$:<br>$p>1$ converge, $p\le1$ diverge | A $\pm\infty$, $f\sim\frac{c}{\lvert x\rvert^\alpha}$:<br>$\alpha>1$ converge, $\alpha\le1$ diverge.<br>In un **numero** $x_0$, $f\sim\frac{c}{(x-x_0)^\alpha}$, **al contrario**:<br>$\alpha<1$ converge, $\alpha\ge1$ diverge |
| $\sin$, $\cos$ che oscillano, $\log$ con $p\ne1$ | **Confronto**, $0\le a_n\le b_n$ oppure $0\le f\le g$ | Riquadro C | Riquadro C |
| $\log$ al denominatore con $p=1$ | **Criterio integrale**: $a_n=f(n)$, $f\ge0$, decrescente, $f\to0$ | $\int f$ converge → converge.<br>$\int f$ diverge → diverge | 🔵 **lim** della primitiva, con $t=\log x$:<br>$\frac{1}{x(\log x)^\beta}$ a $+\infty$ converge se $\beta>1$, diverge se $\beta\le1$ |
| Segni alterni $(-1)^nb_n$ con $\sum b_n$ divergente | **Leibniz**: $b_n\ge0$, $b_n\to0$, $b_n$ decrescente<br>🔵 **lim** di $b_n$ | **Converge semplicemente**, non assolutamente | Non c'è |

**C · Confronto** (da un certo punto in poi, o vicino al problema)

<table>
<tr>
<td valign="top">

| Cosa faccio | |
| --- | --- |
| Controllo il segno | $a_n\ge0$ o $f\ge0$, altrimenti valore assoluto |
| **Previsione** | Tolgo $\log$ e funzioni limitate, leggo $p$ o $\alpha$ e uso la regola del riquadro B |
| Prevedo che **converge** | Cerco una funzione **più grande** che converge |
| Prevedo che **diverge** | Cerco una funzione **più piccola** che diverge |

</td>
<td valign="top">

| Pezzi da sostituire | Converge: più grande | Diverge: più piccola |
| --- | --- | --- |
| $\lvert\sin x\rvert$, $\lvert\cos x\rvert$ | $\le1$ | |
| $\log x$ a $+\infty$ | $\le\sqrt x$ | $\ge1$ |
| $\lvert\log x\rvert$ in $0$ | $\le\frac{1}{\sqrt x}$ | $\ge1$ |

</td>
</tr>
</table>

| Disuguaglianze tipiche | Esempio |
| --- | --- |
| $\lvert\sin x\rvert\le1$, $\lvert\cos x\rvert\le1$, $0\le1-\cos x\le2$ | $\frac{1-\cos x}{x^{5/2}}\le\frac{2}{x^{5/2}}$ → a $+\infty$ converge |
| $\log n\ge1$ per $n\ge3$ | $\frac{\log n}{n}\ge\frac1n$ → diverge |
| $\log n\le n$ | $\frac{1}{\log n}\ge\frac1n$ → diverge |
| Togliere o maggiorare un pezzo | $\frac{1}{n-\sqrt n}>\frac1n$ → diverge |

⚠️ Più grande e divergente, oppure più piccola e convergente → **nessuna conclusione**.

⚠️ Tendere a $0$ **non basta** per convergere: $\frac1n\to0$ e $\frac1x\to0$, ma $\sum\frac1n$ e $\int_1^{+\infty}\frac1x\thinspace dx$ divergono.

## Schema mentale per l’esame

| Consegna | Cosa riconoscere | Criterio | Formula | Quando puoi concludere |
| --- | --- | --- | --- | --- |
| **Calcolare la somma** | Forma $Cq^n$ | [Geometrica](README.md#2-serie-geometriche) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ | $\lvert q\rvert<1$ → converge.<br> $\lvert q\rvert\ge 1$ e $a_m\ne 0$ → non converge. |
| **Calcolare la somma** | Fratti semplici, differenze | [Telescopica](README.md#3-serie-telescopiche)<br>🔵 **lim** | $\displaystyle\sum_{n=m}^{+\infty}a_n=\lim_{n\to+\infty}(a_m-a_{n+1})$ | Limite finito → converge a quel valore.<br> Limite infinito o inesistente → non converge. |
| **Studiare il carattere** | $1/n^p$ con $p$ costante | [Armonica generalizzata](README.md#9-serie-armonica-generalizzata) | $\displaystyle\sum_{n=1}^{+\infty}\frac{1}{n^p}$ | $p>1$ → converge.<br> $p\le 1$ → diverge a $+\infty$. |
| **Studiare il carattere** | Polinomi, radici, termini dominanti | [Confronto asintotico](README.md#8-confronto-asintotico)<br>🔵 **lim** | $\displaystyle L=\lim_{n\to+\infty}\frac{a_n}{b_n}$ <br> $a_n,b_n>0$ da un certo indice in poi | $0<L<+\infty$ → stesso carattere.<br> $L=0$ e $\sum b_n$ converge → converge.<br> $L=+\infty$ e $\sum b_n$ diverge → diverge. |
| **Studiare il carattere** | Fattoriali, esponenziali, potenze $n^n$ | [Rapporto](#criterio-del-rapporto)<br>🔵 **lim** | $\displaystyle L=\lim_{n\to+\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ | $L<1$ → converge assolutamente.<br> $L=1$ → nessuna conclusione.<br> $L>1$ → non converge. |
| **Studiare il carattere** | Tutto il termine alla $n$, oppure $n$ all'esponente ($b_n^{\thinspace n}$, $e^n$, $n^{\sqrt n}$).<br> ⚠️ Con **fattoriali** usa il **rapporto**: $\frac{(n+1)!}{n!}=n+1$, mentre $\sqrt[n]{n!}$ non si calcola. | [Radice n-esima](../Lezioni/Lezione_20261210.pdf) (lezione 10/12, slide 28)<br>🔵 **lim** | $\displaystyle L=\lim_{n\to+\infty}\sqrt[n]{a_n}$, $a_n>0$ <br> $\sqrt[n]{b_n^{\thinspace n}}=b_n$ <br> $f^{\thinspace g}=e^{\thinspace g\log f}$ | $L<1$ → converge.<br> $L=1$ → nessuna conclusione.<br> $L>1$ → diverge. |
| **Studiare il carattere** | Logaritmi al denominatore, primitive riconoscibili | [Integrale](README.md#7-criterio-integrale)<br>🔵 **lim** | $\displaystyle I=\int_m^{+\infty}f(x)\,dx$ <br> $a_n=f(n)$, $f$ non negativa, decrescente e tendente a $0$ | $I<+\infty$ → converge.<br> $I=+\infty$ → diverge a $+\infty$. |
| **Studiare la convergenza assoluta** | Segni alterni, fattore $(-1)^n$ | Valore assoluto e criteri precedenti | $\displaystyle\sum_{n=m}^{+\infty}\lvert a_n\rvert$ | Converge → convergenza assoluta.<br> Diverge → studia $\sum a_n$. Se questa converge, è solo semplice. |

## Criterio del rapporto

Si applica quando $a_n\ne 0$ da un certo indice in poi ed esiste il limite

$$
\boxed{L=\lim_{n\to+\infty}\left|\frac{a_{n+1}}{a_n}\right|}
$$

<a href="./Criterio_del_rapporto_39_casi.pdf"><img src="./Criterio_del_rapporto_39_casi.png" width="420" alt="39 casi del criterio del rapporto. Ogni coppia di colonne mostra il termine e il limite L. Apri la tabella in PDF."></a>

Nella tabella $b,c>0$, $k$ è un intero positivo e $\alpha,\beta$ sono reali.

Conta il limite. I rapporti possono essere tutti minori di $1$ in valore assoluto e tendere a $1$.
