This is a page describing our philosophy in presenting the draft electron diffraction density. It will also help us to track issues that arise.

## Philosophical approach

We are currently using this GitHub project to make concrete the proposals for new or revised data items to handle structure determinations by electron diffraction. We are building the new definitions in a fully consistent extension dictionary written in DDLm. This allows us to focus on the specifics of electron diffraction without the distractions of all the other material already in the core dictionary. In the long term, when consensus has been reached omn the contents of this dictionary, the definitions may be transferred into the core dictionary itself, so there may be no need to keep this as a separate dictionary in the future. But in its early draft, it also allows us to write `straw man' definitions that can be directly criticised on grounds of lack of precision or error, without any commitment to maintain these draft ideas. This can be a more useful way of making progress than endlessly debating possible alternatives.

## Items needing discussion

### All-underscore aliases

This draft dictionary follows the DDLm canonical naming approach, _i.e._ category name separated from the data item identifier by a full point. Since DDLm allows aliases, I have also supplied an 'all-underscore' equivalent, but current COMCIFS practice discourages this for new data names. Does the NanED group have strong views on this?

### `_refine_diff.potential_*` data names

Lukas has suggested that these are needed since the typical items relating to features in the difference Fourier maps relate specifically to scattering density.

~~1. The existing core category REFINE_DIFF seems appropriate, but its textual description retains the 'density' specificity: _The CATEGORY of data items which specify the scattering density limits in a difference Fourier map after the structure has been refined. The RMS value is with respect to the arithmetic mean density, and is derived from summations over each grid point in the asymmetric unit of the cell._ The definition has been reworded to include 'electrostatic potential'. Is the new definition OK, or is it still too specific _i.e._ might there be other quantities represented in a difference Fourier map that this category could also relate to?~~

~~2. The `_refine_diff.potential_*` definitions are modelled very closely on the 'density' ones. Too closely? Should the wordings be modified to a more correct terminology.~~

~~3. Lukas suggests units of 'volt' **or** 'electrons per angstrom' and calls for community discussion. In line with the principle of 'start with a concrete example', I have opted for 'electrons per angstrom'. If either is chosen, the file templ_enum.cif that the core dictionary imports will have to be updated - neither unit is currently allowed within the core dictionary.~~

~~4. We need to provide reasonable enumeration ranges for these quantities (depends on the units chosen, of course). Can Lukas suggest sensible ranges (ideally for both suggested units, so that we can switch to the 'volts'-based definitions if that is the later choice.~~

**UPDATE** Lukas agreed that the definitions of the existing `_refine_diff.density_`* items are OK for this purpose, but the units need to be changed for electron diffraction. DDLm permits this, and a Definition Method has been added to make the `_units.code` 'electrons_per_angstrom' in the case of electron diffraction. (A similar scaling, to 'femtometres_per_angstrom_cubed' was already in place for neutrons.)

### `_diffrn_measurement_method_precession` and `_diffrn_precession_angle`

Lukas is of the opinion that `_diffrn_measurement.method_precession` is unnecessary, because a non-zero value of `_diffrn.precession_angle` implies that precession occurs, and a flag indicating precession is useless if the angle is not supplied. At the moment, we have retained `_diffrn_measurement.method_precession` for two reasons: although apparently redundant if the precession angle is present, it can act as a check - if the precession flag is 'yes' but the angle is **not** given, that could trigger a useful ALERT. Secondly, we see the 'yes' flag as being read alongside the value of `_diffrn_measurement.integration` to give a more complete description of the measurement mode - _i.e._ when IUCr journals build an experimental table for the data collection technique, they can synthesize phrases such as "continuous rotation with precession", rather than having additional enumeration values for `_diffrn_measurement.integration`.