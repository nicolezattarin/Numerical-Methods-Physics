<p align="center">
  <img src="assets/cover.png" alt="Cover: a prism splitting light next to the field lines of a dipole" width="100%" />
</p>

# Numerical Methods for Physics

C++ classes and examples that solve problems in physics and mathematics with numerical methods.

| Topic | Folder |
| --- | --- |
| [Electric field of a dipole](#electric-field-of-a-dipole) | [`dipole_electric_field`](dipole_electric_field) |
| [Root finding](#root-finding) | [`root_finding`](root_finding) |
| [Integrals](#integrals) | [`integrals`](integrals) |
| [Differential equations](#differential-equations) | [`diff_equations`](diff_equations) |
| [Monte Carlo methods](#monte-carlo-methods) | [`montecarlo_integrals`](montecarlo_integrals) |
| [Simulation of an experiment](#simulation-of-an-experiment) | [`experiment_simulation`](experiment_simulation) |

## Build and run

You need a C++ compiler and [CERN ROOT](https://root.cern), which draws the plots. Only `root_finding` works without ROOT.

Each folder with a `makefile` is a separate program. For example:

```bash
git clone https://github.com/nicolezattarin/Numerical-Methods-Physics.git
cd Numerical-Methods-Physics/integrals
make
./main 1e-6
```

These programs need arguments. The others run without any.

| Program | Arguments |
| --- | --- |
| `dipole_electric_field` | `<x> <y> <z>`, the point where the field is computed |
| `integrals` | `<precision>` |
| The three in `diff_equations` | `<step>`, the integration step |
| `montecarlo_integrals/central_limit_theorem` | `<n starting points> <n elements per sum>` |

## Electric field of a dipole

The dipole is made of a proton and an electron, one angstrom apart. The program computes its electric field, and shows how the field changes with the distance.

<p align="center">
  <img src="figs/dipole.png" alt="Direction and strength of the electric field around the dipole" width="600" />
</p>

## Root finding

The `solver` class finds the zeros of a function with the bisection method. To use your own function, inherit from the abstract class `funcbase` and implement `eval`.

The example solves $\tan(x) = x$ in 20 intervals of the form $(n\pi,\ n\pi + \pi/2)$.

## Integrals

The `integral` class computes the integral of a function with the midpoint, Simpson and trapezoid methods. You can fix either the precision or the number of steps. As above, functions inherit from `funcbase`.

The example integrates $\sin(x)$ between $0$ and $\pi$.

## Differential equations

Three programs apply the Euler and Runge-Kutta methods to the harmonic oscillator: the simple oscillator, its period, and the oscillator driven by an external force.

<p align="center">
  <img src="figs/driven_harmonic.png" alt="Solution of the driven harmonic oscillator" width="900" />
  <br />
  <em>Harmonic oscillator with an external force</em>
</p>

<p align="center">
  <img src="figs/diffeq.png" alt="Comparison of the Euler and Runge-Kutta methods" width="900" />
  <br />
  <em>Euler and Runge-Kutta compared on the simple oscillator</em>
</p>

## Monte Carlo methods

| Folder | Content |
| --- | --- |
| [`random_num_generator`](montecarlo_integrals/random_num_generator) | Uniform, exponential and Gaussian generators. The Gaussian ones use Box-Muller and accept-reject |
| [`central_limit_theorem`](montecarlo_integrals/central_limit_theorem) | A test of the central limit theorem |
| [`integrals`](montecarlo_integrals/integrals) | Integrals with the mean method and the hit-or-miss method |
| [`multi_dim_example`](montecarlo_integrals/multi_dim_example) | The mean method in several dimensions |

The central limit theorem says that the sum of many independent random numbers tends to a Gaussian distribution. The figures show sums of uniform random numbers between 0 and 1.

<p align="center">
  <img src="figs/sum2.png" alt="Distribution of the sum of 2 uniform numbers" width="600" />
  <br />
  <em>Sum of 2 numbers</em>
</p>

<p align="center">
  <img src="figs/sum10.png" alt="Distribution of the sum of 10 uniform numbers" width="600" />
  <br />
  <em>Sum of 10 numbers</em>
</p>

## Simulation of an experiment

The real experiment measures the refractive index of a prism at different wavelengths, to estimate the parameters $A$ and $B$ of the Cauchy relation:

```math
n(\lambda) = \sqrt{A + \frac{B}{\lambda^2}}
```

The program repeats the experiment many times with the Monte Carlo method:

1. `execute` generates random values for the measured quantities, from their mean and error.
2. `analyze` computes the derived quantities, exactly as in the real experiment.

This shows how errors propagate, and how the quantities are correlated. The same structure can be reused for other experiments.

<p align="center">
  <img src="figs/corr.png" alt="Correlations between the residuals of different quantities" width="900" />
  <br />
  <em>Correlations between the residuals</em>
</p>

<p align="center">
  <img src="figs/mesures.png" alt="Distributions of the computed quantities" width="900" />
  <br />
  <em>Distributions of the computed quantities</em>
</p>

<p align="center">
  <img src="figs/differences_distr.png" alt="Distributions of the errors of the computed quantities" width="900" />
  <br />
  <em>Distributions of their errors</em>
</p>

## Further reading

[TNDS lab](http://labmaster.mi.infn.it/Laboratorio2/labTNDS/) at the University of Milan (in Italian).

## License

Released under the [GNU General Public License](LICENSE).
