#### [Elements by tagname](https://eloquentjavascript.net/14_dom.html#i_VSftnyRTsV)

```html
<!doctype html>

<h1>Heading with a <span>span</span> element.</h1>
<p>A paragraph with <span>one</span>, <span>two</span>
  spans.</p>

<script>
  var nodes = [];
  
  function byTagName(node, tagName) {
    var currentTagName = node.nodeName;
    var currentTagNameLowerCase = currentTagName.toLowerCase();
    var children = node.childNodes;
    
    //Check if current nodename is the same as tagName
    if (currentTagNameLowerCase === tagName) {
      nodes.push(node);  //Places current node in array
    } 
    
    //Check if it has children
    if (children) {
      for (var i = 0; i < children.length ; i++) {
        var childNode = children[i];
        
        // Check those children as well
        byTagName(childNode, tagName);
      }
    }
  }
  
  byTagName(document.body, "h1")
  console.log(nodes.length)
</script>

```