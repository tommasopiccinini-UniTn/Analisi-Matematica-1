# Serie e integrali impropri · Formulario

[Appunti ed esercizi](README.md)

**A · Cosa chiede il testo**

| Consegna | Serie | Integrali |
| --- | --- | --- |
| **"Calcolare"** | **Geometrica** $Cq^n$: $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ se $\lvert q\rvert<1$<br>**Telescopica**: $\displaystyle\lim_{n\to+\infty}(a_m-a_{n+1})$ | Primitiva $F$, metto $\varepsilon$ o $M$ al posto dell'estremo problematico e faccio il limite.<br>Finito → converge a quel valore. $\pm\infty$ → diverge |
| **"Studiare il carattere"**, "la convergenza" | Riquadro B | Riquadro B, niente primitiva |

**B · Quale criterio** (in ordine)

| Cosa vedo | Criterio | Serie $\sum a_n$ | Integrali $\int f$ |
| --- | --- | --- | --- |
| **Dove è il problema?** | | Sempre $n\to+\infty$ | Un estremo, un punto qualsiasi $f\to\pm\infty$: denominatore $\to0$, $\log$ di qualcosa $\to0^+$.<br>Più di uno → spezzo. Converge solo se convergono **tutti** i pezzi |
| Non tende a $0$ | **Condizione necessaria** | **Non converge** | ⚠️ Non vale: nessuna conclusione |
| Cambia segno | **Assoluta**: studio $\lvert a_n\rvert$ o $\lvert f\rvert$ con le righe sotto | Converge → **converge assolutamente**.<br>Diverge → se i segni sono alterni, Leibniz (ultima riga) | Converge → converge $\int f$.<br>Diverge → nessuna conclusione |
| Esponenziali $b^n$, $n^n$, tutto alla $n$ | **Radice**, $a_n\ge0$ | $L<1$ converge, $L>1$ diverge, $L=1$ nessuna conclusione | Non c'è. Con $e^{-x}$ a $+\infty$: confronto con $\frac{1}{x^2}$ |
| Fattoriali $n!$, $(3n)!$ | **Rapporto**, $a_n>0$ | $L<1$ converge, $L>1$ diverge, $L=1$ nessuna conclusione | Non c'è |
| Potenze, radici, polinomi, Taylor | **Confronto asintotico**, termini $>0$: stesso carattere | $a_n\sim\frac{c}{n^p}$:<br>$p>1$ converge, $p\le1$ diverge | A $\pm\infty$, $f\sim\frac{c}{\lvert x\rvert^\alpha}$:<br>$\alpha>1$ converge, $\alpha\le1$ diverge.<br>In un **numero** $x_0$, $f\sim\frac{c}{(x-x_0)^\alpha}$, **al contrario**:<br>$\alpha<1$ converge, $\alpha\ge1$ diverge |
| $\sin$, $\cos$ che oscillano, $\log$ con $p\ne1$ | **Confronto**, $0\le a_n\le b_n$ oppure $0\le f\le g$ | Riquadro C | Riquadro C |
| $\log$ al denominatore con $p=1$ | **Criterio integrale**: $a_n=f(n)$, $f\ge0$, decrescente, $f\to0$ | $\int f$ converge → converge.<br>$\int f$ diverge → diverge | Primitiva con $t=\log x$:<br>$\frac{1}{x(\log x)^\beta}$ a $+\infty$ converge se $\beta>1$, diverge se $\beta\le1$ |
| Segni alterni $(-1)^nb_n$ con $\sum b_n$ divergente | **Leibniz**: $b_n\ge0$, $b_n\to0$, $b_n$ decrescente | **Converge semplicemente**, non assolutamente | Non c'è |

**C · Confronto** (da un certo punto in poi, o vicino al problema)

| Cosa faccio | |
| --- | --- |
| Controllo il segno | $a_n\ge0$ o $f\ge0$, altrimenti valore assoluto |
| **Previsione** | Tolgo $\log$ e funzioni limitate, leggo $p$ o $\alpha$ e uso la regola del riquadro B |
| Prevedo che **converge** | Cerco una funzione **più grande** che converge |
| Prevedo che **diverge** | Cerco una funzione **più piccola** che diverge |

| Disuguaglianze tipiche | Esempio |
| --- | --- |
| $\lvert\sin x\rvert\le1$, $\lvert\cos x\rvert\le1$, $0\le1-\cos x\le2$ | $\frac{1-\cos x}{x^{5/2}}\le\frac{2}{x^{5/2}}$ → a $+\infty$ converge |
| $\log n\ge1$ per $n\ge3$ | $\frac{\log n}{n}\ge\frac1n$ → diverge |
| $\log n\le n$ | $\frac{1}{\log n}\ge\frac1n$ → diverge |
| Togliere o maggiorare un pezzo | $\frac{1}{n-\sqrt n}>\frac1n$ → diverge |

⚠️ Più grande e divergente, oppure più piccola e convergente → **nessuna conclusione**.

⚠️ Tendere a $0$ **non basta** per convergere: $\frac1n\to0$ e $\frac1x\to0$, ma $\sum\frac1n$ e $\int_1^{+\infty}\frac1x\thinspace dx$ divergono.
