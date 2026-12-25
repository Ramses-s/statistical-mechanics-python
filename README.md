# Statistical mechanics with Python

**English** · [Español](README.es.md)

What sets the position of a peak? In a spin-1 paramagnet, doubling the field doubles the temperature of the heat capacity peak. In a two-dimensional radiation model, doubling the temperature halves the peak wavelength.

[Explore the calculations and six plots](statistical_mechanics.ipynb)

## Model results

| System | Numerical result |
|---|---|
| Classical relativistic gas | Entropy per particle rises from 7.99 to 38.37 in units of kB between 10⁴ and 10¹¹ K. |
| Spin 1 | Increasing the reduced field from 1 to 2 shifts the peak from T = 0.524 to 1.055. |
| 2D radiation | The peak moves from 1.469 µm to 0.732 µm as temperature rises from 2,500 to 5,000 K. |

Peak values come from the sampled grids. The notebook distinguishes reduced units from SI units and checks the spectrum against the analytical peak condition.

## Run locally

Run these commands from the project directory. The notebook saves three PNG figures in the working directory. Running it again overwrites files with the same names.

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook statistical_mechanics.ipynb
```
