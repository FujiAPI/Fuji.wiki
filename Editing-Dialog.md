This guide assumes you've already followed the steps in the [Mod Setup Basics](https://github.com/jasminegamedev/Fuji/wiki/Mod-Setup-Basics) page.

You can add custom dialog to your mods. The basic structure is shown below.

```json
{
	"<Dialog key - must be unique>": [
		{
			"Face": "<The face expression to be used for this line>",
			"Voice": "<The voice audio to be used for this line>",
			"Text": "<The text of this line>"
		},
	]
}
```

> [!TIP]
> Add line breaks to your dialog by writing `\n`

> [!IMPORTANT]
> If this is your first time using JSON, [use a validator!](https://jsonlint.com/)
>
> Using a validator will help you learn JSON and fix any issues before they break the game.

Save your dialog file as `Dialog.json` in your mod's folder. This will allow Fuji to see it.