# Numerical Integration Calculator

A single-file HTML web app that computes definite integrals numerically. Enter a function f(x), the lower and upper limits and the number of subintervals, and the app evaluates the integral with the method you choose.

## Methods

- Trapezoidal Rule
- Simpson's 1/3 Rule
- Simpson's 3/8 Rule
- Combined Simpson's (automatic split)
- Auto mode: picks the best Simpson or Trapezoidal result

## Screenshots

| sin(x) on [0, π], automatic method | x² on [0, 3], Simpson's 3/8 |
| --- | --- |
| ![Integral of sin(x), result 2.000000](docs/01-sin-auto.svg) | ![Integral of x squared, result 9.000000](docs/02-x2-simpson38.svg) |

| eˣ on [0, 1], Trapezoidal | cos(x) on [0, 1], Combined Simpson's |
| --- | --- |
| ![Integral of exp(x), Trapezoidal result](docs/03-exp-trapezoidal.svg) | ![Integral of cos(x), Combined Simpson result](docs/04-cos-combined.svg) |

## Usage

Open `index.html` in any browser, or visit the live demo. No installation or server needed.

Live demo: https://mm9036922-gif.github.io/numerical-integration-calculator/

## Credits

By Mustafa Mahmoud Salah - Thebes Higher Institute for Engineering, Maadi, 2025.
