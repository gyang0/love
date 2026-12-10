# love
## Theory
In Newtonian mechanics, the Love numbers $\lambda_i$ measure a body's tidal response to some external potential. Spherical harmonics are used in the expansion:

$$\phi_\text{ext} = \sum_l A_l\left[r^l + \lambda_l\frac{1}{r^{l+1}}\right]P_l(\cos\theta)$$

The growing mode $r^l$ are identified as tidal effects from the external body. The decaying modes $1/r^{l+1}$ are identified as tidal effects from the internal body structure. For a Schwarzschild solution, it's well-known that the Love numbers vanish: $\lambda_l = 0$. This is a strange conclusion unique to black holes. Other compact objects, e.g. the polytropic neutron star model, have nonvanishing Love numbers.

Because gravity is nonlinear, it's difficult to find exact solutions for tidal response to external potentials. Instead, we use perturbation theory to expand solutions around a vacuum metric. The point-particle effective field theory (EFT) uses a lowest-order action (the Nambu-Goto action) to describe the dynamics of a black hole at sufficiently far distance, for a spacetime with metric $g_{\mu\nu}$. Corrections due to internal structures are encoded in higher-derivative terms.

$$S_{NG} = -M\int d\tau \sqrt{-g_{\mu\nu}\frac{dx^\mu}{d\tau}\frac{dx^\nu}{d\tau}}$$

The spacetime metrics are then expanded perturbatively with $g_{\mu\nu} \rightarrow g_{\mu\nu} + \frac{2}{M_{Pl}}h_{\mu\nu}$, $h_{\mu\nu} \ll 1$. Expanding the Einstein-Hilbert action under this perturbation results in the Fierz-Pauli action $\delta_2 S$ for spin-2 fields (varying the F-P action recreates the vacuum Einstein equation). In the Schwarzschild solution, we take advantage of spherical symmetry to decompose both $\delta_2 S$ and $h_{\mu\nu}$ into even and odd modes of spherical harmonics.

$$\begin{gather*}
    \delta_2 S = \sum_{l=2}^\infty\sum_{m=-l}^l \left(S_\text{even}^{lm} + S_\text{odd}^{lm}\right) \\
    h_{\mu\nu} = \sum_{lm}\left(h_{\mu\nu}^\text{even} + h_{\mu\nu}^\text{odd}\right)
\end{gather*}$$

The even/odd decomposition with auxiliary fields:

$$\begin{gather*}
    h_{\mu\nu}^\text{even} = \begin{pmatrix}
        f(r)H_0(t, r) & H_1(t, r) & \mathcal H_0(t, r)\partial_\theta & \mathcal H_0(t, r)\partial_\varphi \\
        & \frac{1}{f(r)}H_2(t, r) & \mathcal H_1(t, r)\partial_\theta & \mathcal H_1(t, r)\partial_\varphi \\
        && r^2\left(\mathcal K(t, r) + \mathcal G(t, r)\partial_\theta^2\right) & r^2\mathcal G(t, r)\nabla_\theta\nabla_\varphi \\
        &&& r^2\left(\sin^2\theta \;\mathcal K(t, r) + \mathcal G(t, r)\nabla_\varphi^2\right)
    \end{pmatrix}Y_{lm} \\
    h_{\mu\nu}^\text{odd} = \begin{pmatrix}
        0 & 0 & -h_0(t, r)\csc\theta\,\partial_\varphi & h_0(t, r)\sin\theta\,\partial_\theta \\
        && -h_1(t, r)\csc\theta\,\partial_\varphi & h_1(t, r)\sin\theta\,\partial_\theta \\
        && -h_2(t, r)\csc\theta\,\nabla_\theta\nabla_\varphi & \frac 1 2 h_2(t, r)\left(\sin\theta\,\partial_\theta^2 - \csc\theta\,\nabla_\varphi^2\right) \\
        &&& h_2(t, r)\sin\theta\,\nabla_\theta\nabla_\varphi
    \end{pmatrix}Y_{lm} \\
    \nabla_\theta\nabla_\varphi = \partial_\theta\partial_\varphi - \cot\theta\;\partial_\varphi \\
    \nabla^2_\varphi = \partial_\varphi^2 + \sin\theta\cos\theta\;\partial_\theta
\end{gather*}$$

To simplify the 10 fields $(H_0, H_1, H_2, \mathcal H_0, \mathcal H_1, \mathcal K, \mathcal G, h_0, h_1, h_2)$, the Regge-Wheeler gauge is used:

$$\mathcal H_0 = \mathcal H_1 = \mathcal G = h_2 = 0$$

These modes can be solved to find the Regge-Wheeler-Zerilli action. Both obey a Schrodinger-like equation:

$$\begin{align*}
    \text{Even sector: } \ \ &(\partial_t^2 - \partial_{r*}^2)\Psi_+ = V_+(r)\Psi_+ \\
    \text{Odd sector: } \ \ &(\partial_t^2 - \partial_{r*}^2)\Psi_- = V_-(r)\Psi_-
\end{align*}$$

Interestingly, the potentials in both cases can be rewritten from a "superpotential" $W$ and some constant $\beta$ &mdash; a fact called **Chandrasekhar duality.**

$$\begin{gather*}
    V_\pm = W^2 \mp \partial_{r*}W + \beta \\
    \text{Superpotential:} \ \ W(r) = \partial_{r*}\ln\Lambda -\sqrt{-\beta} \\
    \text{Constant:} \ \ \quad \beta = -\left(\frac{(l-1)l(l+1)(l+2)}{6r_s}\right)^2
\end{gather*}$$

## Project
This project is an attempt to do more hands-on work on black hole tidal response physics. The basic goal is to implement a numerical ODE solver in Python for the radial perturbative equations of the Schwarzschild and Kerr metrics in the Regge-Wheeler gauge. Once this is done, the results will be compared to that of a polytropic neutron star model, where Love numbers are nonzero. Throughout, the results will be compared against known results like the asymptotic behavior near the horizon & large radii, as a sanity check.

Todo:
- Radial perturbation equation for Schwarzschild
- Regge-Wheeler and Zerilli master variables
- Comparison of potentials

Resources:

- Slideshow overview: https://indico.in2p3.fr/event/30113/sessions/19512/attachments/80393/118128/AG-GdR-OG_seminar.pdf
- Reference (2009): https://arxiv.org/pdf/0906.1366
- Comprehensive review (2026): https://arxiv.org/pdf/2604.08653
- Ladder symmetries of black holes: https://arxiv.org/abs/2105.01069
- Love numbers of Bardeen black holes: https://arxiv.org/pdf/2512.05767
