My hash icon adventures.

# 05/03/2017

I originally wrote a GitHub-like generator, with a very simple premise:

- A 32-bit hash is provided as input. 3 bytes of the hash represent the RGB colors.
- The 4th and final byte represents a pixel pattern. This pattern is then flipped horizontally.

![image](https://user-images.githubusercontent.com/1408749/74900596-55d8c900-536e-11ea-888c-b88ed1d1510b.png)

Very limited, but it's a start. Here is code for a _2-color version_:

```html
<input><br><canvas width=128 height=128></canvas><script>
var cnv = document.querySelector("canvas"), ctx = cnv.getContext("2d"),
hash=s=>{for(var i=0,h=9;i<s.length;)h=Math.imul(h^s.charCodeAt(i++),9**9);return h^h>>>9}
function gen() {
    ctx.clearRect(0, 0, 128, 128);
    for(let i = 0, n = 32, q = hash(this.value); i < 2; i++, q ^= 9**10) {
        ctx.beginPath();
        for(let j = 0; j < n; j += 2) {
            if(q&255 & Math.pow(2,j))
                ctx.rect(0*n, j/2*n, n, n),  ctx.rect(3*n, j/2*n, n, n);
            if(q&255 & Math.pow(2,j+1))
                ctx.rect(1*n, j/2*n, n, n),  ctx.rect(2*n, j/2*n, n, n);
        }
        ctx.fillStyle = "#"+(q>>>8).toString(16).padStart(6,0), ctx.fill(); 
    }
}
document.querySelector("input").oninput = gen;
</script>
```

# 10/03/2017

Soon after I came up with this version:

![image](https://user-images.githubusercontent.com/1408749/74900311-5b81df00-536d-11ea-8fb5-a5c298e550b5.png)

It uses the hash as a seed to a pseudo-random generator, which offers more flexibility. It reverses the pixel array which creates an x-y reflection rather than just x. I also gave a 90-degree rotation mode. Unfortunately, the generated patterns aren't very nice looking or memorable. I also opted to use HSL colors.

A slight update to this version brings back horizontal flipping only:

![](https://user-images.githubusercontent.com/1408749/44134885-ad034b72-a034-11e8-8742-47a88f43242e.png)

Two colors as separate layers:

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

# Pixicon2

![](https://user-images.githubusercontent.com/1408749/44135563-9091eb44-a037-11e8-8593-3d260853a48d.png)

Eventually I tried exploring more types of symmetry, and added triangles. The triangles required quite a bit of complicated code, and I have since decided to go back to just pixels/squares to simplify things.


I wanted to have highly variable color schemes that looked nice, and came up with this using a list of ~1800 palettes (50kB):

![output_4pBpkZ](https://user-images.githubusercontent.com/1408749/74900106-c2eb5f00-536c-11ea-9a98-401c7ec867f2.gif)

Ultimately the triangles were confusing me on how to reflect/rotate them to achieve the proper symmetry, so sticking with squares seemed best. I encountered some unavoidable anti-aliasing issues that are really annoying.

I also felt that having a prominent background color made the image too 'busy' and hindered the 'shape' of the image and made it less recognizable. I decided on this instead:

![](https://user-images.githubusercontent.com/1408749/74905604-993a3400-537c-11ea-8352-4fa04066467a.gif)

Of course this is also using the 50kB palette set, which is too large and has some 'bad' palettes that are too bright or overly-saturated. Ultimately I need a way to generate random palettes that look at good and varied as above. And combine multiple different symmetry types to form the actual patterns.