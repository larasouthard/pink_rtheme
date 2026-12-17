# pink_rtheme

1. Download 'pink.rstheme'
2. Run this code:
```
rstudioapi::addTheme(file.choose(),
  apply = TRUE,
  force = TRUE)
```
3. cd to theme directory
4. Enjoy :)

If you love rainbow parentheses, like me and it doesn't work with this theme, run this after installation. It could just need a session restart:
```
rstudioapi::writeRStudioPreference(rainbow_parentheses", TRUE)
```
