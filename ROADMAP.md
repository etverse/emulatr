# emulatr roadmap

emulatr will support target-trial emulation: a protocol object that states the trial being emulated, clone-censor-weight analyses and sequential trials, with causatr and survatr as its estimators. The [etverse design](https://etverse.github.io/design.html) fixes its scope and interface. Each item's status is in the [issues](https://github.com/etverse/emulatr/issues), not in this file.

## Planned

- The protocol object, which today is `causatr::target_trial()` ([#2](https://github.com/etverse/emulatr/issues/2)).
- Landmark analysis, a time-zero alignment diagnostic and a target-trial vignette ([#1](https://github.com/etverse/emulatr/issues/1)), which needs survatr's left truncation.

The methods beyond these are chosen from the literature before the first code.

## Not planned here

- The estimators themselves: causatr, dynamatr and survatr.
