## Connect raspberry pi camera module
To know how to connect, please follow [this page](https://www.raspberrypi.org/learning/getting-started-with-picamera/)

## Grab a picture and see it from ssh
First, login to the raspberry pi with `-X` option.
```bash
$ ssh -Y raspberry
```
raspberry is the name set in `~/.ssh/config`
### The Code
Then, make a python script.
```python
from picamera import PiCamera
from time import sleep

camera = PiCamera()

camera.start_preview(alpha=200)
sleep(5)
camera.capture('image.jpg')
camera.stop_preview()
```

### See with ssh
Run the script. An image file `image.jpg` should be made.
First, install `xli`
```bash
pi@raspberry$ sudo apt-get install xli
```
Then, see it by doing
```bash
xli image.jpg
```
