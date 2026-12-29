# cap sync crash on an empty `<array/>` in Info.plist

> :warning:  :robot:  built with the help of Claude

Capacitor CLI 9.2.0, iOS.

## Reproduce

`ios/App/App/Info.plist` already contains the trigger (`<key>ReproList</key><array/>`).

```sh
npm install
npx cap sync ios
```

Result:

```
[fatal] TypeError: requiredElementsArray is not iterable
```

The command still prints `Sync finished` and exits with code 0.

To start from scratch, remove the `ios` folder, then:

```sh
npx cap add ios
plutil -insert ReproList -json '[]' ios/App/App/Info.plist
npx cap sync ios
```

## Control

Without the `ReproList` key, the same sync only warns `Configuration required`.

## Cause

`cordova-plugin-empty-array/plugin.xml` declares `<array>REPRO_LIST</array>` for `ReproList`.
`doesContainElements` (`cli/src/cordova.ts`) matches that childless array with the empty one in
`Info.plist`, then iterates over their children, which are `undefined`.
