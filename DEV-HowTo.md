## How to split fonts strips (like DRFONTA.png and DRFONTR.png) by chars?
```sh
convert -crop 9x12 DRFONTR.png char%03d.png
```