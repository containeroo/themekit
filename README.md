# ThemeKit

ThemeKit provides shared palettes and strict YAML loading for Go applications.
It includes 16 embedded themes and supports custom themes that override built-in themes by name.

## Load the built-in themes

Pass `themekit.Files` and an empty custom directory to load the embedded catalog:

```go
catalog, err := themekit.Load(themekit.Files, "")
if err != nil {
    return err
}
```

## Add or override themes

Pass a directory to load its YAML files alongside the built-in themes:

```go
catalog, err := themekit.Load(themekit.Files, "/config/themes")
if err != nil {
    return err
}
```

Each filename without `.yaml` becomes the theme name. For example, `Ocean.yaml` adds an Ocean theme, while `Dark.yaml` replaces the built-in Dark theme.
Names are matched case-insensitively. ThemeKit reads files each time `Load` is called; applications that load themes only at startup must restart or reload their catalog after changes.

Copy a [bundled palette](themes/Dark.yaml) as a starting point. Every semantic color is required and must be a quoted hexadecimal CSS color (`#RGB`, `#RGBA`, `#RRGGBB`, or `#RRGGBBAA`). The `color_scheme` must be `light` or `dark`. Unknown fields, duplicate keys, and invalid values are rejected.

## Find a theme

Lookups are case-insensitive. Handle a missing name before using the result:

```go
theme, found := themekit.Find(catalog, "dark")
if !found {
    return fmt.Errorf("theme not found")
}
fmt.Println(theme.Title, theme.Colors.Background)
```

## Handle validation errors

The loader wraps validation errors with the filename and color field. Use
`errors.Is` to identify missing and invalid colors without parsing the message:

```go
catalog, err := themekit.Load(themekit.Files, "/config/themes")
if err != nil {
    switch {
    case errors.Is(err, themekit.ErrMissingColor):
        return fmt.Errorf("a required theme color is missing: %w", err)
    case errors.Is(err, themekit.ErrInvalidColor):
        return fmt.Errorf("a theme color is invalid: %w", err)
    default:
        return err
    }
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
