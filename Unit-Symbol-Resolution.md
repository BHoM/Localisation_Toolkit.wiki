# Unit Symbol Resolution

`Query.ResolveUnit`, `Convert.FromUnit` and `Convert.ToUnit` let you convert a value between SI and a named unit using its everyday symbol — `"mm"`, `"kN"`, `"MPa"` — instead of a BHoM enum. This page explains where those symbols come from and how the three methods use them.

## Quick example

```csharp
using BH.Engine.Units;

double siValue = 12.0.FromUnit("mm");   // 0.012  (metres)
double back    = siValue.ToUnit("mm");  // 12     (millimetres, round trip)

double bad = 12.0.FromUnit("MM");       // NaN - unrecognised, symbols are case-sensitive
```

If the symbol is empty or `"-"`, the value is returned unchanged (treated as dimensionless).

## Where the symbols come from

The symbol list is **not** hand-written anywhere in this repo. It's built automatically from [UnitsNet](https://github.com/angularsen/UnitsNet)'s own abbreviation data the first time it's needed, in [`ResolveUnit.cs`](../blob/develop/Units_Engine/Query/ResolveUnit.cs):

1. [`m_SIUnits`](../blob/develop/Units_Engine/Query/ResolveUnit.cs#L171) is a short list we maintain by hand — one entry per quantity, naming which UnitsNet unit counts as "SI" for that quantity in BHoM (e.g. `LengthUnit.Meter` for Length). This is the only place SI is decided; everything else is discovered.
2. For each entry, `BuildUnitTable()` asks UnitsNet for every unit belonging to that quantity (e.g. every `LengthUnit` value: `Meter`, `Millimeter`, `Foot`, `Inch`, ...).
3. For each of those units, it asks UnitsNet's abbreviation cache what symbol strings map to it (e.g. `Millimeter` → `"mm"`).
4. Each symbol is stored once, paired with **both** the unit it means and the SI unit for its quantity — e.g. `"mm"` → (`Millimeter`, SI = `Meter`).

Because this list comes from UnitsNet directly, it grows or shrinks automatically whenever the [UnitsNet package version](../blob/develop/Units_Engine/Units_Engine.csproj) is updated — nobody needs to maintain it by hand.

A handful of symbols are claimed by more than one quantity (e.g. `"t"` is both a tonne and a teaspoon abbreviation upstream). Where UnitsNet's own precedence would give an unhelpful answer for building engineering, [`ResolveUnit.cs`](../blob/develop/Units_Engine/Query/ResolveUnit.cs#L93-L101) overrides it explicitly:

| Symbol | Resolves to (not) |
|---|---|
| `t` | `Mass.Tonne` (not `Volume.MetricTeaspoon`) |
| `h` | `Duration.Hour` (not `Length.Hand`) |
| `min` | `Duration.Minute` (not `Angle.Arcminute`) |
| `sec` | `Duration.Second` (not `Angle.Arcsecond`) |

A few torque symbols UnitsNet doesn't publish at all (`Nm`, `N.m`, `kNm`, `kN.m`) are also added by hand in the same file.

## How the three methods use it

```
"mm"  ──ResolveUnit──▶  UnitSpec { Unit = Millimeter, SIUnit = Meter, QuantityName = "Length" }
                                │
                    FromUnit ───┼─── UnitConverter.Convert(value, Millimeter, Meter)
                    ToUnit   ───┘─── UnitConverter.Convert(value, Meter, Millimeter)
```

- **`ResolveUnit(symbol)`** looks the symbol up in the generated table and returns a [`UnitSpec`](../blob/develop/Units_oM/UnitSpec.cs) — the resolved unit, the SI unit for its quantity, and the quantity's name (for error messages). Returns `null`, and records an error, if the symbol isn't recognised.
- **`FromUnit(value, symbol)`** resolves the symbol, then calls UnitsNet's `UnitConverter.Convert(value, resolvedUnit, siUnit)`. The actual arithmetic (e.g. the ×1/1000 for mm → m) is entirely UnitsNet's — this repo never stores or computes a conversion factor itself.
- **`ToUnit(siValue, symbol)`** is the same call with the two units swapped.

## Supported quantities and symbols

706 symbols across 22 quantities, as currently published by UnitsNet 5.55.0. Expand a quantity to see its symbols and what each resolves to.

<details>
<summary><b>Acceleration</b> — 21 symbols (SI: <code>MeterPerSecondSquared</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `cm/s2` | CentimeterPerSecondSquared |
| `cm/s²` | CentimeterPerSecondSquared |
| `dm/s2` | DecimeterPerSecondSquared |
| `dm/s²` | DecimeterPerSecondSquared |
| `ft/s2` | FootPerSecondSquared |
| `ft/s²` | FootPerSecondSquared |
| `in/s2` | InchPerSecondSquared |
| `in/s²` | InchPerSecondSquared |
| `km/s2` | KilometerPerSecondSquared |
| `km/s²` | KilometerPerSecondSquared |
| `kn/h` | KnotPerHour |
| `kn/min` | KnotPerMinute |
| `kn/s` | KnotPerSecond |
| `m/s2` | MeterPerSecondSquared |
| `m/s²` | MeterPerSecondSquared |
| `mm/s2` | MillimeterPerSecondSquared |
| `mm/s²` | MillimeterPerSecondSquared |
| `nm/s2` | NanometerPerSecondSquared |
| `nm/s²` | NanometerPerSecondSquared |
| `µm/s2` | MicrometerPerSecondSquared |
| `µm/s²` | MicrometerPerSecondSquared |

</details>

<details>
<summary><b>Angle</b> — 20 symbols (SI: <code>Radian</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `amin` | Arcminute |
| `arcmin` | Arcminute |
| `arcsec` | Arcsecond |
| `asec` | Arcsecond |
| `crad` | Centiradian |
| `deg` | Degree |
| `drad` | Deciradian |
| `mdeg` | Millidegree |
| `mrad` | Milliradian |
| `m°` | Millidegree |
| `ndeg` | Nanodegree |
| `nrad` | Nanoradian |
| `n°` | Nanodegree |
| `r` | Revolution |
| `rad` | Radian |
| `sin(θ)` | Tilt |
| `°` | Degree |
| `µdeg` | Microdegree |
| `µrad` | Microradian |
| `µ°` | Microdegree |

</details>

<details>
<summary><b>Area</b> — 26 symbols (SI: <code>SquareMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `ac` | Acre |
| `cm2` | SquareCentimeter |
| `cm²` | SquareCentimeter |
| `dm2` | SquareDecimeter |
| `dm²` | SquareDecimeter |
| `ft2` | SquareFoot |
| `ft2 (US)` | UsSurveySquareFoot |
| `ft²` | SquareFoot |
| `ft² (US)` | UsSurveySquareFoot |
| `ha` | Hectare |
| `in2` | SquareInch |
| `in²` | SquareInch |
| `km2` | SquareKilometer |
| `km²` | SquareKilometer |
| `m2` | SquareMeter |
| `mi2` | SquareMile |
| `mi²` | SquareMile |
| `mm2` | SquareMillimeter |
| `mm²` | SquareMillimeter |
| `m²` | SquareMeter |
| `nmi2` | SquareNauticalMile |
| `nmi²` | SquareNauticalMile |
| `yd2` | SquareYard |
| `yd²` | SquareYard |
| `µm2` | SquareMicrometer |
| `µm²` | SquareMicrometer |

</details>

<details>
<summary><b>AreaMomentOfInertia</b> — 18 symbols (SI: <code>MeterToTheFourth</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `cm4` | CentimeterToTheFourth |
| `cm^4` | CentimeterToTheFourth |
| `cm⁴` | CentimeterToTheFourth |
| `dm4` | DecimeterToTheFourth |
| `dm^4` | DecimeterToTheFourth |
| `dm⁴` | DecimeterToTheFourth |
| `ft4` | FootToTheFourth |
| `ft^4` | FootToTheFourth |
| `ft⁴` | FootToTheFourth |
| `in4` | InchToTheFourth |
| `in^4` | InchToTheFourth |
| `in⁴` | InchToTheFourth |
| `m4` | MeterToTheFourth |
| `m^4` | MeterToTheFourth |
| `mm4` | MillimeterToTheFourth |
| `mm^4` | MillimeterToTheFourth |
| `mm⁴` | MillimeterToTheFourth |
| `m⁴` | MeterToTheFourth |

</details>

<details>
<summary><b>CoefficientOfThermalExpansion</b> — 9 symbols (SI: <code>PerKelvin</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `1/K` | InverseKelvin |
| `1/°C` | InverseDegreeCelsius |
| `1/°F` | InverseDegreeFahrenheit |
| `K⁻¹` | PerKelvin |
| `ppm/K` | PpmPerKelvin |
| `ppm/°C` | PpmPerDegreeCelsius |
| `ppm/°F` | PpmPerDegreeFahrenheit |
| `°C⁻¹` | PerDegreeCelsius |
| `°F⁻¹` | PerDegreeFahrenheit |

</details>

<details>
<summary><b>Density</b> — 85 symbols (SI: <code>KilogramPerCubicMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `cg/L` | CentigramPerLiter |
| `cg/dl` | CentigramPerDeciliter |
| `cg/ml` | CentigramPerMilliliter |
| `dg/L` | DecigramPerLiter |
| `dg/dl` | DecigramPerDeciliter |
| `dg/ml` | DecigramPerMilliliter |
| `fg/L` | FemtogramPerLiter |
| `fg/dl` | FemtogramPerDeciliter |
| `fg/ml` | FemtogramPerMilliliter |
| `g/L` | GramPerLiter |
| `g/cm3` | GramPerCubicCentimeter |
| `g/cm³` | GramPerCubicCentimeter |
| `g/dl` | GramPerDeciliter |
| `g/ft3` | GramPerCubicFoot |
| `g/ft³` | GramPerCubicFoot |
| `g/in3` | GramPerCubicInch |
| `g/in³` | GramPerCubicInch |
| `g/m3` | GramPerCubicMeter |
| `g/ml` | GramPerMilliliter |
| `g/mm3` | GramPerCubicMillimeter |
| `g/mm³` | GramPerCubicMillimeter |
| `g/m³` | GramPerCubicMeter |
| `kg/cm3` | KilogramPerCubicCentimeter |
| `kg/cm³` | KilogramPerCubicCentimeter |
| `kg/l` | KilogramPerLiter |
| `kg/m3` | KilogramPerCubicMeter |
| `kg/mm3` | KilogramPerCubicMillimeter |
| `kg/mm³` | KilogramPerCubicMillimeter |
| `kg/m³` | KilogramPerCubicMeter |
| `kip/ft3` | KilopoundPerCubicFoot |
| `kip/ft³` | KilopoundPerCubicFoot |
| `kip/in3` | KilopoundPerCubicInch |
| `kip/in³` | KilopoundPerCubicInch |
| `kip/yd3` | KilopoundPerCubicYard |
| `kip/yd³` | KilopoundPerCubicYard |
| `lb/cm3` | PoundPerCubicCentimeter |
| `lb/cm³` | PoundPerCubicCentimeter |
| `lb/ft3` | PoundPerCubicFoot |
| `lb/ft³` | PoundPerCubicFoot |
| `lb/in3` | PoundPerCubicInch |
| `lb/in³` | PoundPerCubicInch |
| `lb/m3` | PoundPerCubicMeter |
| `lb/mm3` | PoundPerCubicMillimeter |
| `lb/mm³` | PoundPerCubicMillimeter |
| `lb/m³` | PoundPerCubicMeter |
| `lb/yd3` | PoundPerCubicYard |
| `lb/yd³` | PoundPerCubicYard |
| `mg/L` | MilligramPerLiter |
| `mg/dl` | MilligramPerDeciliter |
| `mg/m3` | MilligramPerCubicMeter |
| `mg/ml` | MilligramPerMilliliter |
| `mg/m³` | MilligramPerCubicMeter |
| `ng/L` | NanogramPerLiter |
| `ng/dl` | NanogramPerDeciliter |
| `ng/ml` | NanogramPerMilliliter |
| `pg/L` | PicogramPerLiter |
| `pg/dl` | PicogramPerDeciliter |
| `pg/ml` | PicogramPerMilliliter |
| `ppg (U.S.)` | PoundPerUSGallon |
| `ppg (imp.)` | PoundPerImperialGallon |
| `slug/cm3` | SlugPerCubicCentimeter |
| `slug/cm³` | SlugPerCubicCentimeter |
| `slug/ft3` | SlugPerCubicFoot |
| `slug/ft³` | SlugPerCubicFoot |
| `slug/in3` | SlugPerCubicInch |
| `slug/in³` | SlugPerCubicInch |
| `slug/m3` | SlugPerCubicMeter |
| `slug/mm3` | SlugPerCubicMillimeter |
| `slug/mm³` | SlugPerCubicMillimeter |
| `slug/m³` | SlugPerCubicMeter |
| `t/cm3` | TonnePerCubicCentimeter |
| `t/cm³` | TonnePerCubicCentimeter |
| `t/ft3` | TonnePerCubicFoot |
| `t/ft³` | TonnePerCubicFoot |
| `t/in3` | TonnePerCubicInch |
| `t/in³` | TonnePerCubicInch |
| `t/m3` | TonnePerCubicMeter |
| `t/mm3` | TonnePerCubicMillimeter |
| `t/mm³` | TonnePerCubicMillimeter |
| `t/m³` | TonnePerCubicMeter |
| `µg/L` | MicrogramPerLiter |
| `µg/dl` | MicrogramPerDeciliter |
| `µg/m3` | MicrogramPerCubicMeter |
| `µg/ml` | MicrogramPerMilliliter |
| `µg/m³` | MicrogramPerCubicMeter |

</details>

<details>
<summary><b>Duration</b> — 43 symbols (SI: <code>Second</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `d` | Day |
| `day` | Day |
| `days` | Day |
| `h` | Hour |
| `hour` | Hour |
| `hours` | Hour |
| `hr` | Hour |
| `hrs` | Hour |
| `jyear` | JulianYear |
| `jyears` | JulianYear |
| `jyr` | JulianYear |
| `min` | Minute |
| `minute` | Minute |
| `minutes` | Minute |
| `mo` | Month30 |
| `month` | Month30 |
| `months` | Month30 |
| `ms` | Millisecond |
| `msec` | Millisecond |
| `msecond` | Millisecond |
| `mseconds` | Millisecond |
| `msecs` | Millisecond |
| `ns` | Nanosecond |
| `nsec` | Nanosecond |
| `nsecond` | Nanosecond |
| `nseconds` | Nanosecond |
| `nsecs` | Nanosecond |
| `s` | Second |
| `sec` | Second |
| `second` | Second |
| `seconds` | Second |
| `secs` | Second |
| `week` | Week |
| `weeks` | Week |
| `wk` | Week |
| `year` | Year365 |
| `years` | Year365 |
| `yr` | Year365 |
| `µs` | Microsecond |
| `µsec` | Microsecond |
| `µsecond` | Microsecond |
| `µseconds` | Microsecond |
| `µsecs` | Microsecond |

</details>

<details>
<summary><b>ElectricConductivity</b> — 6 symbols (SI: <code>SiemensPerMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `S/cm` | SiemensPerCentimeter |
| `S/ft` | SiemensPerFoot |
| `S/in` | SiemensPerInch |
| `S/m` | SiemensPerMeter |
| `mS/cm` | MillisiemensPerCentimeter |
| `µS/cm` | MicrosiemensPerCentimeter |

</details>

<details>
<summary><b>Energy</b> — 40 symbols (SI: <code>Joule</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `BTU` | BritishThermalUnit |
| `Dth (E.C.)` | DecathermEc |
| `Dth (U.S.)` | DecathermUs |
| `Dth (imp.)` | DecathermImperial |
| `GBTU` | GigabritishThermalUnit |
| `GJ` | Gigajoule |
| `GWd` | GigawattDay |
| `GWh` | GigawattHour |
| `GeV` | GigaelectronVolt |
| `J` | Joule |
| `MBTU` | MegabritishThermalUnit |
| `MJ` | Megajoule |
| `MWd` | MegawattDay |
| `MWh` | MegawattHour |
| `Mcal` | Megacalorie |
| `MeV` | MegaelectronVolt |
| `PJ` | Petajoule |
| `TJ` | Terajoule |
| `TWd` | TerawattDay |
| `TWh` | TerawattHour |
| `TeV` | TeraelectronVolt |
| `Wd` | WattDay |
| `Wh` | WattHour |
| `cal` | Calorie |
| `eV` | ElectronVolt |
| `erg` | Erg |
| `ft·lb` | FootPound |
| `hp·h` | HorsepowerHour |
| `kBTU` | KilobritishThermalUnit |
| `kJ` | Kilojoule |
| `kWd` | KilowattDay |
| `kWh` | KilowattHour |
| `kcal` | Kilocalorie |
| `keV` | KiloelectronVolt |
| `mJ` | Millijoule |
| `nJ` | Nanojoule |
| `th (E.C.)` | ThermEc |
| `th (U.S.)` | ThermUs |
| `th (imp.)` | ThermImperial |
| `µJ` | Microjoule |

</details>

<details>
<summary><b>Force</b> — 20 symbols (SI: <code>Newton</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `MN` | Meganewton |
| `N` | Newton |
| `Ton` | TonneForce |
| `daN` | Decanewton |
| `dyn` | Dyn |
| `k` | KilopoundForce |
| `kN` | Kilonewton |
| `kgf` | KilogramForce |
| `kip` | KilopoundForce |
| `kipf` | KilopoundForce |
| `kp` | KiloPond |
| `lbf` | PoundForce |
| `mN` | Millinewton |
| `ozf` | OunceForce |
| `pdl` | Poundal |
| `short tons-force` | ShortTonForce |
| `t (US)f` | ShortTonForce |
| `tf` | TonneForce |
| `tf (short)` | ShortTonForce |
| `µN` | Micronewton |

</details>

<details>
<summary><b>ForcePerLength</b> — 42 symbols (SI: <code>NewtonPerMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `MN/cm` | MeganewtonPerCentimeter |
| `MN/m` | MeganewtonPerMeter |
| `MN/mm` | MeganewtonPerMillimeter |
| `N/cm` | NewtonPerCentimeter |
| `N/m` | NewtonPerMeter |
| `N/mm` | NewtonPerMillimeter |
| `cN/cm` | CentinewtonPerCentimeter |
| `cN/m` | CentinewtonPerMeter |
| `cN/mm` | CentinewtonPerMillimeter |
| `dN/cm` | DecinewtonPerCentimeter |
| `dN/m` | DecinewtonPerMeter |
| `dN/mm` | DecinewtonPerMillimeter |
| `daN/cm` | DecanewtonPerCentimeter |
| `daN/m` | DecanewtonPerMeter |
| `daN/mm` | DecanewtonPerMillimeter |
| `k/ft` | KilopoundForcePerFoot |
| `k/in` | KilopoundForcePerInch |
| `kN/cm` | KilonewtonPerCentimeter |
| `kN/m` | KilonewtonPerMeter |
| `kN/mm` | KilonewtonPerMillimeter |
| `kgf/cm` | KilogramForcePerCentimeter |
| `kgf/m` | KilogramForcePerMeter |
| `kgf/mm` | KilogramForcePerMillimeter |
| `kip/ft` | KilopoundForcePerFoot |
| `kip/in` | KilopoundForcePerInch |
| `kipf/ft` | KilopoundForcePerFoot |
| `kipf/in` | KilopoundForcePerInch |
| `lbf/ft` | PoundForcePerFoot |
| `lbf/in` | PoundForcePerInch |
| `lbf/yd` | PoundForcePerYard |
| `mN/cm` | MillinewtonPerCentimeter |
| `mN/m` | MillinewtonPerMeter |
| `mN/mm` | MillinewtonPerMillimeter |
| `nN/cm` | NanonewtonPerCentimeter |
| `nN/m` | NanonewtonPerMeter |
| `nN/mm` | NanonewtonPerMillimeter |
| `tf/cm` | TonneForcePerCentimeter |
| `tf/m` | TonneForcePerMeter |
| `tf/mm` | TonneForcePerMillimeter |
| `µN/cm` | MicronewtonPerCentimeter |
| `µN/m` | MicronewtonPerMeter |
| `µN/mm` | MicronewtonPerMillimeter |

</details>

<details>
<summary><b>Length</b> — 49 symbols (SI: <code>Meter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `'` | Foot |
| `A` | Angstrom |
| `DM` | DataMile |
| `Gm` | Gigameter |
| `Mly` | MegalightYear |
| `Mm` | Megameter |
| `Mpc` | Megaparsec |
| `NM` | NauticalMile |
| `R⊙` | SolarRadius |
| `au` | AstronomicalUnit |
| `ch` | Chain |
| `cm` | Centimeter |
| `dam` | Decameter |
| `dm` | Decimeter |
| `fathom` | Fathom |
| `fm` | Femtometer |
| `ft` | Foot |
| `ftUS` | UsSurveyFoot |
| `hh` | Hand |
| `hm` | Hectometer |
| `in` | Inch |
| `k'` | Kilofoot |
| `kft` | Kilofoot |
| `kly` | KilolightYear |
| `km` | Kilometer |
| `kpc` | Kiloparsec |
| `kyd` | Kiloyard |
| `k′` | Kilofoot |
| `ly` | LightYear |
| `m` | Meter |
| `mi` | Mile |
| `mil` | Mil |
| `mm` | Millimeter |
| `nm` | Nanometer |
| `nmi` | NauticalMile |
| `pc` | Parsec |
| `pica` | DtpPica |
| `pm` | Picometer |
| `pt` | DtpPoint |
| `shackle` | Shackle |
| `twip` | Twip |
| `ua` | AstronomicalUnit |
| `yd` | Yard |
| `µin` | Microinch |
| `µm` | Micrometer |
| `Å` | Angstrom |
| `′` | Foot |
| `″` | Inch |

</details>

<details>
<summary><b>Mass</b> — 35 symbols (SI: <code>Kilogram</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `Mlb` | Megapound |
| `Mlbm` | Megapound |
| `Mlbs` | Megapound |
| `Mt` | Megatonne |
| `M⊙` | SolarMass |
| `M☉` | SolarMass |
| `ST` | ShortTon |
| `cg` | Centigram |
| `cwt` | LongHundredweight |
| `dag` | Decagram |
| `dg` | Decigram |
| `em` | EarthMass |
| `fg` | Femtogram |
| `g` | Gram |
| `gr` | Grain |
| `hg` | Hectogram |
| `kg` | Kilogram |
| `klb` | Kilopound |
| `klbm` | Kilopound |
| `klbs` | Kilopound |
| `kt` | Kilotonne |
| `lb` | Pound |
| `lbm` | Pound |
| `lbs` | Pound |
| `long tn` | LongTon |
| `mg` | Milligram |
| `ng` | Nanogram |
| `oz` | Ounce |
| `pg` | Picogram |
| `short tn` | ShortTon |
| `slug` | Slug |
| `st` | Stone |
| `t` | Tonne |
| `t (short)` | ShortTon |
| `µg` | Microgram |

</details>

<details>
<summary><b>MassFraction</b> — 24 symbols (SI: <code>KilogramPerKilogram</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `%` | Percent |
| `% (w/w)` | Percent |
| `cg/g` | CentigramPerGram |
| `cg/kg` | CentigramPerKilogram |
| `dag/g` | DecagramPerGram |
| `dag/kg` | DecagramPerKilogram |
| `dg/g` | DecigramPerGram |
| `dg/kg` | DecigramPerKilogram |
| `g/g` | GramPerGram |
| `g/kg` | GramPerKilogram |
| `hg/g` | HectogramPerGram |
| `hg/kg` | HectogramPerKilogram |
| `kg/g` | KilogramPerGram |
| `kg/kg` | KilogramPerKilogram |
| `mg/g` | MilligramPerGram |
| `mg/kg` | MilligramPerKilogram |
| `ng/g` | NanogramPerGram |
| `ng/kg` | NanogramPerKilogram |
| `ppb` | PartPerBillion |
| `ppm` | PartPerMillion |
| `ppt` | PartPerTrillion |
| `µg/g` | MicrogramPerGram |
| `µg/kg` | MicrogramPerKilogram |
| `‰` | PartPerThousand |

</details>

<details>
<summary><b>Molality</b> — 3 symbols (SI: <code>MolePerKilogram</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `mmol/kg` | MillimolePerKilogram |
| `mol/g` | MolePerGram |
| `mol/kg` | MolePerKilogram |

</details>

<details>
<summary><b>Pressure</b> — 87 symbols (SI: <code>Pascal</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `GPa` | Gigapascal |
| `MN/m2` | MeganewtonPerSquareMeter |
| `MN/m²` | MeganewtonPerSquareMeter |
| `MPa` | Megapascal |
| `Mbar` | Megabar |
| `N/cm2` | NewtonPerSquareCentimeter |
| `N/cm²` | NewtonPerSquareCentimeter |
| `N/m2` | NewtonPerSquareMeter |
| `N/mm2` | NewtonPerSquareMillimeter |
| `N/mm²` | NewtonPerSquareMillimeter |
| `N/m²` | NewtonPerSquareMeter |
| `Pa` | Pascal |
| `at` | TechnicalAtmosphere |
| `atm` | Atmosphere |
| `bar` | Bar |
| `cbar` | Centibar |
| `cm wc` | CentimeterOfWaterColumn |
| `cm wg` | CentimeterOfWaterColumn |
| `cmH2O` | CentimeterOfWaterColumn |
| `cmH₂O` | CentimeterOfWaterColumn |
| `daPa` | Decapascal |
| `dbar` | Decibar |
| `dyn/cm2` | DynePerSquareCentimeter |
| `dyn/cm²` | DynePerSquareCentimeter |
| `ft of elevation` | FootOfElevation |
| `ft of head` | FootOfHead |
| `hPa` | Hectopascal |
| `inH2O` | InchOfWaterColumn |
| `inHg` | InchOfMercury |
| `inch wc` | InchOfWaterColumn |
| `kN/cm2` | KilonewtonPerSquareCentimeter |
| `kN/cm²` | KilonewtonPerSquareCentimeter |
| `kN/m2` | KilonewtonPerSquareMeter |
| `kN/mm2` | KilonewtonPerSquareMillimeter |
| `kN/mm²` | KilonewtonPerSquareMillimeter |
| `kN/m²` | KilonewtonPerSquareMeter |
| `kPa` | Kilopascal |
| `kbar` | Kilobar |
| `kgf/cm2` | KilogramForcePerSquareCentimeter |
| `kgf/cm²` | KilogramForcePerSquareCentimeter |
| `kgf/m2` | KilogramForcePerSquareMeter |
| `kgf/mm2` | KilogramForcePerSquareMillimeter |
| `kgf/mm²` | KilogramForcePerSquareMillimeter |
| `kgf/m²` | KilogramForcePerSquareMeter |
| `kipf/ft2` | KilopoundForcePerSquareFoot |
| `kipf/ft²` | KilopoundForcePerSquareFoot |
| `kipf/in2` | KilopoundForcePerSquareInch |
| `kipf/in²` | KilopoundForcePerSquareInch |
| `kipf/mil2` | KilopoundForcePerSquareMil |
| `kipf/mil²` | KilopoundForcePerSquareMil |
| `ksi` | KilopoundForcePerSquareInch |
| `lb/(in·s2)` | PoundPerInchSecondSquared |
| `lb/(in·s²)` | PoundPerInchSecondSquared |
| `lb/ft2` | PoundForcePerSquareFoot |
| `lb/ft²` | PoundForcePerSquareFoot |
| `lb/in2` | PoundForcePerSquareInch |
| `lb/in²` | PoundForcePerSquareInch |
| `lb/mil2` | PoundForcePerSquareMil |
| `lb/mil²` | PoundForcePerSquareMil |
| `lbm/(in·s2)` | PoundPerInchSecondSquared |
| `lbm/(in·s²)` | PoundPerInchSecondSquared |
| `lbs/mil2` | PoundForcePerSquareMil |
| `lbs/mil²` | PoundForcePerSquareMil |
| `m of elevation` | MeterOfElevation |
| `m of head` | MeterOfHead |
| `m wc` | MeterOfWaterColumn |
| `m wg` | MeterOfWaterColumn |
| `mH2O` | MeterOfWaterColumn |
| `mH₂O` | MeterOfWaterColumn |
| `mPa` | Millipascal |
| `mbar` | Millibar |
| `mm wc` | MillimeterOfWaterColumn |
| `mm wg` | MillimeterOfWaterColumn |
| `mmH2O` | MillimeterOfWaterColumn |
| `mmHg` | MillimeterOfMercury |
| `mmH₂O` | MillimeterOfWaterColumn |
| `psi` | PoundForcePerSquareInch |
| `tf/cm2` | TonneForcePerSquareCentimeter |
| `tf/cm²` | TonneForcePerSquareCentimeter |
| `tf/m2` | TonneForcePerSquareMeter |
| `tf/mm2` | TonneForcePerSquareMillimeter |
| `tf/mm²` | TonneForcePerSquareMillimeter |
| `tf/m²` | TonneForcePerSquareMeter |
| `torr` | Torr |
| `wc` | InchOfWaterColumn |
| `µPa` | Micropascal |
| `µbar` | Microbar |

</details>

<details>
<summary><b>Speed</b> — 37 symbols (SI: <code>MeterPerSecond</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `M` | Mach |
| `MACH` | Mach |
| `Ma` | Mach |
| `cm/h` | CentimeterPerHour |
| `cm/min` | CentimeterPerMinute |
| `cm/s` | CentimeterPerSecond |
| `dm/min` | DecimeterPerMinute |
| `dm/s` | DecimeterPerSecond |
| `ft/h` | FootPerHour |
| `ft/min` | FootPerMinute |
| `ft/s` | FootPerSecond |
| `ftUS/h` | UsSurveyFootPerHour |
| `ftUS/min` | UsSurveyFootPerMinute |
| `ftUS/s` | UsSurveyFootPerSecond |
| `in/h` | InchPerHour |
| `in/min` | InchPerMinute |
| `in/s` | InchPerSecond |
| `km/h` | KilometerPerHour |
| `km/min` | KilometerPerMinute |
| `km/s` | KilometerPerSecond |
| `kn` | Knot |
| `knot` | Knot |
| `knots` | Knot |
| `m/h` | MeterPerHour |
| `m/min` | MeterPerMinute |
| `m/s` | MeterPerSecond |
| `mm/h` | MillimeterPerHour |
| `mm/min` | MillimeterPerMinute |
| `mm/s` | MillimeterPerSecond |
| `mph` | MilePerHour |
| `nm/min` | NanometerPerMinute |
| `nm/s` | NanometerPerSecond |
| `yd/h` | YardPerHour |
| `yd/min` | YardPerMinute |
| `yd/s` | YardPerSecond |
| `µm/min` | MicrometerPerMinute |
| `µm/s` | MicrometerPerSecond |

</details>

<details>
<summary><b>Temperature</b> — 10 symbols (SI: <code>DegreeCelsius</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `K` | Kelvin |
| `T⊙` | SolarTemperature |
| `m°C` | MillidegreeCelsius |
| `°C` | DegreeCelsius |
| `°De` | DegreeDelisle |
| `°F` | DegreeFahrenheit |
| `°N` | DegreeNewton |
| `°R` | DegreeRankine |
| `°Ré` | DegreeReaumur |
| `°Rø` | DegreeRoemer |

</details>

<details>
<summary><b>TemperatureDelta</b> — 9 symbols (SI: <code>Kelvin</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `∆K` | Kelvin |
| `∆m°C` | MillidegreeCelsius |
| `∆°C` | DegreeCelsius |
| `∆°De` | DegreeDelisle |
| `∆°F` | DegreeFahrenheit |
| `∆°N` | DegreeNewton |
| `∆°R` | DegreeRankine |
| `∆°Ré` | DegreeReaumur |
| `∆°Rø` | DegreeRoemer |

</details>

<details>
<summary><b>Torque</b> — 29 symbols (SI: <code>NewtonMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `MN·cm` | MeganewtonCentimeter |
| `MN·m` | MeganewtonMeter |
| `MN·mm` | MeganewtonMillimeter |
| `Mlbf·ft` | MegapoundForceFoot |
| `Mlbf·in` | MegapoundForceInch |
| `N.m` | NewtonMeter |
| `Nm` | NewtonMeter |
| `N·cm` | NewtonCentimeter |
| `N·m` | NewtonMeter |
| `N·mm` | NewtonMillimeter |
| `gf·cm` | GramForceCentimeter |
| `gf·m` | GramForceMeter |
| `gf·mm` | GramForceMillimeter |
| `kN.m` | KilonewtonMeter |
| `kNm` | KilonewtonMeter |
| `kN·cm` | KilonewtonCentimeter |
| `kN·m` | KilonewtonMeter |
| `kN·mm` | KilonewtonMillimeter |
| `kgf·cm` | KilogramForceCentimeter |
| `kgf·m` | KilogramForceMeter |
| `kgf·mm` | KilogramForceMillimeter |
| `kipf·ft` | KilopoundForceFoot |
| `kipf·in` | KilopoundForceInch |
| `lbf·ft` | PoundForceFoot |
| `lbf·in` | PoundForceInch |
| `pdl·ft` | PoundalFoot |
| `tf·cm` | TonneForceCentimeter |
| `tf·m` | TonneForceMeter |
| `tf·mm` | TonneForceMillimeter |

</details>

<details>
<summary><b>TorquePerLength</b> — 21 symbols (SI: <code>NewtonMeterPerMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `MN·cm/m` | MeganewtonCentimeterPerMeter |
| `MN·m/m` | MeganewtonMeterPerMeter |
| `MN·mm/m` | MeganewtonMillimeterPerMeter |
| `Mlbf·ft/ft` | MegapoundForceFootPerFoot |
| `Mlbf·in/ft` | MegapoundForceInchPerFoot |
| `N·cm/m` | NewtonCentimeterPerMeter |
| `N·m/m` | NewtonMeterPerMeter |
| `N·mm/m` | NewtonMillimeterPerMeter |
| `kN·cm/m` | KilonewtonCentimeterPerMeter |
| `kN·m/m` | KilonewtonMeterPerMeter |
| `kN·mm/m` | KilonewtonMillimeterPerMeter |
| `kgf·cm/m` | KilogramForceCentimeterPerMeter |
| `kgf·m/m` | KilogramForceMeterPerMeter |
| `kgf·mm/m` | KilogramForceMillimeterPerMeter |
| `kipf·ft/ft` | KilopoundForceFootPerFoot |
| `kipf·in/ft` | KilopoundForceInchPerFoot |
| `lbf·ft/ft` | PoundForceFootPerFoot |
| `lbf·in/ft` | PoundForceInchPerFoot |
| `tf·cm/m` | TonneForceCentimeterPerMeter |
| `tf·m/m` | TonneForceMeterPerMeter |
| `tf·mm/m` | TonneForceMillimeterPerMeter |

</details>

<details>
<summary><b>Volume</b> — 72 symbols (SI: <code>CubicMeter</code>)</summary>

| Symbol | Resolves to |
|---|---|
| `Mft3` | MegacubicFoot |
| `Mft³` | MegacubicFoot |
| `Mgal (U.S.)` | MegausGallon |
| `Mgal (imp.)` | MegaimperialGallon |
| `Ml` | Megaliter |
| `UK pt` | ImperialPint |
| `ac-ft` | AcreFoot |
| `acre-feet` | AcreFoot |
| `acre-foot` | AcreFoot |
| `bbl` | OilBarrel |
| `bf` | BoardFoot |
| `bl (U.S.)` | UsBeerBarrel |
| `bl (imp.)` | ImperialBeerBarrel |
| `board feet` | BoardFoot |
| `board foot` | BoardFoot |
| `cl` | Centiliter |
| `cm3` | CubicCentimeter |
| `cm³` | CubicCentimeter |
| `dagal (U.S.)` | DecausGallon |
| `dal` | Decaliter |
| `dgal (U.S.)` | DeciusGallon |
| `dl` | Deciliter |
| `dm3` | CubicDecimeter |
| `dm³` | CubicDecimeter |
| `ft3` | CubicFoot |
| `ft³` | CubicFoot |
| `gal (U.S.)` | UsGallon |
| `gal (imp.)` | ImperialGallon |
| `hft3` | HectocubicFoot |
| `hft³` | HectocubicFoot |
| `hgal (U.S.)` | HectousGallon |
| `hl` | Hectoliter |
| `hm3` | CubicHectometer |
| `hm³` | CubicHectometer |
| `in3` | CubicInch |
| `in³` | CubicInch |
| `kft3` | KilocubicFoot |
| `kft³` | KilocubicFoot |
| `kgal (U.S.)` | KilousGallon |
| `kgal (imp.)` | KiloimperialGallon |
| `kl` | Kiloliter |
| `km3` | CubicKilometer |
| `km³` | CubicKilometer |
| `l` | Liter |
| `m3` | CubicMeter |
| `mi3` | CubicMile |
| `mi³` | CubicMile |
| `ml` | Milliliter |
| `mm3` | CubicMillimeter |
| `mm³` | CubicMillimeter |
| `m³` | CubicMeter |
| `nl` | Nanoliter |
| `oz (U.S.)` | UsOunce |
| `oz (imp.)` | ImperialOunce |
| `p` | ImperialPint |
| `pt (U.S.)` | UsPint |
| `pt (imp.)` | ImperialPint |
| `qt (U.S.)` | UsQuart |
| `qt (imp.)` | ImperialQuart |
| `t.` | MetricTeaspoon |
| `teaspoon` | MetricTeaspoon |
| `ts` | MetricTeaspoon |
| `ts.` | MetricTeaspoon |
| `tsp` | MetricTeaspoon |
| `tsp.` | MetricTeaspoon |
| `tspn` | MetricTeaspoon |
| `tspn.` | MetricTeaspoon |
| `yd3` | CubicYard |
| `yd³` | CubicYard |
| `µl` | Microliter |
| `µm3` | CubicMicrometer |
| `µm³` | CubicMicrometer |

</details>

---
*This list reflects UnitsNet 5.55.0's published abbreviations. Since it's generated at runtime, it will change automatically if that package version changes — regenerate it by calling `Query.ResolveUnit` for the symbols you care about, or by reading the private `m_UnitTable` field via reflection as done to produce this page.*
