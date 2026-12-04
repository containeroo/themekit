# ThemeKit

ThemeKit provides shared palettes and strict YAML loading for Go applications.
It includes 16 embedded themes and supports custom themes that override built-in themes by name.

```go
catalog, err := themekit.Load(themekit.Files, "/path/to/custom/themes")
if err != nil {
    return err
}
theme, found := themekit.Find(catalog, "Light")
```

Pass an empty directory to use only the supplied filesystem. Custom files are loaded at startup; their filenames become theme names. Matching is case-insensitive, and custom themes replace built-in themes with the same name.
See the bundled YAML files for the required color fields. Color values must be quoted hexadecimal CSS colors, and unknown fields and duplicate keys are rejected.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
