Vitrivr NG can be configured using a JSON configuration file, which can be found under `src/config.json`. The JSON structure reflects the parts of Vitrivr NG that are configured.

The individual settings are described in the following sections.

## Cineast API
The following settings can be used to configure communication with the Cineast API, which is required for Vitrivr NG in order to work.

**api.host:** IP address or resolvable hostname under which the WebSocket API is available.
* **Type:** string
* **Default:** '127.0.0.1'

**api.port:** Port at which the WebSocket API is listening.
* **Type:** number
* **Default:** 4567

**api.protocol_ws:** Protocol that should be used for communication with WebSocket API.
* **Type:** string
* **Default:** 'ws'
* **Values:** 'ws', 'wss'

**api.protocol_http:** Protocol that should be used fo communication with the RESTful API.
* **Type**: string
* **Default:** 'http'
* **Values:** 'http', 'https'

**api.protocol_http:** Interval in milliseconds at which the PingService should try to contact the Cineast WebSocket API.
* **Type:** number
* **Default:** 10000

## Resource endpoints
The following settings can be used to configure access to file resources like the original media files or dervied thumbnails. Even though these are not required for Vitrivr NG to work, it is highly recommended in order to provide a good user experience!

**Important:** Vitrivr NG expects a folder per media type (video, audio, image, model3d) under the respective base path. In the case of a media objects, the path stored in the database will be resolved against that media type folder. For thumbnails, the media type folder is followed by another folder named after the media object's ID. That folder then contains one or multiple thumbnails.

**resources.host_object:** URL /base path relative to which media object paths will be resolved.
* **Type:** string
* **Default:** 'http://localhost/vitrivr/objects'

**resources.host_thumbnails:** URL / base path relative to which thumbnail paths will be resolved.
* **Type:** string
* **Default:** 'http://localhost/vitrivr/thumbnails'

**resources.suffix_default:** Default suffix for thumbnail images. Thedot can be omitted.
* **Type:** string
* **Default:** 'jpg'

**resources.suffix:** An object that can be used to override the default suffix for preview images per media type. The object contains the media types (IMAGE, VIDEO, AUDIO and MODEL3D) as keys and the desired suffix as value. The dot can be omitted.
* **Type:** string
* **Default:** *NULL*
* **Example:** `{ IMAGE : "jpg", AUDIO : "jpg", VIDEO : "png", MODEL3D : "png" }`

## Active query modes
The following settings can be used to toggle query modes. This can be useful, if you want to restrict the functionality of Vitrivr NG to - for example - a few specific type of queries. Generally, *true* means that the respective feature is switched on whereas *false* means that it was switched off.

**queryContainerTypes.image:** Toggles Query-by-Example and Query-by-Sketch for images and video.
* **Type:** boolean
* **Default:** true

**queryContainerTypes.audio:** Toggles Query-by-Example for audio and video.
* **Type:** boolean
* **Default:** true

**queryContainerTypes.model3d:** Toggles Query-by-Example and Query-by-Sketch for 3D models,
* **Type:** boolean
* **Default:** true

**queryContainerTypes.motion:** Toggles Query-by-Sketch for motion in videos.
* **Type:** boolean
* **Default:** true

**queryContainerTypes.motion:** Toggles textual queries.
* **Type:** boolean
* **Default:** true

## VBS mode
The following settings can be used to toggle and configure the VBS (Video Browser Showdown) competition mode.

**vbs.active:** Switches the VBS competition mode on (true) or off (false).
* **Type:** boolean
* **Default:** false

**vbs.team:** The VBS team ID that should be used by Vitrivr NG when submitting results.
* **Type:** number
* **Default:** *NULL*

**vbs.endpoint:** The VBS API endpoint for submitting results.
* **Type:** string
* **Default:** *NULL*