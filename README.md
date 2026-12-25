<img src=".github/banner.jpg" alt="Galapedia, a Flutter app for learning about space, with the surface of Mercury" width="100%">

# Galapedia

| Mercury | |
| --- | --- |
| Gravity | 3.7 m/s² |
| Orbital speed | 47.36 km/s |
| Flattening | 0.0009 |
| One trip around the Sun | 87.97 Earth days |

That is the first page of a space guide for your phone, built in Flutter. Above the numbers sits a 3D Mercury that turns slowly and that you can spin yourself. Below them are the story of the planet's name and a small gallery. The home screen adds a fun fact: there is ice on Mercury, in craters that never see sunlight.

It is an early version. Mercury is the planet you can visit now, and Moons, Stars, Constellations, Favorite and Profile have their place in the menu but no content yet.

## Launching it

```sh
flutter pub get
flutter run
```

The Discovery tab is meant to show NASA's Astronomy Picture of the Day. For that, put your own key in `apiKey` in `lib/common/static.dart` (they are free at [api.nasa.gov](https://api.nasa.gov)). The tab doesn't show pictures yet: the code reads a list, and the API answers with a single item.

## Credits

The 3D planet is [Mercury enhanced color](https://sketchfab.com/3d-models/mercury-enhanced-color-5931d130a5204419b3323dd41f3506b1) by [kongle](https://sketchfab.com/minecraftnorge), under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/). It is shown with `model_viewer_plus`.
