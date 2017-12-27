To import an image on the doc page use the following partial code:

```
{{< img src="path/to/your/image" alt="Your image description" responsive="true" popup="true">}}
```

Available parameters are: 

* `src` - [*Mandatory*]: Path to your image in the `src/images` of the documentation repo. The image path should match your current file path in `content` folder
* `alt` - [*Mandatory*]: A short description of your image
* `responsive` - [*Mandatory*]: If sets to **true**, allows image to be responsive on all devices.
* `popup`- [*Mandatory*]: If sets to **true**, allows image to be expanded on click.
* `width`- [*Optional*]: Override the width of your image, can be an absolute or relative value.
* `height`- [*Optional*]: Override the height of your image, can be an absolute or relative value.
