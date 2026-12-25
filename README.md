# Interactive checks for three AI Open articles

H. Hamam · v1.0.0 · MIT

Download the HTML file of interest using **Download raw file**, then open it in a browser. Each file contains its own source, controls and data. It runs offline, requires no installation and transmits no input. Reset restores the published example. Save results exports a text snapshot.

| File | Test | Expected result at reset |
|---|---|---|
| [UAV.html](UAV.html) | [Jarraya et al.](https://doi.org/10.1016/j.aiopen.2026.10.001), Tables 4 and 6, Figs. 8, 10 and 13 | Zoom mean 4.83759 km and RMSE 8.68384 km. By city, 2.19200 and 4.70024 km. |
| [Fractional.html](Fractional.html) | [Kumar et al.](https://doi.org/10.1016/j.aiopen.2023.12.003), Eqs. 11 and 13, Table 1 and Fig. 3 | At order 0.9 and input 1, finite differences give −0.524479 versus −0.590962 from the table. |
| [DCF.html](DCF.html) | [Zhang et al.](https://doi.org/10.1016/j.aiopen.2026.08.002), Fig. 1 and Eq. 7 | At scale 2, the distinct-index loss is −4.39635 for the square and −1.09794 for coincident pairs. |

## Verification exercises

1. Reduce the fine share below 20%. The CE90 tail test alone no longer excludes the share. Increase the radius allowance to 800 km to remove the conditional distance floors. Shift cases 1–4 correspond to 5, 10, 25 and 50 km.
2. Vary the order, then set it to one. The classical logistic and printed expression still differ, but the gain and control now coincide. The scalar training example illustrates an identity for plain gradient descent.
3. Rotate the second antipodal pair through 90 degrees and toggle self-pairs. Check the numerical residual against the analytic kernel average. The all-pairs linear sum remains −64 at scale 2.

These examples test reported summaries or mathematical expressions. They do not reproduce model training, establish which implementation was used or evaluate the underlying datasets.
