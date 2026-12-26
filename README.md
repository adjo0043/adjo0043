# Alex Djousse Tedongmene

M.Sc. student in Actuarial Science at the Université libre de Bruxelles (ULB), with a B.Sc. in Mathematics from the University of Namur. I work on mortality, option pricing and numerical methods, mostly in R, Python and C++.

[LinkedIn](https://www.linkedin.com/in/alex-djousse-ba6653232)

<a href="https://github.com/adjo0043/Actuarial-Modeling-of-Human-Mortality">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/banner-light.svg" width="100%" alt="Death rates of Belgian men by age, one line per year from 1841 to 2023. Rates fall at every age, most of all in childhood.">
  </picture>
</a>
<sub>Death rates of Belgian men by age, one line per year. From <a href="https://github.com/adjo0043/Actuarial-Modeling-of-Human-Mortality">Life tables and mortality laws</a>. Data: Human Mortality Database.</sub>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/adjo0043/StochasticMortalityModelling">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/mortality-dark.svg">
          <img src="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/mortality-light.svg" width="100%" alt="Death rate at age 65 in the Netherlands for men and women, fitted from 1970 to 2019 and projected with a 95% interval.">
        </picture>
      </a>
      <br><b><a href="https://github.com/adjo0043/StochasticMortalityModelling">Stochastic mortality modelling</a></b>
      <br><code>R</code> · pair project
      <br><br>Poisson Lee–Carter model written from scratch, with Denuit–Goderniaux table closure and bootstrap uncertainty. The projections feed annuity prices and a simplified Solvency II SCR.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/adjo0043/Mathematical-Modeling-Of-Infectious-Diseases-V1">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/epidemic-dark.svg">
          <img src="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/epidemic-light.svg" width="100%" alt="Daily hospital admissions in Spain in 2020: observed counts against the model median and its 95% credible interval.">
        </picture>
      </a>
      <br><b><a href="https://github.com/adjo0043/Mathematical-Modeling-Of-Infectious-Diseases-V1">COVID-19 epidemic model</a></b>
      <br><code>C++</code> <code>Python</code>
      <br><br>Age-structured compartmental model (SEPAIHRD) for Spain. Bayesian calibration by MCMC or NUTS, posterior predictive checks and scenario analysis.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/adjo0043/Options-Europeennes-vs-Lookback---Simulations-Monte-Carlo">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/lookback-dark.svg">
          <img src="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/lookback-light.svg" width="100%" alt="Relative Monte Carlo error of a lookback put against the number of time steps. The error falls like one over the square root of the number of steps.">
        </picture>
      </a>
      <br><b><a href="https://github.com/adjo0043/Options-Europeennes-vs-Lookback---Simulations-Monte-Carlo">European vs. lookback options</a></b>
      <br><code>Python</code> · pair project
      <br><br>Closed-form and Monte Carlo prices under Black–Scholes. The study separates sampling noise, which more paths reduce, from time-step bias, which they do not.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/adjo0043/OptionEngine">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/binomial-dark.svg">
          <img src="https://raw.githubusercontent.com/adjo0043/adjo0043/main/assets/binomial-light.svg" width="100%" alt="Call price from the binomial tree against the number of steps. It swings around the Black–Scholes price and settles on it.">
        </picture>
      </a>
      <br><b><a href="https://github.com/adjo0043/OptionEngine">Option pricing engine</a></b>
      <br><code>C++17</code>
      <br><br>Black–Scholes, binomial trees with American exercise, and parallel Monte Carlo, with Greeks by finite differences.
    </td>
  </tr>
</table>

**In progress:** motor third-party liability pricing in `Python`. Claim frequency and severity models are combined into a pure premium. Pair project, private for now.

## More projects

- **[Life tables and mortality laws](https://github.com/adjo0043/Actuarial-Modeling-of-Human-Mortality)** · `R` · De Moivre, Gompertz and Gompertz–Makeham laws fitted to Belgian data, then used to price a whole life insurance
- **[GMRES](https://github.com/adjo0043/GMRES)** · `Julia` · effect of restarts and incomplete LU preconditioning on convergence
- **[1D wave equation](https://github.com/adjo0043/Equation-Onde-1D)** · `MATLAB` · method of lines with Runge–Kutta, checked against d'Alembert's solution
- **[Student performance](https://github.com/adjo0043/student)** · `R` · linear and logistic regression, model selection by AIC

## Tools

**Statistics:** R, Python (NumPy, SciPy, pandas)<br>
**Fast numerical code:** C++17 (CMake, Eigen, OpenMP, GoogleTest)<br>
**Numerical methods:** MATLAB, Julia<br>
**Writing and versioning:** LaTeX, Git
