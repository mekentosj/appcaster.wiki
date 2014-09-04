## Authentication

HTTP basic authentication is used.  Users can be added and removed under _Clients_ in the administration area.

## Adding a build

Builds are added by posting JSON to `/apps/:url_slug/builds`.

The `:url_slug` option refers to an app's URL slug.  Apps can be added, removed, and edited in the administration area.

### Build JSON

```json
{
  "title" : "$title",
  "filename": "$fileName",
  "identifier": "123",
  "version": "3.0.16",
  "version_string": "Papers 3.0.16",
  "minimum_system_version": "10.6.0",
  "length": "$fileSize",
  "download_url": "$downloadUrl$fileName",
  "signature": "$dsaSignature"
}
```

The fields in the posted JSON are what gets saved to the database, and will be used to generate the Sparkle feed.

* `identifier`: isn't currently used.
* `version`: Must be unique per-app.
* `download_url`: The URL to the location of the application's binary.
* `signature`: Used by Sparkle to verify binaries.

All of these fields can be edited in the administration area.  The administration area also allows release notes to be edited.

### Example

This is taken from my [example upload script](https://github.com/mekentosj/appcaster/blob/master/bin/upload) that includes Sparkle signature generation.

```sh
buildJson=$(cat <<SETVAR
{
  "title" => "$title",
  "filename": "$fileName",
  "identifier": "123",
  "version": "3.0.16",
  "version_string": "Papers 3.0.16",
  "minimum_system_version": "10.6.0",
  "length": "$fileSize",
  "download_url": "$downloadUrl$fileName",
  "signature": "$dsaSignature"
}
SETVAR)

curl -H "Content-Type: application/json" \
  -X POST -d "$buildJson" \
  $uploadUrl
```