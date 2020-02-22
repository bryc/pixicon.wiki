My hash icon adventures. Documenting my old code and techniques.

# 05/03/2017

I originally wrote a GitHub-like generator, with a very simple premise:

- A 32-bit hash is provided as input. 3 bytes of the hash represent the RGB colors.
- The 4th and final byte represents a 2x4 pixel pattern. This pattern is then mirrored horizontally.

![image](https://user-images.githubusercontent.com/1408749/74900596-55d8c900-536e-11ea-888c-b88ed1d1510b.png)

With only 8 pixels (2x4), it's even more limited than the 15 pixels (3x5) of GitHub. But it's a start. Colors aren't great and there is a 1 in 256 chance that a pattern will be completely empty.

Here is the code:

```html
<input placeholder='Type here'oninput=gen(hash(this.value),document.querySelector('canvas'))><br>
<canvas width=128 height=128></canvas><div id=o></div>
<script>
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen(q,cnv) {
    var ctx=cnv.getContext("2d");
    ctx.fillStyle = "#EEE", ctx.fillRect(0,0,160,160);
    ctx.fillStyle = "#"+(q>>>8).toString(16).padStart(6,0);
    for(var j = 0, s = 32; j < 4; j++)
    q & 2**(  j) && (ctx.fillRect(0,j*s,s,s), ctx.fillRect(3*s,j*s,s,s)),
    q & 2**(4+j) && (ctx.fillRect(s,j*s,s,s), ctx.fillRect(2*s,j*s,s,s));
}
gen(Math.random()*2**32, document.querySelector("canvas"));
for(var i=0; i<176; i++) {
    var c = document.createElement("canvas"); c.id='a'; c.width=128, c.height=128; 
    gen(Math.random()*2**32, c); document.querySelector("div#o").appendChild(c);
} 
</script>
<style>canvas#a{width:32;margin:4}
body{text-align:center;width:640;margin:auto;margin-top:9}</style>
```
Slightly modified version that does GitHub (3x5) identicons:
```html
<input placeholder='Type here'oninput=gen(hash(this.value),document.querySelector('canvas'))><br>
<canvas width=160 height=160></canvas><div id=o></div>
<script>
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen(q,cnv) {
    var ctx=cnv.getContext("2d");
    ctx.fillStyle = "#EEE", ctx.fillRect(0,0,160,160);
    ctx.fillStyle = `hsl(${q%360},55%,60%)`;
    for(var j = 0, s = 32; j < 5; j++)
    q & 2**(   j) && (ctx.fillRect(0,j*s,s,s), ctx.fillRect(4*s,j*s,s,s)),
    q & 2**(5 +j) && (ctx.fillRect(s,j*s,s,s), ctx.fillRect(3*s,j*s,s,s)),
    q & 2**(10+j) &&  ctx.fillRect(2*s,j*s,s,s);
}
gen(Math.random()*2**32, document.querySelector("canvas"));
for(var i=0; i<176; i++) {
    var c = document.createElement("canvas"); c.id='a'; c.width=160, c.height=160; 
    gen(Math.random()*2**32, c); document.querySelector("div#o").appendChild(c);
} 
</script>
<style>canvas#a{width:30;margin:4}
body{text-align:center;width:640;margin:auto;margin-top:9}</style>
```


# 10/03/2017

I came up with this version a few days later (which formed the base of pixicon v1 in Dec 2017):

![image](https://user-images.githubusercontent.com/1408749/74900311-5b81df00-536d-11ea-8fb5-a5c298e550b5.png)

It uses the hash as a seed to a **pseudo-random generator**, offering more flexibility. It reverses the pixel array, creating an xy reflection rather than just x. I also added HSL colors and 90-degree rotation for more variation. Unfortunately, the generated patterns aren't that nice looking or memorable.

```html
<input placeholder='Type here'oninput=gen(hash(this.value),document.querySelector('canvas'))><br>
<canvas width=192 height=192></canvas><div id=o></div>
<script>
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen(q, cnv) {
  var LCG=a=>_=>(a=Math.imul(9**9,a)>>>0)/2**32,
  rnd=LCG(q), s=8, sc=cnv.width/s, n=s*s, ctx=cnv.getContext("2d"); // s = size (8x8)
  ctx.fillStyle = "#EEE", ctx.fillRect(0,0,cnv.width,cnv.height);
  ctx.setTransform(1,0,0,1,0,0); // reset rotate
  if(rnd()>.5) ctx.rotate(Math.PI/2), ctx.translate(0,-cnv.width); // rotate 90
  for(var i=0,seq=[]; i<n/2; i++) seq[i]=rnd()>.5;
  seq = seq.concat(seq.slice().reverse()); // append reversed pattern
  for(var x=y=i=0; i<n; i++,x=i%s) {
      if(!i || i==n/2) ctx.fillStyle=`hsl(${rnd()*360},${25+rnd()*56}%,${32+rnd()*25}%)`;
      if(i && !x) y++;
      if(seq[i]) ctx.fillRect(x*sc,y*sc,sc,sc);
  }
}
gen(Math.random()*2**32, document.querySelector("canvas"));
for(var i=0; i<176; i++) {
    var c = document.createElement("canvas"); c.width=32, c.height=32; 
    gen(Math.random()*2**32, c); document.querySelector("div#o").appendChild(c);
} 
</script>
<style>canvas{margin:4}body{text-align:center;width:640;margin:auto;margin-top:9}</style>
</script>
```

```js
// notes:
oldcolor = `hsl(${rnd()*360},${25+rnd()*80}%,${25+rnd()*25}%)` // original colors
newcolor = `hsl(${rnd()*360},${25+rnd()*56}%,${32+rnd()*25}%)` // less saturated, less dark
newcolo2 = `hsl(${rng()*360},${25+rng()*50}%,${28+rng()*25}%)` // slightly modified
// later algorithm: generate specific number of pixels within range, then shuffle
for(var f = n/2/3.5, h = n/2/1.3, i = 0, u = ~~(rnd()*(h-f+1)+f); i<u; s++) a[i] = 1;
for(var v, i = n/2; i;) v = ~~(rnd()*i--), [a[i], a[v]] = [a[v], a[i]];
// Set canvas dimensions if not already set (performance boost). Not sure if still relevant
if(t.width !== q) {
  t.width = t.height = q,
  t.style.imageRendering = "-moz-crisp-edges",
  t.style.imageRendering = "pixelated";
}
// old HSL generator 1
    function HSL(col, sat, lit) {
        function round(i){return Math.round(i)}
        var H = round(col* (360/96) % 360);
        var S = round(20 + (sat/255 * 80 % 80));
        var L = round(25 + (lit/255 * 26 % 26));
        return "hsl("+H+","+S+"%,"+L+"%)";
    }
// old HSL generator 2
function z(t, r, e, i=0) {
    var set = [
        [999*t%360, 24+80*r%40, 26+70*e%40],
        [999*t%360, 9*r%10, 15+36*e%50],
        [999*t%360, 14*r%40, 37+36*e%40]
    ];
    return "hsl("+ ~~set[i][0] +","+ ~~set[i][1] +"%,"+ ~~set[i][2] +"%)";
}

```

A slight update to this version using horizontal flipping:

![](https://user-images.githubusercontent.com/1408749/44134885-ad034b72-a034-11e8-8742-47a88f43242e.png)

```html
<input placeholder='Type here'oninput=gen(hash(this.value),document.querySelector('canvas'))><br>
<canvas width=190 height=190></canvas><div id=o></div>
<script>
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen(q, cnv) {
  var LCG=a=>_=>(a=Math.imul(9**9,a)>>>0)/2**32,
  rnd=LCG(q), s=10, sc=cnv.width/s, n=s*s, ctx=cnv.getContext("2d");
  ctx.fillStyle = "#EEE", ctx.fillRect(0,0,cnv.width,cnv.height);
  ctx.setTransform(1,0,0,1,0,0); // reset rotate
  ctx.rotate(Math.PI/2), ctx.translate(0,-cnv.width); // rotate 90
  for(var i=0,seq=[]; i<n/2; i++) seq[i]=rnd()>.5;
  for(var i=0; i<n/2; i++) seq.push(seq[n/2-i-(n/2-i-1)%s+i%s-1]);
  for(var x=y=i=0; i<n; i++,x=i%s) {
      if(!i || i==n/2) ctx.fillStyle=`hsl(${rnd()*360},${25+rnd()*56}%,${32+rnd()*25}%)`;
      if(i && !x) y++;
      if(seq[i]) ctx.fillRect(x*sc,y*sc,sc,sc);
  }
}
gen(Math.random()*2**32, document.querySelector("canvas"));
for(var i=0; i<176; i++) {
    var c = document.createElement("canvas"); c.width=30, c.height=30; 
    gen(Math.random()*2**32, c); document.querySelector("div#o").appendChild(c);
} 
</script>
<style>canvas{margin:4}body{text-align:center;width:640;margin:auto;margin-top:9}</style>
```

This version uses more sophisticated pixel drawing method, allowing for random pixel densities:

```html
<input placeholder='Type here'oninput=gen(hash(this.value),document.querySelector('canvas'))><br>
<canvas width=190 height=190></canvas><div id=o></div>
<script>
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen(q, cnv) {
  var LCG=a=>_=>(a=Math.imul(9**9,a)>>>0)/2**32,
  rnd=LCG(q), s=10, n=s*s, a=[], ctx=cnv.getContext("2d");
  ctx.fillStyle = "#EEE", ctx.fillRect(0,0,cnv.width,cnv.height);
  ctx.setTransform(1,0,0,1,0,0);
  ctx.rotate(Math.PI/2), ctx.translate(0, -cnv.width);
  for(var i = 0,r = rnd(), u = 0|(2*r*n+8*r+n)*.125; i < u; i++) a[i] = 1;
  for(var i = 0|n/2, v; i;) v = 0|rnd() * i--, [a[i], a[v]] = [a[v], a[i]];
  for(var i=0; i<n/2; i++) a.push(a[n/2-i-(n/2-i-1)%s+i%s-1]);
  for(var x=y=i=0, o = cnv.width/s; i < n; i++, x = i%s)
    (!i || i==n/2) && (ctx.fillStyle=`hsl(${rnd()*360},${25+rnd()*50}%,${28+rnd()*25}%)`),
    (i && !x) && y++,
    (a[i]) && ctx.fillRect(o*x, o*y, o, o);
}

gen(Math.random()*2**32, document.querySelector("canvas"));
for(var i=0; i<176; i++) {
    var c = document.createElement("canvas"); c.width=30, c.height=30; 
    gen(Math.random()*2**32, c); document.querySelector("div#o").appendChild(c);
} 
</script>
<style>canvas{margin:4}body{text-align:center;width:640;margin:auto;margin-top:9}</style>
```

<!--
Two colors as separate layers (newer version, not sure if I have code of this revision):
![](https://user-images.githubusercontent.com/1408749/44201988-b43d3f80-a118-11e8-8025-80d2c59a7c2e.png)
Here is the code for the 2-color layer version:
```html
<input><br><canvas width=128 height=128></canvas><script>
var cnv = document.querySelector("canvas"), ctx = cnv.getContext("2d"),
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen() {
    var LCG=s=>_=>((s=Math.imul(9**10,s))>>>0)/2**32, rnd = LCG(hash(this.value));
    var s = 8, sc = cnv.width/s, n = s*s;
    var ctx = cnv.getContext("2d");
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.clearRect(0, 0, cnv.width, cnv.height);
    ctx.rotate(90 * Math.PI / 180), ctx.translate(0, -cnv.width);
    for(var j = 0; j < 2; j++) {
        ctx.fillStyle = `hsl(${rnd()*360},${21+rnd()*25}%,${(j?9:44)+rnd()*22}%)`;
        for(var seq = [], i = 0; i < n/2; i++) {seq[i] = rnd() > .5;}
        for(var i=0, arr2=[]; i<seq.length; i++) arr2[i]=seq[i-2*(i%8)+8-1];
        seq = seq.concat(arr2.reverse());
        for(var x=y=i=0; i<n; i++,x=i%s) {
            if(i !== 0 && x === 0) y++;
            if(seq[i]) ctx.fillRect(x*sc, y*sc, sc, sc);
        }
    }
}
document.querySelector("input").oninput = gen; gen()
</script>
```
-->

# Pixicon v2

_Ultimately I plan to rewrite pixicon for v3. Pixicon 2 was mostly experimental and got a bit out of hand with the code size and bugs. So I won't add any code here._

The second version of pixicon skyrocketed in code size, in an effort to add triangle shapes into the mix. The initial version combined the horizontal reflection mode with the reversed mode, to maximize the variety of patterns. Unfortunately the xy patterns still look pretty messy. The horizontal reflection mode also doesn't look too good when the canvas is rotated 90 degrees.

![](https://user-images.githubusercontent.com/1408749/75085501-16d67f00-54f8-11ea-94f8-394d4f73cdef.png)

Later I added four-fold symmetry (however not fully diagonally symmetric), which greatly improved the look/feel of the icons. In some cases I used two alternating patterns.
Compare the same icons using pixel vs. triangle mode. 

![](https://user-images.githubusercontent.com/1408749/44135563-9091eb44-a037-11e8-8593-3d260853a48d.png)

One of the main issues with this scheme is that true symmetry was not a guarantee, particularly when using triangles in the diagonal symmetry mode. I also wasn't 100% happy with the color usage and wanted to find ways to get more variable color schemes algorithmically.

Eventually I came up with this proof of concept (none of these changes have been committed, as it's only experimental):

![](https://user-images.githubusercontent.com/1408749/74900106-c2eb5f00-536c-11ea-9a98-401c7ec867f2.gif)

I forced diagonal symmetry, and hard-coded a fix for the triangles to reflect properly. Then added a hard-coded set of 1000+ palettes.

The major difference is that the background color can now vary, leading to some interesting textures, however the pattern design itself is often harder to discern as a result. Having a prominent background color often made the image too 'busy' and hindered the 'shape' of the image and made it less recognizable. I also encountered some unavoidable anti-aliasing issues with the triangles that are really annoying.

I decided to take the triangles away, and reduce the size of the background, so that the border patterns were more discernable:

![](https://user-images.githubusercontent.com/1408749/74905604-993a3400-537c-11ea-8352-4fa04066467a.gif)

I think this works well, as it still gives a bit of 'body' to the image rather than have everything just get splattered onto a white canvas. I may also add differing patterns of the background, such as a brighter centerpiece, so that not all patterns will be dark in the middle.

Also, as nice as those color palettes are, they aren't randomly generated. All 1500+ palettes take up a good 50kB of code so that's not good. I'll mostly use them as references to create an algorithmic generator that gets close.

# Pixicon v3

I plan to rewrite pixicon to be significantly shorter and more efficient than v2. I will also remove the triangles for now and focus on squares/pixels. After I get a rock solid pattern and palette generator, with tons of variety and no ugly modes, then I will see if I can add more shapes later. 

However, there is a ton of unexplored potential in how these patterns can be generated. A radically-symmetric patch is just the tip of the iceberg (albeit one of the most striking ones).

## Concept

The direction I'm headed in is that of layers. The big revelation in pixicon v2 was that of multiple draws (or passes) on top of each other, using different colors each time. I originally started with 3 such draws: Pattern 1, Pattern 2, which gets painted over 1, and the 'Cross', which occupies the yet-untouched horizontal and vertical lines of symmetry.

Going forward, I want to formalize that construction:

1. Background layer. One pass, one color. Typically a square at least one pixel less than the canvas. 3x3 centerpiece can be omitted (or brightened?)
2. Pattern layer. Two passes, two colors. This is what defines the pattern to be used in the 4 quadrants. Different types of pattern symmetry and alternating patterns should be employed. Also a 'wide' mode for when cross section is same color as this layer.
3. The 'top' layer. This is typically what colors the 'Cross' of the image. however I am considering adding different modes, for example perhaps a 3x3 centerpiece pattern, an X cross, or a pattern which goes along the edge as a 'frame'. Not sure if it should be one color or not.


## Palette design

Four colors should be good enough for the full icon. Maybe a bit of color math can be used to make it a bit flashier.

Constructing the palette should be done by choosing different settings such as:

1. Brightness gradient variants - how much the light/dark contrast should be, whether to skew towards one or the other.
2. Saturation variants - how much saturation should be used in colors, the contrast between saturation in colors, whether to use no saturation in some cases.
3. Hue variants - whether to use 1 or 2 hues, or a 3-color 'gradient'. Ideally no 2 hues should be visually similar.

Then the final palette is constructed from the above settings.

Things to avoid:
1. Extreme light colors or extreme dark colors. We want the icons to blend into any background.
2. Color clash. Colors that just don't look good together, usually due to too high or too similar perceived brightness.

To check if two colors are different enough, I can use a "Euclidean distance" of two RGB colors:
```js
function coldis(c1, c2) {
  var rd = c1[0]-c2[0], gd = c1[1]-c2[1], bd = c1[2]-c2[2];
  return Math.sqrt(rd*rd + gd*gd + bd*bd);
}
```

## Pattern design

I definitely want to stick with the 11x11 size, as it's small enough to differentiate at 32x32 or 48x48 sizes.

It will be best to designing the pattern procedurally. Choosing the base pattern, background, the inner pattern, and the overlay pattern.