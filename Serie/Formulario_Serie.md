# Serie · Formulario

[Appunti ed esercizi](README.md)

## Schema mentale per l’esame

| Consegna | Cosa riconoscere | Criterio | Formula |
| --- | --- | --- | --- |
| **Calcolare la somma** | Forma $Cq^n$ | [Geometrica](README.md#2-serie-geometriche) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ con $\lvert q\rvert<1$ |
| **Calcolare la somma** | Fratti semplici, differenze | [Telescopica](README.md#3-serie-telescopiche) | $\displaystyle\sum_{n=m}^{+\infty}a_n=\lim_{n\to+\infty}(a_m-a_{n+1})$ |
| **Studiare il carattere** | Polinomi, radici, termini dominanti | [Confronto asintotico](README.md#8-confronto-asintotico) | $\displaystyle\lim_{n\to+\infty}\frac{a_n}{b_n}$ |
| **Studiare il carattere** | Fattoriali, esponenziali, potenze $n^n$ | [Rapporto](#criterio-del-rapporto) | $\displaystyle\lim_{n\to+\infty}\left\lvert\frac{a_{n+1}}{a_n}\right\rvert$ |
| **Studiare il carattere** | Logaritmi al denominatore, primitive riconoscibili | [Integrale](README.md#7-criterio-integrale) | $\displaystyle\int_m^{+\infty}f(x)\,dx$ |
| **Studiare la convergenza assoluta** | Segni alterni, fattore $(-1)^n$ | Valore assoluto e criteri precedenti | $\displaystyle\sum_{n=m}^{+\infty}\lvert a_n\rvert$ |

## Criterio del rapporto

Si applica quando $a_n\ne 0$ da un certo indice in poi ed esiste il limite

$$
\boxed{L=\lim_{n\to+\infty}\left|\frac{a_{n+1}}{a_n}\right|}
$$

<a href="./Criterio_del_rapporto_39_casi.pdf"><img src="./Criterio_del_rapporto_39_casi.png" width="420" alt="39 casi del criterio del rapporto. Ogni coppia di colonne mostra il termine e il limite L. Apri la tabella in PDF."></a>

Nella tabella $b,c>0$, $k$ è un intero positivo e $\alpha,\beta$ sono reali.

Conta il limite. I rapporti possono essere tutti minori di $1$ in valore assoluto e tendere a $1$.
