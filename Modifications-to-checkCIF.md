## NanED proposal

> * Recognize kinematical and dynamical refinement
> * For kinematical refinement, relax limits for Alerts A/B for some quantities. The proposed quantities are:
>    * Rint – alert A above 25%, alert B above 15%
>    * Robs – Alert A above 25%, alert B above 18%
>    * wRall2 – what would be suitable limits?
Affected alerts: **PLAT082, PLAT084, RINTA01**
> *	Relax the limit for the alert on Low Bond Precision on C-C Bonds. What would be a suitable value ? Affected alert: **PLAT340**
> *	For dynamical refinement remove alerts A and B for missing Rint. Affected alert: **PLAT881**
> *	Adjust the limits for the alert on too long Long O-H bond, because in electron diffraction it is normal to obtain longer bonds than the neutron values. Affected alert : **PLAT355**

## checkCIF procedural changes

**NB All tests to be applied on a per-datablock basis.**

1. Scan for `_refine_diffraction_theory   dynamical`. If present, flag dynamical refinement (load check.def_ed_dyn); if any other value or absent, flag kinematical refinement (load check.def_ed_kin).
2. RINTA01 is "Check that `_diffrn_reflns_av_R_equivalents` is within expected limits." Limits to be set for kinematical refinement in agreement with changes in check-def_ed_kin.

## PLATON changes required

### Program changes

1. Scan for `_diffrn_radiation_probe` and recognise 'electron' as keyword. PLATON still seems to be using `_diffrn_radiation_type` as diagnostic. It should fall back to this if `_diffrn_radiation_probe` is absent and issue an ALERT if both are present but contradictory. The value of `_diffrn_radiation_probe` must take precedence if present.

2. A corollary of `_diffrn_radiation_probe   electron` is that the units must be modified (electrons per angstrom instead of electrons per angstrom cubed). Similarly for 'neutron'. For electron diffraction at least, Lukas is happy with the enumeration limits in the CIF dictionary.

3. Ideally scan for `_refine_diffraction_theory   dynamical` to indicate if dynamical refinement carried out. Does PLATON perform internal calculations that can be done differently for dynamical refinement? If so, what changes are needed in check.def to report accordingly? Or is it sufficient for checkCIF to load the relevant check.def file?

### Changes in check.def_ed_kin

Test changes by mh 2024-04-29:
```
So far the only changes that I have made are the following:

Test _082:
Limits: 0.10 0.15 0.20 to 0.10 0.18 0.25

Test _340:
Limits: .004 0.01 0.05 to .008 0.02 0.10

Test _341:
Limits: .006 .015 .075 to .012 .030 .150

Test _342:
Limits: .008 .020 .100 to .016 .040 .200

Test _355:
_355 0.18 0.25  0.3 3 A   0 0 1 0    
Long   O-H (X0.82,N0.98A) $A -$B . $F Ang.

to

_355 0.27 0.37  0.5 3 A   0 0 1 0    
Long   O-H (X0.82,N0.98A) $A -$B . $F Ang. (electron)

I will need to do some extra coding for the 881 test and 084.
```

### Changes in check.def_ed_dyn