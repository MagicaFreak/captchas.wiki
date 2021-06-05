### Basic Captcha
The basic captcha without any settings
```python
def test_basic_captcha():
    captcha = CaptchaImage()
    captcha.create()
    captcha.image.save(f'../example/basic.png', format='PNG')
```
<img alt="Basic Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/basic.png" width=300px>

### Custom Color
The captcha with a custom color
```python
def test_color_captcha():
    captcha = CaptchaImage(color=(255, 0, 0))
    captcha.create()
    captcha.image.save(f'../example/color.png', format='PNG')
```
<img alt="Color Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/color.png" width=300px>

### Custom Text
The captcha with predefined text
```python
def test_text_captcha():
    captcha = CaptchaImage(text="MagicaFreak")
    captcha.create()
    captcha.image.save(f'../example/text.png', format='PNG')
```
<img alt="Text Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/text.png" width=300px>

### Generated Text
The captcha with a generated text with predefined length
```python
def test_generated_text_captcha():
    captcha = CaptchaImage(char_amount=6)
    captcha.create()
    captcha.image.save(f'../example/chars.png', format='PNG')
```
<img alt="Gernerated Text Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/chars.png" width=300px>

### Background RANDOM
The captcha with the background setting RANDOM
```python
def test_background_random_captcha():
    captcha = CaptchaImage(background=Background.RANDOM)
    captcha.create()
    captcha.image.save(f'../example/bg_random.png', format='PNG')
```
<img alt="Random Background Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/bg_random.png" width=300px>

### Background COLOR
The captcha with the background setting COLOR
```python
def test_background_color_captcha():
    captcha = CaptchaImage(background=Background.COLOR)
    captcha.create()
    captcha.image.save(f'../example/bg_color.png', format='PNG')
```
<img alt="Color Background Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/bg_color.png" width=300px>

### Background COLOR and custom color
The captcha with the background setting COLOR and a custom color
```python
def test_background_custom_color_captcha():
    captcha = CaptchaImage(background=Background.COLOR, color=(128, 0, 64))
    captcha.create()
    captcha.image.save(f'../example/bg_custom_color.png', format='PNG')
```
<img alt="Custom Color Background Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/bg_custom_color.png" width=300px>

### Distortion
The captcha with the distortion setting
```python
def test_distortion_captcha():
    captcha = CaptchaImage(distortion=True, font_size=50)
    captcha.create()
    captcha.image.save(f'../example/distortion.png', format='PNG')
```
<img alt="Distortion Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/distortion.png" width=300px>

### Lines
The captcha with random lines
```python
def test_lines_captcha():
    captcha = CaptchaImage(lines=4)
    captcha.create()
    captcha.image.save(f'../example/lines.png', format='PNG')
```
<img alt="Lines Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/lines.png" width=300px>

### Points
The captcha with random Points
```python
def test_points_captcha():
    captcha = CaptchaImage(points=4)
    captcha.create()
    captcha.image.save(f'../example/points.png', format='PNG')
```
<img alt="Points Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/points.png" width=300px>

### Frame
The captcha with a frame around it
```python
def test_frame_captcha():
    captcha = CaptchaImage(frame=True)
    captcha.create()
    captcha.image.save(f'../example/frame.png', format='PNG')
```
<img alt="Frame Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/frame.png" width=300px>

### Every Setting
The captcha with every setting turned on.(Without Overwrites)
```python
def test_everything_captcha():
    captcha = CaptchaImage(font_size=50, color=(255, 0, 128), text="MagicaFreak",
                           background=Background.RANDOM, distortion=True, lines=10,
                           points=15, frame=True)
    captcha.create()
    captcha.image.save(f'../example/everything.png', format='PNG')
```
<img alt="Everything Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/everything.png" width=300px>

### Overwrite Distortion
The captcha with an overwritten distortion function and distortion factor
```python
def test_overwrite_distortion_captcha():
    captcha = CaptchaImage(distortion=True)
    captcha.distortion = lambda x, a, w: a * cos(5 * pi * x * w + 400)
    captcha.create()
    captcha.image.save(f'../example/overwrite_distortion.png', format='PNG')

    captcha.distortion_factor = (0.5, 16)
    captcha.create()
    captcha.image.save(f'../example/overwrite_distortion_factor.png', format='PNG')
```
<img alt="Distortion Function Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/overwrite_distortion.png" width=300px>
<br>
<img alt="Distortion Factor and Function Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/overwrite_distortion_factor.png" width=300px>

### Overwrite Background RANDOM Colors
The captcha with overwritten colors for background RANDOM
```python
def test_overwrite_random_colors_captcha():
    captcha = CaptchaImage(background=Background.RANDOM)
    captcha.colors = [(255, 0, 0), (0, 255, 0), (0, 0, 255)]
    captcha.create()
    captcha.image.save(f'../example/overwrite_bg_random.png', format='PNG')
```
<img alt="Overwritten Background Captcha" src="https://raw.githubusercontent.com/MagicaFreak/captchas/main/example/overwrite_bg_random.png" width=300px>