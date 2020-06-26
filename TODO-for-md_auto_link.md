# Generalize it before publish to market
## include [keyword], exclude [keyword]\(url\)
  "\[.+?\](?!\(.*\))"
  the range is explicit, so I can convert multiple keyword with re.finditer()
## start with prefix exclude [keyword] of course
  "(?<=^prefix)[^\[\]]+$"