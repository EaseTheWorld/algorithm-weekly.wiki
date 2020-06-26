# Generalize it before publish to market
1. include [keyword], excluding [keyword]\(url\)
  "\[.+?\](?!\(.*\))"
  the range is explicit, so I can convert multiple keyword with re.finditer()
2. start with prefix, excluding the first case
  "(?<=^prefix)[^\[\]]+$"