```html
<style>
  .trail { /* className for the trail elements */
    position: absolute;
    height: 6px; width: 6px;
    border-radius: 3px;
    background: teal;
  }
  body {
    height: 300px;
  }
</style>

<script>
let stip = [];
  
for (i = 0; i < 12; i++) {
    let mousetrail = document.createElement("div");
    mousetrail.className = "trail"
    document.body.appendChild(mousetrail);
    stip.push(mousetrail);
	//aanmaken div in body
}
  
  let huidigeStip = 0;
  
  window.addEventListener("mousemove", move)
  
  function move(a) {
  let dot = stip[huidigeStip];
   dot.style.left = (a.pageX - 3) + "px";
   dot.style.top = (a.pageY - 3) + "px";
   huidigeStip = (huidigeStip + 1) % stip.length;
  }
</script>
```