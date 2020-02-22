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

# Pixicon2

![](https://user-images.githubusercontent.com/1408749/44135563-9091eb44-a037-11e8-8593-3d260853a48d.png)

Eventually I tried exploring more types of symmetry, and added triangles. The triangles required quite a bit of complicated code, and I have since decided to go back to just pixels/squares to simplify things.


I wanted to have highly variable color schemes that looked nice, and came up with this using a list of ~1800 palettes (50kB):

![output_4pBpkZ](https://user-images.githubusercontent.com/1408749/74900106-c2eb5f00-536c-11ea-9a98-401c7ec867f2.gif)

Ultimately the triangles were confusing me on how to reflect/rotate them to achieve the proper symmetry, so sticking with squares seemed best. I encountered some unavoidable anti-aliasing issues that are really annoying.

I also felt that having a prominent background color made the image too 'busy' and hindered the 'shape' of the image and made it less recognizable. I decided on this instead:

![](https://user-images.githubusercontent.com/1408749/74905604-993a3400-537c-11ea-8352-4fa04066467a.gif)

Of course this is also using the 50kB palette set, which is too large and has some 'bad' palettes that are too bright or overly-saturated. Ultimately I need a way to generate random palettes that look at good and varied as above. And combine multiple different symmetry types to form the actual patterns.