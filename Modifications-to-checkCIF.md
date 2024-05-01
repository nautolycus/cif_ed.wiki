## NanED proposal

* Recognize kinematical and dynamical refinement
* For kinematical refinement, relax limits for Alerts A/B for some quantities. The proposed quantities are:
    * Rint – alert A above 25%, alert B above 15%
    * Robs – Alert A above 25%, alert B above 18%
    * wRall2 – what would be suitable limits?
Affected alerts: **PLAT082, PLAT084, RINTA01**
*	Relax the limit for the alert on Low Bond Precision on C-C Bonds. What would be a suitable value ? Affected alert: **PLAT340**

*	For dynamical refinement remove alerts A and B for missing Rint. Affected alert: **PLAT881**

*	Adjust the limits for the alert on too long Long O-H bond, because in electron diffraction it is normal to obtain longer bonds than the neutron values. Affected alert : **PLAT355**

## checkCIF procedural changes

**NB All tests to be applied on a per-datablock basis.**

1. Scan for `_refine_diffraction_theory   dynamical`. If present, flag dynamical refinement (load check.def_ed_dyn); if any other value or absent, flag kinematical refinement (load check.def_ed_kin).
2. RINTA01 is "Check that `_diffrn_reflns_av_R_equivalents` is within expected limits." Limits to be set for kinematical refinement in agreement with changes in check-def_ed_kin.

## PLATON changes required

### Program changes

1. Scan for `_diffrn_radiation_probe` and recognise 'electron' as keyword. PLATON still seems to be using `_diffrn_radiation_type` as diagnostic. It should fall back to this if `_diffrn_radiation_probe` is absent and issue an ALERT if both are present but contradictory. The value of `_diffrn_radiation_probe` must take precedence if present.

2. Ideally scan for `_refine_diffraction_theory   dynamical` to indicate if dynamical refinement carried out. Does PLATON perform internal calculations that can be done differently for dynamical refinement? If so, what changes are needed in check.def to report accordingly? Or is it sufficient for checkCIF to load the relevant check.def file?

### Changes in check.def_ed_kin


### Changes in check.def_ed_dyn