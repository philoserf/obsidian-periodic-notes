# Reconfigure after a breaking change

We let the one vault we use this fork in be set up again. When we changed the settings for version 2 we dropped quarterly notes and opening a note at startup in the same release. There was no conversion of the old period settings.

We still read what we recognise. A bad folder needn't cost you a good format. Without a `granularities` object the periods get their defaults, though a valid week start survives.

## Considered Options

- **Migrate saved settings.** We used to carry import code and flags recording whether migration had run. For one installation it was less work to set the plugin up again.
