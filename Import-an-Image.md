To import an image on the doc page use the following partial code:

```
{{< img src="path/to/your/image" alt="Your image description" responsive="true" popup="true">}}
```

Available parameters are: 

* `src` - [*Required*]: Path to your image in the `src/images` of the documentation repo. The image path should match your current file path in `content` folder
* `alt` - [*Required*]: A short description of your image
* `responsive` - [*Required*]: If sets to **true**, allows the image to be responsive on all devices.
* `popup`- [*Optional*]: Default **true**. If sets to **true**, allows the image to be expanded on click.
* `width`- [*Optional*]: Override the width of your image, can be an absolute or relative value.
* `height`- [*Optional*]: Override the height of your image, can be an absolute or relative value.
