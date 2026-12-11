# Nonlocal surface response: Feibelman d-parameters

## Overview

The optional argument `dparams` adds Feibelman's surface-response functions
$d_\perp$ and $d_\parallel$ to the boundary conditions of

- spheres, including multilayered spheres (`TMatrix.sphere`),
- infinite cylinders, including multilayered cylinders (`TMatrixC.cylinder`),
- planar interfaces and layered slabs (`SMatrices.interface`, `SMatrices.slab`).

With the default `dparams=None`, the standard local result is returned. See
{ref}`feibelman:Limitations` for chiral media.

## Theory

### Boundary conditions

Feibelman's mesoscopic boundary conditions replace the continuity of the tangential
fields at an interface with unit normal $\hat{\mathbf n}$:

$$
\Delta\mathbf E_\parallel = -\,d_\perp\,\nabla_\parallel\,\Delta E_\perp ,
\qquad
\Delta\mathbf H_\parallel = i\omega\,d_\parallel\,\Delta\mathbf D_\parallel\times\hat{\mathbf n} ,
$$

where $\Delta f = f_{\text{after}} - f_{\text{before}}$ is the jump across the interface
along $\hat{\mathbf n}$. Here $d_\perp$ is the centroid of the induced charge density and
$d_\parallel$ the centroid of the normal derivative of the tangential current density,
both measured from the interface (e.g. the jellium edge). The $d$-parameters are a
leading-order correction to the classical boundary conditions and are valid as long as
$|k\,d_{\perp,\parallel}| \ll 1$.

For a helicity wave $s=\pm1$ in a medium with wave number $k_s$, Ampère's law gives
$i\omega\mathbf D_s = -s\,k_s\,\mathbf H_s$. The boundary conditions are therefore
equivalent to the continuity of

$$
\mathbf E_\parallel + d_\perp\,\nabla_\parallel E_\perp ,
\qquad
\mathbf H_\parallel + s\,k_s\,d_\parallel\,\mathbf H_{s,\parallel}\times\hat{\mathbf n} ,
$$

evaluated on each side with that side's fields. For $d_\perp = d_\parallel = 0$, these
reduce to the usual continuity of $\mathbf E_\parallel$ and $\mathbf H_\parallel$.
treams imposes the boundary conditions in this helicity form.

### Sign convention

Feibelman's parameters are defined with the normal pointing **from the metal into the
dielectric**. In treams, the normal always points outward for spheres and cylinders
and along $+z$ for planar interfaces. So for each interface:

- **metal inside or below** (metal sphere or cylinder, metal substrate): pass $+d$.
- **metal outside or above** (metal shell around a dielectric core, top surface of a
  metal film): pass $-d$, flipping the sign of both the real and imaginary parts.

## The `dparams` argument

| Method | Interfaces |
|---|---|
| `TMatrix.sphere(..., dparams=None)` | `len(radii)`, inside → outside |
| `TMatrixC.cylinder(..., dparams=None)` | `len(radii)`, inside → outside |
| `SMatrices.interface(..., dparams=None)` | 1, bottom → top |
| `SMatrices.slab(..., dparams=None)` | `len(materials) - 1`, bottom → top |

- **Format:** one pair `(d_perp, d_par)` per interface, in the order listed above. For a
  single interface the pair can be given directly as a tuple, e.g.
  `dparams=(d_perp, d_par)`; for several interfaces as a list of tuples.
- **Units:** the values are complex and given in the same length unit as the radii and
  $1/k_0$.

## Example

```python
import treams

materials = [treams.Material(-6 + 1j), treams.Material(1.5)]
tm = treams.TMatrix.sphere(4, 0.05, 10, materials, dparams=(0.2 + 0.1j, 0))
```

A metal sphere of radius 10 in a dielectric, with $d_\perp = 0.2 + 0.1i$ and
$d_\parallel = 0$ in the same length unit. Since the metal is inside, the
$d$-parameters are passed with a positive sign.

## Relation to the first-order formulas

treams solves the boundary conditions above exactly. The results therefore also contain
terms with the product $d_\perp d_\parallel$. The closed-form coefficients in
Gonçalves *et al.* keep only terms linear in $d$. Both agree exactly when only one of the two parameters is nonzero, and
differ slightly when both are, within the accuracy of the first-order theory.

## Limitations

The Feibelman formalism considers interfaces between achiral media. Therefore, the
$d$-parameters are not applicable at interfaces with a chiral medium on either side.
Chiral media elsewhere in the structure, and chiral arrangements of achiral particles,
are supported.

## References

- P. J. Feibelman, "Surface electromagnetic fields",
  *Prog. Surf. Sci.* **12**, 287 (1982).
- Y. Yang *et al.*, "A general theoretical and experimental framework for nanoscale
  electromagnetism", *Nature* **576**, 248 (2019).
- P. A. D. Gonçalves, T. Christensen, N. Rivera, A.-P. Jauho, N. A. Mortensen and
  M. Soljačić, "Plasmon–emitter interactions at the nanoscale",
  *Nat. Commun.* **11**, 366 (2020).
