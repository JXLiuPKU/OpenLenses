# OpenLenses

OpenLenses contains 240 optical design tasks and 240 reference prescriptions in Zemax format.

## Dataset

[Tasks](data/tasks.jsonl) contains one JSON record per line. Match each task to its reference by filename. For example, the reference for the first task is [PRIME_0001b21a0fc496.zmx](data/references/prime/PRIME_0001b21a0fc496.zmx).

| Lens family | Tasks | Reference files |
| --- | ---: | --- |
| General prime | 100 | [prime](data/references/prime/) |
| Telephoto | 40 | [telephoto](data/references/telephoto/) |
| Wide-field | 40 | [widefield](data/references/widefield/) |
| Low-NA objective | 20 | [low-NA](data/references/low-NA/) |
| High-NA objective | 20 | [high-NA](data/references/high-NA/) |
| Zoom | 20 | [zoom](data/references/zoom/) |

Use the JSON record for the design requirements and the corresponding .zmx file for the original optical prescription. Use configuration 1 for single-setting tasks. Each zoom task uses three configurations of one system, ordered from shortest to longest focal length.

## Design and evaluation

Focal lengths, image half diagonals and coverslip thicknesses are in millimeters. Wavelengths are in micrometers. Use the three listed wavelengths and five radial field positions at 0%, 25%, 50%, 75% and 100% of the specified image half diagonal. The effective focal length tolerance is ±3%.

**Prime and zoom lenses.** Meet the F-number within ±5% at each setting. Compare the polychromatic RMS spot radius with the corresponding reference at the same field and setting. The limit is 1.2 times the reference, with one field at one setting allowed up to 2 times the reference across the entire task.

**Microscope objectives.** Use the reverse model with the specimen at the image plane. Use the F-number for initialization and meet the target NA within ±5%. Match the specified immersion medium. For oil, use the listed refractive index and Abbe number. A zero thickness means no coverslip. Otherwise the thickness tolerance is ±0.002 mm.

Objective prescriptions are design examples. For acceptance, apply the group limit to the polychromatic RMS spot radius at every field. The limit in micrometers is 0.61 × 0.54607 × Q50 / target NA. Q50 is 5.589247632445674 for the low group and 12.399217389309326 for the high group.

See [NOTICE.md](NOTICE.md) for attribution and terms.
