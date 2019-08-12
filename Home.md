```diff
module: openconfig-interfaces 
    +--rw interfaces 
       +--rw interface* [name] 
          +--rw name             -> ../config/name 
          +--rw config
          |  +--rw name?            string 
          |  +--rw type             identityref 
          |  +--rw mtu?             uint16 
-          |  +--rw loopback-mode?   boolean 
          |  +--rw description?     string 
          |  +--rw enabled?         boolean 
```
<code> _This text will be italic_ **this text will be bold**   </code>
<mark>Marked text</mark>
```text
#comment
x = 0
x = 2 + 2
what is x
```

- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `#f03c15`
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `#c5f015`
- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `#1589F0`

```diff
+ this will be highlighted in green
- this will be highlighted in red
+          +--rw config
          |  +--rw name?            string 
```
```html
<span style="color:red">text in red</span>
```
```diff
- text in red
+ text in green
! text in orange
# text in gray
```
Sometimes you want to :monkey: around a bit ...Consult the [Emoji Cheat Sheet](https://www.emojicopy.com) for a list of all supported emoji codes. :thumbsup:

References: 

1. https://code-examples.net/en/q/afa046
2. https://stackoverflow.com/questions/11509830/how-to-add-color-to-githubs-readme-md-file 