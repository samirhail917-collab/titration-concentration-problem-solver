# Titration Concentration Problem Solver

A problem-solving study tool for titration concentration, moles and volume, with cm3 to dm3 conversion checks, worked steps and practice questions.

## Live page

Open the solver: https://samirhail917-collab.github.io/titration-concentration-problem-solver/

## What it does

- Finds moles from concentration and titre volume.
- Finds concentration from moles and volume.
- Finds volume from moles and concentration, in dm3 and cm3.
- Shows the cm3 to dm3 conversion (divide by 1000) as an explicit first step.
- Includes common mistakes and three practice questions with revealable answers.

## Formulae

- `moles = concentration (mol/dm3) x volume (dm3)`
- `volume (dm3) = volume (cm3) / 1000`

## Why it is built this way

Public GitHub issue feedback shaped the design, and the reporters are credited here with thanks. No code was copied from those projects; this is an original single-file implementation.

- mahek0620's public issue in the CalcDiverse project (issue #1768) raised titration calculator unit handling (litres versus millilitres), which is why the cm3 to dm3 conversion is a separate, labelled step here.
- WillOtheWhisk's public issue on titration equivalence (issue #1) highlighted moles at the equivalence point, supporting the moles-first workflow explained on the page.

## Feedback

Please use this repository's Issues page to report unclear steps or practice questions you would like added. Issue reporters who improve the tool will be credited in this README.

## Licence

MIT. See [LICENSE](LICENSE).
