<div align="center">

# iClothes

**A thrift store app prototype: a clothing showcase, favorites, a cart and a profile that shows the ecological impact of your purchases.**

[🇧🇷 Português](README.md) · 🇺🇸 English

[Portfolio](https://kiwizitos.vercel.app)

![Type](https://img.shields.io/badge/project-study-9B9B9B?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-02569B?style=flat-square)
![Status](https://img.shields.io/badge/status-finished%20prototype%20(2023)-6FCF97?style=flat-square)

</div>

> [!NOTE]
> **Study project.** UI prototype built in 2023 to practice Flutter. The store and its data are fictional, and the app is not a product in use.

## What it is

**iClothes** is an app prototype for a thrift store, a shop for second-hand clothes. The idea is to make buying used clothing as easy as in any regular store, and to show people the good it does: the profile includes a loyalty program and an ecological impact page.

It's a UI prototype. The items come from a fixed list inside the app, with no server or real payments.

## What you can do

- **Browse the showcase** in a grid, split by category (shirts, pants, dresses, shoes, accessories).
- **Search** for items.
- **Open an item** to see its details.
- **Favorite** items and build a **cart**.
- **Save your measurements** to make picking a size easier.
- In the profile: **personal info**, **loyalty program**, **ecological impact**, **coupons** and store information.

## Status

Prototype finished in 2023. No longer updated.

## How it's built

Built with **Flutter**, which produces Android and iOS apps from a single codebase. The project is organized by feature (`home`, `search`, `detail`, `profile`) and has its own theme, with colors and typography (Inter and Poppins) centralized in `lib/core/theme`.

| Part | Technology |
| --- | --- |
| Language and UI | Flutter, Dart |
| Structure | Feature folders, custom theme |
| Data | Item list in JSON (`assets/json/item_list.json`) |
| Extra components | flutter_svg, badges, expandable |

## Run it locally

The project targets Dart 2.18 (Flutter 3.3 to 3.7). With that Flutter version installed:

```sh
flutter pub get
flutter run
```

To run it on a current Flutter version, update the `sdk` constraint in `pubspec.yaml` to Dart 3 and upgrade the dependencies.

## License

Code under the [MIT License](LICENSE): it can be studied, copied and reused as long as the copyright notice is kept.

---

<sub>Made by **Matheus Pinheiro** ([@kiwizitos](https://github.com/kiwizitos)) · [Portfolio](https://kiwizitos.vercel.app) · [LinkedIn](https://linkedin.com/in/kiwizitos)</sub>
