## HSL Palette Generator

```js
function generatePalette(sat, sati, lit, liti) {
  for(var i=0, out=[], hue=rng()*360; i < 4; i++) {
    out.push([hue, sat, lit].join(','));
    hue += (11 + rng() * 60) % 360;
    lit += liti; sat += sati;            
  }
  return out;
}
generatePalette(10+rng()*25, 15+rng()*5,  15+rng()*20, 10+rng()*10)
```

This generates palettes such as these:

![f3](https://user-images.githubusercontent.com/1408749/75597989-bbac0b80-5a66-11ea-8444-5460728954ec.png)


## HSL Palette Generator (old notes n stuff)

Actually seems to give plausible results. TODO: Some way to vary the hue.

```js
function generatePalette(sat, sati, lit, liti) {
  for(var i = 0, out = [], hue = rng()*360; i < 4; i++) {
    out.push([hue, sat, lit].join(','));
    hue += (11 + rng() * 20) % 360;
    lit += liti; sat += sati;            
  }
  return out;
}

// Some good settings
//             (s,  si,  l,  li )
generatePalette( 15,  20, 20, 15)
generatePalette(100, -20, 20, 15)
generatePalette( 80, -10, 20, 15)
generatePalette( 85,  -7, 15, 18)
generatePalette( 10,  22, 25, 15)
generatePalette(39+rng()*5, 12, 12+rng()*45, 11+rng()*7)

24,15,18,14
10,15,19,17
24,20,26,13
10,15,23,15
30,15,27,13
15,17,23,17
50,14,32,13
15,19,28,14
45,13,32,13
15,15,19,13
10,12,17,19
15,20,23,16
25,15,15,12
35,18,35,11
40,15,33,13
99,-7,14,17
40,15,25,17
33,18,28,14
20,20,15,15
40,10,25,15
80,-7,25,15
45,15,25,15
10,15,40,11
25,15,35,12
```

## Normalizing RGB to HSL

Normalizes the HSL lightness of purely random RGB values for use in pixicon.
Ultimately not very effective for nice palettes.

TODO: What about color blending?

```js
// RGB2HSL
function rgb2hsl(a){var n,t,h=a[0]/255,r=a[1]/255,i=a[2]/255,
m=Math.min(h,r,i),M=Math.max(h,r,i),u=M-m;return M==m?n=0:h==
M?n=(r-i)/u:r==M?n=2+(i-h)/u:i==M&&(n=4+(h-r)/u),(n=Math.min(
60*n,360))<0&&(n+=360),t=(m+M)/2,[n,100*(M==m?0:t<=.5?u/(M+m)
:u/(2-M-m)),100*t]}

// Normalize RGB values in HSL space
function fix(a){return [a[0], a[1], 10 + a[2] % 65]}

cols = [
  fix(rgb2hsl([rng()*256, rng()*256, rng()*256])),
  fix(rgb2hsl([rng()*256, rng()*256, rng()*256])),
  fix(rgb2hsl([rng()*256, rng()*256, rng()*256])),
  fix(rgb2hsl([rng()*256, rng()*256, rng()*256])),
]
```