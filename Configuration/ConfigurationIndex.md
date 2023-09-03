# Configuration

Most things can be configured in the `config.json` file, that is placed in the same folder as the MatrixWeb application.

The config is in the json format and is updated with a restart of the application.

You can configure most screens and other features of the application in this file, the screen configs can be found [here](ScreensIndex).

Value type explained:

name | description | example
-----|-------------|--------
integer | a number without decimals places | `100`
float   | a number with decimal places | `10.5`
text    | just a text, can be anything | `"this is a text"`
Guid    | a [Guid](https://en.wikipedia.org/wiki/Universally_unique_identifier) | `"c02d5c1e-60d2-4d69-bea6-724dac72ab4e"`

## Application configs
- [internet connection](ConnectionConfig)
- [logging](LoggerConfig)