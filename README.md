<div align="center">

# ÁreaPro

**A Flutter app that turns measurements into material quantities and cost estimates for construction and renovation.**

<img src="https://img.shields.io/badge/Flutter-011356?style=flat-square&logo=flutter&logoColor=16E6FF" alt="Flutter">
<img src="https://img.shields.io/badge/Dart-011356?style=flat-square&logo=dart&logoColor=16E6FF" alt="Dart">
<img src="https://img.shields.io/badge/Material_3-011356?style=flat-square&logo=materialdesign&logoColor=16E6FF" alt="Material 3">
<a href="https://github.com/mateusprogrid/area-pro/releases/latest"><img src="https://img.shields.io/github/v/release/mateusprogrid/area-pro?style=flat-square&label=Release&labelColor=011356&color=4801FF" alt="Latest release"></a>
<a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-011356?style=flat-square&labelColor=011356&color=4801FF" alt="MIT License"></a>

<br><br>

<img src="./assets/screenshots/home.png" height="460" alt="Home screen with the three calculators">
<img src="./assets/screenshots/circle-form.png" height="460" alt="Circle calculator form">
<img src="./assets/screenshots/circle-result.png" height="460" alt="Result with area, material and estimated cost">

</div>

## About

Knowing that a floor measures 50 m² does not tell you how much flooring to buy. You still have to account for cuts and waste, then work out the cost.

ÁreaPro does it in one step. You choose a shape, enter the measurements and the material, and the app returns the area, the recommended quantity and the estimated cost.

## Features

- Calculators for rectangles, triangles and circles.
- A suggested waste margin for each material, which you can change.
- Cost estimate from an optional price per square meter.
- Input validation on every form.
- Material 3 interface in Portuguese.

| Material | Suggested waste |
| --- | ---: |
| Flooring | 10% |
| Wall covering | 12% |
| Paint | 5% |
| Wood | 15% |
| Custom | Set by the user |

## Example

A 10 m × 5 m floor, with a 10% margin, at R$ 85.00 per m²:

```text
Area                  50.00 m²
Recommended material  55.00 m²   area + waste margin
Estimated cost        R$ 4,675.00
```

## Getting started

You need [Flutter](https://docs.flutter.dev/get-started/install) installed. Run `flutter doctor` to check your setup.

```bash
git clone https://github.com/mateusprogrid/area-pro.git
cd area-pro
flutter pub get
flutter run
```

## Project structure

```text
lib/
├── main.dart                    App entry point and theme
└── screens/
    ├── home_screen.dart         Calculator selection
    ├── retangulo_screen.dart    Rectangle calculator
    ├── triangulo_screen.dart    Triangle calculator
    └── circulo_screen.dart      Circle calculator
```

## Roadmap

- Calculation history and saved projects.
- Quantities by box, liter or unit.
- Exportable estimates.
- English interface.
- Automated tests for the calculations.

## License

Available under the [MIT License](./LICENSE).

---

<div align="center">

Built by **Mateus Melo** · [Portfolio](https://hub.mateusmelo.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/mateus-melo-746818364/) · [GitHub](https://github.com/mateusprogrid)

</div>
