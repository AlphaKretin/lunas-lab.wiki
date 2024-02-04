Based on the Himmel Edition patch of the PC release, though I expect most will transfer.

Majority of game data is in `.dat` files with LNK header. These can be extracted with [AE Visual Novel Tools](https://github.com/niksaak/ae), under the Archive Tool heading, using the "[DAT] KID Engine LiNK" format.

Extracted graphics e.g. from `bg.dat` or `chara.dat` are `.cps` files. AE can also convert these, under the Image Tool heading, using the "[CPS] KID Engine CPS" format.

Extracted audio e.g. from `bgm.dat` are `.waf` files. AE can also convert these, under the Audio Tool heading, using the only available conversion, "KID Engine WAF to RIFF Wave".
