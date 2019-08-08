To import an image on the doc page use the following partial code:

```
{{< img src="path/to/your/image" alt="Your image description" responsive="true">}}
```

Available parameters are: 

* `src` - [*Required*]: Path to your image in the `static/images` of the documentation repo. The image path should match your current file path in `content/en/` folder
* `alt` - [*Required*]: A short description of your image
* `responsive` - [*Required*]: If set to **true**, allows the image to be responsive on all devices.
* `href` - [*Optional*]: Set an href link for the image.
* `width`- [*Optional*]: Override the width of your image, can be an absolute or relative value.
* `height`- [*Optional*]: Override the height of your image, can be an absolute or relative value.
