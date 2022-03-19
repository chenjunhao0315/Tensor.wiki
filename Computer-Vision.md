## Image I/O
Use `stb_image` library

### Load image
Load image from `*.jpg`, `*.png`, ...

* `load_image_pixel(filename);`    Load image from file and store the data in HWC format(**d = 3**)
* `load_image_rgb(filename);` Load image from file and store the data in NCHW format(**d = 4**)

```c++
auto img_hwc = otter::cv::load_image_pixel("hello_world.jpg");    // Memory format: HWC -> for tranditional image processing

auto img_nchw = otter::cv::load_image_rgb("hello_world.jpg");    // Memory format: NCHW -> for neural network input
```

### Save Image
Save image into `*.jpg`, `*.png`, `*.bmp`

* `save_image(img, filename);` Save image in `jpg` format for convience
* `save_image_jpg(img, filename, quality);`    Save image in `jpg` format
* `save_image_png(img, filename);`    Save image in `png` format
* `save_image_bmp(img, filename);`    Save image in `bmp` format

```c++
auto img = otter::cv::load_image_pixel("hello_world.jpg");    // Load image

otter::cv::save_image(img, "test");
```