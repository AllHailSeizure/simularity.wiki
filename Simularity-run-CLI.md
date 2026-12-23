# Simularity run CLI

`simularity run` traces a square pinhole frame through a Kerr–Newman spacetime using the Cartesian Kerr–Schild engine. Mass is fixed at `M = 1` in geometrized units. The camera initially points inward. Use `simularity --help` for available commands and `simularity run --help` for flag help.

## Arguments and defaults

| Argument | JSON field | Default | Meaning |
| --- | --- | --- | --- |
| `--spin A` | `spin` | `0.0` | Signed dimensionless spin `a/M`, with `abs(A) < 1`. |
| `--charge Q` | `charge` | `0.0` | Signed dimensionless charge `Q/M`, with `A² + Q² ≤ 1`. |
| `--r R` | `r` | `10.0` | Boyer–Lindquist radius in units of `M`, strictly above `r₊/M = 1 + sqrt(1 − A² − Q²)`. |
| `--theta DEGREES` | `theta` | `90.0` | Boyer–Lindquist polar angle from 0° to 180°, including the poles. |
| `--phi DEGREES` | `phi` | `0.0` | Boyer–Lindquist azimuth. At a pole the engine uses its canonical axial frame. |
| `--observer MODEL` | `observer` | `"zamo"` | One of `zamo`, `static`, `infall`, `prograde`, `retrograde`, or `boost`. |
| `--beta BR BTHETA BPHI` | `beta` | `null` | Three velocity components in the local ZAMO frame, in units of light speed, with Euclidean norm less than 1. Required for `boost`. Use `null` for every other observer model. |
| `--size N` | `size` | `32` | Positive integer width and height in pixels. |
| `--fov DEGREES` | `fov` | `60.0` | Horizontal field of view, strictly between 0° and 180°. |
| `--yaw DEGREES` | `yaw` | `0.0` | Turns the camera about image up (local `−e_theta`), from inward toward local `+e_phi` for positive yaw. A yaw of 180° points outward. |
| `--disc` / `--no-disc` | `disc` | `false` | Enables or disables M5 thin-disc hit tracing. Disc mode requires M5 and zero charge. |
| `--disc-r-out R` | `disc_r_out` | `20.0` | Positive outer disc radius in units of `M`. When disc tracing is enabled, it must exceed the ISCO, which sets the inner edge. |
| `--backend {cpp,python}` | `backend` | `"cpp"` | Selects the native or Python integration backend. |
| `--rtol VALUE` | `rtol` | `1e-13` | Positive relative solver tolerance. |
| `--atol VALUE` | `atol` | `1e-14` | Positive absolute solver tolerance. |
| `--workers N` | `workers` | `1` | Positive integer native worker count. The Python backend runs serially. |
| `--config FILE.json` | | | Reads simulation settings from a versioned JSON file. |
| `--output-dir DIRECTORY` | | Current working directory | Creates the directory as needed and writes `fields.npz` and `config.json`, replacing earlier files with those names. |
| `-h`, `--help` | | | Displays help and exits. |

A static observer requires a timelike stationary worldline outside the ergosurface. Circular prograde and retrograde observers require the equatorial plane and a radius outside the corresponding photon orbit. The CLI checks the parameters and constructs the observer before integration.

## Examples

Trace a charged black hole with an inclined observer, replay the config, and override the frame size on a subsequent run.

```sh
simularity run --spin 0.7 --charge 0.2 --r 12 --theta 60 --size 32 --output-dir frame
simularity run --config frame/config.json --output-dir replay
simularity run --config frame/config.json --size 64 --output-dir larger
```

Trace an uncharged thin disc with its ISCO as inner edge and an outer edge at `30 M`.

```sh
simularity run --disc --spin 0.7 --r 20 --theta 70 --disc-r-out 30 --output-dir disc
```

## JSON schema version 1

The input is a flat UTF-8 JSON object with required integer `schema_version` equal to `1`. The simulation fields in the table are optional on input. Angles, radii, spin, charge, and tolerances are finite JSON numbers. `size` and `workers` are integers. `observer` and `backend` are strings. `beta` is `null` or a three-number array, and `disc` is a boolean. Unknown fields are rejected.

Built-in defaults fill missing fields. The JSON file supplies values for the fields it contains, and flags explicitly supplied on the command line override the corresponding fields. For example, `--no-disc` overrides `"disc": true`. To change a saved boost configuration to another observer, set its `beta` field to `null` as well. Output locations are chosen separately each time.

```json
{
  "schema_version": 1,
  "spin": 0.7,
  "charge": 0.2,
  "r": 12.0,
  "theta": 60.0,
  "size": 32
}
```

The emitted `config.json` includes every resolved simulation field and a `provenance` object with `package`, `version`, and `commit`. The commit is a Git SHA when available from a source checkout and `null` otherwise. On replay the CLI records provenance from the package executing the new run. Use the same package build and backend to reproduce a frame.

## Output archive

Load `fields.npz` with `numpy.load("fields.npz", allow_pickle=False)`. It embeds the resolved configuration as a scalar string named `config_json`.

- Sky runs save `ray_class`, sky angles `theta` and `phi` in radians, the frequency ratio `g`, `g4`, `temperature_ratio`, and `rgb`. The native backend also saves integration counts `n_steps` and `n_eval`. Physical sky fields use NaN for rays without an escape result.
- Disc runs save the `hit` mask, hit radius `r`, hit azimuth `phi` in radians, frequency ratio `g`, emission cosine `mu_em`, image order `order`, pinhole coordinates `x` and `y`, pixel solid angle `delta_omega`, and field of view `fov` in radians. A missed pixel has NaN hit coordinates, frequency ratio, and emission cosine.
