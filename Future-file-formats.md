The goal of FoxLib is to be able to read and write every Fox Engine data format. Here is a bounty list of file formats to consider supporting in the near future, ranked by ease of reversing and need for modding.

# Formats reversed but currently without tooling
1. [nta](https://metalgearmodding.wikia.com/wiki/NTA)
2. [vfx](https://metalgearmodding.wikia.com/wiki/VFX)

# Formats easiest to reverse
1. tcvp (almost trivial)
2. ladb (exists in non-binary format in GZ)
3. fstb (close to done)
4. grxoc (appears simple)
5. fclo
6. fdes
7. ftdp
8. gpfp (very similar to ftdp)
9. grxla
10. obr
11. obrb
12. ~~vfx (fx_tpp_splbrdwng01_s1.vfx exists in fox2 and binary format)~~

# Formats most urgently wanted
1. fcnp
2. frdv
3. ~~vfx~~
4. geom/geoms
5. ~~htre (terrain import/export)~~
6. ~~tre2 (terrain import/export)~~
7. nav2
8. ~~fstb (for custom levels)~~
9. twpf (for custom levels)