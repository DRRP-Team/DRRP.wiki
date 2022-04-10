## How to split fonts strips (like DRFONTA.png and DRFONTR.png) by chars?
```sh
convert -crop 9x12 DRFONTR.png char%03d.png
```

## How to find text in the Project?
```sh
grep -rn . -e "Put your text here" --exclude-dir=.git -I
```

## How to update localization
```sh
./tools/updateLocalization.sh
```
Or use GitHub Action

## How to update monsters' health and damages
```sh
./tools/updateBalance.sh
```
Or use GitHub Action

## How to depack maps (to UDMF map data and ACS scripts)
```sh
./tools/depack_maps.sh
```

## How to update (generate) final credits
```sh
./TEMP/generate_credits.sh
```